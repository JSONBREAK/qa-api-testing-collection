# QA API Testing Collection

Demonstrates practical API testing techniques used in professional QA engineering.

This repository covers API test design, authentication validation, CRUD workflows, negative testing, response verification, and API-to-database consistency checks.

---

## Why API Testing Matters

Modern applications rely heavily on APIs for communication between services.

Validating API behavior ensures:
- **Backend logic correctness** — APIs execute business logic, not just the UI
- **Data consistency across services** — Multi-service systems depend on reliable APIs
- **Stable integrations between systems** — Broken APIs break entire workflows

API testing often detects issues earlier than UI testing and provides faster feedback in CI pipelines.

---

## 📋 What This Repository Showcases

### ✅ HTTP Method Testing
- GET requests (retrieval, pagination)
- POST requests (creation with validation)
- PUT/PATCH requests (updates)
- DELETE requests (deletion with verification)

### ✅ Authentication Testing
- Valid & invalid credentials
- Token validation (valid, expired, invalid, missing)
- Authorization and permission testing
- Session management

### ✅ CRUD API Testing
- Create → Read → Update → Delete workflows
- Resource lifecycle validation
- Dependency handling

### ✅ Negative Testing (Critical QA Skill)
- Invalid payloads and malformed requests
- Missing required fields
- Type mismatches
- Boundary violations
- Out-of-range values

### ✅ Status Code Validation
- 200 OK, 201 Created
- 400 Bad Request, 422 Unprocessable Entity
- 401 Unauthorized, 403 Forbidden
- 404 Not Found
- 500 Server Error

### ✅ Response & Schema Validation
- Data type validation
- Required fields verification
- Response structure consistency
- Schema compliance

### ✅ API + Database Consistency
- Verify data is persisted correctly
- Cross-check API response with database state
- Validate transactions and rollbacks

### ✅ Automation
- Postman collections for manual & automated testing
- Newman runner for CI/CD integration
- Test execution scripts

---

## 🗂️ Repository Structure

```
qa-api-testing-collection/
│
├─ README.md (this file)
│
├─ 01-api-testing-fundamentals/
│   ├─ api-testing-mindset.md
│   ├─ test-design-techniques.md
│   ├─ common-api-defects.md
│   ├─ http-methods.md
│   ├─ status-codes.md
│   └─ api-test-strategy.md
│
├─ 02-postman-collections/
│   ├─ auth-api.postman_collection.json
│   ├─ users-api.postman_collection.json
│   └─ products-api.postman_collection.json
│
├─ 03-test-scenarios/
│   ├─ auth-api-tests.md
│   ├─ users-api-tests.md
│   └─ error-handling-tests.md
│
├─ 04-negative-testing/
│   ├─ invalid-token-tests.md
│   ├─ malformed-body-tests.md
│   └─ authorization-tests.md
│
├─ 05-data-validation/
│   ├─ api-db-validation.md
│   └─ response-schema-validation.md
│
├─ 06-automation/
│   ├─ newman-runner.md
│   └─ api-test-scripts.js
│
└─ examples/
    ├─ login-flow/
    ├─ crud-user/
    └─ error-responses/
```

---

## 🎯 Key Concepts Demonstrated

### Test Strategy & Planning
- API endpoint audit
- Risk-based prioritization
- Test coverage matrix
- Dependency mapping

### Test Design
- Positive scenario coverage
- Negative scenario coverage
- Edge case identification
- Boundary value testing

### Test Execution
- Request/response validation
- Data assertion
- Status code verification
- Error message analysis

### Advanced Validation
- Contract testing
- Schema validation
- Idempotency verification
- Rate limiting awareness

---

## 🛠️ Tools & Technologies

- **Postman** — API testing & collection management
- **Newman** — Postman collection automation & CI/CD runner
- **JavaScript** — Test script creation & validation logic
- **REST APIs** — HTTP protocol and API design
- **HTTP** — Status codes, headers, request/response structure
- **JSON** — Payload structure, schema validation
- **API Contracts** — Request/response documentation and validation

---

## 🚀 Getting Started

