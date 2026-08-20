# E-Commerce Microservices System

A microservices-based e-commerce backend built with Spring Boot, MongoDB, Docker, and a central API Gateway.

## Architecture

API Gateway (port 8082) - CORS + Rate Limiting
        |
--------------------
|                  |
Auth Service (8081)   Product Service (8083)
JWT Authentication     API-Key Protected
|                  |
--------------------
        |
   MongoDB (27017)

Client App (HTML/JS) --> talks to API Gateway (8082)

## Prerequisites

- Docker Desktop (installed and running)
- Java 21
- Maven

## Running the System

Clone the repository and start the entire stack with a single command from the project root:

```bash
docker compose up --build
```

This starts MongoDB, Auth Service, Product Service, and the API Gateway on a shared Docker network.

To stop everything:

```bash
docker compose down
```

## Services and Ports

| Service | Port | Description |
|---|---|---|
| API Gateway | 8082 | Single entry point for all client requests |
| Auth Service | 8081 | User registration, login, JWT issuance |
| Product Service | 8083 | Product catalog CRUD operations |
| MongoDB | 27017 | Shared database instance |

## API Documentation (Swagger UI)

| Service | Swagger URL |
|---|---|
| Auth Service | http://localhost:8081/swagger-ui/index.html |
| Product Service | http://localhost:8083/swagger-ui/index.html |

## Client Application

A lightweight HTML/JavaScript client is included in /client-app/index.html. It talks exclusively to the API Gateway (http://localhost:8082) and demonstrates registration, login (JWT retrieval), product listing/creation, and access to a protected route.

## Endpoints

### Auth Service (via Gateway: http://localhost:8082/auth/...)

- POST /auth/register - Register a new user
- POST /auth/login - Login and receive a JWT token
- GET /auth/profile - Protected route (requires Authorization: Bearer token)

### Product Service (via Gateway: http://localhost:8082/products)

- GET /products - List all products
- GET /products/{id} - Get a product by ID
- POST /products - Create a product
- PUT /products/{id} - Update a product
- DELETE /products/{id} - Delete a product

All Product Service requests require this header:

X-API-KEY: product-service-secret-key-123

## Security

- Auth Service: JWT (JJWT, HS256) issued on login, validated on protected routes via a custom JwtAuthFilter.
- Product Service: Protected by a custom ApiKeyFilter requiring a valid X-API-KEY header.
- API Gateway: Global CORS policy plus a custom in-memory rate limiter (HTTP 429 after 20 requests per client IP).

## Known Limitations

- Passwords are currently stored in plain text; production deployment should use BCrypt hashing.
- JWT signing key regenerates on every restart.
- Order, Payment, and Notification services were scoped but not completed individually within the project timeline.

## Author

Hansika Sewwandi - Service-Oriented Computing Group Project (Gateway Lead / Sole Contributor)

GitHub Repository: https://github.com/hansikasewwandi003-spec/ecommerce-microservices
