# Build 0.11.81 — Development Verification

## Feature
Advanced Warehouse & Asset Traceability. The existing serialized equipment register now supports unique internal asset tags in addition to manufacturer serial numbers, with asset tags shown on printable asset records.

## Automated checks
- Main inline JavaScript syntax: passed (`node --check`).
- Additional inline JavaScript syntax: passed (`node --check`).
- Service-worker JavaScript syntax: passed (`node --check`).
- Static feature assertions: passed.
- ZIP integrity: checked after packaging.

## Feature controls verified
- Optional internal asset tag field is available.
- Missing asset tags receive an automatically generated `LRS-ASSET-...` identifier.
- Duplicate asset tags are rejected.
- Duplicate manufacturer serial numbers remain rejected.
- Asset tag is included in the asset register and printable asset card.
- Existing warehouse locations, transfers, issues, returns and material reconciliation functions remain in the source.
- Existing `assets` storage collection is reused; no additional IndexedDB store or schema migration is required.

## Limitations
- No camera-based barcode/QR scanning or QR image generation is included.
- Registering a serialized asset does not change inventory quantity.
- Warranty terms and dates require verification against original supplier/manufacturer documents.
- Physical iPhone Safari testing and full end-to-end QA have not been performed.

This is a Phase 4 development candidate. Phase 5 QA and Phase 6 deployment remain subject to separate CEO authorization.


## Build 0.11.82 – Development checks

- Added Receivables Aging dashboard panel using outstanding quotation balances.
- Aging buckets use elapsed calendar days since quotation date; undated quotations are separated.
- The report does not imply contractual due dates and does not alter payment records.
- Service-worker cache key advanced to v199.
- Automated syntax and package-integrity checks are required before release; physical iPhone and end-to-end business workflow testing remain pending.


## Build 0.11.83 – Development checks

- Added CRM follow-up command center groups: overdue/due today, next 7 days, later, and active leads without a date.
- Added confirmed follow-up completion action with a customer activity-history entry.
- Completion clears only the current next action and follow-up date; prior activity history is retained.
- No messaging or background notification is sent.
- Service-worker cache key advanced to v200.
- Physical iPhone and end-to-end CRM workflow testing remain pending.


## Build 0.11.84 – Development checks

- Added project and period filters for stored monitoring readings.
- Added PV/load/grid import/export summaries and average recorded SOC.
- Added status-entry review count, daily PV energy bars, recent readings table, and printable report.
- Data remains manually entered; no inverter API, remote telemetry, or background polling was added.
- Service-worker cache key advanced to v201.
- Physical iPhone, device-specific layout, and end-to-end testing remain pending.


## Build 0.11.85 – Maintenance & Warranty Management
- [x] Added warranty expiration date bands: expired, 0–30, 31–60 and 61–90 days.
- [x] Added maintenance due within 30 days metric.
- [x] Added optional non-negative PHP repair/replacement cost field to warranty claim records.
- [x] Added repair cost to warranty claim history and dashboard aggregate.
- [x] Preserved existing maintenance schedule, completion, warranty and customer follow-up records and workflows.
- [x] Updated service-worker cache key to v202.
- [ ] Physical iPhone/browser workflow testing remains pending.
- [ ] Phase 5 QA and Phase 6 deployment remain unauthorized; this package is a Phase 4 development build.


## Build 0.11.87 – Project Labor Cost & Profitability Integration
- [x] Added manual attendance / timesheet capture to Employee / Team Management.
- [x] Added optional project and work-order links with mismatch validation.
- [x] Validates hours (0–24) and attendance status constraints.
- [x] Snapshots hourly rate and calculates estimated labor cost.
- [x] Integrates timesheet labor into project cost and overall finance dashboard.
- [x] Includes unallocated timesheet labor in unallocated overhead.
- [x] Documents potential double-counting when the same labor is also recorded in payroll or expenses.
- [x] Updated service-worker cache key to v204.
- [ ] Physical iPhone/browser workflow testing remains pending.
- [ ] Phase 5 QA and Phase 6 deployment remain unauthorized; this package is a Phase 4 development build.


## Build 0.11.88 verification notes
- Added Project Operations Dashboard in the existing Projects module.
- Dashboard summarizes portfolio counts, quotation-value budget proxy, recorded project costs, installation milestone progress, work-order schedule, manager assignment, and rule-based risk flags.
- Added per-project printable operations report.
- Manager assignment is optional and saved on the existing project object.
- Financial comparison includes the existing project profitability cost calculation plus linked timesheet labor estimate. Material costs rely on recorded material reconciliation.
- No external integrations or automatic notifications were introduced.
- Static source syntax and ZIP integrity checks are required before distribution. Physical iPhone validation remains pending; this build remains within Phase 4 development only.


## Build 0.11.89 verification notes
- Added optional expiry/renewal date to customer/project document upload records.
- Added expiry governance counts and watchlist for expired, due within 30/60 days, review backlog, and missing expiry dates.
- Existing document revision history and local IndexedDB attachment storage retained.
- Expiry labels are based on manually entered dates; no background notifications or external validation.
- Static JavaScript syntax and ZIP integrity checks performed. Physical iPhone testing remains pending; Phase 5 QA and Phase 6 deployment remain unauthorized.


## Build 0.11.90 verification notes
- Added project-specific required document checklist with six standard handover categories and one conditional permit/utility category.
- Conditional N/A decision requires a reason and is stored per project.
- Matching uploaded documents are category-based; approval status is required to satisfy a checklist item.
- Project Completion & Handover Gate includes missing/unapproved required document categories as automatic blockers.
- Existing project data and general document attachments are retained; cache version v207.
- Static JavaScript syntax and ZIP integrity checks performed. Physical iPhone testing remains pending. Phase 5 QA and Phase 6 deployment remain unauthorized.


## Build 0.11.91 verification notes
- Integrated required-document checklist, customer delivery receipts, customer acceptance records, completion review and package history into the project handover summary.
- Handover ZIP project record and document manifest include checklist state, missing / pending categories, and customer delivery / acceptance record snapshots.
- Added printable handover reconciliation report.
- Completion gate includes acknowledged customer document delivery as an additional blocker; delivery receipt and final acceptance remain distinct checks.
- Service-worker cache updated to v208.
- Static JavaScript syntax and ZIP integrity checks performed. Physical iPhone testing remains pending. Phase 5 QA and Phase 6 deployment remain unauthorized.


## Build 0.11.92 source checks
- Added electrical test record UI and device-local persistence.
- Added manual result selection and printable test record.
- Added work-order filtering and integration into Installation module render cycle.
- Existing QA checklist, installation photo evidence gallery, commissioning and corrective-action register retained.
- Electrical values and results are user-entered; no pass/fail engineering calculations or compliance certification are performed.
- Service worker cache version updated to v209.
- Physical iPhone interaction testing remains pending. Phase 5 QA and Phase 6 deployment remain unauthorized.
