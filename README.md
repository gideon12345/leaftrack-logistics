# leaftrack-logistics
A logistics and tracking platform demonstrating shipment management, tracking workflows, and role-based access for logistics operations.

# Leaftrack Logistics Platform

## Overview
Leaftrack is a logistics and shipment tracking platform designed to support end-to-end management of delivery operations, including shipment registration, status tracking, and operational visibility.

The platform demonstrates how modern full-stack web technologies can be applied to solve real-world logistics challenges such as shipment tracking, accountability, and role-based operational control.  
This repository contains a **demonstration implementation** built using scalable and secure software engineering practices.

---

## Objectives
Leaftrack is designed to:
- Centralize management of logistics and shipment data
- Provide real-time visibility into shipment status
- Support role-based access for logistics administrators and operators
- Demonstrate a clean separation between backend APIs and frontend UI
- Showcase modern full-stack architecture using JavaScript/TypeScript ecosystems

---

## Key Features
- Shipment creation and lifecycle management
- Shipment status updates (Created, In Transit, Delivered, Delayed)
- Role-based access control (Admin, Operations, User)
- RESTful backend API
- Frontend dashboard for managing and tracking shipments
- Modular design for future extensions (GPS tracking, notifications, analytics)

---

## Technology Stack

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** PostgreSQL
- **ORM:** Prisma
- **API Style:** RESTful APIs
- **Authentication & Authorization:** Middleware-based access control

### Frontend
- **Framework:** React
- **Styling:** Tailwind CSS
- **State Management:** React hooks / context
- **API Communication:** REST (JSON)

### DevOps & Tooling
- Git & GitHub
- Environment-based configuration
- Linux-compatible deployment environments

---

## System Architecture
Leaftrack follows a decoupled full-stack architecture:

- **Frontend (React + Tailwind):**
  - User interface for managing shipments
  - Dashboard views for tracking logistics operations

- **Backend (Node.js + Express):**
  - REST APIs handling business logic
  - Authentication and authorization layers
  - Data validation and error handling

- **Data Layer (PostgreSQL + Prisma):**
  - Strongly-typed database schema
  - Migrations and schema versioning
  - Secure and efficient data access

This architecture supports scalability, maintainability, and integration with external systems.

---

## Installation (Local Development)

### Prerequisites
- Node.js (v18+ recommended)
- PostgreSQL
- npm or yarn

---

### Backend Setup
```bash
git clone https://github.com/gideon12345/leaftrack-logistics-platform.git
cd leaftrack-logistics-platform/backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev
