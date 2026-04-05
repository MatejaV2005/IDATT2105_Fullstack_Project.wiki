# User Stories

User stories for each role in the system, written in the standard format: "As a [role], I want [feature], so that [benefit]." Stories marked with a priority tag (SHOULD, COULD) are features that fall outside the MUST category but were still documented to show deliberate scoping decisions. All unmarked stories are MUST priorities.

See [[MoSCoW Table]] for the full prioritization reasoning behind each feature.

## Staff

1. As a staff member, I want to log in with my credentials and receive a session based on my role, so that I only see functionality I have access to.
2. As a staff member, I want to see my assigned tasks, so that I know what I need to do.
3. As a staff member, I want to mark a task as completed with a timestamp, so that there is documentation that it was carried out.
4. As a staff member, I want an overview of the shared checklist for today's routines (opening/closing), so that I can help ensure all tasks get done.
5. As a staff member, I want to log temperatures for refrigerators and freezers, so that the system automatically alerts when readings deviate from critical limits.
6. As a staff member, I want to report a deviation with a description, severity level, and immediate action taken, so that it gets documented and the manager is notified.
7. As a staff member, I want to see the status of deviations I have reported, so that I know whether they are being handled or have been closed.
8. As a staff member, I want to register completed cleaning according to the cleaning plan, so that it is documented what was cleaned, when, and by whom.
9. As a staff member, I want to log alcohol-related incidents (refused service, fake ID), so that they are recorded in the system.
10. As a staff member, I want to see my courses and certifications on my profile page, so that I have an overview of my own competencies.

## Manager

1. As a manager, I want an overview of all critical limits that have been set (e.g. temperature logging) and to be alerted on deviations, so that I can follow up and take corrective action.
2. As a manager, I want an overview of all reported deviations, so that I can sign off and confirm that corrective measures have been carried out.
3. As a manager, I want an overview of all employees' completed courses and their profile pages, so that I can delegate work to those who are qualified for it.
4. As a manager, I want to create and customize checklists (daily, weekly, monthly) for staff, so that the routines reflect the business's current IK requirements.
5. As a manager, I want to create and maintain cleaning plans (what is cleaned, how often, who cleans, how it is cleaned, which cleaning agents are used), so that hygiene requirements in accordance with HACCP Tier 1 are upheld and clear to all employees.
6. As a manager, I want to assign corrective actions to a specific employee with a deadline when a deviation occurs, so that responsibility for follow-up is clear.
7. As a manager, I want to document on an employee's profile that they have passed courses for alcohol serving licenses, so that work can easily be delegated to staff who are qualified to handle alcohol service.
8. As a manager, I want to see a dashboard overview of IK status for my location, so that I can quickly identify missing logs and overdue tasks. *(SHOULD)*

## Admin / Owner

1. As an owner, I want to create routines and define IK requirements (food and alcohol) for the system, so that the business complies with the legislation it is required to follow.
2. As an owner, I want to define critical limits for refrigerators and freezers in the system (e.g. temperatures), so that the system automatically evaluates logged readings against established requirements.
3. As an owner, I want to manage user accounts with different roles (staff, manager), so that access control reflects the business's division of responsibilities.
4. As an owner, I want to generate and export a PDF of compliance reports, so that these can be provided to Mattilsynet for inspections. *(SHOULD)*
5. As an owner, I want to register and configure my business in the system, so that all data, routines, and users are tied to my organization.
6. As an owner, I want to upload and manage documents (course certificates, policies, procedures), so that all compliance documentation is centralized. *(SHOULD)*
7. As an owner, I want to view a change log (audit trail) for critical actions, so that it is traceable who did what and when. *(COULD)*

## General note

This system is not built exclusively for Everest Sushi & Fusion AS. It is designed as a multi-tenant platform for any restaurant business. Any organization must be able to register and operate independently within the system.