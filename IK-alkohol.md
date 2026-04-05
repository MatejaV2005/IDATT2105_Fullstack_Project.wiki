# IK-Alkohol

This page documents the alcohol service compliance domain that drives the IK-Alkohol module of the system. All requirements are derived from the Norwegian Alcohol Act (*alkoholloven*), the alcohol regulation (*alkoholforskriften*) chapter 8, and Trondheim municipality's specific licensing conditions.

## Legal foundation

Any business with a license to serve alcohol (*skjenkebevilling*) is required to have an internal control system for alcohol. The IK system must be adapted to the business's size, activities, and risk profile, and must cover the requirements of the license, the Alcohol Act, and any regulations issued under it.

### IK-Alkohol must include

1. An overview of requirements in the license, the Alcohol Act, and associated regulations
2. Assurance that employees have sufficient knowledge and competence
3. An overview of the organization's structure and division of responsibilities
4. Routines that comply with applicable requirements
5. Routines for preventing, detecting, and correcting deviations
6. Systematic and regular review of the IK system

Points 4, 5, and 6 overlap with IK-Mat and are handled through shared system components (deviation handling, routine logging, verification).

## Serving rules (Trondheim)

These are the specific alcohol serving regulations that apply in Trondheim municipality, which is the location of Everest Sushi & Fusion AS.

**Serving hours**: maximum indoor serving time is until 02:00. A trial period from 02.01.2025 to 02.01.2027 extends serving to 03:00 on Friday and Saturday nights. Spirits (group 3, above 22% ABV) can only be served from 13:00 onwards. Consumption of served alcohol must stop no later than 30 minutes after closing time.

**License conditions**: the license is granted for a maximum of four years at a time. Both the designated manager (*styrer*) and deputy (*stedfortreder*) must have passed the knowledge test on the Alcohol Act, be over 20 years old, work in the establishment, and have completed the "Ansvarlig vertskap" course.

## Staff competence requirements

Alcohol compliance depends heavily on having qualified personnel. The system tracks the following per employee:

**Course type**: what kind of training was completed. The most common are "Ansvarlig vertskap" (responsible hosting, an e-learning course from Helsedirektoratet) and *kunnskapsprøven* (the formal knowledge test on the Alcohol Act).

**Completion date**: when the course was passed or the certificate was issued.

**Course certificate**: the actual document (*kursbevis*) that proves completion. Stored as an uploaded file linked to the employee profile.

**Role qualification**: whether the employee is approved as *styrer* (licensed manager) or *stedfortreder* (deputy). Both positions require passing the knowledge test and the Ansvarlig vertskap course.

### How the manager uses this

Managers can filter employees by competence to determine who is qualified for alcohol service shifts. The system should provide visibility into whether new hires are approaching the deadline for completing required training. When Mattilsynet or the municipality inspects, the manager can demonstrate that all serving staff have valid course certificates on file.

## Incident logging

Alcohol-related incidents must be logged as part of the IK-Alkohol requirements under point 5 (routines for preventing, detecting, and correcting deviations). The types of incidents that should be recorded include:

**Refused service**: when a customer is denied alcohol because they appear intoxicated, cannot verify their age, or for any other reason required by law.

**Suspected fake ID**: when a customer presents identification that the staff member believes is forged or belongs to someone else.

**Underage attempts**: when a person under the legal drinking age attempts to purchase or be served alcohol.

**Disturbances**: alcohol-related disturbances or conflicts that required staff intervention.

Each incident log entry should include the date and time, a description of what happened, what action was taken, and which employee handled it. This documentation serves as evidence that the business is actively enforcing responsible serving practices.

## Connection to IK-Mat

IK-Mat and IK-Alkohol are separate compliance areas reflecting different regulatory requirements and operational workflows. However, they share infrastructure within the system:

**Shared components**: authentication and user management, deviation handling (the same workflow applies to both food and alcohol deviations), file storage for documents and certificates, and reporting.

**What differs**: IK-Mat focuses on HACCP implementation, temperature control, cleaning, and food safety hazards. IK-Alkohol focuses on serving regulations, staff certification, incident logging, and license compliance. The compliance area is tracked as a field on relevant entities (routines, deviations, logs) so that data can be filtered and reported on separately.

## Division of responsibilities

| Role | Responsibility under IK-Alkohol |
|------|-------------------------------|
| Owner (license holder) | Formally responsible for the existence of the IK system. Sets the framework and ensures compliance with regulations |
| Manager / Styrer | Operationally responsible for daily use. Handles training, task assignment, deviation follow-up, and internal audits |
| Staff | Carries out daily routines such as ID checks, temperature control, and cleaning. Required to report deviations and must have training relevant to their tasks |

## Sources

- [Alkoholforskriften chapter 8 (Lovdata)](https://lovdata.no/dokument/SF/forskrift/2005-06-08-538/KAPITTEL_8#KAPITTEL_8)
- [IK-Alkohol guidelines (Eigersund kommune)](https://www.eigersund.kommune.no/internkontroll.6614968-589153.html)
- [Trondheim municipality alcohol licensing](https://www.trondheim.kommune.no/tema/klima-miljo-og-naring/tillatelser-og-bevillinger/bevillinger/)
- [Ansvarlig vertskap e-learning (Helsedirektoratet)](https://ansvarligvertskap.helsedirektoratet.no/client/default.aspx?CAID=331399)