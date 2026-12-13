# LiRod SolarPro — Build 0.11.84

## Advanced Warehouse & Asset Traceability

- Extends the existing serialized equipment asset register with a unique internal asset tag / barcode reference.
- Asset tag is optional at entry; if omitted, the app generates a unique `LRS-ASSET-...` reference.
- Duplicate asset tags and duplicate manufacturer serial numbers are rejected.
- Asset tags appear in the asset register and printable asset record/card.
- Existing warehouse location management, stock-by-location balances, inter-location transfers, work-order material issues, returns and material reconciliation are retained.
- Existing material reconciliation continues to show issued, returned, consumed, damaged/lost, outstanding quantities and allocated cost by project.
- Asset data remains in the existing `assets` collection; no new database store or destructive migration is introduced.

## Usage

1. Open the Serialized Equipment Asset Register.
2. Enter the project (if assigned), inventory catalogue item, equipment name, exact model and manufacturer serial number.
3. Enter an internal asset tag, or leave it blank for automatic generation.
4. Record purchase/receipt date, installation/commissioning date, supplier and status.
5. Register the asset. Use **Print asset card / label** to print its record and asset tag.
6. Link the asset to a warranty record in the Warranty Register where applicable.

## Important limitations

- The asset tag is a text identifier. This build does not implement camera-based barcode/QR scanning or generate a QR image.
- Warranty coverage and dates must be verified against supplier/manufacturer documents; the app stores user-entered references.
- Printed labels are identification aids, not proof of authenticity or warranty entitlement.
- Warehouse stock quantities and serialized asset records are separate: registering an asset does not change inventory quantity.

## Verification

- Inline JavaScript syntax validation
- Service-worker syntax validation
- Static assertions for asset tag entry, uniqueness, auto-generation and printable display
- Confirmation that existing warehouse transfer, issue, return and reconciliation functions remain present
- ZIP integrity validation

Physical iPhone testing and full end-to-end QA remain outstanding. This is a Phase 4 development candidate; Phase 5 QA and Phase 6 deployment remain subject to separate CEO authorization.


## Build 0.11.84 – Advanced Project Financial Intelligence

Added a Receivables Aging panel to the Business Financial Dashboard. It groups outstanding quotation balances by elapsed days since quotation date (0–30, 31–60, 61–90, over 90 days, and undated), with per-quotation customer/project detail. This is an aging indicator based on quotation date, not a contractual due-date calculation or audited accounts report.

Existing project profitability, cash-flow scenario, expense, payroll, supplier payable, and monthly reporting features are retained.


## Build 0.11.84 – Advanced CRM Follow-up Command Center

Enhanced the Sales Pipeline follow-up panel with separate groups for overdue/due-today, due within 7 days, later follow-ups, and active leads without a scheduled follow-up. Added a Mark completed action that asks for confirmation, records a Follow-up Completed entry in customer sales activity history, and clears the customer's next action/date. This is a local-device action; it does not send messages or create background notifications.


## Build 0.11.84 – Advanced Solar Monitoring Dashboard

Added project and reporting-period filters, recorded PV/load/grid energy summaries, average recorded battery SOC, status-entry review count, latest reading details, a daily PV-energy bar view, latest-reading table, and printable monitoring report. This dashboard summarizes manually entered readings and is not a live inverter/cloud API integration. Totals are sums of saved entries; users should avoid entering cumulative meter totals into the daily-energy field.


## Build 0.11.85 – Advanced Maintenance & Warranty Management

- Expanded the Customer Retention & Warranty Renewal Dashboard with separate expired, 0–30, 31–60 and 61–90 day warranty date bands.
- Added a 30-day preventive maintenance due count alongside overdue maintenance and open after-sales cases.
- Added optional actual repair/replacement cost capture to warranty claim records and displays the recorded cost in claim history.
- Added a dashboard total for logged warranty repair costs. This is a partial cost view only: it includes entered warranty-claim costs and is not a complete maintenance expense ledger.
- Existing maintenance schedules, technician assignment, completion checklists, maintenance reports, warranty claims, serialized assets and customer follow-ups are retained.
- All records remain locally stored; no customer messages, reminders, manufacturer warranty checks or live equipment connections are sent or performed automatically.


## Build 0.11.87 – Project Labor Cost & Profitability Integration

