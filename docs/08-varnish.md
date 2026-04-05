## 8. Varnish Configuration

### Setup

- Installed Varnish
- Configured backend to NGINX (8080)
- Set Varnish to port 80

---

### Issues

- Port conflict with NGINX
- Varnish not starting

---

### Fixes

- Moved NGINX to 8080
- Updated systemd config
