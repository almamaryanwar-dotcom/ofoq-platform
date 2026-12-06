# Ofoq Platform — System Architecture & Workflow

## 1. Overview
**Ofoq Platform (منصة أفق)** provides a lightweight, structured data layer and executive visualization interface for organizational talent management and succession planning.

## 2. Core Entities
- **Organization / Department (`departments`):** Groups critical operational units (e.g., Production & Milling, Maintenance, Quality Assurance).
- **Critical Roles (`critical_roles`):** Tracks positions with high operational impact and assigns a `vacancy_risk` level (`High`, `Medium`, `Low`).
- **Successors (`successors`):** Maps internal candidates to critical roles with quantified readiness scores (`0–100`) and target readiness horizons:
  - `Ready Now` (85–100)
  - `Ready in 1–2 Years` (70–84)
  - `High Potential (3+ Years)` (< 70)
- **Development Plans (`development_plan`):** Actionable training, certification, and job-rotation milestones tied to competency gaps.

## 3. Data Flow
```text
[HR & Department Assessments]
          │
          ▼
[schemas/succession_model.json]  ──► Standardized JSON Data Layer
          │
          ▼
[index.html Executive Dashboard] ──► Role Risk & Readiness Filtering