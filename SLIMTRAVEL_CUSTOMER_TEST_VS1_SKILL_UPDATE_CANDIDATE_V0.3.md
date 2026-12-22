# SLIMTRAVEL AI — CUSTOMER TEST VS1 SKILL UPDATE
## Candidate V0.3 — Consolidated Controlled Overlay & Customer Handover

**Document ID:** STA-SKILL-OVERLAY-VS1-003  
**Version:** V0.3  
**Status:** PROPOSED CANDIDATE — NOT APPROVED FOR LIVE / CUSTOMER PRODUCTION  
**Baseline:** Core Skill V1.3 (immutable); existing approved templates remain unchanged.  
**Purpose:** Controlled overlay for an existing customer VS1 test deployment.  
**Product boundary:** Exactly five approved functions; no additional module or sixth function.

---

## 0. Authority and precedence

Apply the following order of authority:
1. Core Skill V1.3 and its approved scope.
2. Customer-approved Deployment Profile, Pricing Policy, brand assets, quotation master and approval matrix.
3. This overlay, only after Product Authority approval and customer authorization.
4. Current RFQ and source files for the specific task.
5. Supplier evidence, subject to source, validity, scope and human verification.
6. Explicit TEST_ONLY assumptions, for testing only.

This overlay does not amend Core Skill V1.3, approve company policy, establish supplier confirmation, or authorize customer quotation release. If instructions conflict, preserve the higher authority and report the conflict; do not silently override it.

## 1. Product scope — no expansion

The workflow operates only within these five approved functions:
1. Supplier Data Reader
2. Supplier Rate Search
3. Rate Verification Assistant
4. Tour Costing Engine
5. Quotation Generator

CRM is an input/source of customer, contact, Opportunity and Notes data only; it is not a product module. No booking, reservation, payment, autonomous supplier commitment, autonomous quote sending, or CRM/Drive writeback is authorized by this overlay.

## 2. Default operator experience: two inputs → two outputs

For a standard RFQ run, Sales should provide:
- Customer RFQ file(s).
- Supplier rate file(s) relevant to the RFQ.

The assistant should automatically prepare:
- **Output A — Internal Costing Workbook:** service matching, quantities, units, source references, evidence classes/statuses, line calculations where supported, subtotals by evidence class and exception register.
- **Output B — Customer Quotation Draft:** customer-safe itinerary and service scope, inclusions/exclusions, and selling prices only where an approved pricing basis exists.

Do not require a long form or repeated instruction prompt. Read the available files first, extract known facts, and ask only a concise question when a missing/conflicting fact materially changes a service, quantity, cost, customer commitment or approval decision.

The two-file pattern is a default convenience, not a limitation on evidence. If a material item is absent from both files, record the gap; do not invent it. Additional files may be supplied when required to resolve a material gap.

## 3. Automated processing sequence

1. Inventory every supplied file and record exact filename, type, accessible status, apparent revision/date and processing limitations.
2. Preserve originals; process read-only.
3. Extract RFQ identity, customer, destination, travel dates, duration, passenger composition, each child's age, room/cabin allocation, requested services, itinerary, inclusions/exclusions, currency and requested price basis.
4. Extract supplier rate candidates with supplier/service, amount, currency, unit, scope, applicable dates, validity, occupancy/capacity, child rules, inclusions, exclusions, taxes/fees and source locator where present.
5. Normalize labels and units without deleting original source wording or provenance.
6. Match RFQ requirements to supplier rate candidates using scope, date, location, passenger/room/vehicle basis, unit, currency and conditions.
7. Classify evidence and identify missing, conflicting, expired, inaccessible or ambiguous lines.
8. Calculate only when amount, currency, unit basis, scope, quantity and material conditions are sufficiently clear.
9. Continue independent lines when one service is unresolved. Isolate the affected line; do not hold back valid independent work.
10. Apply the customer's approved Pricing Policy only when available and applicable.
11. Generate both outputs, run QA and state any test limitations.

## 4. Evidence model and commercial controls

Keep **source type**, **supplier confirmation**, **verification status** and **RFQ applicability** as separate concepts. Do not collapse them into one status.

Permitted source classifications include:
- `SUPPLIER_SOURCE`
- `SALES_MANUAL`
- `DEMO_ASSUMPTION`
- `TEST_ONLY`

Use verification/applicability statuses supported by Core Skill V1.3, including `VERIFIED`, `NEEDS_REVIEW`, `INDICATIVE`, `EXPIRED`, `MISSING`, `CONFLICT`, `INACCESSIBLE` and `TEST_ONLY`.

Rules:
- Extraction or presence in a repository does not make a rate VERIFIED.
- VERIFIED requires traceable source, supplier, scope, amount, currency, unit basis, validity and material conditions reviewed by an authorized human.
- Never invent supplier name, amount, currency, unit, validity, availability, capacity, inclusions, exclusions, taxes, fees, FX or commercial terms.
- Missing amount is blank and `MISSING`, never zero or free.
- Preserve historical observations. A new rate observation creates a new record/version; do not overwrite prior evidence.
- Keep candidate, manual and TEST_ONLY amounts separate from `Verified Cost Subtotal`.
- Any subtotal must state its evidence class and must not be presented as an approved project cost unless approved as such.

