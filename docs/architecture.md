# System Architecture

---

## Overview

This project implements a production-like Magento deployment architecture using multiple layers for performance, scalability, and security.

---

## Architecture Flow

User → Varnish (80) → NGINX (8080) → PHP-FPM → Magento → MySQL / Redis / Elasticsearch

---

## Components

### 1. User Layer
- End user accessing Magento via browser

---

### 2. Varnish (Port 80)
- Acts as reverse proxy
- Handles full-page caching
- Improves performance

---

### 3. NGINX (Port 8080)
- Web server for Magento
- Handles incoming requests from Varnish
- Routes requests to PHP-FPM

---

### 4. PHP-FPM

- Processes PHP requests
- Custom pool configured:

User: test-ssh  
Group: clp  
Socket: /run/php/php-magento.sock  

---

### 5. Magento Application

- Core business logic
- Runs in developer mode
- Handles application flow

---

### 6. MySQL Database

- Stores application data
- Products, users, orders

---

### 7. Redis

- Cache storage
- Session storage
- Improves performance

---

### 8. Elasticsearch

- Handles product search
- Provides fast search results

---

## Design Decisions

- Varnish placed in front for performance optimization
- NGINX moved to port 8080 to avoid conflict
- Redis used for caching and sessions
- Custom PHP-FPM pool for better control
- Elasticsearch used for scalable search functionality

---

## Outcome

- High performance architecture
- Scalable and optimized setup
- Production-like deployment environment
