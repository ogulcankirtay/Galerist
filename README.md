# Galerist

A Spring Boot REST API for a car dealership ("galeri"): manage dealers, cars, customers and their bank accounts, and sell cars with live USD/TRY conversion.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.7-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI%203-85EA2D?logo=swagger&logoColor=black)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

## Overview

Galerist models the core records of a used-car dealership: addresses, dealers (galerists), cars, customers and customer bank accounts. Cars are assigned to dealers, and a customer can buy a car through a dealer once the system has checked that their account balance covers the price. Prices and balances in Turkish lira are converted to USD using daily exchange rates from the Central Bank of the Republic of Turkey (TCMB EVDS) API. All business endpoints are protected with stateless JWT authentication.

## Features

- User registration with BCrypt-hashed passwords
- JWT login (HS256, 2-hour access tokens) plus UUID refresh tokens stored in the database (4-hour lifetime)
- Stateless security: a custom `OncePerRequestFilter` validates the `Authorization: Bearer <token>` header
- Create addresses, accounts, customers, dealers, cars and dealer-car assignments
- Car sale flow (`/soled_car/buy`): checks the car exists and is `SALABLE`, checks the customer's balance, records the sale, marks the car `SOLD` and updates the balance
- USD/TRY rates fetched from the TCMB EVDS service via `RestTemplate`
- Unique constraints on dealer-car and dealer-car-customer pairs
- Bean Validation on request bodies, with field errors grouped per field in the response
- Global exception handler returning a uniform error body (status, message, path, host name, timestamp)
- Uniform success envelope `RootEntity<T>` (`status`, `payload`, `errorMessage`)
- OpenAPI 3 docs with a Bearer JWT security scheme in Swagger UI

## Tech stack

| Layer | Technology |
|-------|------------|
| Language | Java 17 |
| Framework | Spring Boot 3.5.7 (Web, Data JPA, Security, Validation) |
| Auth | JJWT 0.11.5, BCrypt |
| Database | PostgreSQL (Hibernate, `ddl-auto=update`, schema `galerist`) |
| API docs | springdoc-openapi 2.8.7 (Swagger UI) |
| Build | Maven (wrapper included), Lombok |
| External API | TCMB EVDS exchange rates |

## Architecture

The code follows a classic layered layout: interface-plus-implementation controllers delegate to services, services use Spring Data JPA repositories, and DTOs (`Dto*` for responses, `Dto*IU` for inserts) keep entities out of the API. The JWT filter runs before Spring Security's username/password filter.

```mermaid
flowchart LR
    Client["Client / Swagger UI"] --> Filter["JWT AuthenticationFilter"]
    Filter --> Controllers["REST Controllers"]
    Controllers --> Services["Services"]
    Services --> Repos["Spring Data JPA Repositories"]
    Repos --> DB[("PostgreSQL")]
    Services --> EVDS["TCMB EVDS API"]
    Controllers --> Handler["GlobalExceptionHandler"]
```

## Project structure

```
src/main/java/com/oglcnkrty
├── config/        # AppConfig (auth beans), SecurityConfig, SwaggerConfig
├── controller/    # IRest*Controller interfaces, RestBaseController
│   └── impl/      # REST controller implementations
├── dto/           # Request/response DTOs, RootEntity, ApiError
├── enums/         # CarStatus, CurrencyType, ErrorType
├── exception/     # BaseException, ErrorMessage, handler/
├── jwt/           # AuthenticationFilter, JWTService
├── model/         # JPA entities and auth request models
├── repository/    # Spring Data JPA repositories
├── service/       # Service interfaces and impl/
├── starter/       # GaleristApplication (entry point)
└── utils/         # DateUtils
```

## API endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | `/register` | Register a user (`username`, `password`) | Public |
| POST | `/authenticate` | Log in; returns `accessToken` and `refreshToken` | Public |
| POST | `/refresh_token` | Exchange a refresh token for a new token pair | Public |
| POST | `/address/save` | Create an address | JWT |
| POST | `/account/save` | Create a bank account (number, IBAN, amount, currency) | JWT |
| POST | `/customer/save` | Create a customer linked to an address and account IDs | JWT |
| POST | `/galerist/save` | Create a dealer linked to an address | JWT |
| POST | `/car/save` | Create a car (plate, brand, model, price, currency, status) | JWT |
| POST | `/galerist_car/save` | Assign a car to a dealer | JWT |
| POST | `/soled_car/buy` | Sell a car to a customer through a dealer | JWT |
| GET | `/currency_rate` | Get USD/TRY rates for a date range (JSON body: `startDate`, `endDate`) | JWT |

Protected endpoints need the header `Authorization: Bearer <accessToken>`.

**Swagger UI:** http://localhost:8080/swagger-ui/index.html (OpenAPI JSON at `/v3/api-docs`). Use the **Authorize** button to paste a JWT.

## Getting started

### Prerequisites

- JDK 17
- PostgreSQL running locally
- A TCMB EVDS API key (free, from evds2.tcmb.gov.tr) if you want to use currency conversion and car sales

### Configuration

Set these keys in `src/main/resources/application.properties` (or as environment variables such as `SPRING_DATASOURCE_PASSWORD`):

| Key | Purpose |
|-----|---------|
| `spring.datasource.url` | JDBC URL, default `jdbc:postgresql://localhost:5432/postgres` |
| `spring.datasource.username` | Database user |
| `spring.datasource.password` | Database password |
| `spring.jpa.properties.hibernate.default_schema` | Schema name, default `galerist` |

Create the schema before the first run:

```sql
CREATE SCHEMA IF NOT EXISTS galerist;
```

The JWT signing key is currently a constant in `jwt/JWTService.java`, and the EVDS API key is a placeholder in `service/impl/CurrencyRateServiceImpl.java`. Replace both with your own values before running.

### Run

```bash
git clone https://github.com/ogulcankirtay/Galerist.git
cd Galerist
./mvnw spring-boot:run
```

On Windows use `mvnw.cmd spring-boot:run`. The API starts on port 8080, and Hibernate creates the tables on startup.

### Example

```bash
curl -X POST http://localhost:8080/register -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"demo123"}'

curl -X POST http://localhost:8080/authenticate -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"demo123"}'
```

---

Developed by [Oğulcan Kırtay](https://github.com/ogulcankirtay)
