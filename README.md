# B2B Supply Chain Platform

A full-stack B2B marketplace that connects buyers and suppliers through product discovery, order placement, and role-based dashboards.

## Overview

The application has a React frontend and a Spring Boot REST API. Buyers can browse products, manage a cart, place orders, and review their orders. Suppliers can manage their product listings and view supplier-side order information. The backend provides authentication, role-based access control, persistence, and supporting APIs.

## Features

- Buyer and supplier registration and login.
- JWT-based authentication and role-aware route protection.
- Product listing, supplier product management, and product updates.
- Buyer product browsing and product details.
- Cart operations and checkout.
- Buyer and supplier order views, including order-status updates.
- Buyer and supplier dashboards.
- Notifications and notification read status.
- PostgreSQL persistence through Spring Data JPA.

## Technology

| Layer | Tools |
| --- | --- |
| Frontend | React 19, React Router, Vite |
| Backend | Java 17, Spring Boot 3.5 |
| API | Spring MVC / REST |
| Security | Spring Security, JSON Web Tokens |
| Persistence | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Build tools | Maven, npm |

## Repository layout

```text
.
├── backend/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/xo/supplychain/
│       │   │   ├── config/
│       │   │   ├── controller/
│       │   │   ├── dto/
│       │   │   ├── model/
│       │   │   ├── repository/
│       │   │   ├── security/
│       │   │   └── service/
│       │   └── resources/
│       └── test/
├── src/
│   ├── components/
│   ├── pages/
│   ├── styles/
│   ├── utils/
│   ├── api.js
│   └── App.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Prerequisites

- Java 17
- Maven 3.9 or later
- Node.js 20 or later
- npm
- PostgreSQL

## Configuration

The backend reads database and JWT settings from environment variables. Set these before starting the backend:

| Variable | Purpose |
| --- | --- |
| `DB_URL` | JDBC URL for the PostgreSQL database |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET` | Secret used to sign JWTs |
| `VITE_API_URL` | Backend origin used by the frontend; defaults to `http://localhost:8081` |

Example PowerShell configuration for a local PostgreSQL database:

```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5432/supply_chain"
$env:DB_USERNAME = "postgres"
$env:DB_PASSWORD = "your-local-database-password"
$env:JWT_SECRET = "replace-with-a-long-random-secret"
```

Use your own local values. Do not commit real credentials or production secrets.

## Run the backend

From the repository root:

```powershell
cd backend
mvn spring-boot:run
```

The backend listens on port `8081` by default.

## Run the frontend

Open another terminal at the repository root:

```powershell
npm install
npm run dev
```

Vite serves the frontend at the local URL printed in the terminal (configured for port `5173`).

If the backend is running at a different origin, set `VITE_API_URL` before starting Vite:

```powershell
$env:VITE_API_URL = "http://localhost:8081"
npm run dev
```

## Build checks

Build the frontend:

```powershell
npm run build
```

Package the backend:

```powershell
cd backend
mvn package
```

These commands are provided as local verification steps; test and build status should be confirmed in the environment where the project is run.

## Notes

- The backend is configured for PostgreSQL.
- Database seeding is controlled by the `app.seed.enabled` setting in the backend configuration.
- No hosted deployment or production-readiness claim is made here; configure and validate the application in your own environment before deployment.
