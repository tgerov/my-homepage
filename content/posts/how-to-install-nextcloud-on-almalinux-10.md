---
title: "How to Install Nextcloud on AlmaLinux 10"
date: 2026-12-12
draft: false
tags: ["Nextcloud", "AlmaLinux", "Rocky Linux", "Linux", "Nginx", "PHP", "MariaDB"]
---

## Introduction

Nextcloud is a free and open-source, self-hosted cloud platform for storing, synchronizing, and sharing files, calendars, and contacts. It provides an alternative to Google Drive and Dropbox while giving you control over your data.

In this tutorial, we'll build the foundation for a production-ready Nextcloud deployment on AlmaLinux 10 or Rocky Linux 10. We'll configure a dedicated PHP-FPM pool, keep SELinux in enforcing mode, and automate TLS certificate renewal.

We'll use the following software stack:

- AlmaLinux 10 or Rocky Linux 10
- Nginx
- PHP 8.4 with PHP-FPM
- MariaDB 11.8
- Nextcloud
- Certbot (Let's Encrypt) for SSL/TLS certificates

## Prerequisites

- AlmaLinux 10 or Rocky Linux 10.
- A domain or subdomain with a DNS record pointing to the server's IP address.
- SELinux enabled in Enforcing mode.
- Firewalld enabled and running.
- Root access to the server.

In this tutorial, we will use `cloud.gerov.eu`. Replace it with your own domain wherever applicable. All commands are executed as root.

## Step 1: Update Your System

```bash
dnf upgrade -y
```

## Step 2: Install Required Dependencies

EPEL (Extra Packages for Enterprise Linux) provides additional packages for Enterprise Linux distributions.

```bash
dnf install -y epel-release yum-utils unzip curl wget bash-completion policycoreutils-python-utils bzip2
```

## Step 3: Enable the CRB Repository

CRB (CodeReady Builder) provides additional development libraries and dependencies, including dependencies required by some EPEL packages.

```bash
crb enable
```

Verify the enabled repositories:

```bash
dnf repolist
```

## Step 4: Install Nginx and Certbot

Nginx will serve our Nextcloud instance. Certbot obtains and renews free SSL/TLS certificates from Let's Encrypt.

```bash
dnf install -y nginx certbot
```

### Configure Firewalld

Install firewalld if needed, start it, and enable it at boot.

```bash
dnf install -y firewalld
systemctl enable --now firewalld
```

Allow HTTP and HTTPS traffic:

```bash
firewall-cmd --add-service={http,https} --permanent
firewall-cmd --reload
```

### Start and Enable Nginx

```bash
systemctl enable --now nginx
```

### Obtain an SSL/TLS Certificate

```bash
certbot certonly --webroot -w /usr/share/nginx/html/ -d cloud.gerov.eu
```

Follow the interactive prompts. Ensure that your domain resolves to the server and port 80 is publicly accessible.

## Step 5: Configure Nginx for Nextcloud

Create a new configuration file at `/etc/nginx/conf.d/your-domain.conf`. In our example:

```bash
vi /etc/nginx/conf.d/cloud.gerov.eu.conf
```

Copy the configuration from [here](https://git.gerov.eu/tsvetan/nextcloud/src/branch/main/cloud.example.com.conf) into the file.

Update both `server_name` directives (HTTP and HTTPS) with your own domain. In our example:

```nginx
server_name cloud.gerov.eu;
```

Update the certificate paths:

```nginx
ssl_certificate     /etc/letsencrypt/live/your-domain/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/your-domain/privkey.pem;
```

In our example:

```nginx
ssl_certificate     /etc/letsencrypt/live/cloud.gerov.eu/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/cloud.gerov.eu/privkey.pem;
```

### Create the Nextcloud Document Root

```bash
mkdir /var/www/nextcloud -p
```

### Configure SELinux

Define and apply a persistent SELinux context allowing Nginx to read the document root:

```bash
semanage fcontext -a -t httpd_sys_content_t "/var/www/nextcloud(/.*)?"
restorecon -Rv /var/www/nextcloud
```

### Test and Restart Nginx

```bash
nginx -t
```

If the configuration test succeeds:

```bash
systemctl restart nginx
```

### Reconfigure Certbot

Update the renewal configuration to use the new document root:

```bash
certbot reconfigure --cert-name cloud.gerov.eu --webroot-path /var/www/nextcloud
```

Test certificate renewal:

```bash
certbot renew --cert-name cloud.gerov.eu --dry-run
```

Once the dry run succeeds, start Certbot’s automatic renewal timer and enable it at boot.

```bash
systemctl enable --now certbot-renew.timer
```

## Step 6: Install PHP 8.4 and PHP-FPM

Install PHP 8.4 and the required extensions:

```bash
dnf install -y php8.4 php8.4-cli php8.4-gd php8.4-mbstring php8.4-intl php8.4-pecl-apcu php8.4-mysqlnd php8.4-opcache php8.4-process php8.4-fpm php8.4-pecl-zip
```

### Step 6.1: Create a Dedicated Nextcloud User

```bash
useradd nextcloud
```

### Step 6.2: Configure a Dedicated PHP-FPM Pool

Create `/etc/php-fpm.d/nextcloud.conf`:

```bash
vi /etc/php-fpm.d/nextcloud.conf
```

Add the following configuration:

```ini
[nextcloud]

user = nextcloud
group = nextcloud

listen = /run/php-fpm/nextcloud.sock
listen.owner = nextcloud
listen.group = nginx
listen.mode = 0660

pm = dynamic
pm.max_children = 32
pm.start_servers = 4
pm.min_spare_servers = 4
pm.max_spare_servers = 8
pm.max_requests = 500

request_terminate_timeout = 3600s

clear_env = yes
env[PATH] = /usr/local/bin:/usr/bin:/bin
env[TMP] = /tmp
env[TMPDIR] = /tmp
env[TEMP] = /tmp
catch_workers_output = yes

security.limit_extensions = .php

php_admin_value[memory_limit] = 512M
php_admin_value[upload_max_filesize] = 10G
php_admin_value[post_max_size] = 11G
php_admin_value[max_execution_time] = 3600
php_admin_value[max_input_time] = 3600
php_admin_value[max_input_vars] = 10000

php_admin_value[output_buffering] = 0
php_admin_flag[log_errors] = on
php_admin_flag[display_errors] = off

php_admin_value[apc.enabled] = 1
```

This example allows up to 32 simultaneous PHP requests. To estimate `pm.max_children`, divide the memory available to this pool by the average memory usage of a busy worker and round down. Reserve memory for the operating system, MariaDB, Nginx, and other services.

The Nginx configuration in Step 5 limits each request to `512M`. Nextcloud clients that split uploads into chunks can upload larger files. To accept a 10 GB file in a single request, set `client_max_body_size 11G;` in the Nextcloud server block, then test and reload Nginx with `nginx -t && systemctl reload nginx`.

### Step 6.3: Set Nextcloud Directory Ownership and Permissions

```bash
chown nextcloud:nginx /var/www/nextcloud
chmod 750 /var/www/nextcloud/
```

### Step 6.4: Start and Enable PHP-FPM

Test the PHP-FPM configuration:

```bash
php-fpm -t
```

If the test succeeds, start PHP-FPM and enable it at boot:

```bash
systemctl enable --now php-fpm
```

## Step 7: Install and Configure MariaDB

In this tutorial, we will use MariaDB 11.8.

```bash
dnf install -y mariadb11.8 mariadb11.8-server
```

### Start and Enable MariaDB

```bash
systemctl enable --now mariadb
```

### Harden the Default Installation

```bash
mysql_secure_installation
```

The individual prompts are not covered in this tutorial, as the process is interactive and straightforward.

### Step 7.1: Create the Nextcloud Database and Database User

To start the MariaDB command-line interface:

```bash
mariadb -uroot
```

Execute the following SQL commands:

```sql
CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'password';
CREATE DATABASE IF NOT EXISTS nextcloud CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
GRANT ALL PRIVILEGES on nextcloud.* to 'nextcloud'@'localhost';
```

Replace `password` with a strong, unique password.

You can quit the prompt by entering:

```sql
quit;
```

## Step 8: Install Nextcloud

Download the latest Nextcloud release:

```bash
cd ~
wget https://download.nextcloud.com/server/releases/latest.zip
```

### Step 8.1: Extract the Nextcloud Archive

```bash
unzip latest.zip
cp -R nextcloud/. /var/www/nextcloud/
```

Using `nextcloud/.` copies the contents, including hidden files, without creating an additional nested directory.

### Step 8.2: Create the Nextcloud Data Directory

```bash
mkdir /var/www/nextcloud/data
```

### Step 8.3: Set Ownership

```bash
chown -R nextcloud:nginx /var/www/nextcloud/
```

### Step 8.4: Configure SELinux

Allow Nextcloud to write to its data, config, and apps directories:

```bash
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/nextcloud/data(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/nextcloud/config(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/nextcloud/apps(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/nextcloud/.htaccess'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/nextcloud/.user.ini'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/nextcloud/3rdparty/aws/aws-sdk-php/src/data/logs(/.*)?'

restorecon -Rv /var/www/nextcloud

setsebool -P httpd_can_network_connect on
```

### Step 8.5: Complete the Nextcloud Web Installation

Open your browser and navigate to [https://your.domain](https://your.domain). In our example, we will use [https://cloud.gerov.eu](https://cloud.gerov.eu).

Follow the on-screen instructions to create your administrator account and complete the installation. Use `/var/www/nextcloud/data` as the data directory and select MySQL/MariaDB as the database type.

Enter the MariaDB credentials created in Step 7.1:

| Parameter | Value |
| --- | --- |
| Database user | `nextcloud` |
| Database password | Your previously configured password |
| Database name | `nextcloud` |
| Database host | `localhost` |

Click **Install** to complete the installation.

**Reference:** [Nextcloud installation guide for CentOS 8](https://docs.nextcloud.com/server/latest/admin_manual/installation/example_centos.html)
