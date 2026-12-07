# SLIMCRM API FIELD MAPPING & DISCOVERY V1.2

## Purpose
Confirm the actual API operations and schemas available in each customer's SlimCRM tenant. The Opportunity detail UI screenshot is a discovery reference, not proof of API field names or endpoint behaviour.

## A. Opportunity record
Map actual API fields for:
- Opportunity ID and name
- stage/status
- source
- owner/assigned Sales
- created/updated timestamps
- expected close date
- estimated value
- contact name, role, email, phone
- company/address
- description/original requirement
- source form/URL
- other fields visible in the tenant UI and relevant to quotation

For each field record: API endpoint, JSON path, type, nullability, permission, update semantics and test evidence.

## B. Notes
Verify:
- list all Notes for one Opportunity;
- pagination/cursor and page-size limits;
- stable Note ID;
- original text/content;
- author/creator;
- created timestamp;
- updated timestamp;
- edit/delete visibility or audit history;
- sorting guarantees;
- incremental sync/filter by updated time;
- permission requirements.

Do not assume Notes are complete if the endpoint returns only a latest note, limited page or filtered subset.

## C. Files and other tabs
Verify API availability and permissions for:
- files/attachments, metadata and download URL/content;
- reminders;
- activity/journal/history;
- emails/SMS if relevant and authorized.

Only retrieve data necessary for quotation. Do not ingest unrelated personal or sensitive records.

## D. Integration contract
Define:
- authentication and token expiry/rotation;
- least-privilege access;
- pagination and rate limits;
- retry/backoff and idempotency;
- webhook event payload/signature if used;
- incremental sync strategy;
- source snapshot and audit fields;
- tenant separation;
- secure token storage.

## E. Write-back (optional)
Separately verify APIs for:
- quotation reference/status;
- custom field updates;
- notes/activity creation;
- PDF attachment or secure URL;
- owner/task update if required.

Do not assume write-back is supported merely because read APIs exist. Require customer/vendor confirmation and a successful test.

## F. Evidence record
For each API capability save:
- endpoint and HTTP method;
- request/response sample with personal data redacted;
- tested tenant/environment and date;
- permissions/scopes;
- pagination result;
- error behaviour;
- reviewer and acceptance status.

## G. Stage 2 GO criteria
GO only after Opportunity read, complete Notes retrieval, chronology, attachment behaviour, security, failure recovery and required write-back are demonstrated in a test environment.
