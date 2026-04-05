# Magento 2 Deployment on AWS (NGINX + Redis + Varnish + Elasticsearch)

---

## 🚀 Project Overview

This project demonstrates a complete end-to-end deployment of Magento 2 on an AWS EC2 instance (Debian 12).

The setup simulates a production-like architecture with multiple layers for performance, scalability, and security.

---

## 🛠️ Tech Stack

- AWS EC2 (Debian 12)
- NGINX (Web Server)
- PHP 8.3 (PHP-FPM)
- MySQL 8 (Database)
- Redis (Cache & Session)
- Varnish (Reverse Proxy Cache)
- Elasticsearch (Search Engine)

---

## ⚙️ Architecture Overview

User → Varnish (Port 80) → NGINX (Port 8080) → PHP-FPM → Magento → MySQL / Redis / Elasticsearch

---

## 📁 Project Structure

docs/
  01-server-setup.md
  02-installation.md
  03-magento-setup.md
  04-redis.md
  05-permissions.md
  06-phpmyadmin.md
  07-https.md
  08-varnish.md

troubleshooting.md
architecture.md

---

## 🔧 Key Features

- Full Magento 2 deployment on AWS
- Redis configured for cache and session storage
- Varnish implemented as reverse proxy cache
- Elasticsearch integrated for product search
- Custom PHP-FPM pool (test-ssh:clp)
- HTTPS enabled using SSL
- Proper Linux user and permission architecture

---

## 🔍 Elasticsearch Integration

- Installed and configured Elasticsearch
- Verified using:

curl localhost:9200

- Integrated with Magento search functionality

---

## 🧪 Validation

curl -I http://127.0.0.1

Expected:

- X-Varnish header present
- Via: varnish
- HTTP → HTTPS redirection

---

## 📌 Conclusion

Successfully deployed a production-like Magento infrastructure with:

- Multi-layer caching (Redis + Varnish)
- Search optimization (Elasticsearch)
- Secure communication (HTTPS)
- Efficient request handling (NGINX + PHP-FPM)

---

## 🎯 Key Learnings

- End-to-end Magento deployment
- Debugging real-world server issues
- NGINX and PHP-FPM integration
- Redis caching strategies
- Varnish reverse proxy architecture
- Elasticsearch integration
