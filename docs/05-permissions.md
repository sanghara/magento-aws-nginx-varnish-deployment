## 5. Permissions & User Setup

### Configuration

- User: test-ssh
- Group: clp

---

### Steps

- Created group clp
- Added user to group
- Changed ownership:

sudo chown -R test-ssh:clp /var/www/magento

---

### PHP-FPM

- Created custom pool
- Socket: php-magento.sock

---

### NGINX

- Changed user to test-ssh
