# RabbitMQ Overview

RabbitMQ is an open-source message broker. It sits between applications and passes messages from the services that produce them to the services that consume them, so those services don't have to talk to each other directly. It implements AMQP 0-9-1 as its core protocol and also supports others, including MQTT, STOMP, and AMQP 1.0.

## Core Concepts

- **Producer** publishes messages.
- **Exchange** receives messages from producers and routes them to queues based on rules.
- **Queue** stores messages until a consumer processes them.
- **Binding** is the rule that links an exchange to a queue (often with a routing key).
- **Consumer** receives and processes messages from a queue.

<img width="505" height="382" alt="image" src="https://github.com/user-attachments/assets/0812ba75-3a72-4dc5-8a3f-08401c003480" />
<img width="469" height="569" alt="image" src="https://github.com/user-attachments/assets/cd0092ca-003c-44bc-bdac-b6f34701d130" />



## Exchange Types

| Type | Routing behavior |
|------|------------------|
| **Direct** | Routes to queues whose binding key exactly matches the routing key |
| **Fanout** | Broadcasts to all bound queues, ignoring the routing key |
| **Topic** | Pattern matching on the routing key (e.g. `orders.*.created`) |
| **Headers** | Routes on message header attributes instead of the routing key |

## Reliability Features

- Message acknowledgements (ack/nack) so a message isn't lost if a consumer crashes.
- Durable queues and persistent messages that survive broker restarts.
- Publisher confirms to know the broker has accepted a message.
- Dead-letter exchanges for failed or expired messages, plus TTLs and retry patterns.
- Quorum queues (the recommended replicated queue type) for high availability.

## Common Use Cases

- Decoupling microservices and handling background jobs (emails, report generation).
- Work queues that spread load across multiple workers.
- Pub/sub notifications and event-driven workflows.

## RabbitMQ vs Kafka

RabbitMQ is a smart broker with flexible routing, where messages are typically removed once consumed. It suits task queues and complex routing.

Kafka is a distributed log where messages are retained and can be replayed, which suits high-throughput event streaming and analytics pipelines.

RabbitMQ also offers Streams now, which covers some log-style use cases.

## In .NET

Use the official `RabbitMQ.Client` library directly, or a higher-level abstraction like MassTransit or NServiceBus, which handle retries, serialization, and sagas for you.
