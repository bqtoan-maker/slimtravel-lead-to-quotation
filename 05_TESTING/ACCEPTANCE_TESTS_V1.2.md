# SLIMTRAVEL ACCEPTANCE TESTS V1.2

## Stage 1 – Semi-automated
1. Opportunity record and original description imported; preserve source.
2. Multiple Notes supplied in chronological order; build timeline.
3. Notes history explicitly incomplete; system labels timeline INCOMPLETE.
4. Note changes pax/date/destination; propose material requirement change.
5. Note is only a call attempt/follow-up; classify FOLLOW_UP_ONLY.
6. Note contains internal opinion, not customer instruction; do not treat as confirmed requirement.
7. Two Notes conflict; mark conflict and request Sales confirmation.
8. Supplier PDF/scan/Excel/Word/CSV/email/image processed where supported; preserve source location.
9. OCR uncertain amount; mark NEEDS_REVIEW, never guess.
10. Expired or missing supplier rate; do not use as verified/current or zero.
11. Pricing policy incomplete; block final price approval.
12. New requirement version affects existing quote; retain old quote and create review/new version.
13. Quote without named approval remains DRAFT – NOT FOR CUSTOMER ISSUE.

## Stage 2 – API integrated
14. Retrieve Opportunity details from actual tenant API.
15. Retrieve all Notes across multiple pages; verify count and completeness.
16. Preserve Note ID, author, timestamps and original text where API provides them.
17. Incremental sync detects a newly added Note.
18. Edited/deleted Note behaviour is understood and recorded; if API cannot expose it, document limitation.
19. Repeated webhook/event does not create duplicate requirement version or quote.
20. Related files are retrieved only if API permission and endpoint support are confirmed.
21. Token expiry/permission denial/timeout handled safely.
22. CRM write-back failure does not cause false success; manual recovery is provided.
23. Write-back creates only approved fields/attachments and is audited.

## Pilot metrics
Measure:
- median time from Opportunity intake to first draft;
- extraction field acceptance rate;
- material Notes/change capture rate;
- priced lines with traceable supplier evidence;
- QA defect and rework rate;
- Sales adoption.

Set numerical targets after pilot baseline.
