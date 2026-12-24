# Unilever | Supplier Invoice Process Optimisation

### Independent Business Analysis Case Study

**Author:** Pushti Shah  
**Domain:** Accounts Payable, Procurement & Enterprise Operations  
**Tools:** Excel, Draw.io, Figma  
**Project Type:** Business Process Improvement  
**Duration:** December 2026

---

## 1. Executive Summary

This independent Business Analysis case study investigates
Unilever's reported supplier payment performance and explores
how earlier invoice validation could potentially reduce
processing errors, operational rework and invoice corrections.

The project follows a structured Business Analysis lifecycle,
from business problem identification and requirements analysis
to process optimisation, interactive prototyping and simulated
user acceptance testing.

---

## 2. Business Problem

Unilever's reported supplier payment performance declined
between 2024 and 2025, particularly among identified small
and medium-sized enterprises (SMEs).

| Performance Metric | 2024 | 2025 | Change |
|---|---:|---:|---:|
| Overall on-time payments | 87% | 85% | -2 pp |
| SME on-time payments | 84% | 80% | -4 pp |
| Average payment days | 56 | 57 | +1 day |
| SME payment days | 38 | 48 | +10 days |
| Overall-SME performance gap | 3 pp | 5 pp | +2 pp |

**Source:** Unilever Annual Report and Accounts 2025, page 270.

### Key Business Findings

- Overall supplier payment performance deteriorated.
- SME on-time payment performance experienced a larger decline.
- Average SME payment duration increased by approximately 26.3%.
- The payment performance gap between overall suppliers and SMEs widened.

These findings indicate an opportunity for further investigation.
They do not establish invoice errors as the root cause of
declining payment performance.

---

## 3. Business Objective

To investigate whether earlier invoice validation could reduce
avoidable invoice corrections and improve submission readiness
within the supplier invoice processing workflow.

### Business Question

Could pre-submission invoice validation reduce operational
rework and support more efficient supplier invoice processing?

### Project Scope

**In Scope**

- Supplier invoice preparation and submission
- Invoice information completeness
- Purchase order references
- Supporting documentation
- Validation and correction workflows
- Invoice submission confirmation
- Proposed invoice status visibility

**Out of Scope**

- Bank settlement
- Payment schedule restructuring
- Supplier contract renegotiation
- Live ERP implementation
- Actual financial benefit measurement

---

## 4. Business Analysis Methodology

| Phase | Activity |
|---|---|
| 01 | Business problem identification |
| 02 | Project charter and scope definition |
| 03 | Payment performance analysis |
| 04 | Business rules identification |
| 05 | Stakeholder analysis |
| 06 | Power-interest matrix |
| 07 | AS-IS process mapping |
| 08 | TO-BE process mapping |
| 09 | Gap analysis |
| 10 | Business Requirements Document |
| 11 | User stories and acceptance criteria |
| 12 | Interactive solution prototyping |
| 13 | Prototype acceptance testing |
| 14 | Business recommendations |

---

## 5. Stakeholder Analysis

| Stakeholder | Primary Business Need |
|---|---|
| Suppliers | Clear instructions and fewer invoice corrections |
| Accounts Payable | Complete invoices and reduced rework |
| Procurement | Accurate purchase order references |
| Invoice Approvers | Complete and accurate invoice information |
| ERP / IT Team | Feasible validation and integration requirements |
| Finance Management | Improved operational efficiency |

Stakeholder assessments are proposed analytical outputs.
No internal stakeholder interviews were conducted.

---

## 6. Business Process Mapping

### AS-IS Process

The reference process illustrates supplier invoice preparation,
submission and potential internal validation and correction
activities.

**Workflow:**

Supplier prepares invoice → Submits invoice → Internal
validation → Potential correction request → Resubmission →
Approval readiness

Internal validation and correction activities are illustrative
and require stakeholder confirmation.

### TO-BE Process

The proposed process introduces earlier validation and clear
correction guidance before invoice submission.

**Workflow:**

Supplier prepares invoice → Pre-submission validation →
Correction if required → Successful validation →
Submission confirmation

The proposed enhancement aims to reduce avoidable rework
without replacing existing electronic invoicing systems.

[View Editable AS-IS and TO-BE Process Maps](Unilever_Invoice_Process_Mapping.drawio)

---

## 7. Proposed Solution

A supplier-facing invoice validation enhancement designed
to identify incomplete invoice information before submission.

### Business Rules

| Rule ID | Validation Requirement |
|---|---|
| R01 | Correct billing information |
| R02 | Relevant purchase order reference |
| R03 | Correct supplier name |
| R04 | Consistent invoice amounts |
| R05 | Required supporting documents |
| R06 | Applicable file size restrictions |
| R07 | Duplicate invoice prevention |

Approved non-PO exceptions would require confirmation
from Accounts Payable.

The proposed solution is conceptual and does not imply
that Unilever currently lacks automated validation.

---

## 8. Interactive Figma Prototype

### [Launch Interactive Prototype](https://www.figma.com/proto/DjjffT0PTGkRy8O4p1mOpS/Unilever-%7C-Supplier-Invoice-Validation-Portal?node-id=0-1&t=d3oOz9ohc07cpF1u-1)

The prototype demonstrates a proposed supplier invoice
submission and correction workflow.

### Prototype Workflow

Dashboard → New Invoice → Validation Failed →
Simulated Correction → Validation Passed →
Submission Confirmation → Invoice Tracking

### Screen 01 — Supplier Dashboard

Provides an overview of invoices, processing status
and supplier actions.

![Supplier Dashboard](01_Supplier_Dashboard.jpeg)

