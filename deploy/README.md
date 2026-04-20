# Practical Database Deployment - Week 7

This project is a Spring Boot application designed for managing User data with PostgreSQL. It includes a frontend interface for CRUD operations and is fully containerized with Docker.

## Tech Stack
- **Backend**: Spring Boot 3.x, Spring Data JPA, Lombok
- **Database**: PostgreSQL (Aiven Cloud / Docker)
- **Frontend**: HTML5, jQuery, CSS
- **Containerization**: Docker, Docker Compose

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Maven (if running locally)
- Java 17

### Running with Docker Compose
```bash
docker-compose up --build
```
The application will be available at `http://localhost:8080`.

### Running Locally
1. Build the project:
   ```bash
   mvn clean package
   ```
2. Run the application:
   ```bash
   java -jar target/deploy-0.0.1-SNAPSHOT.jar
   ```

## Project Structure
- `src/main/java`: Backend source code (Controller, Service, Repository, Model).
- `src/main/resources/static`: Frontend source code.
- `Dockerfile`: Multi-stage build for containerization.
- `docker-compose.yml`: Orchestration for app and database services.
