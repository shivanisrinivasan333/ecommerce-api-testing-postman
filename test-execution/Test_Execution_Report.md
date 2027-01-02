# API Testing – Test Execution Report

## Project Overview
- **Project:** E-commerce API Testing
- **Tool:** Postman
- **API:** DummyJSON
- **Testing Type:** API Functional Testing
- **Total Test Cases Executed:** 9

## Test Execution Summary

| Test Case ID | Test Scenario | Assertions Passed | Result |
|---|---|---:|---|
| TC_PROD_001 | Get All Products | 4/4 | PASS |
| TC_PROD_002 | Get Product by ID | 4/4 | PASS |
| TC_PROD_003 | Invalid Product ID | 3/3 | PASS |
| TC_PROD_004 | Search Products | 4/4 | PASS |
| TC_CART_001 | Shopping Cart – Add Products | 4/4 | PASS |
| TC_CART_002 | Negative Quantity Validation | 2/3 | FAIL |
| TC_CART_003 | Invalid Product ID in Cart | 5/5 | PASS |
| TC_CART_004 | Get Existing Cart | 5/5 | PASS |
| TC_CART_005 | Get Non-existing Cart | 3/3 | PASS |

## Overall Results

- **Total Test Cases:** 9
- **Passed Test Cases:** 8
- **Failed Test Cases:** 1
- **Total Assertions:** 35
- **Passed Assertions:** 34
- **Failed Assertions:** 1

## Key Findings

1. The Shopping Cart API accepted a negative product quantity and returned a successful response. This was recorded as a potential defect.
2. When an invalid product ID was submitted, the API returned a successful response with an empty products array. This behaviour was documented for further review against the expected requirements.

## Conclusion

Functional API testing was performed on the Products and Shopping Cart endpoints using Postman. A total of 9 test cases were executed, with 8 passing and 1 failing.

The test execution helped identify validation-related issues and provided practical experience in API requests, response validation, test assertions, and bug reporting.

**Tools Used:** Postman, GitHub, DummyJSON API
