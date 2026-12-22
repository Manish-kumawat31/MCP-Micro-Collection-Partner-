# MCP System – Micro Collection Partner

A full-stack MERN application designed to manage Micro Collection Partner operations, pickup partners, orders and wallet transactions through a centralized dashboard.

**Live Demo:** https://mcp-ruby.vercel.app

**GitHub Repository:** https://github.com/Manish-kumawat31/MCP-Micro-Collection-Partner-

---

## Overview

MCP System provides a web-based interface for managing collection partners and their operations. It includes user authentication, role-based access, partner management, order management, dashboard statistics and wallet-related operations.

The application uses React for the frontend, Node.js and Express for the backend, and MongoDB for data storage.

## Screenshots

### Home Page
![MCP Home Page](docs/screenshots/home.png)

### Login
![MCP Login](docs/screenshots/login.png)

### User Registration
![MCP Registration](docs/screenshots/signup.png)

### MCP Dashboard
![MCP Dashboard](docs/screenshots/dashboard.png)

### Manage Pickup Partners
![Manage Pickup Partners](docs/screenshots/manage-partners.png)

---

## Features

- User registration and login.
- JWT-based authentication using HTTP-only cookies.
- Role-based user access for MCP and Pickup users.
- MCP dashboard with wallet balance and order statistics.
- Pickup partner management.
- Add and delete pickup partners.
- Partner wallet and fund transfer operations.
- Order listing, assignment and status management.
- Order reports.
- Responsive user interface with Tailwind CSS.
- Interactive UI animations using Framer Motion.

*Note: Some workflows have known implementation limitations, described below.*

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Styling | Tailwind CSS, DaisyUI |
| State Management | Zustand |
| Forms | React Hook Form |
| HTTP Client | Axios |
| Animations | Framer Motion |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Deployment | Vercel (Frontend) |

## Project Structure

```text
MCP-System/
│
├── mcp-frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── lib/
│   │   └── store/
│   └── package.json
│
├── mcp-backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB database
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Manish-kumawat31/MCP-Micro-Collection-Partner-.git
cd MCP-Micro-Collection-Partner-
```

### 2. Setup Backend

```bash
cd mcp-backend
npm install
```

Create a `.env` file inside the `mcp-backend` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

Start the backend:

```bash
node server.js
```

### 3. Setup Frontend

Open another terminal:

```bash
cd mcp-frontend
npm install
```

Configure the frontend API URL using the existing Axios configuration and your backend URL.

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Code0 Usage and Development Activities

The Code0 VS Code extension was used during the assessment preparation to review the existing project and identify improvement opportunities.

The following five activities were performed:

1. **Backend Architecture Review:** Reviewed backend structure, controllers, routes, models, middleware and database configuration.
2. **Authentication and Authorization Review:** Examined registration, login, JWT handling, protected routes and role-based access.
3. **Frontend Architecture Review:** Reviewed React component organization, Zustand state management, Axios integration, form validation and error handling.
4. **Major Workflow Review:** Analysed registration, login, authentication persistence, dashboard, order management, pickup partner operations and logout.
5. **Final Technical Assessment:** Reviewed project architecture, implemented features, known limitations, setup instructions and submission readiness.

These activities were primarily code-review exercises. The reports identified areas for improvement; they should not be interpreted as proof that all suggested fixes were implemented or that all workflows passed runtime testing.

## Testing

The project was reviewed using the Code0 VS Code extension through source-code analysis.

No automated test suite is currently available. Complete end-to-end testing of all workflows has not been established.

## Known Limitations

- Order API routes require stronger authentication and authorization protection.
- Order creation is not fully connected to the current frontend workflow.
- Partner ownership validation needs improvement.
- The commission update workflow has a model-reference issue identified during review.
- Fund transfers need database transaction handling.
- Error handling and input validation need standardization.
- Automated tests are not currently implemented.

These limitations are documented as part of the project's current development status.

## Future Improvements

- Strengthen API authentication and role-based authorization.
- Improve order creation and assignment workflows.
- Introduce centralized error handling and validation.
- Implement atomic wallet transactions.
- Add automated backend and frontend tests.
- Improve component reusability and maintainability.

---

**Project:** MCP – Micro Collection Partner  
**Type:** Full-Stack MERN Application  
**Frontend Demo:** https://mcp-ruby.vercel.app
