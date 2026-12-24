# Unilever | Supplier Invoice Process Optimisation

Independent Business Analysis portfolio case study — Pushti Shah

## Overview
This project explores whether earlier invoice validation could reduce supplier invoice corrections and processing rework. It is a conceptual enhancement to existing invoicing capabilities, not a replacement system or an official Unilever project.

## Payment performance
Figures recorded in the project workbook, attributed to Unilever Annual Report 2025, p. 270:

| Metric | 2024 | 2025 | Change |
|---|---:|---:|---:|
| Overall on-time payments | 87% | 85% | -2 pp |
| SME on-time payments | 84% | 80% | -4 pp |
| Average payment days | 56 | 57 | +1 day |
| SME payment days | 38 | 48 | +10 days |

Aggregate figures do not establish the root cause of payment delays.

## Deliverables
- [Business analysis workbook (14 sheets)](Documentation/Unilever_Business_Analysis.xlsx): charter, payment trends, rules, stakeholders, power-interest matrix, process mapping, gap analysis, BRD, user stories, prototype plan, UAT, pilot KPIs, recommendations and sources.
- [Final business analysis report](Documentation/Final_Business_Analysis_Report.pdf)
- [Editable AS-IS and TO-BE process maps](Process_Mapping/Unilever_Invoice_Process_Mapping.drawio)
- [Interactive Figma prototype](https://www.figma.com/proto/DjjffT0PTGkRy8O4p1mOpS/Unilever-%7C-Supplier-Invoice-Validation-Portal?node-id=0-1&t=d3oOz9ohc07cpF1u-1) (public access not independently confirmed).

## Prototype walkthrough
Dashboard → New invoice → Validation failed → Simulated correction → Validation passed → Submission confirmation → Invoice tracking.

### Supplier Dashboard
![01_Supplier_Dashboard](Prototype/01_Supplier_Dashboard.jpeg)

### New Invoice
![02_New_Invoice](Prototype/02_New_Invoice.jpeg)

### Validation Failed
![03_Validation_Failed](Prototype/03_Validation_Failed.jpeg)

### Validation Passed
![04_Validation_Passed](Prototype/04_Validation_Passed.jpeg)

### Submission Confirmation
![05_Submission_Confirmation](Prototype/05_Submission_Confirmation.jpeg)

### Invoice Tracking
![06_Invoice_Tracking](Prototype/06_Invoice_Tracking.jpeg)

## Acceptance testing
| Status | Count |
|---|---:|
| PASS (user-reported prototype navigation) | 7 |
| Review required | 5 |
| Not executed | 6 |
| Total | 18 |

TC05 and PT04 overlap. Counts represent recorded test rows, not distinct capabilities. No live ERP or formal company acceptance testing occurred.

## Recommendation
Establish baseline invoice readiness, correction time and false-block rates; validate existing controls and exception rules with stakeholders before piloting. No actual improvements or savings are claimed.

## Tools and skills
Excel, Draw.io and Figma; requirements analysis, stakeholder mapping, process improvement, business rules, acceptance criteria, prototyping and UAT.

## Public references
- [Unilever Annual Report and Accounts 2025](https://www.unilever.com/files/unilever-annual-report-and-accounts-2025.pdf), p. 270.
- [Unilever supplier invoicing guidelines](https://www.unilever.com/suppliers/how-to-invoice-us/).

Original publications and local rule applicability have not been independently rechecked for this package. Stakeholder assessments and internal process models are proposed, not confirmed company practices. All prototype records and outcomes are illustrative. No confidential data or internal systems were accessed. This project is not affiliated with or endorsed by Unilever.
