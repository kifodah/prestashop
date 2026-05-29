# PrestaShop Installation on AWS EC2

## Project Overview

This project demonstrates how to deploy a PrestaShop e-commerce application on an AWS EC2 Ubuntu server using:

* Apache Web Server
* MySQL Database
* PHP
* AWS EC2

The setup provides a complete environment for hosting and managing a PrestaShop online store.

---

# Architecture

* **Cloud Provider:** AWS
* **Compute Service:** EC2
* **Operating System:** Ubuntu Server 26.04 LTS
* **Web Server:** Apache2
* **Database:** MySQL
* **Backend Language:** PHP
* **E-commerce Platform:** PrestaShop 8.1.5

---

# EC2 Configuration

| Component      | Configuration                    |
| -------------- | -------------------------------- |
| Instance Type  | t3.micro                         |
| Storage        | 20 GB gp3                        |
| OS             | Ubuntu Server 26.04 LTS          |
| Security Group | SSH (22), HTTP (80), HTTPS (443) |

---

# Security Group Rules

| Type  | Protocol | Port | Source   |
| ----- | -------- | ---- | -------- |
| SSH   | TCP      | 22   | My IP    |
| HTTP  | TCP      | 80   | Anywhere |
| HTTPS | TCP      | 443  | Anywhere |

---

# Step 1: Launch EC2 Instance

1. Login to AWS Console
2. Navigate to EC2 Dashboard
3. Click **Launch Instance**
4. Configure:

   * Ubuntu Server 26.04 LTS
   * t3.micro
   * Create or select key pair
   * Configure storage and security group

---

# Step 2: Connect to EC2 via SSH

```bash
chmod 400 "prestakey.pem"
ssh -i "prestakey.pem" ubuntu@YOUR_PUBLIC_DNS
```

---

# Step 3: Update Ubuntu Server

```bash
sudo apt update && sudo apt upgrade -y
```

---

# Step 4: Install Apache Web Server

```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```

Verify Apache status:

```bash
sudo systemctl status apache2
```

---

# Step 5: Install MySQL Server

```bash
sudo apt install mysql-server -y
```

Secure MySQL installation:

```bash
sudo mysql_secure_installation
```

Recommended options:

* Remove anonymous users → Yes
* Disallow root login remotely → Yes
* Remove test database → Yes
* Reload privilege tables → Yes

---

# Step 6: Install PHP and Required Extensions

```bash
sudo apt install php php-cli php-common php-mysql php-xml php-gd php-curl php-intl php-mbstring php-zip php-bcmath unzip curl -y
```

---

# Step 7: Create PrestaShop Database

Login to MySQL:

```bash
sudo mysql
```

Create database and user:

```sql
CREATE DATABASE prestashop;
CREATE USER 'prestashopuser'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON prestashop.* TO 'prestashopuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

# Step 8: Download and Configure PrestaShop

Move to temporary directory:

```bash
cd /tmp
```

Download PrestaShop:

```bash
wget https://github.com/PrestaShop/PrestaShop/releases/download/8.1.5/prestashop_8.1.5.zip
```

Extract files:

```bash
unzip prestashop_8.1.5.zip
sudo mkdir -p /var/www/html/prestashop
sudo unzip prestashop.zip -d /var/www/html/prestashop
```

Set permissions:

```bash
sudo chown -R www-data:www-data /var/www/html/prestashop
sudo chmod -R 755 /var/www/html/prestashop
```

---

# Step 9: Configure Apache Virtual Host

Create Apache configuration file:

```bash
sudo nano /etc/apache2/sites-available/prestashop.conf
```

Add the following configuration:

```apache
<VirtualHost *:80>
    ServerAdmin admin@example.com
    DocumentRoot /var/www/html/prestashop

    <Directory /var/www/html/prestashop>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/prestashop_error.log
    CustomLog ${APACHE_LOG_DIR}/prestashop_access.log combined
</VirtualHost>
```

Enable Apache rewrite module:

```bash
sudo a2enmod rewrite
```

Enable the site:

```bash
sudo a2ensite prestashop.conf
```

Disable default Apache site:

```bash
sudo a2dissite 000-default.conf
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# Step 10: Complete PrestaShop Installation

Open your browser:

```text
http://YOUR_PUBLIC_IP
```

Follow the installation wizard and provide:

* Store Name
* Country
* Admin Email
* Admin Password
* Database Name: prestashop
* Database User: prestashopuser
* Database Password: StrongPassword123!

Click **Install Now**.

---

# Step 11: Secure the Installation

Remove installation folder:

```bash
sudo rm -rf /var/www/html/prestashop/install
```

Rename admin folder:

```bash
cd /var/www/html/prestashop
sudo mv admin admin_secure
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# Step 12: Access the Application

## Storefront

```text
http://YOUR_PUBLIC_IP
```

## Admin Dashboard

```text
http://YOUR_PUBLIC_IP/admin_secure
```

---

# Features

* Cloud-hosted PrestaShop deployment
* Apache web server configuration
* MySQL database integration
* PHP environment setup
* Secure admin configuration
* AWS EC2 deployment

---

# Future Improvements

* Configure SSL using Let's Encrypt
* Use Route 53 custom domain
* Configure automated backups
* Implement CI/CD pipeline
* Dockerize the application
* Add monitoring with CloudWatch

---

# Author

Ayomikun Muhammed

---
