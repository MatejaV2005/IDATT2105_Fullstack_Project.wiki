# MoSCoW Prioritization

This table documents how the team prioritized features for the project. Each feature is categorized using the MoSCoW framework (Must have, Should have, Could have, Won't have) based on legal requirements, the project specification, and what is realistically achievable within the deadline.

The "API Chapter" column references the corresponding section in our API endpoint plan, making it easier to trace a feature from requirement to implementation.

Features marked as MUST are either legally mandated (e.g. deviation handling under §5 nr. 4 and 5) or technically foundational (e.g. authentication, multi-tenancy). SHOULD features add significant operational value but the system functions without them. COULD features are nice-to-haves that we would implement if time permits after all MUSTs are complete. WONT features were deliberately excluded from scope with documented reasoning.

| Priority | Feature | API Chapter | Reasoning |
|----------|---------|-------------|-----------|
| MUST | Authentication and authorization (JWT) | Ch. 4 | Required by the project spec under section 4.2. Necessary for handling permissions across admin, manager, and staff roles |
| MUST | Multi-tenant organization management | Ch. 5 | The spec explicitly requires multi-tenant support, allowing multiple organizations to configure and manage their own compliance processes independently within the same platform |
| MUST | Organization registration | Ch. 5 | Directly tied to multi-tenancy. Without organization registration, no data can be associated with the correct business |
| MUST | User roles (Staff, Manager, Admin) | Ch. 6 | Each role must be limited to its own responsibilities without overlapping with other roles |
| MUST | Login handling and role verification | Ch. 4, 6 | Required to separate access rights between different users |
| MUST | Employee management (CRUD, role assignment) | Ch. 6 | Necessary for admins to manage users with different roles, ref. owner user story nr. 3 |
| MUST | Daily checklists for staff to log completed IK tasks, deviations, etc. | Ch. 7, 9 | Required by industry regulation (Mattilsynet, food safety legislation) |
| MUST | Temperature logging with deviation alerts | Ch. 10 | Required under HACCP Tier 1 (management of basic prerequisites) |
| MUST | Cleaning plan and corresponding forms | Ch. 7, 9 | Required under HACCP Tier 1 (management of basic prerequisites) |
| MUST | Deviation handling | Ch. 11 | Legally mandated under §5 nr. 4 and 5 |
| MUST | Training documentation and competency requirements per employee | Ch. 12 | Legally mandated for licensed managers and deputies in establishments with alcohol serving licenses |
| MUST | Overview of legal requirements (Food Safety Act, Alcohol Act, etc.) | — | Legally mandated under §5 nr. 1: overview of applicable requirements in food safety legislation |
| MUST | Logging of alcohol-related incidents (refused service, fake ID, etc.) | Ch. 9 | Legally mandated under IK-Alkohol point 5 |
| SHOULD | Dashboard for administrator / daily manager | Ch. 14 | Visual overview of IK status, open deviations, and missing logs. Important for operational efficiency |
| SHOULD | Routine templates and checklist definitions (admin creation) | Ch. 7 | Admins need to create and customize checklists. Without this, routines are hardcoded |
| SHOULD | Routine scheduling and task generation | Ch. 8 | Daily, weekly, and monthly tasks generated automatically from templates, reducing manual work |
| SHOULD | File uploads and attachments | Ch. 13 | Course certificates, deviation photos, documents. Important for traceability but not critical for MVP |
| SHOULD | PDF/JSON export of reports | Ch. 14 | Mentioned in the project description as example functionality. Useful for Mattilsynet inspections |
| COULD | Notifications and reminders | Ch. 15 | Useful for overdue tasks and missing logs, but the system works without them |
| COULD | Audit trail / change log | Ch. 15 | Traceability for who changed what. Valuable for compliance but not legally required for MVP |
| COULD | Product descriptions and flow diagrams (HACCP Tier 2) | — | Relevant for hazard analysis, but can be documented outside the system in the first version |
| COULD | Critical control points / CCP (HACCP Tier 3) | — | Important for sushi, but complex to implement digitally. Can be prioritized after MVP |
| WONT | Real-time alerts via email/SMS | — | Requires external integration (email service, SMS gateway). Outside scope given the timeline |
| WONT | Native mobile app | — | The spec requires responsive design, not a native app. Solved through responsive frontend |
| WONT | Integration with Mattilsynet systems | — | Mattilsynet has no public API. HACCP configuration is done manually in the system |
| WONT | SUPER_ADMIN role for platform administration | — | Not necessary for a single-platform MVP. The ADMIN role covers the need |