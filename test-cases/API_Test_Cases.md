# E-commerce API Test Cases

## 1. User Registration

| Test Case ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| REG_001 | Register with valid details | Valid name, email, password | Registration successful |
| REG_002 | Register with invalid email | Invalid email format | Validation error |
| REG_003 | Register without email | Email missing | Required field error |
| REG_004 | Register with empty password | Empty password | Validation error |

## 2. User Login

| Test Case ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| LOGIN_001 | Login with valid credentials | Valid email and password | Login successful |
| LOGIN_002 | Login with invalid password | Wrong password | Authentication error |
| LOGIN_003 | Login with empty email | Empty email | Validation error |
| LOGIN_004 | Login without password | Password missing | Validation error |

## 3. Product Management

| Test Case ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| PROD_001 | Retrieve all products | Valid GET request | Product list returned |
| PROD_002 | Retrieve product by valid ID | Existing product ID | Correct product details |
| PROD_003 | Retrieve product by invalid ID | Non-existing ID | Appropriate error response |
| PROD_004 | Search for a product | Valid search keyword | Matching products returned |

## 4. Shopping Cart

| Test Case ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| CART_001 | Add product to cart | Valid product ID and quantity | Product added |
| CART_002 | Add product with zero quantity | Quantity = 0 | Validation error |
| CART_003 | Add product with negative quantity | Quantity = -1 | Validation error |
| CART_004 | Retrieve cart details | Valid cart ID | Cart details returned |

## 5. Order and Payment

| Test Case ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| ORD_001 | Create order with valid details | Valid cart and user details | Order created |
| ORD_002 | Create order with invalid cart ID | Invalid cart ID | Appropriate error |
| PAY_001 | Process valid payment | Valid payment details | Payment successful |
| PAY_002 | Process payment with invalid details | Invalid payment data | Payment rejected |
| PAY_003 | Verify duplicate payment handling | Same payment request repeated | No duplicate charge |

## 6. General API Validation

- Verify HTTP status codes.
- Verify response body and JSON format.
- Verify mandatory fields.
- Verify response data types.
- Verify response time.
- Verify authentication and authorization.
- Verify appropriate error messages.