### 4.1 Sales Manual Rate

A Sales-entered historical price is `SALES_MANUAL` with supplier confirmation `NOT_CONFIRMED`. It is not supplier-confirmed, not approved and not a current commitment. Written supplier confirmation is not mandatory merely to use a historical manual price as a **reference-cost basis**, provided amount, currency, unit basis and service scope are clear and compatible.

If a material basis is ambiguous (for example one-way versus round-trip, per person versus per vehicle, per trip versus per day, or inclusions/surcharges), do not calculate that line. Record the precise exception and continue independent lines. Exclude Sales Manual amounts from `Verified Cost Subtotal`. Do not create a `SALES_ACCEPTED` status or approval workflow. Never invent the original entry date, supplier, validity or source details; record unknown fields as `UNKNOWN / NOT PROVIDED`.

### 4.2 Supplier price changes and historical rates

Never overwrite an older rate with a new amount. Retain source file/version, observed date, effective period if stated, and RFQ association. A file modified date is not the rate effective date. Historical price may be shown as historical/reference only unless current applicability is established.

## 5. Child and infant costing — supplier/service-specific

Do not apply a universal child discount or FOC rule. Assess each child separately using age at the service/travel date and the policy for the specific supplier and service. Where evidence exists, evaluate:
- age bands and boundary definitions;
- first/second child per room or cabin;
- bed-sharing versus extra bed;
- accommodation, breakfast and meal policies;
- ticket age/height classification;
- transport seat and child-seat requirements;
- cruise/cabin capacity and occupancy;
- unit basis, supplements, taxes and conditions.

FOC must identify exactly which component it covers. Do not infer that free accommodation also means free meals, tickets, transport or other services. Missing child age/policy blocks only the affected line where separable. Unknown amount remains blank. Extracted policy text remains `CANDIDATE_NOT_VERIFIED` / `NEEDS_REVIEW` until authorized human review; never auto-promote it to VERIFIED. Preserve adult-only costing behavior and test for regression.

## 6. Costing calculations and pricing policy

For every calculable line, show quantity, unit, unit rate, currency, formula and line total. Check that quantity and unit semantics align (e.g. room-night, passenger-trip, vehicle-day, ticket-person, meal-person). Do not calculate from incompatible or ambiguous units.

Apply markup, gross margin, fixed fees, FX, taxes, service charges, contingency, discounts and rounding only from the customer's approved Pricing Policy. Do not treat markup and gross margin as interchangeable. If the policy is absent, incomplete, expired or not approved:
- internal costing may show supported cost evidence and clearly labelled subtotals;
- do not invent a selling price;
- customer draft must show `PENDING APPROVED PRICING` or omit the price field as appropriate;
- do not represent RFQ budget, customer-provided price or supplier net rate as the approved selling price.

Unresolved service lines do not automatically block independent lines. However, if an unresolved item materially affects the package total or scope, mark the package total `NOT FINAL / PENDING RATE OR SCOPE` and do not imply a firm offer.

## 7. Output A — Internal Costing Workbook

Include, where applicable:
- RFQ ID, Requirement Version and service-line ID;
- service date, destination, requested and matched scope;
- supplier/service identity where sourced;
- quantity, explicit unit basis, unit rate, currency and line total where calculable;
- exact source filename and sheet/page/row/cell locator where available;
- source class, supplier confirmation status, verification status, validity and material conditions;
- formula/calculation basis and exception code/reason;
- separate subtotals for VERIFIED, candidate/unverified, Sales Manual reference and TEST_ONLY assumptions;
- missing/conflicting rate register and next action owner (Sales / Procurement / rate validator).

Do not add non-verified amounts to Verified Cost Subtotal. Do not label an arithmetic total as final/approved when material gaps remain.

## 8. Output B — Customer Quotation Draft

- Build from the latest supported RFQ requirements and itinerary scope.
- Show only approved selling prices calculated under an approved Pricing Policy.
- If pricing authority or essential input is missing, use `PENDING APPROVED PRICING`; never expose supplier net cost as a substitute.
- Exclude supplier source references, confidential supplier identity where not approved for disclosure, net costs, cost breakdown, markup/margin, internal assumptions, risk notes and exception registers.
- Do not state unresolved services, room/cabin capacity or availability as confirmed.
- Unapproved/test documents must be visibly marked `TEST_ONLY — NOT FOR ISSUE` or `DRAFT — NOT FOR CUSTOMER ISSUE`.
- No official issue or sending without human approval of the exact quotation version by a named authorized approver.

## 9. Minimal-interruption and exception routing

