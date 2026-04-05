## 4. Redis Configuration

### Setup

- Installed Redis
- Started service
- Verified using:

redis-cli ping

---

### Magento Integration

- Configured Redis for cache
- Configured Redis for sessions

---

### Issue

- Wrong service name used

### Fix

- Used redis-server instead of redis
