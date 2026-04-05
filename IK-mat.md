# IK-Mat

This page documents the food safety compliance domain that drives the IK-Mat module of the system. All requirements are derived from Norwegian food safety legislation, primarily *Forskrift om internkontroll for å oppfylle næringsmiddellovgivningen* and HACCP principles as described by Mattilsynet and NDLA.

## Legal foundation

Every business that produces, stores, transports, or serves food is legally required to have an internal control system (IK) in place. The responsibility lies with the business owner, but all employees are obligated to follow the established routines. IK must be documented to the extent necessary, and written documentation is specifically required for the items listed under §5 nr. 4, 5, 7, and 8 of the regulation. These four points form the core of what this system digitizes.

### §5 requirements mapped to system functionality

| §5 point | Requirement | How the system addresses it |
|----------|------------|----------------------------|
| Nr. 1 | Overview of applicable legal requirements | A dedicated page in the system listing relevant laws and regulations |
| Nr. 2 | Overview of how the business is organized, including responsibilities | Organization registration with role-based user management (Staff, Manager, Admin) |
| Nr. 3 | Routines to ensure compliance with regulations | Routine templates, checklists, and cleaning plans that staff complete and log |
| Nr. 4 | Routines for handling deviations (must be written) | Deviation reporting with severity, immediate action, corrective measures, and follow-up |
| Nr. 5 | Routines to prevent recurrence of deviations (must be written) | Corrective action assignment with deadlines and responsible persons |
| Nr. 7 | Routine for regular review of the IK system (must be written) | Verification logs and internal audit documentation |
| Nr. 8 | Routine to ensure only current procedures are in use (must be written) | Versioned routine templates managed by Admin/Manager roles |
| Nr. 9 | Routines to ensure adequate employee competence | Course and certification tracking per employee profile |

## HACCP overview

HACCP (Hazard Analysis and Critical Control Points) is the methodology that structures how food safety hazards are identified and controlled. It is applied in three tiers of increasing complexity. Everest Sushi & Fusion handles raw fish (sushi), which means all three tiers must be implemented.

### Tier 1: Basic prerequisites (Grunnforutsetninger)

The foundation that applies to every food business. These are the minimum requirements before any hazard analysis is needed. The system handles the following prerequisites digitally:

**Cleaning and sanitation**: the cleaning plan (*renholdsplan*) specifies what must be cleaned, how often, using which method and cleaning agents, and who is responsible. Staff register completed cleaning tasks through the system.

**Temperature control**: refrigerators, freezers, and other storage units have defined critical limits. Staff log temperatures daily, and the system automatically flags readings outside the acceptable range as deviations.

**Staff training**: employee profiles track completed courses and certifications relevant to food handling. Managers can filter employees by competence to ensure qualified staff are assigned to appropriate tasks.

**Deviation handling**: when something goes wrong, staff report it with a description, severity level, and what was done immediately. Managers assign corrective actions with deadlines to prevent recurrence.

For simple food businesses (cafes, bars, market stalls), Tier 1 alone may be sufficient.

### Tier 2: Hazard analysis (Fareanalyse)

Applies to businesses handling perishable raw materials, which includes restaurants, canteens, and cafes. The steps in a hazard analysis are:

1. Establish a HACCP group within the organization
2. Create product descriptions, grouping products that are prepared in similar ways
3. Create flow diagrams showing all steps from receiving raw materials to serving
4. Identify hazards at each step and assess the associated risk
5. Implement preventive measures for identified hazards

Hazards fall into four categories: biological (bacteria, viruses, parasites, mould), chemical (cleaning agents, pesticides, packaging substances), physical (glass, stones, metal fragments), and allergens.

**Allergens relevant to sushi restaurants specifically**: fish, shellfish (shrimp, crab), molluscs (squid, mussels), soy (soy sauce), sesame seeds (maki topping), gluten-containing grains (wheat flour in tempura, wheat in soy sauce), egg (tamagoyaki), and nuts (cashew/peanut in certain rolls).

### Tier 3: Critical control points (CCP)

Applies to larger production facilities and establishments handling high-risk products. A CCP is a point in the production process that poses a critical hazard to the final product, can be controlled and monitored continuously, and has defined critical limits (typically time and temperature).

CCP implementation is required for businesses with large production volumes, risk products like sushi and raw meat, complex processes like sous vide, or food intended for vulnerable groups.

**Identifying a CCP**: for each hazard at each production step, a decision tree is applied: Is the hazard caused by gaps in basic prerequisites? Are there preventive measures at this step? Does this step eliminate or reduce the hazard to an acceptable level? Could the hazard increase to unacceptable levels? Will a subsequent step eliminate or reduce it?

**Once a CCP is identified**, the business must set a critical limit (e.g. core temperature ≥ 75°C), set a tolerance limit (a stricter internal threshold that triggers action before the critical limit is breached), establish a monitoring routine (continuous or at set frequency), and document everything.

**CCP monitoring must document**: who performs the control, who substitutes, who is reported to if the critical limit is exceeded, who verifies that monitoring was completed, how the control is performed, what equipment is used, how and when equipment is calibrated, and the frequency of controls.

## Deviation handling

All food businesses must have a written routine for deviation handling. When something goes wrong, the following must be documented:

| Field | Description |
|-------|------------|
| Date | When the deviation occurred |
| Severity | Minor, major, or critical |
| Discovered by | Name of the employee who found it |
| Reported to | Name of the responsible manager |
| Description | What went wrong |
| Immediate action | What was done right away |
| Corrective action | What will be done to prevent recurrence |
| Follow-up confirmed | Signature and date when the corrective action was verified |

## Verification and internal audit

The HACCP plan must be verified after it is put into use to confirm it works effectively. Verification activities include internal audits, supplier audits, inspection of work tasks, review of control measures, and review of corrective actions.

The HACCP plan should be reviewed and updated when regulations change, customer complaints increase, new knowledge about hazards or processes emerges, production processes change, premises or equipment change, or internal audits reveal the plan is not being followed.

All HACCP work must be documented, including the analysis itself, all monitoring records, verifications, and corrective actions.

## Daily flow of an IK control

This describes a typical day in a restaurant using the system:

**Morning**: the opening manager goes through the kitchen with a checklist. Temperature logs are recorded for all refrigerators and freezers. Any deviations are documented in a deviation form.

**During the day**: staff follow cleaning and dishwashing routines. The cleaning plan shows what needs to be done, how often, by whom, and how.

**Alcohol service**: reminders and posters are visible for staff. Incidents such as refused service or suspected fake ID are logged in the system.

**Receiving goods**: temperature checks on incoming deliveries, label and date verification, inspection for damaged packaging.

**Periodic review**: written routine for how often and how the business checks whether its IK system is functioning. Responsibility is clearly assigned.

## Sources

- [Forskrift om internkontroll for å oppfylle næringsmiddellovgivningen](https://lovdata.no/dokument/SF/forskrift/1994-12-15-1187)
- [HACCP introduction (Mattilsynet)](https://www.mattilsynet.no/mat-og-drikke/matservering/internkontroll/innforing-i-haccp)
- [HACCP detailed guide (NDLA)](https://ndla.no/r/ravare-produksjon-og-kvalitet-rm-rmf-vg1/internkontroll---mat/bf6fae7c89)
- [Starter pack for new food businesses (Mattilsynet)](https://www.mattilsynet.no/mat-og-drikke/startpakke-for-nye-matbedrifter?kapittel=5-merking-av-allergener)