### 1. Develop QA Mindset
Start with [api-testing-mindset.md](./01-api-testing-fundamentals/api-testing-mindset.md) to understand:
- Why defensive testing mindset matters
- Common testing traps to avoid
- How to shift from "does it work?" to "how does it fail?"

### 2. Learn Test Design Techniques
Read [test-design-techniques.md](./01-api-testing-fundamentals/test-design-techniques.md) to master:
- Boundary Value Analysis (BVA)
- Equivalence Partitioning (EP)
- Decision Table Testing
- State Transition Testing
- Error Guessing
- Risk-Based Testing

### 3. Explore Fundamentals
Study [01-api-testing-fundamentals/](./01-api-testing-fundamentals/) to understand:
- HTTP methods and their usage
- Status codes and their meaning
- API testing strategy and approach

### 4. Know Common API Defects
Reference [common-api-defects.md](./01-api-testing-fundamentals/common-api-defects.md) to identify:
- Validation defects
- Authorization vulnerabilities
- Data consistency issues
- Business logic errors
- Common pitfalls to catch

### 5. Review Test Scenarios
Check [03-test-scenarios/](./03-test-scenarios/) for real-world examples:
- Authentication flows
- CRUD operations
- Error handling

### 6. Understand Negative Testing
Study [04-negative-testing/](./04-negative-testing/) to learn how to:
- Test invalid inputs systematically
- Validate error responses
- Ensure data integrity with edge cases

### 7. Database Validation
Review [05-data-validation/](./05-data-validation/) for:
- API to database consistency checks
- Response schema validation
- Data consistency verification

### 8. Execute & Automate
See [06-automation/](./06-automation/) for:
- Postman collection execution
- Newman runner setup
- CI/CD integration examples

---

## � Knowledge Base Layers

This repository follows a **three-layer knowledge structure** that mirrors professional QA training:

### Layer 1️⃣: Concept (Mindset & Foundation)
Learn *why* and *how* to think like a QA engineer:
- API Testing Mindset — shift from "does it work?" to "how can it fail?"
- Test Design Techniques — systematic approaches to test case creation
- Common API Defects — recognize and prevent real-world bugs

### Layer 2️⃣: Strategy (Practical Understanding)
Apply concepts to real scenarios:
- HTTP Methods, Status Codes, API Testing Strategy
- Test scenarios covering authentication, CRUD, error handling
- Negative testing and edge case strategies

### Layer 3️⃣: Execution (Hands-On Practice)
Build and run actual tests:
- Postman collections for testing coverage
- API-to-database validation examples
- Automation scripts and CI/CD integration

---

## What Makes This a Knowledge Repository

Unlike typical API test collections, this repo emphasizes **QA thinking**:

✅ **Not just scripts** — includes QA methodology and decision frameworks  
✅ **Not just examples** — backed by testing principles and techniques  
✅ **Not just happy paths** — covers edge cases, defects, and failure scenarios  
✅ **Scalable knowledge** — techniques apply to any API project  

This structure demonstrates that you understand QA as a discipline, not just a tooling skill.

✅ **API Testing Proficiency**
- Understanding of REST principles
- HTTP method and status code knowledge
- Response validation expertise

✅ **Test Design & Strategy**
- Scenario-driven test case design
- Edge case identification
- Risk-based prioritization

✅ **Backend Validation**
- Database consistency verification
- Data integrity checking
- API-to-DB workflow validation

✅ **Quality Assurance Mindset**
- Negative testing discipline
- Comprehensive coverage thinking
- Defect prevention approach

✅ **Automation Awareness**
- Postman automation capabilities
- Test execution automation
- CI/CD integration readiness
- Newman command-line runner

```bash
# Run collection with environment variables
newman run users-api.postman_collection.json \
  --environment dev.postman_environment.json \
  --reporters cli,json \
  --reporter-json-export results.json
```

---

## 💡 Example Test Scenarios

### Authentication API
```
POST /auth/login
├─ Valid credentials → 200 OK
├─ Invalid password → 401 Unauthorized
├─ Missing email → 422 Validation Error
└─ Expired token → 401 Invalid Token
```

