# 🧪 Testing

This page outlines the testing strategy used during the project, including automated testing, basic integration testing, and manual UI testing.

---

## 🎯 Testing Strategy

Testing was used to check the reliability, correctness, and basic security of the application. We focused on testing core logic, important routes, and user input handling.

We use:
- Unit testing for core logic, such as cart total calculation and inventory updates.
- Input validation testing for edge cases, such as empty inputs, negative values, and invalid quantities.
- Basic integration testing to check important routes, such as the products page loading correctly.
- Manual testing for UI flows, such as opening pages, checking navigation, and making sure key features work.

---

## ⚙️ Automated Testing

Automated tests are implemented using Kotlin testing tools and Ktor’s test engine.

### ✅ Unit Tests
- Validate basic logic and input handling
- Fast and isolated
- Examples:
   - Cart total calculation
   - Inventory update logic
   - Empty input validation
   - Negative value validation
   - Invalid quantity validation

### 🔗 Integration Tests
- Test simple request → response behaviour
- Used to check that important pages/routes load correctly
- Include:
  - Product page route
  - Page response status
  - Basic route availability

Examples:
- Products page returns a successful response
- Invalid inputs are handled in test cases
- Core logic tests pass successfully using Gradle

---

## 🔐 Input Validation & Security Testing

Security testing was considered by checking how the system handles invalid or unusual input. The aim was to reduce unexpected behaviour and prevent invalid data being accepted.

- Input validation testing:
   - Empty username input
   - Negative quantity values
   - Negative price values
   - Very large quantity values
   - Special characters in username
- Error handling:
   - Tests check that invalid values are detected
   - The system should not accept impossible values such as negative prices or negative item quantities
- Basic route testing:
   - Important routes, such as the products page, were tested to make sure they return a successful response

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