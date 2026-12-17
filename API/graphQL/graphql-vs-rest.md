# GraphQL vs. REST: Overview and Real-World Example

**GraphQL** is a query language and runtime for APIs that lets clients request the exact data they need from a single endpoint, unlike **REST**, which relies on multiple endpoints returning fixed data structures.

---

## Key Differences: GraphQL vs. REST

| Feature | REST | GraphQL |
| :--- | :--- | :--- |
| **Endpoints** | Multiple endpoints (e.g., `/users`, `/orders`, `/products`). | Single endpoint (typically `/graphql`). |
| **Data Fetching** | Server defines what data is returned. | Client specifies the exact fields it wants. |
| **Over-fetching / Under-fetching** | Common; you often get extra data or need multiple requests. | Eliminated; you get everything in one tailored payload. |
| **Versioning** | Often requires URL versioning (e.g., `/v1/`, `/v2/`). | Evolves without versions by adding/deprecating fields. |
| **Caching** | Built-in HTTP caching works out of the box. | More complex; requires client-side caching libraries (like Apollo). |

---

## Real-World Example: E-Commerce Order Screen

Imagine building a mobile screen that displays a user's **name**, their **most recent order date**, and the **names of the products** in that order.

### 1. The REST Approach (Multiple Requests & Over-fetching)
With a traditional REST API, data is split by resource, forcing your app to make three separate network calls:

1. `GET /users/42` → Returns the user's name, plus email, address, password hash, and preferences (over-fetching).
2. `GET /users/42/orders` → Returns a list of all orders with shipping details, tax breakdowns, and statuses.
3. `GET /orders/99/items` → Returns the product details for that specific order.

### 2. The GraphQL Approach (Single Request & Exact Data)
With GraphQL, you send one `POST` request to `/graphql` describing the exact shape of the data you want:

```graphql
query {
  user(id: "42") {
    name
    latestOrder {
      date
      items {
        productName
      }
    }
  }
}
```

**The JSON Response:**
```json
{
  "data": {
    "user": {
      "name": "Aarav Sharma",
      "latestOrder": {
        "date": "2026-12-01",
        "items": [
          { "productName": "Wireless Mechanical Keyboard" },
          { "productName": "USB-C Hub" }
        ]
      }
    }
  }
}
```

---

## When to Choose Which

* **Choose GraphQL** when building complex frontends (like mobile apps) where bandwidth matters, data is deeply nested, or different screens need wildly different views of the same data.
* **Choose REST** for simpler APIs, microservices that rely heavily on standard HTTP caching, or when file uploads and simple CRUD operations make up most of your traffic.
