# Grimni — Digital Internal Control System
Grimni is a full-stack web application for managing food safety (IK-Mat) and alcohol compliance (IK-Alkohol) in restaurants, bars, and other food-serving businesses.  
It is developed as part of the IDATT2105 Full-stack Application Development course (Spring 2026), in collaboration with Everest Sushi & Fusion AS.
## What this system does
The goal is to replace paper-based routines with a single digital system that is easier to use, easier to follow up, and easier to document.
Employees can log daily tasks, register temperatures, report deviations, and complete training. Managers can monitor compliance status, follow up deviations, and assign corrective actions. Everything is scoped to each organization and user role.
Grimni is multi-tenant, so multiple organizations can use the same platform while keeping users, routines, and compliance data fully separated.
## Tech stack
| Layer | Technology |
|-------|-----------|
| Frontend | Vue.js 3, clean CSS (no frameworks) |
| Backend | Java 21, Spring Boot 3.5, Spring Security, JPA |
| Database | MySQL 8 |
| Storage | SeaweedFS (S3 API) |
| Auth | JWT access tokens + httpOnly refresh token cookies |
| Testing | Vitest, Cypress, JUnit |
| CI/CD | GitHub Actions with JaCoCo coverage enforcement (≥50%) |
| Containerization | Docker, Docker Compose, nginx reverse proxy |
## Compliance areas
The system has two main compliance domains that share common infrastructure (authentication, user management, file handling, etc.):

**IK-Mat**  
Food safety compliance based on HACCP principles. Covers all three tiers: hygiene prerequisites (Tier 1), hazard analysis (Tier 2), and critical control points (Tier 3). See [[IK-mat]] for full details.

**IK-Alkohol**  
Alcohol service compliance based on the Norwegian Alcohol Act and Trondheim municipality requirements. Covers serving rules, staff certification tracking (Ansvarlig vertskap), and incident logging. See [[IK-alkohol]] for full details.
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
- Theodor Strøm-Thrane  
- Mateja Vasic  
- Benjamin Kvello-Hansen  
- Aleksander Emil Moltu  
## Repository workflow
- **Main branch**: production-ready code
- **Dev branch**: integration branch for merged features
- **Feature/Issue branches**: one branch per issue, merged into `dev` through PRs after conflict resolution and test verification
If you want, I can also make a slightly shorter “public-facing” version and a more technical “developer-facing” version so your wiki has both.