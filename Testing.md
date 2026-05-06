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

Manual testing was used to check the main user experience and page navigation.

We tested:
- Navigation between pages
- Products page loading
- Cart page and order page access
- Basic form/input behaviour
- Layout and page display


---

## 📊 Test Coverage

- Basic unit tests were implemented for core logic
- Basic integration testing was used to check important routes
- Input validation and edge cases were tested, including:
   - Empty inputs
   - Negative values
   - Invalid quantities
   - Special characters
- Manual frontend testing was used to check page navigation and layout
- Further testing could be added in the future for login, checkout, and database operations

---

## 🧪 Example Test Cases

| Feature | Test Case | Expected Result |
|--------|----------|----------------|
| Cart | Calculate total price | Correct total is returned |
| Inventory | Reduce stock after order | Stock value is updated correctly |
| Products page | Load products route | Page returns successful response |
| Frontend navigation | Open main pages manually | Pages display and navigation works |

---

## 🚧 Future Improvements

- Add more integration tests for full user flows, such as login, cart and checkout
- Add GitHub Actions CI/CD so tests can run automatically on every push
- Improve test coverage for error handling and invalid user inputs

---

## ✅ Summary

- Basic automated testing was implemented using Kotlin
- Unit tests were used to check core logic, such as cart total calculation and inventory update logic
- Input validation tests were added for empty inputs, negative values and invalid quantities
- A basic integration test was added to check that the products page loads successfully
- Manual frontend testing was used to check page navigation and layout

Testing helped improve the reliability of the project and made it easier to find simple errors before pushing changes to GitHub.