- Added manual employee attendance and timesheet entry under Employee / Team Management, with date, employee, project, optional work order, attendance status, hours and notes.
- Timesheet entries snapshot the employee's hourly rate and calculate an estimated labor cost at the time the entry is saved.
- Integrated project-linked timesheet labor estimates into the project cost summary and overall finance dashboard.
- Timesheet entries without a project are included in unallocated overhead.
- Finance dashboard now distinguishes payroll labor from timesheet-based labor estimates.
- Important: avoid recording the same labor in both timesheets and payroll / expenses, otherwise labor may be double-counted. Timesheet cost is an estimate based on the saved hourly rate, not a verified payroll liability or cash payment.
- All records remain local. No GPS, biometric time clock, automatic attendance, or external payroll sync is included.


## Build 0.11.88 — Project Operations & Management Dashboard

- Consolidated project portfolio view with project status, assigned project manager, installation milestone completion, linked work orders, and rule-based delivery risk indicators.
- Optional project manager/owner name assignment is stored on the existing project record; no existing project records are reset.
- Project financial comparison uses saved quotation totals as a clearly labeled budget proxy, compared with recorded project costs and linked timesheet labor estimates.
- Material cost shown in the dashboard is based on saved material reconciliation records; no unrecorded material purchases or quantities are treated as costs.
- Per-project printable operations report includes work-order schedules, milestone completion, financial snapshot, and overdue active work orders.
- Risk rules flag overdue active work orders, technician schedule conflicts, projects without work orders, and closed work orders with incomplete milestones.
- No automatic project status changes, predictive schedule engine, notifications, external PM integrations, or accounting certification.
- Service-worker cache updated to v205.

Financial caution: quotation value is not necessarily an approved internal budget. Recorded costs depend on accurate project links and may omit unrecorded purchases or duplicated labor entries. Timesheet labor is an estimate based on saved hourly rates.


## Build 0.11.89 — Document Governance & Expiry Control

- Extended customer/project document uploads with an optional expiry / renewal date.
- Added a document governance dashboard for expired documents, documents due within 30/60 days, review/approval backlog, and records with no expiry date.
- Added an expiry/renewal status label to customer/project document records.
- Expiry watchlist excludes archived and superseded records; records without dates are counted separately and are not treated as valid.
- Existing document revision history, reviewer/status workflow, attachments, search and folder filters are retained.
- Expiry dates are user-entered metadata; no automatic external verification, reminder delivery, or manufacturer/authority database lookup is performed.
- Service-worker cache updated to v206.


## Build 0.11.90 — Project Document Automation & Handover Readiness

- Added project-specific required document checklist in the Document Center.
- Standard checklist covers approved/as-built SLD, installed equipment datasheets, manufacturer manuals, commissioning report, warranty references and customer operating/maintenance guide.
- Permits / utility / net-metering records are conditional and may be marked Not Applicable only with a recorded reason.
- Checklist detects matching uploaded project documents by their selected document category.
- A category is satisfied only when at least one matching document is marked Approved. Uploaded but unreviewed items remain pending.
- Project Completion & Handover Gate now blocks readiness when required document categories are missing or unapproved.
- Existing document uploads, revisions, local attachments, expiry tracking and customer delivery register are retained.
- This is a document-presence and review workflow; it does not validate engineering correctness, document authenticity, legal sufficiency or external submission status.
- Service-worker cache updated to v207.


## Build 0.11.91 — Integrated Project Handover & Customer Acceptance

- Connected the project handover package summary to required-document checklist results, customer delivery receipt history, customer acceptance records, completion review and prior package generation history.
- The generated ZIP project record and document manifest now include a snapshot of required-document states, missing categories, pending review categories, customer delivery receipts and latest delivery / acceptance references.
- Added a printable Project Handover Reconciliation Report covering required documents, delivery receipt history, customer acceptance history, commissioning and corrective-action summary.
- Project Completion & Handover Gate now also requires a customer document delivery receipt with an acknowledgement status other than Not Recorded or Receipt Declined / Unavailable.
- Delivery and acceptance remain separate events: ZIP generation does not prove delivery, and delivery acknowledgement does not prove final acceptance.
- No files are sent automatically. The app does not authenticate recipient identity, verify message transmission, validate signatures, or certify engineering/legal compliance.
- Service-worker cache updated to v208.


## Build 0.11.92 — Electrical Test Register & QA Evidence
- Adds a work-order-linked electrical test register for manually entered PV/DC/AC, insulation, grounding, battery and functional test observations.
- Captures measured value, unit, test date, tester, reference/acceptance source, instrument/calibration reference, manually selected result and notes.
- Adds a printable individual electrical test record.
- Records are stored in the existing device-local settings store and are included in the app's normal local data backup.
- This is a recordkeeping tool only: it does not calculate engineering limits, validate instruments or measurements, or certify safety/compliance.
- Existing installation QA checklist, field photo gallery, commissioning records, defect register and handover workflows are retained.
- Service worker cache version: v209.
