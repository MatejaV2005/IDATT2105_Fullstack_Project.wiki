
<img width="auto" height="auto" alt="ER diagram" src="https://github.com/user-attachments/assets/70a85ae7-a2e2-40e5-9f97-c35fc0a07d35" />

### ER diagram explanation

The ER diagram shows the overall relational structure of Grimni’s database. The schema is designed around **organizations as the tenant boundary**, meaning that most operational data belongs to a specific organization. This makes the system suitable for multi-tenant use, where several restaurants or businesses can use the same platform without sharing users, routines, files, or compliance records.

The model can be understood as five main parts:

#### 1. Users, organizations, and access

The foundation of the schema is built around `users`, `organization`, and `org_user_bridge`.

- `users` stores the people using the system
- `organization` stores the company or restaurant
- `org_user_bridge` connects users to organizations and defines their role

This makes it possible for one user to belong to one or more organizations, while each membership has a clearly defined responsibility level such as owner, manager, or worker.

#### 2. Files, training, and certificates

The system also supports documentation and employee training.

- `file_object` stores uploaded files and access rules
- `course` represents training content
- `course_link` and `file_course_bridge` connect courses to learning resources
- `course_user_bridge_progress` tracks course completion
- `user_course_bridge_responsible` tracks who is responsible for verifying completion
- `certificates` connects users to uploaded proof of certification

This part of the model supports training workflows such as staff onboarding, certification tracking, and access-controlled file storage.

#### 3. IK-Mat and IK-Alkohol domain data

The database supports both food safety and alcohol compliance.

For food safety, the schema includes:
- `product_category`
- `danger_risk_combo`
- `prerequisite_category`
- `prerequisite_standard`
- `prerequisite_routine`
- `ccp`
- `ccp_corrective_measure`

These tables represent the structure behind hazard analysis, hygiene prerequisites, and critical control points.

For alcohol compliance, the schema includes:
- `mapping_point`

This table is used to store legal or operational control points, related challenges, measures, and responsibility.

#### 4. Scheduling, execution, and traceability

A key idea in the database is the separation between **definitions** and **records**.

Definitions describe what should be done:
- `prerequisite_routine`
- `ccp`
- `interval_rule`

Records describe what was actually done:
- `prerequisite_routine_record`
- `ccp_record`

This separation improves traceability. Even if a routine or CCP definition changes later, historical records still preserve what was performed at the time, including measured values, comments, status, and responsible users.

#### 5. Deviations and follow-up

The schema includes support for non-conformities and internal reviews:

- `deviation` stores incidents, mistakes, or compliance failures
- `internal_control_review` stores higher-level reviews of an organization’s control work
- `todo` stores smaller follow-up tasks that do not fit naturally into the rest of the domain model

The `deviation` table is especially important because it can be linked to either a CCP record or a prerequisite routine record. This allows the system to trace problems back to the exact control activity where they occurred.

---

### Important design choices

A few design decisions are central to the schema:

- **Multi-tenancy:** Most business data is scoped to an organization
- **Role-based responsibility:** Several bridge tables assign users to routines, CCPs, courses, and organizations
- **Historical integrity:** Record tables store snapshots of performed work instead of relying only on live reference data
- **Flexible deletion rules:** Some foreign keys use `ON DELETE CASCADE`, while others use `ON DELETE SET NULL` or `NO ACTION`, depending on whether related history should be preserved

---

### In summary

The ER diagram reflects a database designed for a digital internal control system where documentation, routines, training, verification, and deviations all need to be structured and auditable. The schema supports both daily operational use and long-term compliance follow-up, which is especially important in domains such as **IK-Mat** and **IK-Alkohol**.