# NovaShop — E-Commerce Platform

## Overview

NovaShop is a full-stack e-commerce platform designed for selling electronic devices and computer accessories, including smartphones, laptops, desktop computers, and headphones.

The platform will provide a shopping experience for customers and an administration dashboard for managing products, inventory, and orders.

## Project Objectives

- Build a functional end-to-end e-commerce application.
- Develop practical full-stack software development skills.
- Implement RESTful APIs and a relational database.
- Apply authentication, authorization, and secure development practices.
- Ensure data consistency through transactional inventory and order management.
- Implement automated testing, containerization, and CI/CD.

## Planned Features

### Customer Storefront

- User registration and authentication
- Product browsing and product details
- Product search, filtering, and sorting
- Shopping cart management
- Simulated checkout
- Order history and order status tracking
- User profile management

### Admin Dashboard

- Product and category management
- Inventory management
- Order processing and status management
- Role-based access control
- Sales analytics and reporting

### Project Scope

The initial release will focus on core e-commerce functionality. Real payment processing, multi-vendor support, and AI-powered product recommendations are outside the scope of the MVP.

## Planned Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript, TypeScript, React, Vite |
| UI Styling | Tailwind CSS |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL |
| ORM & Migrations | SQLAlchemy, Alembic |
| Testing | pytest, Vitest, Playwright |
| Version Control | Git, GitHub |
| Deployment | Docker, Docker Compose, Nginx |
| CI/CD | GitHub Actions |

## Project Status

**Status: In Development — Initial Setup**

The project is currently in the planning and initial setup phase.

- [x] Project planning
- [x] Requirements analysis
- [x] Technology stack selection
- [x] Local repository initialization
- [x] GitHub repository setup
- [ ] Frontend development
- [ ] Database design
- [ ] Backend development
- [ ] Authentication and authorization
- [ ] Full-stack integration
- [ ] Testing and security
- [ ] Deployment and documentation

## Environment Configuration

NovaShop uses environment variables to separate application
configuration from source code.

Create a local environment configuration file:

```powershell
Copy-Item .env.example .env
```

Update the values in `.env` according to your local development
environment.

- `.env.example` provides the configuration template.
- `.env` contains local configuration and must not be committed.
- Actual credentials and secrets must not be stored in source code.
- Frontend configuration must not contain sensitive information.

The configuration template is currently intended for future
frontend and backend integration.

## Documentation

- [Software Requirements Specification](docs/requirements.md)
- [Business Rules](docs/business-rules.md)
- [User Stories and Acceptance Criteria](docs/user-stories.md)
- [Development Guide](CONTRIBUTING.md)

## Disclaimer

NovaShop is a personal portfolio project developed for educational purposes. The platform will use sample product data and simulated transactions without processing real payments.