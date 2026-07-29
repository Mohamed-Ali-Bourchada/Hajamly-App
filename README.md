# 💈 Hajamly

A modern barber appointment and management platform built with a scalable full-stack architecture.

---

## 📖 Project Overview

Hajamly is a full-stack platform that allows customers to discover barbers, book appointments, schedule services, and manage their reservations while providing barbers with tools to manage their business efficiently.

---

## 📂 Project Repositories

### 🚀 Deployment & Infrastructure

Contains the production deployment configuration, Docker setup, Nginx reverse proxy, SSL configuration, and server environment.

🔗 **Repository:**
https://github.com/Mohamed-Ali-Bourchada/hajamly_deploy

---

### ⚙️ Backend API

Spring Boot REST API responsible for authentication, business logic, database management, and all server-side operations.

🔗 **Repository:**
https://github.com/Mohamed-Ali-Bourchada/hajamly_backend

---

## 🏗️ Architecture

```text
                👤 Client
                   │
                   ▼
            🌐 Nginx Reverse Proxy
                   │
                   ▼
           ⚙️ Spring Boot API
                   │
         ┌─────────┴─────────┐
         │                   │
         ▼                   ▼
 🔐 JWT Authentication   🗄️ MySQL Database
      + Google OAuth
```

---

## 🛠️ Tech Stack

### Backend

* ☕ Java
* 🍃 Spring Boot
* 🔒 Spring Security
* 🎫 JWT Authentication
* 🌐 Google OAuth 2.0
* 🗄️ MySQL
* 🧩 Maven

### Deployment

* 🐳 Docker
* 🐳 Docker Compose
* 🌐 Nginx
* 🔐 Let's Encrypt SSL
* ☁️ Cloudflare
* 🐧 Linux VPS

---

## ✨ Features

* 🔐 JWT Authentication
* 🌐 Google Sign-In
* 👤 Role-Based Authorization
* 💈 Barber Management
* 📅 Appointment Booking
* ⏰ Schedule Management
* 🔍 Search & Discovery
* 📱 RESTful API
* 🐳 Dockerized Deployment
* 🔒 HTTPS with SSL
* 🚀 Production Ready

---

## 📌 Repository Structure

```text
Hajamly
├── 🚀 Deployment
│   └── Docker, Nginx, SSL, VPS
│
└── ⚙️ Backend
    └── Spring Boot REST API
```

---

## 👨‍💻 Author

**Mohamed Ali Bourchada**
