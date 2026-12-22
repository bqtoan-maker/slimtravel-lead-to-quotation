# CUSTOMER VS1 — SKILL UPDATE CHECKLIST V0.3

**Status:** PRE-INSTALLATION CONTROL — NOT CUSTOMER ACCEPTANCE

## A. Source and authority gate
- [ ] Obtain exact current customer VS1 Skill/package export.
- [ ] Record current version, file list, SHA-256 and configuration snapshot.
- [ ] Confirm target customer/workspace/project and update authorization.
- [ ] Confirm Core Skill V1.3 baseline remains unchanged.
- [ ] Confirm the five-function scope; no extra module or feature.
- [ ] Review Candidate V0.3 against the current VS1 baseline for conflicts.

## B. Customer deployment readiness
- [ ] Legal entity/company identity verified.
- [ ] Deployment owner and user roles confirmed.
- [ ] Official logo, brand guideline and quotation master approved.
- [ ] Pricing Policy completed and approved (markup/margin, FX, tax, fees, rounding, discounts).
- [ ] Quote validity, payment, cancellation and amendment terms approved.
- [ ] Child/infant policy sources and review authority defined.
- [ ] Named person authorized to approve the exact quotation version.
- [ ] Data access, storage, retention and permissions confirmed.

If any item required for a commercial quotation is missing, remain in TEST / DRAFT ONLY. Do not fabricate a policy or brand asset.

## C. Backup and installation control
- [ ] Backup current Skill/package and relevant configuration.
- [ ] Verify backup integrity and rollback availability.
- [ ] Product Authority approval recorded.
- [ ] Customer authorization recorded.
- [ ] Apply only the approved overlay/package to the authorized test target.
- [ ] Record installed version, files, hash, operator and timestamp.

## D. Post-update TEST_ONLY acceptance
- [ ] RFQ + supplier rate file(s) produce internal costing workbook.
- [ ] Same inputs produce customer quotation draft.
- [ ] Missing rate is flagged; independent lines continue.
- [ ] Candidate source rates are not auto-promoted to VERIFIED.
- [ ] Sales Manual clear-basis reference is handled as SALES_MANUAL / NOT_CONFIRMED.
- [ ] Ambiguous Sales Manual basis is not calculated.
- [ ] Child rules are evaluated per supplier/service; no generic discount/FOC.
- [ ] Room/cabin/vehicle capacity conflict is isolated and flagged.
- [ ] Missing Pricing Policy prevents invented selling price.
- [ ] Customer output contains no internal cost, supplier source, margin or internal notes.
- [ ] Adult-only costing regression passes.
- [ ] Formula recalculation, file readability and PDF layout checks pass where applicable.

Record each result as PASS / FAIL / NOT RUN and attach evidence. NOT RUN is not PASS.

## E. Release decision
- [ ] All critical tests pass with evidence.
- [ ] No open critical issue affecting customer data, cost correctness or quotation confidentiality.
- [ ] Human approval recorded for exact version.
- [ ] Customer explicitly accepts the tested version.

**If any gate is incomplete:** Candidate remains TEST_ONLY / NOT APPROVED FOR LIVE. Do not label customer production-ready.
