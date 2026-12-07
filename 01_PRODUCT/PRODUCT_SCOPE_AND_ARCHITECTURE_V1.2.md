# SLIMTRAVEL PRODUCT SCOPE & ARCHITECTURE V1.2
Status: Final design baseline for current scope
Product: SlimTravel AI – Lead-to-Quotation for SlimCRM users

## 1. Product definition
SlimTravel AI supports Sales teams at businesses already using SlimCRM. It closes the workflow gap between a CRM Opportunity and a supplier-evidence-based customer quotation.

SlimCRM remains the system of record for:
- customer/contact information;
- Opportunity identity and status;
- original requirement/description;
- Notes entered by Sales during follow-up;
- related files and activity history, where available through the tenant/API.

SlimTravel is responsible for:
- reading and consolidating Opportunity requirements;
- interpreting changes recorded by Sales;
- extracting and validating supplier rates from heterogeneous documents;
- matching services;
- calculating cost and selling price using company policy;
- producing, checking and versioning quotations.

SlimTravel is not a replacement CRM, booking engine, payment system, supplier marketplace or tour operations platform.

## 2. Core business problem
Leads and Opportunities are already collected in SlimCRM, but Sales lacks a fast, structured quotation workflow. Supplier prices are distributed across PDF, scanned PDF, Excel, Word, CSV, email and image files. Sales must manually find rates, interpret customer changes, compare services, calculate prices and rebuild quotations.

## 3. Stage 1 – Semi-automated MVP
### Input
- Opportunity information exported/copied from SlimCRM;
- original requirement/description;
- available Notes and follow-up records exported/copied by Sales;
- related RFQ/customer files;
- supplier quotations and rate sheets;
- approved company pricing policy, quotation format and brand assets.

### Workflow
1. Sales selects an Opportunity and provides its current information.
2. SlimTravel creates an Opportunity Intake Record.
3. Sales supplies original requirement and available chronological Notes.
4. SlimTravel classifies each note: requirement change, clarification, commercial discussion, follow-up/no requirement impact, or unclear.
5. SlimTravel builds a Requirement Timeline and current Requirement Profile.
6. Sales confirms material ambiguities and conflicts.
7. SlimTravel extracts supplier data and marks extracted values NEEDS_REVIEW.
8. Human validates material supplier rates and conditions.
9. SlimTravel matches services, calculates costing and creates quotation draft.
10. QA and named human approval.
11. Sales manually updates the Opportunity in SlimCRM.

### Stage 1 exclusions
- No direct API sync.
- No autonomous sending of customer quotations.
- No booking, availability reservation, payment or supplier confirmation.
- No silent inference of missing supplier rates, taxes, FX or terms.
- No assumption that an incomplete set of Notes represents the complete Opportunity history.

## 4. Stage 2 – API-integrated deployment
### Intended API read scope
Retrieve the Opportunity record and the relevant data visible in the SlimCRM Opportunity interface, subject to actual API support and authorization:
- Opportunity ID/name/status/stage/source/owner/created date/expected close date/estimated value and other available fields;
- contact details and company;
- original description/requirement and source information;
- all Notes associated with the Opportunity, including note ID, content, creator and timestamps where available;
- related files/attachments and activity/journal data where supported.

### Integration workflow
1. User selects or opens an Opportunity in SlimCRM or starts a quotation action from the authorized workflow.
2. SlimTravel Integration Adapter retrieves the Opportunity and associated Notes/files.
3. Adapter handles pagination and retrieves all available records, not merely the latest note.
4. SlimTravel stores an immutable sync snapshot and source metadata.
5. Change Intelligence compares the new snapshot with the previous one.
6. Requirement Version Control creates a new version only when a material requirement change is confirmed.
7. Supplier Evidence, Pricing and Quotation modules produce a new draft when needed.
8. After named human approval, SlimTravel may write back quotation reference, status, amount, version and file/link if those specific write APIs are confirmed and authorized.
9. Every sync and write-back has an auditable result.

