# Software Architecture Requirements
## Event-Driven System with Full Observability and High-Traffic API


# 1. Objective

Design and implement a scalable, resilient, observable, and event-driven platform capable of supporting high-volume API traffic and asynchronous business processing.

The system must:

- Support horizontal scaling
- Handle API-heavy workloads
- Support event-driven communication
- Provide end-to-end observability
- Minimize service coupling
- Support failure recovery and retries
- Support real-time monitoring and alerting


# 2. Technology Stack

| Component | Technology |
|------------|------------|
| Programming Language | Golang |
| API Framework | Gin |
| Message Broker | RabbitMQ |
| Cache | Redis |
| Database | MongoDB |
| Metrics | Prometheus |
| Dashboard | Grafana |
| Distributed Tracing | OpenTelemetry + Jaeger |
| Logging | slog + Loki |
| Container Platform | Docker and docker compose |


# 3. Functional Requirements

## FR-001 Create Order

The system shall:

- Accept order creation requests
- Validate request payload
- Store order data in MongoDB
- Generate OrderCreated event
- Publish event to RabbitMQ

Format of OrderCreated event:

```json
{
  "orderId": "string",
  "customerId": "string",
  "items": [
    {
      "itemId": "string",
      "quantity": "integer"
    }
  ],
  "totalAmount": "float",
  "createdAt": "timestamp"
}
```

### Success Criteria

- Response time < 200ms
- Event published successfully


## FR-002 Payment Processing

The system shall:

- Subscribe to OrderCreated events
- Process payment asynchronously
- Publish:
  - PaymentSuccess
  - PaymentFailed

Format of PaymentSuccess event:

```json
{
  "orderId": "string",
  "paymentId": "string",
  "amount": "float",
  "status": "success",
  "processedAt": "timestamp"
}
```

Format of PaymentFailed event:

```json
{
  "orderId": "string",
  "paymentId": "string",
  "amount": "float",
  "status": "failed",
  "errorCode": "string",
  "errorMessage": "string",
  "processedAt": "timestamp"
}
```

events

### Success Criteria
- No synchronous dependency with Order API


## FR-003 Inventory Reservation

The system shall:

- Subscribe to OrderCreated events
- Reserve inventory
- Publish:
  - InventoryReserved
  - InventoryFailed

Format of InventoryReserved event:

```json
{
  "orderId": "string",
  "inventoryId": "string",
  "status": "reserved",
  "reservedAt": "timestamp"
}
```

Format of InventoryFailed event:

```json
{
  "orderId": "string",
  "inventoryId": "string",
  "status": "failed",
  "errorCode": "string",
  "errorMessage": "string",
  "processedAt": "timestamp"
}
```

## FR-004 Notification Delivery

The system shall:

- Subscribe to business events
- Send:
  - Email
  - SMS
  - Push Notification

asynchronously

## FR-005 Audit Logging

The system shall:
- Capture all business events
- Store immutable audit records


## FR-006 Reporting

The system shall:
- Build read models from events
- Support operational dashboards
- Support business reporting


## FR-007 API Rate Limiting

The system shall:
- Protect APIs from abuse
- Enforce request quotas

using Redis


## FR-008 Idempotency

The system shall:
- Prevent duplicate requests
- Prevent duplicate event processing

---

# 4. Event-Driven Requirements

## ER-001 Event Publishing

The system shall publish events for:

```text
order.created
order.confirmed
order.cancelled

payment.paid
payment.failed

inventory.reserved
inventory.failed

notification.sent
notification.failed
```

Events format in json that show in table format

| Event Name | Payload Example |
|------------|----------------|
| order.created | { "orderId": "string", "customerId": "string", "items": [{"itemId": "string", "quantity": "integer"}], "totalAmount": "float", "createdAt": "timestamp" } |
| order.confirmed | { "orderId": "string", "confirmedAt": "timestamp" } |
| order.cancelled | { "orderId": "string", "cancelledAt": "timestamp", "reason": "string" } |
| payment.paid | { "orderId": "string", "paymentId": "string", "amount": "float", "status": "success", "processedAt": "timestamp" } |
| payment.failed | { "orderId": "string", "paymentId": "string", "amount": "float", "status": "failed", "errorCode": "string", "errorMessage": "string", "processedAt": "timestamp" } |
| inventory.reserved | { "orderId": "string", "inventoryId": "string", "status": "reserved", "reservedAt": "timestamp" } |
| inventory.failed | { "orderId": "string", "inventoryId": "string", "status": "failed", "errorCode": "string", "errorMessage": "string", "processedAt": "timestamp" } |
| notification.sent | { "notificationId": "string", "orderId": "string", "type": "email/sms/push", "status": "sent", "sentAt": "timestamp" } |
| notification.failed | { "notificationId": "string", "orderId": "string", "type": "email/sms/push", "status": "failed", "errorCode": "string", "errorMessage": "string", "processedAt": "timestamp" } |    


# 5. Architecture diagram in mermaid format

```mermaid
sequenceDiagram
    autonumber

    participant User
    participant API as API Gateway
    participant Order as Order Service
    participant Broker as RabbitMQ
    participant Payment as Payment Service
    participant Inventory as Inventory Service
    participant Notify as Notification Service
    participant Audit as Audit Logging Service
    participant Report as Reporting Service
    participant OrderDB as Order MongoDB
    participant PaymentDB as Payment MongoDB
    participant InventoryDB as Inventory MongoDB
    participant External as Email/SMS/Push
    participant Metrics as Prometheus
    participant Trace as OpenTelemetry + Jaeger
    participant Dashboard as Grafana

    User->>API: HTTP Request: Create Order
    API->>Metrics: Record API metrics
    API->>Trace: Create distributed trace
    API->>Order: Forward create order request

    Order->>OrderDB: Store order data
    Order->>Broker: Publish OrderCreated event

    Broker-->>Payment: Deliver OrderCreated event
    Payment->>PaymentDB: Store payment data
    Payment->>Broker: Publish PaymentSuccess / PaymentFailed event

    Broker-->>Inventory: Deliver OrderCreated event
    Inventory->>InventoryDB: Store inventory data
    Inventory->>Broker: Publish InventoryReserved / InventoryFailed event

    Broker-->>Notify: Deliver domain events
    Notify->>External: Send notification

    Broker-->>Audit: Deliver domain events
    Audit->>Audit: Store audit logs

    Broker-->>Report: Deliver domain events
    Report->>Report: Build read models

    Metrics-->>Dashboard: Visualize metrics
``` 

## Service diagram in mermaid format

```mermaid
graph TD
    API[API Gateway] -->|HTTP| Order[Order Service]
    Order -->|Store| OrderDB[Order MongoDB]
    Order -->|Publish| Broker[RabbitMQ]
    Broker -->|Deliver| Payment[Payment Service]
    Payment -->|Store| PaymentDB[Payment MongoDB]
    Payment -->|Publish| Broker
    Broker -->|Deliver| Inventory[Inventory Service]
    Inventory -->|Store| InventoryDB[Inventory MongoDB]
    Inventory -->|Publish| Broker
    Broker -->|Deliver| Notify[Notification Service]
    Notify -->|Send| External[Email/SMS/Push]
    Broker -->|Deliver| Audit[Audit Logging Service]
    Audit -->|Store| AuditDB[Audit MongoDB]
    Broker -->|Deliver| Report[Reporting Service]
    Report -->|Build| ReportDB[Report MongoDB]
    Metrics[Prometheus] -->|Visualize| Dashboard[Grafana]
    Trace[OpenTelemetry + Jaeger] -->|Trace| Dashboard
```
