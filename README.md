# SLIMTRAVEL LEAD-TO-QUOTATION V1.2
**Final scope baseline for the current design round**

## Product definition
SlimTravel AI is a quotation assistant for businesses using SlimCRM. SlimCRM remains the source of truth for customer and Opportunity information. SlimTravel reads the Opportunity, original requirement, ongoing Notes and related files (subject to API capability), then converts the current confirmed requirements and supplier evidence into controlled quotation versions.

## Two-stage delivery
- Stage 1 – Semi-automated MVP: Sales exports/copies Opportunity information and uploads available RFQ/supplier files. SlimTravel analyzes and prepares draft quotations. Sales manually updates SlimCRM.
- Stage 2 – API-integrated customer deployment: SlimTravel retrieves Opportunity data and its Notes/change history from SlimCRM API, detects changes, maintains requirement versions and writes back approved quotation references/status/files only where API capabilities and permissions are verified.

## Package contents
1. Product scope and architecture
2. Final Skill instructions
3. Opportunity intake, supplier evidence and pricing templates
4. SlimCRM API discovery and field mapping checklist
5. MVP and integration acceptance tests

## Important
This is a final design/Skill package, not a deployed application or completed SlimCRM API integration. No customer tenant credentials, live supplier rates or customer records are included. Each customer deployment must isolate its own data, files, credentials and pricing rules.
