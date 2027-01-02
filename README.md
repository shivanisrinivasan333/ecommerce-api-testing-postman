# E-commerce API Testing Using Postman

## Project Overview
This project focuses on testing REST APIs for a sample e-commerce application using Postman. It covers functional testing, positive and negative scenarios, response validation, and basic API test automation using JavaScript in Postman.

## Objectives
- Understand and test REST API endpoints.
- Validate HTTP status codes and response bodies.
- Test positive and negative scenarios.
- Verify request and response data.
- Identify and document API defects.
- Organize and execute API tests using Postman collections.

## Tools and Technologies
- Postman
- REST API
- JavaScript (Postman test scripts)
- JSON
- Git and GitHub

## Modules to Be Tested
1. User Registration and Login
2. Product Listing and Search
3. Shopping Cart
4. Order Management
5. Payment Scenarios

## Testing Scope
- HTTP methods: GET, POST, PUT, PATCH, DELETE
- Status code validation
- Request and response validation
- Header and parameter validation
- Positive and negative testing
- Authentication and authorization
- Boundary value testing
- Response time checks
- Regression testing

## Planned Project Structure

```text
ecommerce-api-testing-postman/
│
├── README.md
├── collections/
│   └── Ecommerce_API_Tests.postman_collection.json
├── environments/
│   └── Ecommerce_Environment.postman_environment.json
├── test-cases/
│   └── API_Test_Cases.md
├── bug-reports/
│   └── Bug_Reports.md
└── reports/
    └── Test_Execution_Report.md
```

## Project Status

**Completed** — Functional API testing performed for Products and Shopping Cart modules using Postman. Test cases, validation scripts, bug reports, screenshots, and execution documentation have been added to this repository.

## Author
Shivani Srinivasan



## Project Summary

This project focuses on functional API testing of an E-commerce application using Postman and the DummyJSON API.

### Modules Tested
- **Products API:** Retrieve all products, retrieve products by ID, search products, and validate invalid product IDs.
- **Shopping Cart API:** Add products to cart, validate negative quantities, handle invalid product IDs, retrieve existing carts, and check non-existing carts.

### Testing Activities
- Created and executed API test cases.
- Validated HTTP status codes and JSON response data.
- Performed positive and negative testing.
- Used Postman JavaScript assertions for response validation.
- Identified and documented potential API defects.
- Captured screenshots as test execution evidence.

### Tools & Technologies
- Postman
- JavaScript (Postman test scripts)
- GitHub
- DummyJSON API

### Project Highlights
- Executed 9 API test cases.
- Identified and documented 2 potential API defects.
- Maintained test cases, bug reports, screenshots, and execution results in GitHub.

**Note:** This is a hands-on API testing practice project using the DummyJSON API.
