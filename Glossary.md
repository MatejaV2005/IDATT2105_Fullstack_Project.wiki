# Glossary

Domain-specific terms used throughout this project, intended to help new developers and reviewers understand the Norwegian food safety and alcohol compliance terminology that drives the system's requirements.

## Compliance and regulatory terms

**Internkontroll (IK)**: Internal control. A systematic approach to ensuring that a business plans, organizes, executes, and maintains its operations in compliance with applicable laws and regulations. Legal basis: *Forskrift om internkontroll for å oppfylle næringsmiddellovgivningen* (1994-12-15 nr. 1187).

**IK-Mat**: Internal control for food safety. The routines, documentation, and procedures a food-serving business must maintain to comply with Norwegian food safety law (*næringsmiddellovgivningen*). Covers hygiene, temperature control, cleaning, deviation handling, and HACCP implementation.

**IK-Alkohol**: Internal control for alcohol service. Routines ensuring compliance with the Alcohol Act (*alkoholloven*) and municipal serving regulations. Covers serving hours, age verification, staff certification, and incident logging. Regulated under *alkoholforskriften* chapter 8.

**Næringsmiddellovgivningen**: The body of Norwegian food safety law governing all businesses that produce, store, transport, or serve food products, including restaurants.

**Alkoholloven**: The Norwegian Alcohol Act. Regulates the sale and serving of alcoholic beverages, including licensing requirements, serving hours, and staff qualifications.

**Mattilsynet**: The Norwegian Food Safety Authority. Responsible for inspecting food-serving businesses and enforcing compliance with food safety legislation. There is no public API, so all HACCP configuration in this system is done manually.

**Bevilling**: A license to serve alcohol, granted by the municipality for a maximum of four years at a time. Requires designated responsible persons (*styrer* and *stedfortreder*) who have passed the required knowledge test.

## HACCP terms

**HACCP**: Hazard Analysis and Critical Control Points. A systematic methodology for identifying, evaluating, and controlling food safety hazards. Consists of seven principles applied across three tiers of increasing complexity.

**Trinn 1 (Grunnforutsetninger)**: Tier 1, basic prerequisites. The foundation of food safety applying to all food businesses. Covers cleaning and sanitation, personal hygiene, staff training, pest control, equipment maintenance, purchasing and receiving controls, and water quality.

**Trinn 2 (Fareanalyse)**: Tier 2, hazard analysis. Applies to businesses handling perishable raw materials such as restaurants, cafes, and canteens. Involves establishing a HACCP group, creating product descriptions and flow diagrams, and identifying hazards with risk assessments.

**Trinn 3 (Kritiske styringspunkter / CCP)**: Tier 3, critical control points. Applies to production facilities and larger establishments handling high-risk products. A CCP is a point in the production process where a hazard can be controlled and monitored with defined critical limits. Required for businesses handling sushi, raw meat, unpasteurized dairy, and sous vide preparation.

**Kritisk grense**: Critical limit. A measurable threshold, typically time or temperature, that separates acceptable from unacceptable conditions at a CCP. Example: core temperature ≥ 75°C for cooked protein, or cold storage ≤ 4°C.

**Toleransegrense**: Tolerance limit. A stricter internal limit set below the critical limit that triggers corrective action before the critical limit is actually breached. Acts as an early warning.

**Farekategori**: Hazard category. Hazards are classified into four types: biological (bacteria, viruses, parasites, mould), chemical (cleaning agents, pesticides, packaging substances), physical (glass, stones, metal fragments), and allergens (nuts, shellfish, egg, milk, gluten, and others).

**Produktbeskrivelse**: Product description. A detailed description of products and the processes they undergo, used in HACCP Tier 2 analysis. Products with similar preparation methods are grouped together for assessment.

**Flytskjema**: Flow diagram. A visual representation of all production steps from receiving raw materials to serving the final product. Each product group should have its own flow diagram.

