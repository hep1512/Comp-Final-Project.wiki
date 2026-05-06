# 🧪 Testing

This page outlines the testing strategy used throughout the project, including automated testing, integration testing, and continuous integration.

---

## 🎯 Testing Strategy

Testing is integrated throughout development to ensure reliability, correctness, and security of the application.

We use:
- Unit testing for core logic
- Integration testing for API and database interactions
- Manual testing for UI flows
- Continuous testing via GitHub Actions (CI/CD)

---

## ⚙️ Automated Testing

Automated tests are implemented using Kotlin testing tools and Ktor’s test engine.

### ✅ Unit Tests
- Validate individual functions and business logic
- Fast and isolated
- Examples:
  - Price calculations
  - Basket logic
  - Input validation

### 🔗 Integration Tests
- Test full request → response cycle
- Include:
  - API routes
  - Database (Neon PostgreSQL)
  - Authentication (JWT)

Examples:
- User login returns valid JWT
- Adding item updates database correctly
- Protected routes require authentication

---

## 🔐 Authentication & Security Testing

Security testing is implemented to ensure safe access control:

- JWT validation:
  - Valid tokens grant access
  - Invalid/expired tokens are rejected
- Protected endpoints tested for unauthorized access
- Input validation to prevent malformed data

---

## 🗄️ Database Testing

Database interactions are tested through integration tests:

- CRUD operations verified
- Data persistence checked
- Edge cases tested:
  - Missing fields
  - Duplicate entries
  - Invalid data types

---

## 🌐 Frontend Testing

Manual testing is used to validate user experience:

- Navigation between pages
- Basket functionality
- Form validation
- API error handling

---

## 🔁 Continuous Integration (CI/CD)

Testing is integrated into development using GitHub Actions.

### ✔️ Workflow includes:
- Running all automated tests on every push
- Preventing merges if tests fail
- Ensuring stability of main branch

This ensures tests are:
- Run frequently
- Used to catch issues early
- Part of the development workflow

---

## 📊 Test Coverage

- Wide range of unit and integration tests implemented
- Core functionality fully covered:
  - Authentication
  - API endpoints
  - Database operations
- Focus on high-risk and critical features

---

## 🧪 Example Test Cases

| Feature | Test Case | Expected Result |
|--------|----------|----------------|
| Login | Valid credentials | JWT token returned |
| Login | Invalid credentials | Error response |
| Basket | Add item | Item stored correctly |
| API | Unauthorized request | Access denied (401) |

---

## 🚧 Future Improvements

- Increase automated frontend testing
- Add end-to-end (E2E) testing
- Improve coverage reporting tools

---

## ✅ Summary

- Extensive automated testing implemented
- Unit and integration tests cover core functionality
- CI/CD pipeline ensures tests run continuously
- Security testing applied to authentication and API access

Testing is actively used throughout development to improve reliability and maintain code quality.