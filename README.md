
A modern, cloud-native microservices platform for managing vehicle and client data. Built with Spring Boot and Spring Cloud, this project demonstrates best practices in distributed systems architecture, service discovery, API gateway patterns, and containerized deployment.


## 🚀 Microservices

### 1. **API Gateway Service** (Port 8888)
- **Purpose**: Centralized entry point for all client requests
- **Technologies**: Spring Cloud Gateway, Consul Discovery
- **Features**:
  - Dynamic service routing
  - Load balancing
  - Service discovery integration
  - Health monitoring

### 2. **Client Service** (Port 8088)
- **Purpose**: Manages client data and operations
- **Technologies**: Spring Boot, Spring Data JPA, MySQL
- **Endpoints**:
  - `GET /` - Health check
  - `GET /clients` - Retrieve all clients
- **Database**: Micro_ClientDB

### 3. **Vehicle Management Service** (Port 8089)
- **Purpose**: Manages vehicle inventory and client associations
- **Technologies**: Spring Boot, Spring Data JPA, MySQL
- **Endpoints**:
  - `GET /` - Health check
  - `GET /voitures` - Retrieve all vehicles
- **Database**: Micro_VoitureDB

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| **Framework** | Spring Boot 3.1.5, Spring Cloud 2022.0.4 |
| **Service Discovery** | Consul 1.15.4 |
| **API Gateway** | Spring Cloud Gateway |
| **Data Persistence** | Spring Data JPA, Hibernate |
| **Database** | MySQL 8.0+ |
| **Containerization** | Docker, Docker Compose |
| **Orchestration** | Kubernetes |
| **Monitoring** | Spring Actuator |
| **Build Tool** | Maven |
| **Java Version** | 17 |
