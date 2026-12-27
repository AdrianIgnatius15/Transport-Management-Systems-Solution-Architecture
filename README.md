# Transportation Management System - Solution Architecture

An applied solution-architecture portfolio for a modern **Transportation Management System (TMS)**. This repository documents the system design, data model, event-driven integrations, and engineering decisions behind a shipment and logistics platform spanning order management, document handling, tracking, identity, and real-time communication.

> **Repository scope:** Architecture research, implementation notes, proof-of-concept work, infrastructure patterns, and system diagrams. Backend services are under active development and integration rather than presented as a production-deployed platform.

## Why This Project Matters

The platform addresses a practical logistics workflow:

1. A shipper or sales administrator creates an order containing one or more shipments.
2. Each shipment contains one or more pieces with dimensional and volumetric information.
3. A driver accepts the shipment and sends pickup, transit, delivery, or failure milestones.
4. Tracking updates are delivered in near real time.
5. Shipping documents, such as proof of delivery and invoices, are associated with the shipment.
6. Order, tracking, and document state remain synchronized across independent services.

This project demonstrates how a TMS can be decomposed into maintainable services while preserving end-to-end business consistency.

## Solution Architecture

The architecture uses REST APIs for commands and queries, RabbitMQ for asynchronous domain events, SignalR for real-time client updates, PostgreSQL with TimescaleDB for operational and time-series data, and object storage for physical documents.

### Core Domain

| Domain | Responsibility |
|---|---|
| **Order Service** | Creates orders, maintains shipment state, and publishes or consumes order-related events |
| **Tracking Service** | Receives shipment milestones and exposes real-time location and status updates |
| **Document Service** | Handles document metadata and coordinates document creation and retrieval |
| **SeaweedFS** | Stores the binary contents of shipment documents |
| **PostgreSQL / TimescaleDB** | Stores transactional data and high-volume, time-series tracking events |
| **RabbitMQ** | Provides asynchronous communication and decouples domain services |
| **SignalR** | Streams tracking updates to connected web and mobile clients |
| **Keycloak** | Provides identity, SSO, realm configuration, and authorization |

## Event-Driven Integration

RabbitMQ is used as a lightweight enterprise service bus for the proof of concept. Domain events are organized into topic-based routing:

- `tms.order.#` - order creation and order state changes
- `tms.tracking.#` - shipment milestones and location updates
- `tms.document.#` - document creation and metadata changes

This separation allows the Order, Tracking, and Document services to react independently to business events instead of relying exclusively on synchronous coupling.

### Order-to-Document Flow

The Order Service publishes an order event when an order is created. The Document Service receives the event and can initialize or verify document requirements for the shipment.

![Order-to-document event-driven flow](.github/images/TMS%20Architecture-Order%20%26%20Document%20Service%20Event-Driven%20Architecture.jpg)

### Document-to-Order Flow

The Document Service reports when a document is uploaded or a document-related action succeeds. The resulting event enables the Order Service to update its document metadata or shipment state.

![Document-to-order event-driven flow](.github/images/TMS%20Architecture-Document%20%26%20Order%20Service%20Event-Driven%20Architecture.jpg)

### Tracking-to-Order Flow

Tracking updates flow from the Tracking Service through RabbitMQ and update the corresponding order shipment status in the Order Service.

![Tracking-to-order event-driven flow](.github/images/TMS%20Architecture-Tracking%20and%20Order%20Event-Driven%20Architecture.jpg)

## Real-Time Tracking

SignalR is integrated with the REST API for near-real-time communication with web and mobile clients. It complements RabbitMQ: RabbitMQ distributes domain events between backend services, while SignalR delivers updates to connected users.

The Tracking Service uses a SignalR hub such as:

```csharp
public class TrackingHubController : Hub
```

The hub is registered in `Program.cs`:

```csharp
app.MapHub<TrackingHubController>("/hubs/tracking");
```

This design enables drivers to publish milestones and subscribed clients to receive location and shipment status updates without polling.

## Data Architecture

The data model separates shipment ownership, physical shipment units, address details, document metadata, and time-series tracking events.

![TMS data architecture](.github/images/TMS%20Architecture-Data%20Architecture.jpg)

| Area | Design Purpose |
|---|---|
| **Client** | Represents a shipper or receiver, including company and contact details |
| **Order** | Represents the commercial shipment and its current lifecycle status |
| **Shipment** | Links an order to the physical shipment being transported |
| **Pieces** | Captures item-level dimensions, descriptions, and volumetric measurements |
| **Document** | Stores document metadata and the SeaweedFS storage path |
| **TrackingEvent** | Stores time-series location and milestone data in a TimescaleDB hypertable |
| **Address** | Represents origin and delivery locations with geographic coordinates |

