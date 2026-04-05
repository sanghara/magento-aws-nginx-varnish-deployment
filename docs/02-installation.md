## 2. Installation of Required Components

### Installed Components

- NGINX
- PHP 8.3 (PHP-FPM)
- MySQL 8
- Elasticsearch
- Redis
- Varnish

---

## Issues & Fixes

### GPG Key Error (MySQL)

- Issue: Repository key expired
- Fix: Updated GPG key using keyring method

---

### PHP Repo Issue

- Issue: Unsupported key format
- Fix: Reconfigured PHP repo using signed-by method

---

### Redis Service Issue

- Issue: redis.service not working
- Fix: Used correct service name:

sudo systemctl enable redis-server
