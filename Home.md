
# Microservices Architecture Documentation

Welcome to the documentation for our Microservices Architecture project. This wiki covers the overall architecture, setup instructions, development environment, and other relevant details.

---

## Overview

This project demonstrates a microservices-based architecture using Spring Boot, Spring Cloud Gateway, and MySQL. It consists of multiple services—each in its own Git submodule—that communicate internally using both synchronous (REST/gRPC) and asynchronous (message queue) methods.

---

## Architecture

### Components
- **API Gateway**: The central entry point that routes requests from the Client to the appropriate microservices.
- **Microservices**:
  - **User Service**: Handles user registration, authentication, and profile management.
  - **Product/Inventory Service**: Manages product details and stock levels.
  - **Order Service**: Processes orders and manages order statuses.
  - **Payment Service**: Handles payment processing and records transactions.
  - **Shipping Service**: Manages shipping and delivery (if applicable).
- **MySQL Database**: Shared or service-specific databases used for data persistence.
- **Message Queue**: Uses Kafka or RabbitMQ for asynchronous, event-driven communication.
- **Service Discovery (Optional)**: Tools like Eureka or Consul enable dynamic service registration and discovery.
- **Client**: A web or mobile application that interacts with the system exclusively through the API Gateway.

### Communication Patterns
- **Synchronous**: REST or gRPC calls for immediate request/response interactions.
- **Asynchronous**: Event-driven messaging for decoupled communication and eventual consistency.

---

## Setup and Installation

### Prerequisites
- **Java 11+**
- **Maven**
- **MySQL**
- **Git** (with submodule support)
- **IntelliJ IDEA** (recommended for development)
- **Docker & Docker Compose** (optional for containerization)

### Cloning the Repository
Clone the parent repository with all submodules:
```bash
git clone --recursive https://github.com/yourusername/microservices-project.git
```
If submodules were not cloned initially, run:
```bash
git submodule update --init --recursive
```

### Database Setup
1. Install MySQL locally or use Docker to run a MySQL container.
2. Create required databases (e.g., `user_db`, `product_db`, etc.).
3. Update the `application.properties` or `application.yml` for each microservice with your database connection settings.

---

## Project Structure

```
microservices-project/
├── api-gateway/                      # API Gateway service (Spring Cloud Gateway)
│   └── src/ & configuration files
├── microservices/                    
│   ├── user-service/                 # User Service submodule
│   ├── product-service/              # Product/Inventory Service submodule
│   ├── order-service/                # Order Service submodule
│   ├── payment-service/              # Payment Service submodule
│   └── shipping-service/             # Shipping Service submodule (optional)
├── docker-compose.yml                # Docker Compose file (if using Docker)
└── README.md                         # Main project README
```

Each microservice is maintained in its own Git repository and added as a submodule in the parent repository.

---

## Running the Application

### Using Maven/IntelliJ IDEA
1. **Set Unique Ports**: Modify `server.port` in each service’s configuration file (or use IntelliJ run configurations with `-Dserver.port=XXXX`).
   - Example:
     ```properties
     server.port=8081  # For User Service
     ```
2. **Run Each Service**: Open the respective module in IntelliJ IDEA and run the application.

### Using Docker Compose
If using Docker, build and run all services with:
```bash
docker-compose up --build
```
The `docker-compose.yml` maps internal container ports (e.g., 8080) to different host ports (e.g., 8081, 8082, etc.).

---

## Git Submodules Management

### Updating Submodules
When you make changes in a submodule:
1. Commit changes within the submodule:
   ```bash
   cd microservices/user-service
   git add .
   git commit -m "Update user service logic"
   git push
   ```
2. Update the submodule reference in the parent repository:
   ```bash
   cd ../..
   git add microservices/user-service
   git commit -m "Update user-service submodule reference"
   git push
   ```

### Cloning/Submodule Update Command
For others cloning the repo:
```bash
git clone --recursive https://github.com/yourusername/microservices-project.git
```
Or, after cloning:
```bash
git submodule update --init --recursive
```

---

## Internal Service Communication

### Synchronous
- **REST/gRPC**: Services communicate via HTTP endpoints or gRPC calls. For example, Order Service calls Inventory Service to verify product stock.

### Asynchronous
- **Message Queue**: Events (e.g., order_created) are published to a message broker (Kafka/RabbitMQ), allowing services like Payment and Shipping to react asynchronously.

### Service Discovery (Optional)
Use Eureka or Consul for dynamic service registration and discovery if deploying in a scalable environment.

---

## API Gateway

- **Routing**: The API Gateway routes client requests to the appropriate microservices based on URL patterns.
- **Security**: Can handle authentication (e.g., JWT validation) before forwarding requests.
- **Load Balancing & Monitoring**: Integrates with other tools to manage load and log requests.

---

## Troubleshooting & FAQs

- **Port Conflicts**: Ensure each microservice is configured with a unique port in development.
- **Submodule Issues**: If submodules are missing or outdated, run `git submodule update --init --recursive`.
- **Database Connection**: Verify database credentials in configuration files.
- **Service Discovery**: Confirm that services register correctly when using Eureka/Consul.

---

## Conclusion

This documentation covers the core components and operational procedures for our microservices architecture project. For additional details, refer to each service’s README file within its respective submodule.

Feel free to update this documentation as the project evolves.

---

You can create separate Wiki pages for more in-depth topics if needed. This structure provides a solid starting point for documenting your project in GitHub Wiki.