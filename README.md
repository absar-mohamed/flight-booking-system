# Flight Booking System

Secure REST API for searching flights and booking seats.

## Tech Stack
- **Language:** Java 17 (Java 8 features: Streams, lambdas, Optional, functional interfaces)
- **Framework:** Spring Boot 3, Spring Data JPA, Spring Security
- **Auth:** JWT (jjwt), BCrypt, role-based access (USER / ADMIN)
- **Database:** MySQL 8
- **Build and deploy:** Maven, Docker, Docker Compose
- **API docs:** Swagger / OpenAPI

## Features
- Register / login, BCrypt password hashing, stateless JWT authentication
- Role-based access: `USER` books flights, `ADMIN` manages flights
- Flight search by origin, destination and date (indexed query)
- Concurrency-safe booking: pessimistic row lock (`SELECT ... FOR UPDATE`) prevents overbooking
- Cancel booking with seat inventory restored in the same transaction
- Bean validation, centralised error handling (RFC 7807 `ProblemDetail`)
- Swagger UI at `/swagger-ui.html`

## Screenshots

### Swagger UI
![Swagger UI](docs/Swagger-UI.png)

### Login and JWT token
![Login response](docs/login-token-response.png)

### Booking a flight
![Booking response](docs/booking-response.png)

## Run
```bash
docker compose up --build        # MySQL + app on :8081
# or: start MySQL locally, then
mvn spring-boot:run
```
Default admin: `admin@flights.com` / `Admin@12345` (override with ADMIN_EMAIL / ADMIN_PASSWORD).
Set `JWT_SECRET` (Base64, >= 32 bytes) in any real environment.

## Try it
```bash
# 1. register a user
curl -X POST localhost:8081/api/auth/register -H 'Content-Type: application/json' \
  -d '{"name":"Ravi","email":"ravi@mail.com","password":"password123"}'

# 2. login as admin and create a flight
ADMIN=$(curl -s -X POST localhost:8081/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"admin@flights.com","password":"Admin@12345"}' | jq -r .token)

curl -X POST localhost:8081/api/admin/flights -H "Authorization: Bearer $ADMIN" \
  -H 'Content-Type: application/json' \
  -d '{"flightNumber":"AI501","origin":"BLR","destination":"DEL","departureTime":"2027-01-15T09:30:00","arrivalTime":"2027-01-15T12:15:00","price":5499.00,"totalSeats":180}'

# 3. search (public)
curl 'localhost:8081/api/flights/search?origin=BLR&destination=DEL&date=2027-01-15'

# 4. book as the user
TOKEN=$(curl -s -X POST localhost:8081/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"ravi@mail.com","password":"password123"}' | jq -r .token)

curl -X POST localhost:8081/api/bookings -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"flightId":1,"seats":2}'

curl localhost:8081/api/bookings/my -H "Authorization: Bearer $TOKEN"
curl -X POST localhost:8081/api/bookings/1/cancel -H "Authorization: Bearer $TOKEN"
```

## API
| Method | Path | Access |
|---|---|---|
| POST | /api/auth/register, /api/auth/login | public |
| GET | /api/flights/search, /api/flights/{id} | public |
| POST | /api/admin/flights | ADMIN |
| POST | /api/bookings | USER |
| GET | /api/bookings/my | USER |
| GET | /api/bookings/my/summary | USER (total, confirmed, amount spent) |
| POST | /api/bookings/{id}/cancel | USER (own bookings only) |
| GET | /api/admin/reports/revenue | ADMIN (revenue per route) |
| GET | /api/admin/reports/busiest-routes?limit=3 | ADMIN |

Search also accepts `maxPrice` and `sortBy=price|departure|duration`:
`/api/flights/search?origin=BLR&destination=DEL&date=2027-01-15&maxPrice=6000&sortBy=price`

## Java 8 features used (and where)
| Concept | Where |
|---|---|
| Lambda expressions | `BookingRules`, `FlightService` (predicates/comparators), `ReportService`, `orElseThrow(() -> ...)` |
| Functional interfaces | custom `@FunctionalInterface BookingRule` (with a `default` method `and()`); built-ins `Predicate`, `Function`, `Supplier` |
| Streams API | `FlightService.search`, `BookingService.summary`, `ReportService` (filter, map, sorted, limit, reduce, groupingBy, toMap) |
| Optional | repository `findBy...` results, `Optional.ofNullable(sortBy).map(...).orElse(...)` |
| Method references | `FlightResponse::from`, `Booking::getTotalPrice`, `BigDecimal::add`, `String::toLowerCase`, `TreeMap::new` |
| Date/Time API | `LocalDateTime`, `LocalDate`, `Duration` |
