# Azure Service Bus

**Azure Service Bus** is a fully managed enterprise message broker from Microsoft designed to decouple applications and services across cloud and on-premises environments. It acts as a reliable middleman that stores and routes messages asynchronously, ensuring data is not lost even if a receiving service goes offline or experiences a sudden traffic spike.

## Core Components

* **Namespaces:** A management container that groups all your messaging components and provides a unique fully qualified domain name (FQDN).
* **Queues:** Designed for point-to-point (1-to-1) communication where messages are stored in triple-redundant storage until a single receiving application pulls and processes them.
* **Topics and Subscriptions:** Built for publish/subscribe (1-to-many) communication. A sender publishes a message to a topic, and multiple independent subscriptions receive copies of that message based on defined filtering rules.

## Key Capabilities

* **Reliability and Ordering:** Guarantees First-In, First-Out (FIFO) delivery using message sessions, prevents duplicate messages, and moves undeliverable or failed messages to a dedicated **Dead-Letter Queue (DLQ)** for inspection.
* **Advanced Routing and Control:** Supports scheduled message delivery, message deferral, transactions, and auto-forwarding between entities.
* **Standards and Security:** Communicates over AMQP 1.0, HTTPS/REST, and JMS 2.0, secured via Microsoft Entra ID, Managed Identities, or Shared Access Signatures (SAS).

## Pricing Tiers Overview

| Feature | Basic | Standard | Premium |
| :--- | :--- | :--- | :--- |
| **Best For** | Dev/test and simple queuing | Most production workloads | High-throughput enterprise apps |
| **Core Entities** | Queues only | Queues and Topics/Subscriptions | Queues and Topics/Subscriptions |
| **Max Message Size** | 256 KB | 256 KB | 100 MB |
| **Isolation & DR** | Shared capacity | Shared capacity | Dedicated capacity, VNet isolation, Geo-DR |
