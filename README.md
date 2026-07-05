# E-Commerce API Testing with Postman

## Overview

This project demonstrates end-to-end API testing of an e-commerce application using **Postman**.

The collection simulates a real user workflow by authenticating a user, retrieving products, adding an item to the shopping cart, and validating the cart details using automated assertions.

The objective of this project is to showcase API testing fundamentals, request chaining, environment variables, and JavaScript-based validations.

---

## Tech Stack

* Postman
* REST APIs
* JavaScript (Postman Test Scripts)
* JSON
* Git & GitHub

---

## Test Workflow

The collection executes the following API flow:

1. **Login**

   * Authenticate user
   * Validate HTTP status code
   * Store JWT access token in an environment variable

2. **Get User Profile**

   * Access a protected endpoint using Bearer Token
   * Validate successful response

3. **Get Products**

   * Retrieve available products
   * Store the first product ID for later requests

4. **Add Product to Cart**

   * Add a selected product to the cart
   * Verify successful cart creation
   * Validate that the cart contains products
   * Store the generated Cart ID

5. **Get Cart Details**

   * Retrieve cart information
   * Validate successful response
   * Verify that the cart total is greater than zero

---

## Features

* Automated API validation
* Authentication using JWT Bearer Token
* Environment variables
* Dynamic data sharing between requests
* JavaScript assertions
* Request chaining

---

## Assertions Implemented

* HTTP status code validation
* Authentication verification
* Product retrieval validation
* Cart contains products
* Cart total is greater than zero

---

## Environment Variables

| Variable    | Purpose                       |
| ----------- | ----------------------------- |
| `base_url`  | API base URL                  |
| `token`     | JWT access token              |
| `productId` | Product selected dynamically  |
| `cartId`    | Cart created during execution |

---

## Project Structure

```text
.
├── Ecom API Proj.postman_collection.json
├── API Test Proj.postman_environment.json
└── README.md
```

---

## How to Run

1. Clone this repository.
2. Import the Postman Collection.
3. Import the Environment.
4. Set the `base_url` variable.
5. Run the collection using the Collection Runner.

---

## Learning Outcomes

Through this project I practiced:

* REST API testing
* API authentication
* Request chaining
* Environment variables
* Writing automated assertions
* Validating API responses
* Organizing API test collections

---

## Future Improvements

* Add negative test scenarios
* Validate response schema
* Add response time assertions
* Execute the collection using Newman
* Integrate with GitHub Actions for CI/CD
* Generate HTML execution reports

---

## Author

**Sasank**

Learning QA Automation with Postman, Playwright, and API Testing.