### CRUD Users API
```
POST /users → 201 Created
GET /users/{id} → 200 OK
PUT /users/{id} → 200 OK or 204 No Content
DELETE /users/{id} → 200 OK or 204 No Content
GET /users/{id} → 404 Not Found (after deletion)
```

### Negative Testing
```
Invalid payload → 400 Bad Request
Malformed JSON → 400 Bad Request
Missing required field → 422 Unprocessable Entity
Invalid data type → 422 Unprocessable Entity
```

### Response Validation (Schema)
```
GET /users/{id}

Expected Response:
{
  "id": number,
  "name": string,
  "email": string,
  "created_at": ISO8601 timestamp,
  "role": string (enum: admin, user, guest)
}

Validation Checks:
✓ Status 200 OK
✓ Content-Type: application/json
✓ All required fields present
✓ Data types match schema
✓ Email format valid
✓ Role is one of allowed values
```

---

## 🧪 Real API Testing Example

### Test Case: Get User by ID

**API:** https://reqres.in (public testing API)

#### Request
```http
GET https://reqres.in/api/users/2
Content-Type: application/json
```

#### Response
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": {
    "id": 2,
    "email": "janet.weaver@reqres.in",
    "first_name": "Janet",
    "last_name": "Weaver",
    "avatar": "https://reqres.in/img/faces/2-image.jpg"
  },
  "support": {
    "url": "https://reqres.in/#support-heading",
    "text": "To keep ReqRes free, contributions towards server costs are appreciated!"
  }
}
```

#### Validation Checks
```
✓ Status Code: 200 OK
✓ Content-Type: application/json
✓ Response has "data" object
✓ User ID matches request (id = 2)
✓ Email format valid (contains @)
✓ first_name is string, not null
✓ last_name is string, not null
✓ avatar is valid URL
✓ Response time < 500ms
```

#### What This Tests
- **Happy path GET** — Retrieving existing resource
- **Response structure** — Verifying schema compliance
- **Data type validation** — Strings, numbers, URLs
- **HTTP status** — Correct success code
- **Response headers** — Content type verification

---

### Test Case: Create User (Negative)

#### Request
```http
POST https://reqres.in/api/users
Content-Type: application/json

{
  "name": "",
  "job": "qa engineer"
}
```

#### Response
```json
HTTP/1.1 201 Created
Content-Type: application/json

{
  "name": "",
  "job": "qa engineer",
  "id": "999",
  "createdAt": "2024-03-08T10:30:00.000Z"
}
```

#### Validation Checks
```
✓ Status Code: 201 Created (or 400 if server validates)
✓ User created with provided data
✓ System assigned ID and timestamp
✓ Empty name accepted (or rejected with 400)

⚠️ QA Insight: Does the API validate empty names?
   - If it accepts: Document behavior
   - If it rejects: Verify error message clarity
```

#### What This Tests
- **Negative scenario** — Edge case with empty string
- **Field validation** — Does API check data?
- **Error response** — Clarity of validation errors
- **Boundary testing** — Minimum valid input

---

## 📖 Documentation Reference

Each section includes:
- **Concept explanations** — What and why
- **Test examples** — Real-world scenarios
- **Postman collections** — Ready-to-use tests
- **Expected results** — Pass/fail criteria
- **Common pitfalls** — What to watch out for

---

## 🔗 Related Repositories

This repository complements:
- [**QA Learning Journey**](https://github.com/JSONBREAK/qa-learning-journey-repository) — Comprehensive QA knowledge base
- [**QA SauceDemo Automation**](https://github.com/JSONBREAK/qa-saucedemo-test-automation) — E2E test automation (Playwright)
- [**JavaScript for Test Automation**](https://github.com/JSONBREAK/javascript-for-test-automation) — JS fundamentals for automation

---

## ⭐ Key Takeaway

API testing is fundamental to modern QA. This repository demonstrates:
- How to design comprehensive API test scenarios
- How to validate both positive and negative cases
- How to ensure backend data consistency
- How to automate API testing for CI/CD pipelines

These are **production-level skills** that professional QA engineers use daily.

---

## 📞 Questions?

This repository is part of my QA learning portfolio. See [portfolio](https://jetsurachok.netlify.app) for more projects.

---

> Building reliable quality systems through comprehensive testing and data validation.