## 5. Opportunity Change Intelligence
### Note classification
Every Note is classified as one of:
- REQUIREMENT_CHANGE: changes dates, destination, duration, pax, rooming, hotel category, transport, guide, meals, activities, inclusions, budget or other priced scope;
- REQUIREMENT_CLARIFICATION: explains or resolves an ambiguity without necessarily changing scope;
- COMMERCIAL_CHANGE: changes budget, currency, payment or commercial expectations;
- FOLLOW_UP_ONLY: contact attempt/status note with no identified quotation impact;
- INTERNAL_SALES_NOTE: internal context not intended as a customer requirement;
- UNCLEAR_REQUIRES_REVIEW: ambiguous or conflicting content.

Classification is an assistant suggestion, not an authoritative CRM edit. Sales confirms material changes.

### Timeline and traceability
For each Note preserve, where available:
- CRM Opportunity ID;
- Note ID;
- original note text;
- creator/author;
- created and updated timestamps;
- source endpoint/reference;
- sync timestamp;
- classification and confidence;
- affected requirement fields;
- human review/confirmation status.

Never overwrite original Note text. Do not treat the note's creation time as the time a customer made a request unless the note explicitly establishes that fact.

### Requirement versioning
- V01 represents the original requirement snapshot.
- V02+ represent subsequent confirmed material changes.
- Each version stores effective requirement fields, source Notes and confirmation status.
- Non-material follow-up Notes do not automatically create a new requirement version.
- Conflicting or ambiguous Notes create a REVIEW_REQUIRED state, not a guessed current value.
- Every quotation references exactly one Requirement Version and one supplier-evidence/costing snapshot.

## 6. Supplier Data Intelligence
Support intake, where file parsing capability is available, for PDF, scanned PDF, XLS/XLSX, DOC/DOCX, CSV, email content and images.
For each extracted rate capture source filename, supplier, page/sheet/row, service scope, amount, currency, unit basis, validity, conditions, tax/commission status and extraction confidence.
Extracted rates are NEEDS_REVIEW until validated by a human. Conflicting or unreadable values must be shown for review. Missing prices are never zero.

## 7. Pricing and quotation control
Use only the customer's approved Pricing Policy. Display formulas, units, FX source/date and evidence references. Distinguish markup on cost from gross margin on selling price. Customer-facing quotations must not expose internal supplier net rates or margins.

Every quotation version includes:
- Opportunity ID;
- Requirement Version;
- supplier evidence snapshot/version;
- quotation version;
- prepared timestamp and owner;
- QA status;
- named approver and approval timestamp;
- final file/reference.

## 8. Change impact and re-quotation
When a new CRM Note or Opportunity update is detected:
1. classify the update;
2. identify affected requirement fields;
3. compare against the Requirement Version used by the latest quotation;
4. determine affected supplier services and cost lines;
5. mark previous quotation REVIEW_REQUIRED / SUPERSEDED where appropriate;
6. prepare a new draft only after material changes are confirmed;
7. retain prior quotation and its evidence.

A new Note does not automatically invalidate a quotation. The system must assess whether it changes the priced scope or commercial assumptions.

## 9. Security and customer separation
Each customer company has its own workspace, CRM credentials, supplier evidence, pricing policy and quotation records. Apply least privilege. Store API tokens in a secure secret manager, never in prompts or shared files. Do not expose internal cost or another customer's data.

## 10. Success measures
Measure during Stage 1 and pilot:
- median time from complete Opportunity to first quotation draft;
- extraction field acceptance rate;
- proportion of priced lines with traceable supplier evidence;
- missed-change rate in Requirement Timeline;
- quotation QA defect/rework rate;
- Sales adoption and repeat usage.

Set numerical targets only after measuring a baseline.

## 11. Release gates
Stage 1 pilot requires approved pricing policy, templates, source evidence, named approver and passed acceptance tests.

Stage 2 GO requires actual SlimCRM tenant/API verification for Opportunity read, complete Notes retrieval, pagination, attachments/files, timestamps/authorship, change detection, and any intended write-back. Test permissions, token security, retries, duplicate events and failure recovery in a non-production environment.
