# Design & Planning

Wireframes, UI decisions, architecture planning, and technical choices.

---

## System Overview

The supermarket system is a full-stack web application that allows customers to browse products, manage a basket, and place grocery orders online. It also provides internal tools for employees to manage orders and inventory, and for administrators to analyse sales performance.

The system is designed for three main user groups:
- **Customers**, who shop for groceries and manage their orders
- **Employees**, who handle orders and stock management
- **Administrators**, who review sales data and business performance

The application uses a Kotlin + Ktor backend with JWT-based authentication and a Neon PostgreSQL database for persistent data storage and an easily expandable data solution. The frontend is built using HTML, CSS and JavaScript to provide a responsive and user-friendly interface across devices.

Overall, the system aims to streamline the online grocery shopping process while supporting efficient store operations and data first decision making.

## Tech Stack

| Layer | Technology | Notes / Reason |
|---|---|---|
| Frontend | HTML + CSS | Used to structure and style the user interface, ensuring a responsive and accessible design across devices |
| Backend | Kotlin + Ktor | Lightweight backend framework to and handle business logic efficiently |
| Authentication | JWT | Secure authentication method used to securely manage user sessions and protect API endpoints |
| Database | Neon PostgreSQL | Cloud-based serverless PostgreSQL database used for persistent storage |
| Hosting / Deployment | Currently Local Only | Application runs locally during development |
| Version Control | Git / GitHub | Used for source control, collaboration, and version tracking throughout development |
| Testing | Gradle | Build tool used to run automated tests and manage project dependencies, including test execution |

---

## Site Map

`Unauthenticated`
|-- /login
`-- /register

`Authenticated customer`
|-- /dashboard
|-- /products
|   `-- /products/{id}
|-- /cart
|-- /checkout
`-- /orders

`Employee`
|-- /dashboard
|-- /products
|-- /cart
|-- /orders
|-- /inventory
`-- /picklists

`Admin`
|-- /dashboard
|-- /products
|-- /cart
|-- /orders
|-- /inventory
|-- /picklists
|-- /admin
|-- /admin/users
|-- /admin/products/add
`-- /analytics
    `-- /analytics/download


## UI Design

### Version [1.0.0] — 07/05/2026

Login Screen
<img width="1920" height="1026" alt="image" src="https://github.com/user-attachments/assets/c365df84-dfd5-4921-ac34-3458cdd0f860" />

Warehousing Picklists
<img width="1127" height="857" alt="image" src="https://github.com/user-attachments/assets/17b772f9-4f65-49ff-945a-4a36c20a1c95" />

Admin Panel / Sales data
<img width="1167" height="610" alt="image" src="https://github.com/user-attachments/assets/2c9784e3-f064-4df2-a934-af7f6289a00c" />

Products browsing
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/88509809-88a3-4004-89a8-777a836121e7" />


**Notes / Decisions:**
- Accessibility compliant, Bold text, Colour scheme accessible, UI works with mobile devices and zoom functionality

---

## Wireframes

### Version [1.0.0] — 07/05/2026
### Final Site wireframes
<img width="826" height="661" alt="image" src="https://github.com/user-attachments/assets/ece91d32-a05d-4beb-9182-42f8771ef179" />
<img width="1027" height="290" alt="image" src="https://github.com/user-attachments/assets/6b9ab058-5994-4c64-af62-755ba2e5ce0c" />
<img width="1030" height="314" alt="image" src="https://github.com/user-attachments/assets/4ec1f086-9d8e-41bc-b791-12853bb1f88a" />
<img width="616" height="343" alt="image" src="https://github.com/user-attachments/assets/5f4648af-d5a5-4898-9f04-dd8441701b90" />


### Version [0.0.0] - March 2026
### Original design site wireframes
<img width="809" height="783" alt="image" src="https://github.com/user-attachments/assets/b5338213-6784-489c-abff-db3668d8d3a5" />
<img width="785" height="421" alt="image" src="https://github.com/user-attachments/assets/6c30f30e-db73-4cd5-9dd9-9e1c03918f56" />



