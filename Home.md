# Grimni — Digital Internal Control System

A full-stack web application for managing food safety (IK-Mat) and alcohol compliance (IK-Alkohol) in restaurants, bars, and food-serving establishments. Built for the IDATT2105 Full-stack Application Development course (Spring 2026), sponsored by Everest Sushi & Fusion AS.

## What this system does

The platform replaces paper-based checklists and manual routines with a centralized digital solution. Employees log daily tasks, record temperatures, report deviations, and document training — all scoped to their organization and role. Managers review compliance status, assign corrective actions, and ensure the business meets requirements set by Mattilsynet (the Norwegian Food Safety Authority) and the Alcohol Act.

The system is multi-tenant, meaning multiple independent organizations can operate on the same platform, each with their own users, routines, and compliance data.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vue.js 3, clean CSS (no frameworks) |
| Backend | Java 21, Spring Boot 3.5, Spring Security, JPA |
| Database | MySQL 8 (production), H2 (testing) |
| Auth | JWT access tokens + httpOnly refresh token cookies |
| CI/CD | GitHub Actions with JaCoCo coverage enforcement (≥50%) |
| Containerization | Docker, docker-compose, nginx reverse proxy |

## Compliance areas

The system covers two independent compliance domains that share common infrastructure (auth, user management, file storage):

**IK-Mat** — food safety compliance based on HACCP principles. Covers all three tiers: basic hygiene prerequisites (Tier 1), hazard analysis (Tier 2), and critical control points (Tier 3). See [[IK-mat]] for full domain documentation.

**IK-Alkohol** — alcohol service compliance based on the Alcohol Act and Trondheim municipality regulations. Covers serving rules, staff certification tracking (Ansvarlig vertskap), and incident logging. See [[IK-alkohol]] for full domain documentation.

## Roles

| Role | Responsibilities |
|------|-----------------|
| Staff | Log temperatures, complete checklists, report deviations, record alcohol incidents |
| Manager | Review deviations, assign corrective actions, manage cleaning plans, oversee staff certifications |
| Admin | Register organization, manage users and roles, define critical limits, configure routines |

## Quick links

| Topic | Page |
|-------|------|
| Run the project locally | [[Getting Started]] |
| System architecture and layered design | [[Architecture]] |
| API endpoints and Swagger | [[API documentation]] |
| Database schema and ER diagram | [[ER diagram]] |
| JWT authentication and OWASP | [[Security]] |
| How to run tests and view coverage | [[Testing]] |
| CI/CD pipeline and GitHub Actions | [[CI CD]] |
| Feature prioritization | [[MoSCoW Table]] |
| Requirements per role | [[User Stories]] |
| WCAG 2.1 AA compliance | [[Universal Design (WCAG)]] |
| Domain terminology | [[Glossary]] |
| AI declaration | [[AI declaration]] |

## Team

| Name | Responsibilities |
|------|-----------------|
| Member 1 | *(add your areas)* |
| Member 2 | *(add your areas)* |
| Member 3 | *(add your areas)* |
| Member 4 | *(add your areas)* |

## Repository

- **Main branch**: production-ready code
- **Dev branch**: integration branch for feature merges
- **Feature/Issue branches**: one per issue, merged into dev via PR after local conflict resolution and test verification