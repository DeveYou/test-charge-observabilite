# Test Charge Observabilité

This project demonstrates a microservices architecture designed for load testing and observing concurrency handling capabilities. It consists of multiple services containerized using Docker.

## Architecture

The project is composed of the following services:

- **MySQL**: Relational database for storing application data.
- **Pricing Service**: Microservice handling pricing logic, running on port `8082`.
- **Book Service**: Microservice for book management. It is deployed with 3 replicas to demonstrate load balancing and concurrency:
  - Instance 1: Port `8081`
  - Instance 2: Port `8083`
  - Instance 3: Port `8084`

## Prerequisites

- [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/)
- Java 17+ (for local development)
- Maven (for local development)

## Getting Started

### 1. Build and Start Services

To build the images and start the entire stack, run:

```bash
docker-compose up --build
```

Wait until all services are healthy. You can check the status using `docker-compose ps`.

### 2. Run Load Tests

This project includes scripts to simulate high concurrency load on the `book-service`.

#### Linux / macOS

```bash
# Usage: ./loadtest.sh <BOOK_ID> <REQUESTS>
./loadtest.sh 1 50
```

#### Windows (PowerShell)

```powershell
# Usage: .\loadtest.ps1 <BOOK_ID> <REQUESTS>
.\loadtest.ps1 1 50
```

These scripts simulate multiple concurrent requests to borrow a book, distributing traffic across the available `book-service` instances.

## API Endpoints

- **Book Borrow**: `POST /api/books/{id}/borrow`
- **Health Check**: `/actuator/health`

## Troubleshooting

- If services fail to start, ensure ports `3306`, `8081`, `8082`, `8083`, and `8084` are not occupied.
- Check logs with:
  ```bash
  docker-compose logs -f
  ```