**Verifisering**: Verification. The process of confirming that the HACCP plan works effectively after it has been put into use. Involves periodic internal audits, supplier audits, task inspections, and review of corrective actions.

## Operational terms

**Avvik**: Deviation. A failure to meet a requirement set by law or regulation. Must be documented with date, severity, who discovered it, immediate action taken, corrective measures to prevent recurrence, and follow-up confirmation. Written deviation handling routines are legally required under §5 nr. 4 and 5.

**Korrigerende tiltak**: Corrective action. A measure taken after a deviation occurs to prevent it from happening again. This is distinct from the immediate action taken to address the problem on the spot.

**Rutine**: Routine. An accepted procedure for carrying out a specific activity. In the context of IK, routines are documented procedures that staff follow for tasks such as cleaning, temperature logging, and opening/closing procedures.

**Renholdsplan**: Cleaning plan. A documented plan specifying what must be cleaned, how often, what method and cleaning agents to use, and who is responsible. Required under HACCP Tier 1.

**Temperaturregistrering**: Temperature logging. The systematic recording of temperatures for refrigerators, freezers, and other storage units. Each log entry includes the date, measured temperature, whether corrective action is needed, remarks on what was done, and the responsible person's signature.

**Alvorlighetsgrad**: Severity level. Deviations are classified as *mindre* (minor), *større* (major), or *kritisk* (critical) based on their impact on food safety or regulatory compliance.

## Alcohol-specific terms

**Skjenkebevilling**: Alcohol serving license. The municipal authorization required for any establishment serving alcoholic beverages.

**Styrer**: Licensed manager. The person formally responsible for alcohol service operations. Must be over 20 years old, have passed the knowledge test on the Alcohol Act (*kunnskapsprøven*), and have completed the "Ansvarlig vertskap" course.

**Stedfortreder**: Deputy licensed manager. A designated substitute for the *styrer* who must meet the same qualification requirements. Both the *styrer* and *stedfortreder* must work in the establishment.

**Ansvarlig vertskap**: Responsible hosting. A mandatory e-learning course from Helsedirektoratet covering responsible alcohol service practices. Upon passing, the participant receives a course certificate (*kursbevis*) that must be documented in the system.

**Kunnskapsprøven**: Knowledge test. A formal test on the Alcohol Act that both the *styrer* and *stedfortreder* must pass to qualify for their roles.

**Skjenketid**: Permitted serving hours. In Trondheim, indoor serving is allowed until 02:00 (with a trial extension to 03:00 on Friday and Saturday nights during 2025–2027). Spirits (group 3) can only be served from 13:00. Consumption of served alcohol must stop within 30 minutes of closing time.

**Alkoholholdig drikk gruppe 3**: Alcoholic beverages group 3. Spirits with an alcohol content above 22%, subject to stricter serving time regulations than beer and wine.

## System and technical terms

**Multi-tenant**: An architecture where a single instance of the application serves multiple independent organizations. Each organization's data, users, and routines are isolated through scoping by *orgId* on all database queries.

**Tenant**: A single organization within the multi-tenant platform. Each tenant manages its own users, routines, compliance data, and configuration independently.

**RBAC**: Role-based access control. The authorization model used in this system, with three roles (Staff, Manager, and Admin). Each role has a defined set of permitted actions enforced server-side by Spring Security.

**JWT**: JSON Web Token. A short-lived (15-minute) stateless access token carried in the HTTP Authorization header. Contains claims for username, role, and organization. Used for authenticating API requests without server-side session state.

**Refresh token**: An opaque, long-lived (7-day) token stored as an httpOnly cookie. Used to obtain a new JWT when the current one expires. Stored as a SHA-256 hash in the database to protect against database breaches.

**Allergen**: A substance that can cause an allergic reaction. The system tracks allergens relevant to sushi restaurants specifically: fish, shellfish, molluscs, soy, sesame seeds, gluten-containing grains, egg, and nuts.