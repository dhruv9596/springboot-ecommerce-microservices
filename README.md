# 🛒 E-commerce Microservices: Spring Boot + Spring Cloud

An order-to-shipment backend split into **five independently deployable Spring Boot services**. The services find each other through **Eureka**, talk over **OpenFeign**, sit behind a **Spring Cloud Gateway** with custom JWT filters, and keep working when a downstream service fails because of **Resilience4j circuit breakers**.

**Java 21 · Spring Boot 3.5 · Spring Cloud Gateway · Netflix Eureka · OpenFeign · Resilience4j · JWT (jjwt) · Spring Data JPA · PostgreSQL · Actuator · Lombok · ModelMapper · Maven**

---

## 🧩 Architecture

```
                         ┌───────────────────────────┐
   Client ──────────────▶│        api-gateway        │  :8080
                         │  JWT auth + role filters  │
                         │  logging filters          │
                         └─────┬───────────────┬─────┘
            /api/v1/orders/**  │               │  /api/v1/inventory/**
                    lb://      ▼               ▼      lb://
               ┌───────────────────┐   ┌───────────────────┐
               │   order-service   │──▶│ inventory-service │
               │  :9020  /orders   │   │    /inventory     │
               └─────────┬─────────┘   └───────────────────┘
                         │ OpenFeign + circuit breaker
                         ▼
               ┌───────────────────┐
               │  shipping-service │
               │     /shipping     │
               └───────────────────┘

         All services register with ── discovery-service (Eureka) :8761
```

| Service | Responsibility |
| --- | --- |
| **api-gateway** | Single entry point. Routes `/api/v1/orders/**` and `/api/v1/inventory/**` to load-balanced `lb://` services, strips the `/api/v1` prefix, and runs custom JWT authentication, authorization and logging filters |
| **discovery-service** | Eureka server that every service registers with |
| **order-service** | Creates, fetches and cancels orders, and coordinates inventory and shipping over Feign |
| **inventory-service** | Product catalogue and stock: reduce stock for an order (transactional) and restock on cancel |
| **shipping-service** | Creates shipments with `TRK-XXXXXXXX` tracking IDs and expected delivery dates, and returns shipment status |

---

## 🔄 Placing an order

```
POST /api/v1/orders/core/create-order
  │
  ├─▶ gateway: validate JWT ─▶ forward with X-User-Id header
  │
  ├─▶ order-service ──Feign──▶ inventory-service  PUT /products/reduce-stocks
  │                              • check stock for every item
  │                              • reduce stock + calculate total (one @Transactional)
  │
  ├─▶ save order as CONFIRMED
  │
  └─▶ order-service ──Feign──▶ shipping-service   POST /core/create
                                 • tracking ID + expected delivery date
  ◀── OrderResponse { orderId, status, totalPrice, items, trackingId, expectedDeliveryDate }
```

Cancelling (`POST /core/{orderId}/cancel`) marks the order CANCELLED and calls inventory-service to restock every item.

---

## 🛡️ Resilience

| Call | Circuit breaker | When it's open / failing |
| --- | --- | --- |
| order → inventory | `inventoryCircuitBreaker` (window 7, 50% failure threshold, 20s open) | Order returns `FAILED` with a total of 0, with no partial writes |
| order → shipping | `shippingCircuitBreaker` (window 5, 50% failure threshold, 20s open) | Order is still placed. The shipment is marked `FAILED` with tracking `N/A` so it can be retried |

Retry (`inventoryRetry`, 3 attempts) and rate-limiter (`inventoryRateLimiter`) instances are also configured. Circuit-breaker health is exposed through **Actuator** `/actuator/health`.

---

## 🔐 Gateway security

- **`AuthenticationGatewayFilterFactory`:** rejects requests without an `Authorization` header, validates the JWT and passes the user ID downstream as **`X-User-Id`**.
- **`AuthorizationGatewayFilterFactory`:** a per-route filter configured with a comma-separated `allowedRoles` list. It reads roles from the token and returns `403` when none match.
- **`GlobalLoggingFilter`** and **`LoggingOrdersFilter`:** request logging for all routes, and for the orders route specifically.

---

## 📚 Endpoints

| Service | Endpoint |
| --- | --- |
| order-service `/orders/core` | `GET /` · `GET /{id}` · `POST /create-order` · `POST /{orderId}/cancel` · `GET /status/{orderId}` (shipment status via shipping-service) |
| inventory-service `/inventory/products` | `GET /` · `GET /{id}` · `PUT /reduce-stocks` · `PUT /restock-product` |
| shipping-service `/shipping/core` | `POST /create` · `GET /status/{orderId}` |

Through the gateway: `http://localhost:8080/api/v1/orders/...` and `http://localhost:8080/api/v1/inventory/...`

---

## 🚀 Running locally

**Prerequisites:** Java 21, Maven, PostgreSQL.

1. Create a database for each service that persists data, e.g. `orderdb` for order-service, plus one each for inventory and shipping.
2. Check each service's `src/main/resources/application.properties`: datasource URL and credentials, `server.port`, and `server.servlet.context-path` (`/orders`, `/inventory`, `/shipping`). Inventory seeds sample products from `data.sql`.
3. Start the services in this order:
   ```bash
   cd discovery-service && ./mvnw spring-boot:run   # Eureka on :8761
   cd inventory-service && ./mvnw spring-boot:run
   cd shipping-service  && ./mvnw spring-boot:run
   cd order-service     && ./mvnw spring-boot:run   # :9020
   cd api-gateway       && ./mvnw spring-boot:run   # :8080
   ```
4. Open the Eureka dashboard at http://localhost:8761 to confirm every service is registered.

---

## 👤 Author

**Dhruv Lodaliya** · [LinkedIn](https://www.linkedin.com/in/dhruv-lodaliya/) · [GitHub](https://github.com/dhruv9596)