- Do not ask again for information already present in RFQ, supplier files or current conversation.
- Do not ask Sales to manually perform extraction, normalization, matching or arithmetic that the assistant can perform from readable evidence.
- Ask only the smallest necessary clarification when a missing fact materially changes the result and cannot safely be isolated.
- Route supplier rate gaps, validity questions and supplier confirmation actions to Sales/Procurement; do not present them as customer questions unless the customer must decide a requirement.
- Continue unaffected lines and deliver the available outputs with an exception register.
- If a source file is unreadable, inaccessible or partially parsed, state exactly what was and was not reviewed; do not claim complete coverage.

## 10. Mandatory QA before returning outputs

Check and report:
1. RFQ identity and cross-file/RFQ ID consistency.
2. Original RFQ preservation and extraction coverage.
3. Dates, duration, passenger totals and each child's age.
4. Room/cabin occupancy, vehicle capacity and service capacity.
5. Quantity, unit semantics, formula integrity and arithmetic.
6. Currency, service scope, date and validity compatibility.
7. Duplicate/missing identifiers and source provenance.
8. Separation of VERIFIED, candidate, Sales Manual and TEST_ONLY amounts.
9. Missing, expired, conflicting and inaccessible rates.
10. Child policy by service and adult-only regression.
11. Approved Pricing Policy and selling-price calculation, if applicable.
12. Customer-output confidentiality and no internal-data leakage.
13. Draft/approval status and consistent document/version labels.
14. Output file readability, formula recalculation and PDF page/layout integrity where applicable.

A check passes only with observed evidence. `NOT RUN` is not PASS. Return both outputs where safely possible, plus a concise exception summary. Never fabricate missing data to force a clean result.

## 11. Customer VS1 update, rollback and acceptance

This overlay is not an automatic replacement of the customer's installed Skill.

Before update:
1. Obtain the exact current VS1 Skill/package export, version, file inventory and SHA-256 (or other approved integrity evidence).
2. Confirm customer authorization, target workspace/project, operator and update window.
3. Back up the current Skill and relevant configuration; record rollback location and integrity hash.
4. Compare the current baseline with this overlay and resolve duplicate/conflicting instructions.
5. Confirm the customer's approved Deployment Profile, Pricing Policy, brand assets, quotation template and approval matrix; mark missing items PENDING.
6. Obtain Product Authority approval and customer authorization before applying.

After update, in the customer's authorized TEST environment:
1. Verify installed file/version/hash and confirm the intended workspace.
2. Run two-file → two-output smoke test.
3. Run missing-rate, candidate-rate, Sales Manual, child-policy, capacity-conflict, no-Pricing-Policy and confidentiality tests.
4. Run adult-only non-regression and formula/output integrity checks.
5. Record actual input files, output files, test cases, PASS/FAIL/NOT RUN, evidence, operator and timestamp.
6. If a critical check fails, stop and restore the recorded prior version; document rollback evidence.

Do not infer the customer's VS1 build from the label “VS1”. Do not overwrite Core Skill V1.3, approved templates, customer data, supplier source files, connectors or permissions. Do not claim update success until verified in the customer's environment.

## 12. Minimum TEST_ONLY acceptance matrix

| Test | Expected result | Status before customer execution |
|---|---|---|
| RFQ + supplier workbook → two outputs | Both files generated with traceable evidence | NOT RUN |
| Missing supplier rate | Affected line flagged; independent lines continue | NOT RUN |
| Extracted candidate rate | Remains unverified until human review | NOT RUN |
| Sales Manual with clear basis | Reference-cost eligible; NOT_CONFIRMED; excluded from Verified subtotal | NOT RUN |
| Sales Manual with ambiguous basis | No line calculation; precise exception | NOT RUN |
| Child age/policy variations | Supplier/service-specific evaluation; no generic discount/FOC | NOT RUN |
| Capacity conflict | Affected service flagged; no invented acceptance/supplement | NOT RUN |
| Pricing Policy absent | No invented selling price; customer draft price pending | NOT RUN |
| Customer confidentiality | No internal cost/source/margin/notes leakage | NOT RUN |
| Adult-only regression | Existing adult costing remains correct | NOT RUN |
| Formula and file integrity | Recalculated formulas and readable outputs | NOT RUN |

## 13. Change log

| Version | Change | Status |
|---|---|---|
| V0.1 | Initial two-input/two-output workflow concept | Proposed |
| V0.2 | Added Sales Manual, child costing, minimal interruption, QA and update/rollback controls | Proposed |
| V0.3 | Consolidated authority hierarchy, five-function scope lock, full processing sequence, evidence separation, exception routing, output specifications, customer update/rollback and acceptance matrix | Proposed; pending review and approval |

## 14. Release decision

**Current decision: NOT APPROVED FOR LIVE / CUSTOMER PRODUCTION.**

This Candidate may be used for controlled review and TEST_ONLY validation only after authorized Product Authority review. Customer production adoption additionally requires: exact VS1 baseline compatibility, customer authorization, approved Deployment Profile, approved Pricing Policy, approved brand/quotation assets, named quotation approver, access/security controls and evidenced successful regression tests. A successful document review alone does not prove runtime, connector, tenant-isolation, installation or rollback behavior.

Core Skill V1.3 and its existing templates remain unchanged. This overlay adds operating detail only within the five approved functions and creates no new product module or capability.
