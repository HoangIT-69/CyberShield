# 🛡️ CyberShield Academy

**CyberShield Academy** is a specialized Security Awareness & Phishing Simulation platform. It provides a gamified desktop environment where users encounter real-world cyber threats—ranging from deceptive emails to sophisticated multi-step social engineering schemes—to evaluate and improve their **User Risk Profile**.

---

## 🚀 Tech Stack

- **Backend:** Spring Boot 3.2 (Java 21), Spring Security (JWT + Redis)
- **API Gateway:** Spring Cloud Gateway
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Chart.js
- **Database:** PostgreSQL 15, Redis 7
- **DevOps:** Docker, Docker Compose

---

## 📋 System Requirements

- **Docker Desktop** (Recommended for full stack deployment)
- **JDK 21**
- **Node.js** (v18 or higher)
- **Git**

---

## ⚙️ Setup and Installation

Follow these steps in order to launch the entire ecosystem.

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd CyberShield-Academy
```

### 2. Launch with Docker Compose
This is the fastest way to start the Database, Redis, Gateway, Backend, and Frontend simultaneously.

```bash
# Build and start all containers in detached mode
docker-compose up --build -d

# Verify that all services are running
docker-compose ps
```

> 🌐 **Frontend:** `http://localhost:3000`  
> 🛰️ **API Gateway:** `http://localhost:8000`  
> 📚 **Swagger UI:** `http://localhost:8080/swagger-ui.html`

### 3. Manual Execution (For Development)

**A. Start Infrastructure:**
```bash
docker-compose up -d db redis
```

**B. Run Backend & Gateway:**
```bash
# In /cybershield or /gateway directory
./gradlew bootRun
```

---

## 🛡️ Attack Vectors & Risk Assessment

The system evaluates users based on their interactions with various simulated threats:

| Attack Vector | Description | Key Red Flags |
| :--- | :--- | :--- |
| **Spear Phishing** | Highly targeted emails from spoofed identities. | Suspicious sender domains (e.g., .net vs .com). |
| **Social Engineering** | Multi-step traps starting from Zalo/IM lures. | Urgent tone and unusual requests from "managers". |
| **In-app Browser** | Simulated landing pages for credential theft. | Typosquatting in the fake address bar. |
| **Quishing** | Malicious QR codes leading to fake login portals. | Requests for sensitive info after scanning. |

### 📈 User Risk Profile (URP) Indicators
After each session, the system analyzes:
* **Detection Speed:** Response time vs. accuracy.
* **Data Leakage:** Whether Passwords or OTPs were submitted.
* **Vigilance Level:** Ability to spot technical inconsistencies.

---

## 🗄️ Database Access

Manage scenarios and analyze user logs directly via PostgreSQL.

- **Host:** `localhost` | **Port:** `5432`
- **User:** `admin` | **Pass:** `password123`
- **DB Name:** `cybershield`

---
