# GraphQL Core Operations: Query, Mutation, and Subscription

**Query, Mutation, and Subscription are the three core operation types in GraphQL used to read, modify, and listen for real-time data.** Unlike REST APIs that rely on different HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) and multiple endpoints, GraphQL uses a single endpoint and separates operations by what they do to the data.

## Quick Comparison

| Operation | Purpose | REST Equivalent | Connection Type |
| :--- | :--- | :--- | :--- |
| **Query** | Fetches or reads data without changing it | `GET` | Standard HTTP (Request/Response) |
| **Mutation** | Creates, updates, or deletes data | `POST`, `PUT`, `PATCH`, `DELETE` | Standard HTTP (Request/Response) |
| **Subscription** | Listens for real-time data updates from the server | WebSockets / Server-Sent Events | Persistent connection (usually WebSockets) |

---

## 1. Query (Reading Data)

A **Query** is used whenever a client needs to fetch data from the server. Its biggest advantage is allowing the client to ask for the *exact* fields it needs—no more, no less—preventing over-fetching or under-fetching.

* **Real-World Example (E-commerce App):** When you open a product page on an app like Amazon or Flipkart, the app sends a Query to fetch the product's title, price, and customer ratings—ignoring heavy backend data like warehouse inventory logs.
* **Code Example:**
  ```graphql
  query {
    product(id: "101") {
      name
      price
      rating
    }
  }
  ```

---

## 2. Mutation (Modifying Data)

A **Mutation** is any operation that writes to the server—creating new records, updating existing ones, or deleting data. After making the change, a Mutation also lets you immediately query the updated data in the same round trip.

* **Real-World Example (Social Media App):** When you tap the "Like" button on an Instagram post or submit a new comment, the app sends a Mutation to update the database and immediately returns the new like count to update your screen.
* **Code Example:**
  ```graphql
  mutation {
    addComment(postId: "55", text: "Great photo!") {
      id
      text
      createdAt
    }
  }
  ```

---

## 3. Subscription (Real-Time Updates)

A **Subscription** keeps a long-lived connection open between the client and the server (typically over WebSockets). Instead of the client repeatedly asking the server *"Is there anything new?"*, the server automatically pushes data to the client whenever a specific event occurs.

* **Real-World Example (Food Delivery or Chat App):** When you order food on Zomato or Swiggy and watch the delivery partner's bike move across the map in real time, your app is subscribed to location updates pushed by the server.
* **Code Example:**
  ```graphql
  subscription {
    orderLocationUpdated(orderId: "9988") {
      latitude
      longitude
      estimatedArrival
    }
  }
  ```
