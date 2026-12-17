# Azure Functions Overview

**Azure Functions** is a serverless, event-driven compute service from Microsoft that lets you run small blocks of code on demand without provisioning or managing underlying servers. You write your code, define what triggers it, and Azure handles the infrastructure, scaling, and billing based purely on execution time and resources consumed.

---

## How It Works

* **Triggers:** Every function must have one trigger that defines how it starts. Common triggers include HTTP requests, scheduled timers, database updates (Cosmos DB), file uploads (Blob Storage), and messaging queues (Service Bus, Event Grid).
* **Bindings:** Optional declarative connections allow your function to read data from or write data to other Azure and third-party services without writing boilerplate integration code.
* **Stateless Execution:** Functions are stateless by design, meaning they do not retain memory between executions. For complex, stateful workflows (such as chaining multiple functions or fan-out/fan-in patterns), you can use the **Durable Functions** extension.
* **Automatic Scaling:** Azure dynamically scales the number of instances up during traffic spikes and scales all the way down to zero when idle.

---

## Supported Languages & Tooling

* **Languages:** Native support includes C#, JavaScript, TypeScript, Python, Java, and PowerShell, with custom handler support for languages like Go and Rust.
* **Development:** You can develop, debug, and deploy functions locally using Visual Studio, VS Code, or the Azure Functions Core Tools CLI, or edit simple scripts directly in the Azure Portal.

---

## Common Use Cases

* **Lightweight APIs and Webhooks:** Building serverless backend endpoints or handling incoming webhooks from external platforms.
* **Scheduled Tasks:** Running cron-style background jobs such as database cleanups, report generation, or automated reminders.
* **Real-Time File and Stream Processing:** Automatically resizing images upon upload to Blob Storage or processing telemetry streams from IoT devices.
* **AI and Copilot Extensions:** Creating custom plugins and backend actions for Microsoft 365 Copilot and Power Platform apps.

---

## Hosting Plans

| Hosting Plan | Best For | Scaling & Billing |
| :--- | :--- | :--- |
| **Consumption** | Intermittent, unpredictable workloads | Scales to zero; billed strictly per execution and memory used (includes a monthly free grant). |
| **Flex Consumption** | High-scalability workloads needing VNet integration and fast cold starts | Event-driven scaling with per-second billing and configurable instance memory sizes. |
| **Premium** | Continuous workloads requiring no cold starts or longer runtimes | Pre-warmed instances always ready; billed per second based on allocated vCPU and memory. |
| **Dedicated (App Service)** | Teams with existing, underutilized App Service VMs | Runs on dedicated VMs at a fixed monthly rate; manual or rule-based autoscaling. |
