# Architecture

## Overview

The system is a digital internal control platform (IK-Mat and IK-Alkohol) for restaurants and food/alcohol serving establishments. It replaces paper-based compliance routines with a centralized web application that handles temperature logging, deviation management, cleaning routines, course tracking, and certification documentation.

The platform is designed as a multi-tenant system where multiple organizations can operate independently on the same deployment, with data isolation enforced at the service layer through organization membership verification.

---

## System Components

The application consists of four containerized services orchestrated through Docker Compose:

**Frontend (frontend_app)** - A Vue 3 single-page application built for production and served by Nginx on port 80 inside the container, mapped to port 8080 on the host. Nginx serves the static Vue build files and acts as a reverse proxy, forwarding all `/api/` requests to the backend. This means the frontend and API share the same origin, eliminating CORS issues in the standard deployment.

**Backend (backend_app)** - A Java 21 Spring Boot application exposing a REST API on port 8080 inside the container, mapped to port 1234 on the host. Handles all business logic, authentication, authorization, and database communication through Spring Data JPA. Communicates with both MySQL for relational data and SeaweedFS for file storage.

**Database (db)** - MySQL 8.4 storing all relational data: users, organizations, courses, certificates, CCP records, deviation reports, routine records, and all bridge tables for role/membership management. Data is persisted through a Docker volume (`db_data`). The schema is initialized through SQL scripts.

**File Storage (seaweedfs)** - SeaweedFS 3.94 providing S3-compatible object storage for file uploads such as course materials, certificate documents (kursbevis), and deviation attachments. Accessed by the backend through the S3 API on port 8333. Data is persisted through a Docker volume (`seaweedfs_data`). A custom startup script configures the master, volume, filer, and S3 gateway components.

---

## Request Flow

```
Browser (port 8080)
    |
    v
Nginx (frontend container, port 80)
    |
    |-- Static files (/, /login, /dashboard, etc.)
    |       -> Serves Vue SPA build files
    |       -> All client-side routes handled by try_files -> /index.html
    |
    |-- API requests (/api/*)
            -> proxy_pass to backend_app:8080
            -> Spring Boot processes the request
            -> JwtAuthFilter validates the token
            -> Controller handles the endpoint
            -> Service layer enforces business rules + tenant scoping
            -> Repository layer communicates with MySQL
            -> File operations go through S3 to SeaweedFS
```

The frontend never communicates directly with the database or file storage. All data access goes through the backend API, which enforces authentication, authorization, and tenant isolation on every request.

---

## Multi-Tenant Design

The platform supports multiple organizations on a single deployment. Tenant isolation is not achieved through separate databases or schemas, but through application-level scoping:

Every user-to-organization relationship is stored in the `org_user_bridge` table, which also holds the user's role (OWNER, MANAGER, WORKER) within that organization. When a user logs in, their JWT is scoped to a specific organization. Every service-layer method verifies that the caller is a member of the target organization before executing any data operation.

This means Organization A's data is completely invisible to users in Organization B, even though both share the same database tables.

---

## IK-Mat and IK-Alkohol

The system addresses two distinct compliance areas that reflect different regulatory requirements:

**IK-Mat** covers food safety compliance based on HACCP principles. This includes prerequisite routines (cleaning, hygiene, maintenance), critical control points (temperature monitoring with critical limits), danger analysis (product categories, risk assessments, flowcharts), and deviation handling.

**IK-Alkohol** covers alcohol compliance based on the Alcohol Act. This includes mapping points (specific laws and how the organization addresses them), course tracking for required certifications (Ansvarlig vertskap, Kunnskapsproven), and logging of alcohol-related incidents.

Both areas share common infrastructure: user management, authentication, file storage, deviation reporting, and course/certification tracking. This shared foundation avoids duplication while keeping the compliance-specific logic separate through distinct database tables and service methods.

---

## Environment Configuration

Sensitive configuration values are stored in environment variables and injected through Docker Compose, not hardcoded in source files:

- Database credentials (`MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`)
- S3 storage credentials (`S3_ACCESS_KEY`, `S3_SECRET_KEY`)
- JWT signing key (`JWT_SECRET_KEY`)

These are defined in a `.env` file that is excluded from version control through `.gitignore`.

---

## Service Dependencies

Docker Compose manages startup ordering through health checks:

- The **backend** waits for both **MySQL** and **SeaweedFS** to be healthy before starting
- MySQL health is verified by `mysqladmin ping`
- SeaweedFS health is verified by an HTTP check on the filer endpoint (port 8888)

This ensures the backend never starts before its dependencies are ready, preventing connection failures on startup.