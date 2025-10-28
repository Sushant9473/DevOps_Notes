# 📘 Microservices Architecture Notes

## 🧩 Typical Microservices Architecture

A **Microservices Architecture** is a design pattern where an application is composed of small, independent services that communicate with each other over well-defined APIs.

### 🔑 Key Characteristics:
- **Independently deployable** components.
- **Decentralized data management** (each service owns its database).
- **Resilience** — failure in one service doesn’t take down the whole system.
- **Scalability** — scale specific services independently.
- **Continuous delivery friendly** — enables faster development cycles.

### 🏗️ Common Components:
- **API Gateway** — entry point for clients.
- **Service Registry & Discovery** — dynamic detection of running services.
- **Load Balancer** — distributes requests across instances.
- **Configuration Server** — manages shared configurations.
- **Logging & Monitoring** — centralized observability.
- **Message Broker** — for asynchronous communication.

---

## 🌐 DNS (Domain Name System)

### 📖 Definition:
DNS is a **naming system** that translates **human-readable domain names** (like `api.example.com`) into **IP addresses** (like `192.168.0.10`).

### 🔍 Role in Microservices:
- Services can communicate via **service names** rather than IPs.
- Often integrated with **service discovery** tools (like Consul, Eureka, etcd).
- Supports **load balancing** through DNS round-robin.

---

## ⚖️ Load Balancers

### 📖 Definition:
A **Load Balancer (LB)** distributes incoming traffic across multiple instances of services to ensure no single instance is overwhelmed.

### 🧠 Types:
- **L4 (Transport Layer)** — based on IP and port.
- **L7 (Application Layer)** — based on HTTP headers, paths, cookies, etc.

### 🧩 Examples:
- **Hardware**: F5, Citrix ADC  
- **Software / Cloud**: NGINX, HAProxy, AWS ELB, GCP Load Balancer

### 🎯 Benefits:
- Improved **availability**, **scalability**, and **fault tolerance**.
- Can perform **health checks** to route traffic only to healthy instances.

---

## 🔁 Synchronous vs Asynchronous Communication

| Feature | Synchronous | Asynchronous |
|----------|--------------|---------------|
| **Definition** | Request/response style — caller waits for a response | Message or event-based — caller continues without waiting |
| **Example** | REST API, gRPC | Message Queue, Kafka, RabbitMQ |
| **Coupling** | Tightly coupled | Loosely coupled |
| **Failure Handling** | Immediate errors | Retry or eventual consistency |
| **Use Cases** | Real-time requests (auth, payments) | Background jobs, event-driven systems |

---

## 🗄️ SQL vs NoSQL Database

| Feature | SQL | NoSQL |
|----------|-----|--------|
| **Data Model** | Relational (tables) | Non-relational (key-value, document, column, graph) |
| **Schema** | Fixed schema | Flexible schema |
| **Scalability** | Vertical | Horizontal |
| **Consistency** | Strong (ACID) | Eventual (BASE) |
| **Examples** | MySQL, PostgreSQL | MongoDB, Cassandra, DynamoDB |
| **Use Case** | Structured, transactional data | Unstructured or high-volume data |

---

## 🚪 API Gateway

### 📖 Definition:
An **API Gateway** acts as a single entry point for all client requests, routing them to appropriate backend microservices.

### ⚙️ Responsibilities:
- **Routing & Composition** — route requests to correct service.
- **Authentication & Authorization**.
- **Rate Limiting & Caching**.
- **Request Transformation**.
- **Monitoring & Logging**.

### 🧰 Examples:
- **Kong**
- **NGINX**
- **AWS API Gateway**
- **Istio (as service mesh gateway)**

---

## 📜 Externalizing Logs & Event Syncing

### 🪵 Externalizing Logs
- Store and manage logs **outside the container/service**.
- Helps with **troubleshooting, auditing, and monitoring**.
- Use centralized logging tools:
  - **ELK Stack** (Elasticsearch, Logstash, Kibana)
  - **Fluentd / Fluent Bit**
  - **Prometheus + Grafana**

### ⏰ Event/Time Synchronization
- Microservices often run on different nodes → **clock drift** can occur.
- Use **NTP (Network Time Protocol)** or services like **Chrony** to sync clocks.
- Accurate timestamps are essential for **distributed tracing** and **log correlation**.

---

## 🧱 12-Factor App Principles

A methodology for building **scalable, maintainable cloud-native applications**.

| # | Factor | Description |
|---|---------|-------------|
| 1 | **Codebase** | One codebase tracked in version control, many deploys. |
| 2 | **Dependencies** | Explicitly declare and isolate dependencies. |
| 3 | **Config** | Store configuration in the environment, not in code. |
| 4 | **Backing Services** | Treat backing services (DBs, MQs) as attached resources. |
| 5 | **Build, Release, Run** | Strictly separate build and run stages. |
| 6 | **Processes** | Execute the app as one or more stateless processes. |
| 7 | **Port Binding** | Export services via port binding. |
| 8 | **Concurrency** | Scale out via the process model. |
| 9 | **Disposability** | Fast startup and graceful shutdown for resilience. |
| 10 | **Dev/Prod Parity** | Keep development, staging, and production as similar as possible. |
| 11 | **Logs** | Treat logs as event streams; do not manage log files. |
| 12 | **Admin Processes** | Run admin tasks as one-off processes. |

---

✅ **References / Tools:**
- Service Discovery: *Consul, Eureka, Zookeeper*
- Message Brokers: *Kafka, RabbitMQ, NATS*
- Observability: *Prometheus, Grafana, ELK*
- Container Orchestration: *Kubernetes, Docker Swarm*
