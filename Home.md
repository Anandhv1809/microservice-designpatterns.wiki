Welcome to the microservice-designpatterns wiki!

**1. API Gateway Pattern**
-----------------------
**What is API Gateway?**
  * A single entry point for all microservice requests.
  * Instead of clients calling services directly, they call API Gateway.

**Why API Gateway?**
  * Hide internal microservices details
  * Authentication, logging, rate-limiting centralized
  * Easier versioning
  
Example Code : api-gateway/main.go

**How to Run**

Start API Gateway:

go run main.go

**Test:**

curl http://localhost:8080/users/1

curl http://localhost:8080/orders/100

**2:  Database per Service Pattern**

**What is Database per Service?**

  * Each microservice has its own database.
  * It cannot directly access another service's database.

Example:

User Service → users_db

Order Service → orders_db
Why Database per Service?
Loose coupling

Scalability

Easier ownership


