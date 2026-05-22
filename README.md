# 🛒 E-Commerce Microservices Application

A robust, cloud-native e-commerce backend built on a **Spring Boot microservices architecture**. This platform leverages service discovery, centralized configuration management, and heterogeneous databases (relational and non-relational) to deliver scalable user, product, and order services.

---

## 🏗️ Architecture Overview

The system is split into multiple decoupled microservices communicating dynamically:

```mermaid
graph TD
    subgraph Client Space
        Client[HTTP Client / Postman]
    end

    subgraph Service Registry & Config
        Eureka[Eureka Discovery Server\nPort: 8761]
        Config[Spring Cloud Config Server\nPort: 8888]
    end

    subgraph Core Microservices
        UserSvc[User Service\nPort: 8091]
        ProdSvc[Product Service\nPort: 8092]
        OrderSvc[Order Service\nPort: 8093]
    end

    subgraph Databases
        MongoDB[(MongoDB\nPort: 27017)]
        Postgres[(PostgreSQL\nPort: 5432)]
    end

    %% Client Interactions
    Client -->|API Requests| UserSvc
    Client -->|API Requests| ProdSvc
    Client -->|API Requests| OrderSvc

    %% Service Registry & Config Connections
    UserSvc -->|Registers| Eureka
    ProdSvc -->|Registers| Eureka
    OrderSvc -->|Registers| Eureka

    UserSvc -->|Fetch Config| Config
    ProdSvc -->|Fetch Config| Config
    OrderSvc -->|Fetch Config| Config

    %% Database connections
    UserSvc -->|Read/Write| MongoDB
    ProdSvc -->|Read/Write| Postgres
    OrderSvc -->|Read/Write| Postgres
```

---

## 🛠️ Technology Stack

* **Core Framework:** Java 17, Spring Boot 3.2.6
* **Cloud & Middleware:** Spring Cloud (Netflix Eureka Client/Server, Centralized Config Server)
* **Databases:** 
  * **PostgreSQL 14** (Relational storage for Products and Orders)
  * **MongoDB 6.0** (Document-based storage for flexible User Profiles)
* **Containerization:** Docker, Docker Compose
* **Utilities:** Lombok, Maven, pgAdmin 4

---

## 📁 Project Structure

```text
ecom-application/
├── configserver/         # Centralized configuration server configuration & properties
├── db-init/              # SQL script to initialize user_db, product_db, and order_db
├── docker-compose.yml    # Main orchestration file to spin up databases and microservices
├── eureka/               # Service Registry (Eureka Server)
├── user/                 # User Microservice (Spring Boot + MongoDB)
├── product/              # Product Catalog Microservice (Spring Boot + PostgreSQL)
├── order/                # Order & Cart Microservice (Spring Boot + PostgreSQL)
└── app.jar               # Precompiled bootable JAR for quick deploy/testing
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your development machine:
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)
* [Java 17 JDK](https://adoptium.net/) (only if running services locally)
* [Maven 3.8+](https://maven.apache.org/) (only if building locally)

---

### 🐳 Quick Start: Running Everything with Docker

The easiest way to run the entire suite is using `docker-compose`. 

1. **Clone the repository:**
   ```bash
   git clone https://github.com/abhisheksouw21/ecom-application.git
   cd ecom-application
   ```

2. **Launch all services:**
   ```bash
   docker-compose up -d --build
   ```
   This will spin up PostgreSQL, MongoDB, pgAdmin, Eureka, Config Server, and the three core microservices in the correct order.

3. **Verify running containers:**
   ```bash
   docker ps
   ```

---

### 🌐 Port Mapping & Services

| Service Name | Description | Access Port | Backend Tech |
| :--- | :--- | :--- | :--- |
| **Eureka Server** | Service Registry & Discovery | `8761` | Spring Cloud Netflix Eureka |
| **Config Server** | Centralized properties holder | `8888` | Spring Cloud Config |
| **User Service** | User management & profiles | `8091` | Spring Boot + MongoDB |
| **Product Service**| Catalog search, add & updates | `8092` | Spring Boot + PostgreSQL |
| **Order Service** | Shopping cart & order placement| `8093` | Spring Boot + PostgreSQL |
| **PostgreSQL** | Primary relational database | `5432` | DBs: `user_db`, `product_db`, `order_db` |
| **MongoDB** | Primary NoSQL database | `27017`| DB: `user_db` (For User Service) |
| **pgAdmin 4** | Web UI tool to manage PostgreSQL | `8081` | admin@admin.com / admin |

---

## 🔌 API Documentation & Endpoints

### 👤 User Service (`http://localhost:8091`)

Manages customer records and roles. Stored in MongoDB.

* **Get All Users:** `GET /api/users`
* **Get Single User:** `GET /api/users/{id}`
* **Create User:** `POST /api/users`
  * **Payload:**
    ```json
    {
      "name": "Jane Doe",
      "email": "jane@example.com",
      "password": "password123",
      "role": "CUSTOMER",
      "address": {
        "street": "123 Main St",
        "city": "Seattle",
        "zipCode": "98101"
      }
    }
    ```
* **Update User:** `PUT /api/users/{id}`

---

### 📦 Product Service (`http://localhost:8092`)

Handles catalog inventory and product search. Stored in PostgreSQL (`product_db`).

* **Get All Products:** `GET /api/products`
* **Create Product:** `POST /api/products`
  * **Payload:**
    ```json
    {
      "name": "Smart Watch",
      "description": "Fitness tracking smartwatch",
      "price": 199.99,
      "category": "Electronics",
      "stockQuantity": 150,
      "imageUrl": "https://example.com/watch.png",
      "active": true
    }
    ```
* **Update Product:** `PUT /api/products/{id}`
* **Delete Product:** `DELETE /api/products/{id}`
* **Search Products:** `GET /api/products/search?keyword={keyword}`

---

### 🛒 Order Service (`http://localhost:8093`)

Manages individual shopping carts and processes orders. Stored in PostgreSQL (`order_db`).

> [!NOTE]
> All Cart and Order endpoints require the HTTP header `X-User-ID` indicating the active customer ID (e.g. `X-User-ID: <mongo-user-id>`).

#### Cart Endpoints
* **Get Cart:** `GET /api/cart`
* **Add item to Cart:** `POST /api/cart`
  * **Payload:**
    ```json
    {
      "productId": 102,
      "quantity": 2
    }
    ```
* **Remove item from Cart:** `DELETE /api/cart/items/{productId}`

#### Order Endpoints
* **Place Order (checkout cart):** `POST /api/orders`
  * Creates a finalized transaction and clears the active user's cart.

---

## 🛠️ Running Locally (Developer Mode)

If you wish to run/debug a specific service locally outside of Docker:

1. **Start the databases first:**
   ```bash
   docker-compose up -d postgres mongodb
   ```
2. **Start the Service Registry & Config Server:**
   * Run the Eureka Application
   * Run the Config Server Application
3. **Run your desired service:**
   Navigate into the service folder and run:
   ```bash
   mvn spring-boot:run
   ```

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.
