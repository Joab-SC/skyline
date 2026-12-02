# Skyline

Skyline is a flight booking platform. Airlines publish aircraft, scheduled flight legs and optional services. Travelers compare direct and connecting flights, choose seats and luggage, and pay for a one-way or round-trip booking. Guests can book without an account, and registered customers can return to their booking history. Airline staff manage their own inventory, while platform administrators register airlines and compare their fleets. This repository contains the Java 21 and Spring Boot REST API. The companion application provides the booking screens and staff dashboards. [Skyline Web](https://github.com/LauraDuarte720/skyline-web)

## Team contributions

Laura and Joab built Skyline across both repositories, from the rules for connecting flights and holding seats to the screens travelers and airline staff use. Their work covers the booking lifecycle, airline operations, access control, persistence and testing.

- **Laura Camila Duarte Quiceno** built the graph traversal for flight search, outbound and return flight selection, passenger registration and seat assignment. She implemented cancellation and expiration so unused seats return to inventory, exposed booking and airline operations through REST, and tested the controllers and aircraft persistence. In Angular, she built the passenger and baggage forms, customer account pages and staff dashboards.
- **Joab Leandro Suárez Correa** implemented the flight search filters and cache, luggage and extra-service pricing, payment attempts and the simulated gateway. He built JPA adapters for airlines, legs, flights and bookings, added JWT authentication and airline-scoped permissions, and packaged the API for deployment. In Angular, he connected itinerary selection, the cabin seat map and payment confirmation to those services.

## Run locally

Install **JDK 21**. The Gradle Wrapper builds the application, and the default profile starts an in-memory H2 database. On startup, the API loads airlines, aircraft and scheduled legs from `data.sql` and creates the demo accounts. Restarting restores the sample data.

```sh
git clone https://github.com/Joab-SC/skyline.git
cd skyline
```

| Platform | Start the API | Run the test suite |
| --- | --- | --- |
| Windows PowerShell | `.\gradlew.bat bootRun` | `.\gradlew.bat test` |
| macOS or Linux | `./gradlew bootRun` | `./gradlew test` |

If the wrapper lacks execute permission on macOS or Linux, run `chmod +x gradlew` once or invoke it with `bash gradlew bootRun`.

- **Explore the API.** Open Swagger UI. For a protected operation, call `POST /api/auth/login` with the account's email in `username` and its password in `password`. Copy the returned token into **Authorize**. [Local Swagger UI](http://localhost:8080/swagger-ui.html)
- **Try a search.** The seed schedule includes Bogotá (`BOG`) to Cartagena (`CTG`) on December 15, 2026. This request searches for one passenger and returns flight IDs you can use to create a booking. [Run the sample search](http://localhost:8080/api/flights?origin=BOG&destination=CTG&departureDay=2026-12-15&passengers=1)
- **Inspect the demo database.** Use JDBC URL `jdbc:h2:mem:skylinedb`, username `sa` and an empty password. The project also includes MariaDB and PostgreSQL profiles. [Local H2 console](http://localhost:8080/h2-console)

## Demo accounts

The application creates these accounts at startup in `InitialUsers.java`. Sign in with `POST /api/auth/login`, using the email as `username` and the demo password as `password`. The passwords are for local development. New accounts require at least eight characters, one uppercase letter and one digit.

| Email | Demo password | Role | Airline |
| --- | --- | --- | --- |
| `admin@skyline.com` | `admin123` | `ADMIN` | — |
| `airline1@skyline.com` | `airline123` | `AIRLINE_ADMIN` | Avianca (`airline-avianca`) |
| `airline2@skyline.com` | `airline123` | `AIRLINE_ADMIN` | Wingo (`airline-wingo`) |
| `seller1@skyline.com` | `seller123` | `AIRLINE_SELLER` | Avianca (`airline-avianca`) |
| `customer1@skyline.com` | `customer123` | `CUSTOMER` | — |

### Roles

| Role | Who it represents | What they can do |
| --- | --- | --- |
| `ADMIN` | Platform administrator | Create airlines, register airline administrators and view the fleet ranking. |
| `AIRLINE_ADMIN` | Airline administrator | Manage their airline's aircraft, scheduled legs and extra services, and register its sellers. |
| `AIRLINE_SELLER` | Airline seller | Manage their airline's aircraft, scheduled legs and extra services. |
| `CUSTOMER` | Traveler with an account | Use guest checkout features and view bookings linked to their account with `GET /api/bookings/mine`. |

Guests can complete checkout without an account. A booking created while signed in as a customer is linked to that account. For airline staff, the JWT determines which airline they can manage.

## Main features

| Area | What the API does |
| --- | --- |
| Flight search | Finds direct and connecting itineraries for the requested date and party size, checking capacity on every leg and allowing time for connections. |
| Reservations | Holds space for outbound and return travel, records each passenger and the booking holder, and tracks seat assignments, luggage and extras. |
| Checkout and cancellation | Records each simulated payment attempt, confirms approved bookings and releases seats when a pending booking expires or is cancelled. |
| Airline operations | Lets airline staff register aircraft, schedule legs and set prices for extra services. Airline administrators can also register sellers. |
| Platform administration | Registers airlines and their administrators, enforces role and airline boundaries, and ranks airlines by fleet size. |

## Architecture

Skyline uses **hexagonal architecture (ports and adapters)**. The domain defines what makes a flight, seat assignment or booking valid. Application use cases coordinate those rules. Infrastructure translates between the application's interfaces and the technologies outside it.

| Part | How Skyline applies it |
| --- | --- |
| Domain | `Booking` owns the payment deadline and booking state. `Leg` owns its seat map. Domain services such as `SeatAssigner` enforce rules involving both objects. |
| Application | Classes in `application/usecase` expose operations such as selecting a seat. The use case loads the booking and leg through repository interfaces, calls the domain service and saves the changes. |
| Inbound adapters | REST controllers translate HTTP requests into use-case calls and map results to response DTOs. The expiration scheduler is another entry point that invokes use cases on a timer. |
| Outbound ports and adapters | Interfaces such as `BookingRepository` and `PaymentGateway` describe what the core needs from storage and payment processing. JPA adapters map domain objects to database entities. `FakePaymentGateway` implements the payment contract for the demo. |

The dependency direction is visible in payment processing. The application declares the contract it needs to charge a booking, and the simulator in infrastructure implements that contract. A second provider could implement the same interface while the booking keeps its existing rules for recording the outcome. [Payment port](src/main/java/com/uniquindio/skyline/application/port/PaymentGateway.java) · [Payment adapter](src/main/java/com/uniquindio/skyline/infrastructure/payment/FakePaymentGateway.java)

### Directory tree

```text
skyline/
├── src/main/java/com/uniquindio/skyline/
│   ├── SkylineApplication.java    Spring Boot entry point
│   ├── domain/                    Entities, value objects, services and repository interfaces
│   ├── application/               Use cases, DTOs and ports for payments and password hashing
│   └── infrastructure/
│       ├── rest/                  Controllers, response mappers and HTTP error handling
│       ├── persistence/           Flight search cache and JPA adapters, entities and mappers
│       ├── security/              JWT, access rules, password hashing and demo accounts
│       ├── payment/               Simulated payment provider
│       ├── scheduling/            Periodic check for expired bookings
│       └── config/                Spring bean and application configuration
├── src/main/resources/            Database profiles and demo schedule in data.sql
├── src/test/java/                 Domain, use-case, controller, security and persistence tests
├── docs/                          Use cases, aggregate rules and design notes
├── gradle/wrapper/                Gradle Wrapper distribution settings
├── build.gradle                   Dependencies and Java toolchain
├── Dockerfile                     Application image
└── docker-compose.yml             Local MariaDB service
```

The design documents explain the vocabulary, aggregate boundaries and individual workflows. [Domain glossary](glosario_lenguaje_obicuo.md) · [Aggregate diagram](diagrama-agregado.md) · [Use-case index](docs/use-cases/README.md)

## From a search result to a confirmed booking

1. `FlightSearcher` builds a graph from legs with enough seats. It searches from the departure airport on the requested date and checks the airline, timing and layover rules before extending a connection. The search use case caches the resulting itineraries. [Flight search](src/main/java/com/uniquindio/skyline/domain/service/FlightSearcher.java)
2. Selecting an outbound flight retrieves it from the cache, reserves capacity on each leg and saves the flight and a pending booking with a 20-minute payment deadline. Choosing a particular cabin seat later assigns it to one passenger on one leg. [Outbound selection](src/main/java/com/uniquindio/skyline/application/usecase/SelectOutboundFlightUseCase.java)
3. At checkout, the booking records a payment attempt. The simulated gateway returns a result and an approved payment confirms the booking. Cancellation or expiration of a pending booking releases its seats. [Payment use case](docs/use-cases/pay-booking.md) · [Booking expiration](docs/use-cases/expire-booking.md)

## Domain-to-API mapping

**Airline staff** in the tables means either `AIRLINE_ADMIN` or `AIRLINE_SELLER`. **Public** operations support guest access.

### Authentication and airline users

| Domain operation | Method | Endpoint | Access |
| --- | --- | --- | --- |
| `User.registerCustomer` | POST | `/api/auth/register` | Public |
| Authenticate and issue a JWT | POST | `/api/auth/login` | Public |
| `User.registerAirlineAdmin` | POST | `/api/airlines/{id}/admins` | `ADMIN` |
| List administrators for an airline | GET | `/api/airlines/{id}/admins` | `ADMIN` |
| `User.registerAirlineSeller` | POST | `/api/airlines/sellers` | `AIRLINE_ADMIN` |
| List the signed-in administrator's sellers | GET | `/api/airlines/sellers` | `AIRLINE_ADMIN` |

### Airlines and extra services

| Domain operation | Method | Endpoint | Access |
| --- | --- | --- | --- |
| `Airline.createAirline` | POST | `/api/airlines` | `ADMIN` |
| List airlines | GET | `/api/airlines` | Public |
| Get one airline | GET | `/api/airlines/{id}` | Public |
| Rank airlines by aircraft count | GET | `/api/airlines/top` | `ADMIN` |
| `airline.getActiveExtraServices` | GET | `/api/airlines/{id}/extra-services` | Public |
| `airline.createExtraService` | POST | `/api/extra_services` | Airline staff |
| Search active services by text or airline, with pagination | GET | `/api/extra_services` | Public |
| `airline.deleteExtraService` (soft delete) | DELETE | `/api/extra_services/{extraServiceId}` | Airline staff |

### Aircraft, airports, legs and flights

| Domain operation | Method | Endpoint | Access |
| --- | --- | --- | --- |
| `Aircraft.createAircraft` and `airline.addAircraft` | POST | `/api/aircrafts` | Airline staff |
| List the signed-in user's airline fleet | GET | `/api/aircrafts` | Airline staff |
| List airports and their IATA codes | GET | `/api/airports` | Public |
| `Leg.createLeg` and `airline.addLeg` | POST | `/api/legs` | Airline staff |
| List the airline's scheduled legs, with pagination | GET | `/api/legs` | Airline staff |
| Get the seat map for one leg | GET | `/api/legs/{id}/seats` | Public |
| `flightSearcher.searchFlights` | GET | `/api/flights` | Public |

### Bookings

| Domain operation | Method | Endpoint | Access |
| --- | --- | --- | --- |
| `Booking.createPendingBooking` | POST | `/api/bookings` | Public. A customer token links the booking to that account. |
| `booking.addReturnFlight` | PUT | `/api/bookings/{id}/return-flight` | Public |
| `booking.addPassengers` and `booking.choseHolder` | PUT | `/api/bookings/{id}/passengers` | Public |
| `seatAssigner.assignSeat` or `releaseSeat` | PUT | `/api/bookings/{id}/seats` | Public |
| `booking.registerPassengerLuggage` or `removePassengerLuggage` | PUT | `/api/bookings/{id}/luggage` | Public |
| `booking.addExtraService` or `removeExtraService` | PUT | `/api/bookings/{id}/extra-services` | Public |
| `booking.startPayment` and `booking.registerPaymentResult` | POST | `/api/bookings/{id}/payment` | Public |
| `booking.cancelBooking` | PUT | `/api/bookings/{id}/cancel` | Public |
| Get a booking with each passenger's seats | GET | `/api/bookings/{id}` | Public |
| List the signed-in customer's bookings | GET | `/api/bookings/mine` | `CUSTOMER` |

## Advanced backend tests

### 1. Testing a protected endpoint

**Which endpoint did we choose, and why is it restricted to platform administrators?**

We chose `GET /api/airlines/top`. This route is protected because it is used to analyze all the airlines registered on the platform. That makes it an action for the platform administrator rather than for an individual user or seller.

**Which three access cases did we test, and what status did each return?**

We ran three tests. A request without a token returns 401, a request with the wrong role (`CUSTOMER`) returns 403, and a request with the correct role returns 200.

**What is the difference between a 401 and a 403?**

A 401 means *Unauthorized*. The server could not validate the token, whether because the user does not exist, the token has expired or the token itself is invalid. A 403 means *Forbidden*. The server validated the token and recognized the user, but the user's role does not have permission to access the requested route.

**How does Spring Security Test’s `jwt()` help us test permissions?**

Spring Security Test is a library that provides tools for testing code that uses Spring Security. Here we use `jwt()` to skip generating and validating a token. We can specify that an authenticated user with particular roles made the request and use that to test the permissions for each endpoint.

**Why did we use `@SpringBootTest` with `@AutoConfigureMockMvc` for this endpoint?**

We need both `@SpringBootTest` and `@AutoConfigureMockMvc`. The first starts the application with its beans and security rules. The second lets us send simulated HTTP requests through that application context. With `@WebMvcTest` alone, our controller test would load the web layer without our configured security beans.

**Why do we pass role names without a prefix?**

The roles have no prefix because we deliberately removed it with `authorities.setAuthorityPrefix("");` in `JwtConfig`.

**What was hardest to understand about testing JWT authorization?**

The hardest part for us was understanding how `jwt()` bypasses token validation to simulate a user with roles, and how to configure the claims and authorities in `JwtConfig` and `JwtTokenProvider`.

### 2. Comparing `@DataJpaTest` and `@SpringBootTest`

**What does each annotation load, and why did our JPA tests need `@Import`?**

`@SpringBootTest` starts the entire application, including the controllers, use cases, repositories and H2 database. We used it in `AirlineRepositoryJpaTest` and `AircraftRepositoryJpaTest` because we needed to save an entity and retrieve it to see whether its data and value objects came back unchanged. `@DataJpaTest` loads only the persistence layer (entities, `JpaRepository` and H2), which makes it faster. It also rolls back each test automatically when it finishes. Since it does not load our own classes, we had to bring in the adapter and mappers with `@Import` in `AirlineRepositoryDataJpaTest`, `AircraftRepositoryDataJpaTest` and `AirlineRankingDataJpaTest`. If one is missing, the test fails with “No qualifying bean”.

**Which import and test dependency did we need in Spring Boot 4?**

In Spring Boot 4, `@DataJpaTest` moved to a different package. The correct import is `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest`, and it requires the `spring-boot-starter-data-jpa-test` dependency in `build.gradle`.

**Which database did the JPA tests use, and how could we change it?**

By default, `@DataJpaTest` creates a separate in-memory H2 database. To test against the database configured in `application.properties`, we would need `@AutoConfigureTestDatabase(replace = Replace.NONE)`. We kept the default behavior because we already use H2.

**Why did the fleet ranking test need more seed data?**

The ranking test gave us the most trouble. Our `data.sql` contained the aircraft IDs for each airline, but the aircraft records themselves were missing. Since the query joins the `aircrafts` table, those records had to exist or the result would be empty. We added them using the existing IDs.

### 3. Integration testing

**How does our integration test exercise the request from the controller through to H2?**

An integration test exercises the real system without mocking any of its components. In `CreateExtraServiceIntegrationTest`, we send a `POST /api/extra_services` request with MockMvc. The request passes through the controller, the use case and the JPA repository and reaches H2, without any `@MockitoBean`. Because the endpoint is protected, the test generates a real token for a Wingo user with `JwtTokenProvider` and sends it in the `Authorization` header, so the request also passes through security. There is a second case. With an `ADMIN` token, the endpoint returns 403 because only airline users (`AIRLINE_ADMIN` or `AIRLINE_SELLER`) can create extra services. After the 201 response, we look up the airline in the repository and check that the extra service was saved.

**How does this differ from a unit test, and when is the extra cost worthwhile?**

A unit test exercises one class and uses Mockito to mock everything that class uses. That makes it fast, but it cannot guarantee that the pieces work together. An integration test can detect problems between layers, such as an incorrect JPA mapping, a bean that fails to get injected or JSON fields with different names. Since the integration test is slower and depends on `data.sql`, it makes sense to keep just a few of these tests for the most important flows.

**What was hardest about verifying the saved service and understanding dependency injection?**

What we found hardest was checking equality between objects without having their ID on hand because it is generated as a UUID, and understanding `@Autowired`, which we later learned injects beans automatically.
