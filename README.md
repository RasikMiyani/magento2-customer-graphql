# Magento 2 GraphQL Custom Module – Customer Details

This repository contains a **Magento 2 custom GraphQL module** that demonstrates how to expose **customer data** through Magento’s GraphQL API using a **custom schema and resolver**.

The module is designed following **Magento standards** and is suitable for **headless commerce** and **API-driven Magento projects**.

---

## Features

* Custom GraphQL schema
* Custom GraphQL resolver
* Uses Magento’s single `/graphql` endpoint
* Secure customer access using customer token
* Clean, extensible, and Magento-standard compliant structure
* Compatible with headless storefronts and external integrations

---

## Requirements

* Magento Open Source or Adobe Commerce **2.4.7+**
* PHP **7.2+**

---

## Module Information

* **Module Name:** `Rasik_CustomerGraphQl`
* **Module Type:** Magento 2 Custom Module
* **API Type:** GraphQL
* **Authentication:** Customer Token Required


## Installation

1. Copy the module into your Magento installation:

```
app/code/Rasik/CustomerGraphQl
```

2. Run the following Magento commands:

```
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:flush
php bin/magento setup:static-content:deploy -f
```


## GraphQL Endpoint

After installation, Magento’s GraphQL endpoint will be available at:

```
https://your-magento-site.com/graphql
```

## GraphQL Schema

**File:** `etc/schema.graphqls`

```graphql
type CustomerDetails {
    id: Int
    firstname: String
    lastname: String
    email: String
}

type Query {
    CustomerDetails: CustomerDetails
        @resolver(class: "Rasik\\CustomerGraphQl\\Model\\Resolver\\CustomerDetails")
}
```

## Usage

### Step 1: Generate Customer Token

```graphql
mutation {
  generateCustomerToken(
    email: "customer@example.com"
    password: "password123"
  ) {
    token
  }
}
```

### Step 2: Add Authorization Header

```
Authorization: Bearer <customer-token>
```

### Step 3: Execute Customer Details Query

```graphql
query {
  customerDetails {
    id
    firstname
    email
  }
}
```

## Example Response

```json
{
  "data": {
    "customerDetails": {
      "id": 1,
      "firstname": "Rasik",
      "email": "customer@example.com"
    }
  }
}
```

## Authorization Notes

* This query **requires a customer token**
* Guest users and admin tokens are **not authorized**
* This behavior follows Magento’s built-in GraphQL security model

## Use Cases

* Headless Magento storefronts
* Mobile applications
* External systems requiring customer data
* Learning and extending Magento GraphQL

## License

This module is provided as an example for learning and development purposes.
You may modify and use it according to your project requirements.