---

### Screen 02 — New Invoice

Demonstrates invoice information, purchase order references,
supporting documents and validation requirements.

![New Invoice](02_New_Invoice.jpeg)

---

### Screen 03 — Validation Failed

Demonstrates a missing purchase order reference,
validation feedback and blocked submission.

![Validation Failed](03_Validation_Failed.jpeg)

---

### Screen 04 — Validation Passed

Demonstrates the simulated corrected invoice and
successful validation outcome.

![Validation Passed](04_Validation_Passed.jpeg)

---

### Screen 05 — Submission Confirmation

Demonstrates successful simulated submission and
invoice reference generation.

![Submission Confirmation](05_Submission_Confirmation.jpeg)

---

### Screen 06 — Invoice Tracking

Provides visibility into the proposed invoice
processing status and timeline.

![Invoice Tracking](06_Invoice_Tracking.jpeg)

All prototype records and validation outcomes are illustrative.
The prototype does not perform live ERP validation.

---

## 9. User Acceptance Testing (UAT)

The project includes 18 documented test cases.

| Test Status | Count |
|---|---:|
| PASS | 7 |
| Review Required | 5 |
| Not Executed | 6 |
| **Total** | **18** |

PASS results relate to reported prototype behaviour.
Some test cases cover overlapping workflow activities.

Tests requiring actual system validation, duplicate detection
or ERP integration remain unexecuted.

---

## 10. Proposed Pilot KPIs

| KPI | Measurement Objective |
|---|---|
| First-pass invoice acceptance rate | Measure submission completeness |
| Invoice correction rate | Monitor avoidable rework |
| Invoice processing time | Evaluate processing efficiency |
| Approval turnaround time | Monitor approval delays |
| Supplier enquiry volume | Evaluate communication efficiency |
| On-time supplier payment rate | Monitor broader payment performance |

These indicators are proposed for future pilot measurement.
No actual operational improvements or financial savings
are claimed.

---

## 11. Project Deliverables

### Business Analysis Workbook

[Download Complete Business Analysis Workbook](Unilever_Business_Analysis.xlsx)

The workbook contains 14 sheets covering:

1. Project Charter
2. Payment Trends
3. Invoice Rules
4. Stakeholder Analysis
5. Power-Interest Matrix
6. Process Mapping
7. Gap Analysis
8. Business Requirements Document
9. User Stories
10. Prototype Plan
11. UAT Test Cases
12. Pilot KPIs
13. Recommendations
14. Sources

### Final Business Analysis Report

[View Final Business Analysis Report](Final_Business_Analysis_Report.pdf)

### Process Mapping

[Download Editable Process Maps](Unilever_Invoice_Process_Mapping.drawio)

### Interactive Prototype

[Explore Figma Prototype](https://www.figma.com/proto/DjjffT0PTGkRy8O4p1mOpS/Unilever-%7C-Supplier-Invoice-Validation-Portal?node-id=0-1&t=d3oOz9ohc07cpF1u-1)

---

## 12. Tools and Technologies

| Tool | Application |
|---|---|
| Excel / WPS Office | Business analysis and documentation |
| Draw.io | AS-IS and TO-BE process mapping |
| Figma | Functional design and interactive prototyping |
| GitHub | Project documentation and portfolio management |
| Canva | Project presentation |

---

## 13. Skills Demonstrated

- Business Analysis
- Requirements Analysis
- Business Process Management
- Business Process Optimisation
- Stakeholder Analysis
- Gap Analysis
- KPI Analysis
- Business Requirements Documentation
- Agile User Stories
- Acceptance Criteria
- Functional Prototyping
- User Acceptance Testing
- Business Problem Solving
- Accounts Payable Process Understanding
- Business Communication
- Data-driven Decision Making

---

## 14. Final Business Recommendations

1. Confirm existing invoice validation capabilities.
2. Conduct stakeholder requirements workshops.
3. Investigate invoice-level processing and correction data.
4. Establish baseline operational KPIs.
5. Validate proposed requirements with Accounts Payable.
6. Conduct a controlled pilot before wider implementation.
7. Evaluate measurable outcomes before recommending rollout.

The proposed solution should be evaluated against existing
business processes, technical feasibility and supplier needs
before implementation.

---

## 15. Research Sources

- [Unilever Annual Report and Accounts 2025](https://www.unilever.com/files/unilever-annual-report-and-accounts-2025.pdf)
- [Unilever Supplier Invoicing Guidelines](https://www.unilever.com/suppliers/how-to-invoice-us/)
- [Tungsten Network - Unilever PO Services](https://www.tungsten-network.com/customer-campaigns/unilever/po-services/)

Source references are documented in the project workbook.
Independent source re-verification remains outstanding.

---

## 16. Project Limitations and Disclaimer

This is an independent educational portfolio project.
It is not affiliated with, commissioned by or endorsed
by Unilever.

The research is based on publicly available company
information. No confidential company data or internal
systems were accessed.

Internal process assumptions, stakeholder assessments
and proposed requirements require further validation.

The prototype uses demonstration data and simulated
validation outcomes.

The analysis does not establish invoice errors as the
quantified root cause of declining payment performance.

No actual cost savings, financial benefits or operational
improvements are claimed.

---

## 17. Author

### Pushti Shah

**B.Sc. IT — Data Science & Analytics**  
**Aspiring Business Analyst**

Interested in business analysis, enterprise operations,
process improvement, requirements analysis and
data-driven business decision-making.

[GitHub Profile](https://github.com/pushtishah13)

---

**Business Analysis Portfolio | Project 02**
