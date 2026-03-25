# 📦 PROG3360 – Assignment Two

## Feature Flag Development with Unleash

**Course:** PROG3360 – Software Delivery and Release Management
**Assignment:** Assignment 2
**Student Name:** Shyamal Kakadia
**Student ID:** *8940119*

---

# 🧩 Project Overview

This project extends the e-commerce microservices system from Assignment One by implementing **Feature Flags using Unleash** for Progressive Delivery.

The system consists of:

* Product Service
* Order Service
* PostgreSQL (Unleash database)
* Unleash Feature Flag Server
* Docker Compose Infrastructure
* GitHub Actions CI/CD Pipeline

---

# 🏗 Architecture Overview

```
PostgreSQL  →  Unleash Server  →  Product Service  →  Order Service
```

All services run in Docker containers and communicate through a dedicated Docker network.

---

# 🚀 Implemented Feature Flags

| Feature Flag        | Service         | Description                                            |
| ------------------- | --------------- | ------------------------------------------------------ |
| premium-pricing     | Product Service | Applies 10% discount to all products for premium users |
| order-notifications | Order Service   | Logs simulated notification after order creation       |
| bulk-order-discount | Order Service   | Applies 15% discount if quantity > 5                   |

---

# 🔧 Technology Stack

* Java 21
* Spring Boot
* Maven
* PostgreSQL 15
* Unleash Server
* Docker & Docker Compose
* GitHub Actions

---

# 📁 Project Structure

```
/product-service
/order-service
/scripts
  └── init-flags.sh
/docker-compose.yml
/.github/workflows/ci.yml
/README.md
```

---

# 🐳 Running the Application (Docker)

## Step 1: Build and Start All Services

```bash
docker-compose up --build
```

---

## Step 2: Access Services

| Service         | URL                                            |
| --------------- | ---------------------------------------------- |
| Unleash UI      | [http://localhost:4242](http://localhost:4242) |
| Product Service | [http://localhost:8081](http://localhost:8081) |
| Order Service   | [http://localhost:8082](http://localhost:8082) |

---

## 🔐 Default Unleash Credentials

Configured via environment variables in docker-compose:

```
Username: admin
Password: unleash4all
```

---

# 🎛 Using Unleash UI

1. Open: [http://localhost:4242](http://localhost:4242)
2. Navigate to Feature Flags
3. Toggle:

    * premium-pricing
    * order-notifications
    * bulk-order-discount

Changes take effect immediately.

---

# 🧪 API Endpoints

## Product Service

### Get Regular Products

```
GET /api/products
```

### Get Premium Products

```
GET /api/products/premium
```

When `premium-pricing` is ON → 10% discount applied
When OFF → Normal pricing

---

## Order Service

### Create Order

```
POST /api/orders
```

Behavior:

* `bulk-order-discount` ON + quantity > 5 → 15% discount
* `order-notifications` ON → Logs simulated notification
* Flags OFF → Normal behavior

---

# 🧠 FeatureFlagService Design

Each service contains a dedicated:

```
FeatureFlagService.java
```

Responsibilities:

* Encapsulates Unleash SDK usage
* Uses constructor injection
* Implements fallback behavior
* Handles Unleash connection failures safely

Example:

```java
public boolean isPremiumPricingEnabled() {
    try {
        return unleash.isEnabled("premium-pricing", false);
    } catch (Exception e) {
        return false;
    }
}
```

---

# 🐘 Docker Infrastructure

## Services

| Service         | Description                    |
| --------------- | ------------------------------ |
| postgres        | Database for Unleash           |
| unleash-server  | Feature flag management server |
| product-service | Product microservice           |
| order-service   | Order microservice             |

## Features Implemented

* Multi-stage Docker builds
* Named volume for PostgreSQL
* Health checks
* Startup dependency order
* Dedicated Docker network
* Environment variable configuration

---

# ⚙️ Initialize Feature Flags

Feature flags are automatically created using:

```
/scripts/init-flags.sh
```

The script calls the Unleash Admin API to create:

* premium-pricing
* order-notifications
* bulk-order-discount

---

# 🔁 CI/CD Pipeline

Located at:

```
.github/workflows/ci.yml
```

### Job 1 – Build & Test

* Setup JDK 21
* Run unit tests
* Upload test reports

### Job 2 – Docker & Integration Test

* Build Docker images
* Start full stack
* Initialize flags
* Toggle flags via API
* Validate API behavior
* Tear down stack

### Job 3 – Feature Flag Validation

* Verify flags exist
* Test ON/OFF behavior
* Validate fallback logic

Pipeline triggers on:

* Push to main
* Pull Requests

---

# 🧪 Testing Strategy

### Unit Tests

* Mocked FeatureFlagService
* Tested ON/OFF states
* Tested fallback behavior

### Integration Tests

* Toggle flags via Unleash API
* Verify runtime behavior changes
* Validate discount calculations

---

# 📸 Required Screenshots (Submitted Separately)

* Unleash dashboard with all three flags
* Flag toggle affecting behavior
* docker-compose running all services
* Successful GitHub Actions run
* API responses with flag ON vs OFF

---

# 🎥 Video Demonstration

The video demonstrates:

* Unleash dashboard
* Real-time flag toggling
* Code walkthrough
* Docker orchestration
* GitHub Actions execution

Video length: Under 12 minutes
Audio and resolution configured for clarity.

---

# 🛑 Fallback Behavior

If Unleash is unavailable:

* All feature flags default to OFF
* Application continues functioning safely
* No runtime crashes occur

---

# 🧹 Clean Shutdown

To stop all services:

```bash
docker-compose down
```

To remove volumes:

```bash
docker-compose down -v
```

---

