# Patient Data ER Model — NHS Visits

> Conceptual (and optional physical) Entity–Relationship model for patient data captured across visits to public and private health structures within a National Health System. Built as a foundation for downstream predictive analytics. / *Εννοιολογικό μοντέλο οντοτήτων–συσχετίσεων για δεδομένα ασθενών στο πλαίσιο ενός Εθνικού Συστήματος Υγείας, ως υπόβαθρο για προβλεπτική αναλυτική.*

**Course:** Data Management (Part A — Relational Databases) / *Διαχείριση Δεδομένων (Α' μέρος — Σχεσιακές Βάσεις Δεδομένων)*
**Programme:** MSc in Information Systems & Services — Big Data & Analytics track
**Institution:** University of Piraeus, Department of Digital Systems
**Term:** February 2025–26 (exempting assignment / *απαλλακτική εργασία*)

---

## Problem Overview

Patient data are recorded **per visit** to a health structure (clinic, health center, hospital, diagnostic center) and fall into three categories:

1. **Referral / arrival data** — appointment, emergency, voluntary visit, referral source, etc.
2. **In-visit health processes** — diagnostic and therapeutic procedures performed during the visit.
3. **Discharge data** — outcome, follow-up instructions, etc.

The full payload of each category is assumed to be stored as an **XML (CDA/HL7) or JSON document**. Only **chronic-disease reference data** (code, description, severity) are stored autonomously in their own relational structure.

Health structures and patients are uniquely identified by codes.

## Goal

Design an entity–relationship model that captures the entities, attributes, and relationships needed to understand patient data well enough to feed predictive-analytics pipelines (risk scoring, readmission prediction, chronic-disease progression, etc.).


## Deliverable Sections (per assignment brief)

1. Cover page — *Εξώφυλλο*
2. Table of contents — *Περιεχόμενα*
3. Problem description — *Περιγραφή Προβλήματος*
4. Assumptions — *Παραδοχές*
5. Conceptual data model — *Εννοιολογικό Μοντέλο Δεδομένων*
6. Description of the conceptual model — *Περιγραφή Εννοιολογικού Μοντέλου*
7. Physical data model (optional) — *Φυσικό Μοντέλο Δεδομένων*
8. Bibliography & references — *Βιβλιογραφία – Αναφορές*

## Key Modeling Assumptions

- Each **Patient** and each **Health Structure** has a unique identifier.
- A **Visit** links one patient to one health structure at a point in time and aggregates the three document payloads (referral, in-visit, discharge).
- The three payloads are persisted as semi-structured documents (XML CDA/HL7 or JSON); the relational schema stores their identifiers, metadata, and the references needed for analytics — not the documents' internal structure.
- **Chronic conditions** are first-class relational entities (code, description, severity) and associate to patients with onset/status attributes.
- Additional reasonable assumptions are documented in `docs/assumptions.md`.

## Authors

- *Antonios Papakonstantinou*



## License

Academic work submitted for course credit. Not licensed for redistribution.
