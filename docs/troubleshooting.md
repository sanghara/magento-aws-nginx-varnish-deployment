# Troubleshooting & Issues Faced

This document captures real issues encountered during the Magento deployment and how they were resolved step-by-step.

---

## 1. MySQL GPG Key Error

**Issue:**
apt update failed due to invalid/expired MySQL repository key.

**Error:**
EXPKEYSIG MySQL Release Engineering

**Root Cause:**
Expired GPG key in MySQL repository.

**Resolution Steps:**
- Removed old repository
- Added new key using keyring method:

curl -fsSL https://repo.mysql.com/RPM-GPG-KEY-mysql-2023 | sudo gpg --dearmor -o /usr/share/keyrings/mysql.gpg

- Re-added repository using signed-by option

---

## 2. PHP Repository Key Issue

**Issue:**
apt update failed with unsupported key format

**Error:**
unsupported filetype

**Root Cause:**
Incorrect GPG key format

**Resolution Steps:**

curl -fsSL https://packages.sury.org/php/apt.gpg | sudo gpg --dearmor -o /usr/share/keyrings/php.gpg

---

## 3. Redis Service Not Starting

**Issue:**
Failed to enable Redis service

**Error:**
Refusing to operate on alias name

**Root Cause:**
Wrong service name used

**Resolution Steps:**

sudo systemctl enable redis-server
sudo systemctl start redis-server
redis-cli ping

---

## 4. Permission Denied in Magento

**Issue:**
Missing write permissions to /var/www/magento/app/etc

**Root Cause:**
Incorrect ownership

**Resolution Steps:**

sudo groupadd clp
sudo usermod -aG clp test-ssh
sudo chown -R test-ssh:clp /var/www/magento

---

## 5. Invalid Group Error

**Error:**
chown: invalid group: test-ssh:clp

**Root Cause:**
Group not created

**Resolution Steps:**

sudo groupadd clp
sudo usermod -aG clp test-ssh

---

## 6. Composer Installation Failure

**Issue:**
php: command not found

**Root Cause:**
Command executed on local machine

**Resolution Steps:**
Run commands on EC2 server instead of local machine

---

## 7. MySQL Access Denied Error

**Error:**
Access denied for user 'magento_user'

**Root Cause:**
Authentication plugin mismatch

**Resolution Steps:**

DROP USER IF EXISTS 'magento_user'@'localhost';

CREATE USER 'magento_user'@'localhost'
IDENTIFIED WITH mysql_native_password BY 'Magento@123';

GRANT ALL PRIVILEGES ON magento.* TO 'magento_user'@'localhost';

FLUSH PRIVILEGES;

---

## 8. Elasticsearch Not Starting

**Root Cause:**
Low memory

**Resolution Steps:**

sudo nano /etc/elasticsearch/jvm.options

Update:

-Xms512m
-Xmx512m

sudo systemctl restart elasticsearch

---

## 9. PHPMyAdmin Installation Loop

**Issue:**
Repeated DB configuration loop

**Root Cause:**
dbconfig-common failure

**Resolution Steps:**
Selected "ignore" and completed setup manually

---

## 10. PHPMyAdmin Showing Ads Page

**Root Cause:**
Domain not mapped

**Resolution Steps:**

sudo nano /etc/hosts

Add:

<server-ip> pma.mgt.com

---

## 11. Apache Conflict

**Root Cause:**
Apache running with NGINX

**Resolution Steps:**

sudo systemctl stop apache2
sudo systemctl disable apache2

---

## 12. Varnish Not Starting

**Root Cause:**
Incorrect systemd config

**Resolution Steps:**
Updated ExecStart with -F flag

---

## 13. Port Conflict

**Root Cause:**
NGINX using port 80

**Resolution Steps:**
Moved NGINX to port 8080

---

## 14. Varnish Not Handling Requests

**Root Cause:**
Other configs still using port 80

**Resolution Steps:**

curl -I http://127.0.0.1

---

## 15. PHP-FPM Socket Issue

**Error:**
502 Bad Gateway

**Root Cause:**
Wrong socket

**Resolution Steps:**

fastcgi_pass unix:/run/php/php-magento.sock;

---

## Final Outcome

- Magento working
- Redis integrated
- Elasticsearch working
- Varnish caching active
- HTTPS configured
