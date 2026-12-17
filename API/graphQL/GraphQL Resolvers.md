# GraphQL Resolvers: Overview and Policy Retrieval Walkthrough

In GraphQL, **resolvers are functions responsible for populating the data for a single field in your schema**. While a GraphQL schema defines *what* data a client can request, resolvers define *how* and *where* that data is retrieved—acting as the bridge between your API and underlying data sources like databases, REST APIs, or microservices.

---

## Core Anatomy of a Resolver

Every resolver function in GraphQL accepts four positional arguments in a specific order:

```javascript
fieldName: (parent, args, context, info) => { ... }
```

* **`parent` (or `root`):** The return value from the resolver of the parent field in a nested query. For top-level queries, this is usually `undefined` or a root value.
* **`args`:** An object containing any arguments passed into the field in the query (e.g., `policyNumber: "POL-123"`).
* **`context`:** An object shared across all resolvers during a single request, typically holding authentication tokens, user permissions, or database connections.
* **`info`:** Metadata about the execution state of the query, such as the field name and the path from the root.

---

## How a Resolver Works: Retrieving Policy Information

When a client queries for insurance or company policy information, GraphQL executes a **resolver chain** to gather the exact shape of data requested.

### 1. The Schema & Query

Suppose you have a schema defining a `Policy` and a nested `PolicyHolder`, and a client sends the following query:

```graphql
# Schema
type Policy {
  id: ID!
  policyNumber: String!
  coverageAmount: Float!
  holder: PolicyHolder!
}

type PolicyHolder {
  id: ID!
  name: String!
}

type Query {
  policy(policyNumber: String!): Policy
}

# Client Query
query {
  policy(policyNumber: "POL-987") {
    coverageAmount
    holder {
      name
    }
  }
}
```

### 2. Step-by-Step Execution

1. **Validation:** GraphQL checks the incoming query against the schema to ensure `policy`, `coverageAmount`, `holder`, and `name` are valid fields.
2. **Root Resolver Execution (`Query.policy`):** GraphQL calls the top-level `policy` resolver. It passes `{ policyNumber: "POL-987" }` into the `args` parameter. The resolver uses the database connection in `context` to fetch the policy record:

```javascript
Query: {
  policy: async (parent, args, context) => {
    // Check if user is authorized via context
    if (!context.user) throw new Error("Unauthorized");
    // Fetch policy from SQL database
    return await context.db.policies.findOne({ number: args.policyNumber });
  }
}
```

3. **Scalar Field Resolution (`coverageAmount`):** The `Query.policy` resolver returns a policy object (e.g., `{ id: "1", policyNumber: "POL-987", coverageAmount: 500000, holderId: "U-42" }`). Because `coverageAmount` is a simple scalar value and matches a property name on the returned object, GraphQL uses a **default resolver** to automatically extract `500000` without needing custom code.
4. **Nested Field Resolver (`Policy.holder`):** Because `holder` returns a custom object type (`PolicyHolder`) rather than a simple scalar, GraphQL invokes the `Policy.holder` resolver. The policy object fetched in Step 2 is passed into this resolver as the **`parent`** argument, allowing it to fetch the holder's details from a separate service or table:

```javascript
Policy: {
  holder: async (parent, args, context) => {
    // 'parent' is the policy object returned by Query.policy
    // Fetch holder details from a separate CRM REST API
    return await context.crmApi.getCustomerById(parent.holderId);
  }
}
```

5. **Bottoming Out & Response Assembly:** Finally, the default resolver extracts `name` from the object returned by `Policy.holder`. Once all requested fields resolve to scalar values, GraphQL strips out unused fields (like `id` and `policyNumber`) and returns the exact JSON payload the client requested.