### Tracking as Time-Series Data

`TrackingEvents` is modeled as a TimescaleDB hypertable using the event timestamp as the partition key. This supports efficient insertion and time-range querying for frequently changing shipment location data.

```sql
SELECT create_hypertable('tms."TrackingEvents"', 'Timestamp');
```

## Technology and Engineering Decisions

| Capability | Technology | Architectural Reason |
|---|---|---|
| API services | ASP.NET Core REST APIs | Strong .NET ecosystem support and consistent service implementation |
| Identity | Keycloak | Centralized authentication and authorization |
| Messaging | RabbitMQ | Lightweight asynchronous integration for the proof of concept |
| Real-time updates | SignalR | Native .NET client/server experience and support across web and mobile |
| Operational data | PostgreSQL | Reliable relational modeling and SQL-based queries |
| Tracking data | TimescaleDB | Time-based partitioning for high-frequency tracking events |
| Document storage | SeaweedFS | Object storage decoupled from relational document metadata |
| Containerization | Docker / Docker Compose | Reproducible local infrastructure and application packaging |
| Orchestration readiness | Kubernetes | Planned deployment model after end-to-end integration is validated |

## Containerization and Local Operation

Docker is used to reproduce supporting infrastructure and proof-of-concept application images. The Order Service is designed for a multi-stage .NET container build:

1. Restore dependencies and publish the application in the .NET SDK image.
2. Run the compiled release using the smaller ASP.NET runtime image.
3. Expose HTTP ports and start the API through `dotnet`.

This approach separates build tooling from runtime dependencies and produces a smaller, repeatable deployment artifact.

## Mobile and Network Integration

The architecture accommodates both Android Studio emulators and physical devices:

- Emulator: `http://10.0.2.2:<port>`
- Physical device: `http://<development-computer-LAN-IP>:<port>`
- Containerized API: publish the API port and listen on `0.0.0.0`

Cleartext HTTP is limited to trusted development environments. Production deployments should use HTTPS and network controls appropriate to the environment.

## Identity and Environment Replication

Keycloak realms can be exported and imported through Docker, allowing SSO configuration and application authorization settings to be reproduced across development environments.

This repository documents the operational mechanics required to replicate the local TMS foundation, including:

- Keycloak realm import
- Android emulator and physical-device API access
- PostgreSQL/TimescaleDB backup restoration
- Timescale hypertable creation
- RabbitMQ service setup
- Docker image build patterns

## Current Implementation Status

### Established

- TMS domain and data architecture
- Order, shipment, piece, address, document, and tracking-event concepts
- RabbitMQ event-routing design
- SignalR integration approach
- TimescaleDB hypertable pattern
- Keycloak SSO setup and replication notes
- Docker and Docker Compose proof-of-concept patterns

### In Progress

- End-to-end integration across the three REST APIs
- Kubernetes deployment after service validation
- Transport-mode entities for trucks, vans, containers, and other equipment
- Complete driver and fleet assignment data
- Production-grade observability and deployment automation

## Architectural Roadmap

1. Complete and stabilize the Order, Tracking, and Document service contracts.
2. Validate event ordering and duplicate handling for RabbitMQ consumers.
3. Expand transport and fleet entities.
4. Add policy-based authorization and service-to-service security.
5. Deploy the integrated services to Kubernetes.
6. Add health checks, tracing, metrics, centralized logging, and alerting.
7. Add automated data pipelines for logistics and volumetric analytics.

## Detailed Engineering Notes

Implementation commands, environment setup, backup procedures, network testing, Docker patterns, RabbitMQ configuration, SignalR examples, and the data-model rationale are available in [SOLUTION-ARCHITECT-NOTES.md](Notes/SOLUTION-ARCHITECT-NOTES.md).

## Repository Structure

```text
.
|-- README.md
|-- Notes/
|   `-- SOLUTION-ARCHITECT-NOTES.md
`-- .github/
    `-- images/
        |-- TMS Architecture-Data Architecture.jpg
        |-- TMS Architecture-Document & Order Service Event-Driven Architecture.jpg
        |-- TMS Architecture-Order & Document Service Event-Driven Architecture.jpg
        `-- TMS Architecture-Tracking and Order Event-Driven Architecture.jpg
```