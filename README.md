# Population Health Readmissions Program: Solution Design

> **Status: solution design, not yet implemented.** This repository holds the design for a 30-day readmission risk and care-management outreach program: problem, requirements, architecture, delivery plan, governance and risks. It contains no code yet. A working baseline model on public data is in [DM_UCI_ML_REPO › diabetes_readmission_uci](https://github.com/dallen91801/DM_UCI_ML_REPO).

## 1. Problem
Unplanned 30-day readmissions drive avoidable cost and CMS penalties. Care managers have limited capacity and often work lists that aren't ranked by risk, and the models that exist are rarely explained or tied to workflow.

## 2. Objectives and success metrics
| Objective | Metric | Target |
|---|---|---|
| Focus outreach on the highest-risk discharges | Share of readmissions occurring in the top-risk outreach tier | ≥ 50% captured by top 20% of scores |
| Reduce readmissions | 30-day all-cause readmission rate, outreach cohort vs baseline | −2 percentage points in 12 months |
| Beat the clinical baseline | AUROC vs LACE index | ≥ +0.05 |
| Be trustworthy | Calibration slope; subgroup performance reviewed | Slope 0.9–1.1; quarterly fairness review |
| Show ROI | Net savings (avoided readmissions − outreach cost) | Positive within 2 quarters |

Worked ROI example: 5,000 discharges/year × 2-point reduction (14% → 12%) × $15,200 average readmission cost ≈ **$1.52M gross savings/year**, before outreach costs.

## 3. Stakeholders
CMO or VP of population health (sponsor) · care management leadership and RN care managers · hospitalists and discharge planners · quality department · data science / analytics · IT and EHR team · compliance and privacy.

## 4. Scope
**In scope:** daily risk scoring of recent discharges; LACE baseline and gradient-boosted model; reason codes (SHAP); tiered outreach queue; ROI calculator; drift and performance monitoring; model card.
**Out of scope:** writing results back into the EHR (phase 2), real-time inpatient scoring, claims-based attribution.

## 5. Architecture

```mermaid
flowchart TB
  A["FHIR Bulk $export"] --> E["Bronze: raw"]
  B["X12 837/835 claims"] --> E
  C["SDOH (SVI, deprivation)"] --> E
  E --> F["Silver: canonical member,<br/>encounter, dx, rx, labs"]
  F --> G["Feature store<br/>as-of-date windows"]
  G --> H["Training: CV, calibration, SHAP"]
  H --> I["Model registry"]
  G --> J["Daily batch scoring"]
  I --> J
  J --> K["Care-manager outreach queue"]
  J --> L["Monitoring: drift and performance"]
```

**Features:** prior utilization (ED/IP 6–12 months), Charlson/Elixhauser burden, length of stay and disposition, medication adherence (PDC), last PCP visit, SDOH, seasonality. **Label:** unplanned readmission within 30 days.

## 6. Care-management workflow
| Tier | Who | Action | Timing |
|---|---|---|---|
| 1, very high risk | RN care manager | Call, medication reconciliation, 7-day PCP visit, transport support | Within 48 h of discharge |
| 2, high risk | Care navigator | Call, PCP visit within 14 days, pharmacy consult if PDC < 80% | Within 72 h |
| 3, moderate risk | Automated | SMS plus follow-up call if symptoms escalate | Within 5 days |

Tier sizes are set to care-management capacity, not to a fixed score cut-off.

## 7. Delivery plan
| Phase | Deliverables | Exit criteria | Duration |
|---|---|---|---|
| 0. Charter | Charter, baseline readmission rate, data access approvals | Sponsor sign-off; data use approved by privacy | 3 weeks |
| 1. Data | Canonical tables, feature store, LACE baseline | Data-quality checks pass; LACE reproduces published performance | 6 weeks |
| 2. Model | Trained and calibrated model, SHAP reason codes, model card | Beats LACE; clinical review of reason codes | 4 weeks |
| 3. Pilot | Outreach queue for one unit; training; feedback loop | Care managers use the queue daily for 4 weeks | 8 weeks |
| 4. Scale | All units; monitoring; quarterly governance review | Steering committee approves scale-up | 6 weeks |

## 8. Governance and risks
| Risk | Mitigation |
|---|---|
| Model under-performs for some subgroups | Subgroup metrics in the model card; quarterly fairness review |
| Alert fatigue; care managers ignore the list | Size tiers to capacity; show reason codes; co-design with care managers |
| Data drift after EHR upgrades | Weekly drift report; retrain trigger |
| PHI handling | Minimum-necessary features; role-based access; synthetic data outside production |
