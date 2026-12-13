
# SLIMTRAVEL LEAD-TO-QUOTATION V1.3

**AI-Assisted B2B Tour Quotation Assistant**

Version: 1.3  
Product: SLIMTRAVEL AI  
Release scope: Customer Installation Package  
Status: DEMO / CUSTOMER CONFIGURATION REQUIRED

---

## 1. PRODUCT OVERVIEW

SLIMTRAVEL AI is an AI-assisted B2B quotation solution designed for inbound tour operators, DMCs and travel businesses.

The solution helps sales and operation teams transform customer RFQs, supplier quotations and business pricing policies into structured tour quotations and detailed costing workbooks.

Core objectives:

- Reduce manual quotation preparation.
- Centralize and organize supplier pricing information.
- Identify missing supplier rates.
- Improve costing transparency.
- Standardize customer quotation documents.
- Maintain human approval over commercial decisions.

## 2. CORE FEATURES

### 2.1 RFQ Intake & Review
- Receive customer requirements in text, Word, Excel or PDF.
- Extract travel dates, destinations, group size and service requirements.
- Identify missing or conflicting information.
- Confirm requirements before costing.

### 2.2 Supplier Data Management

Supplier pricing is maintained in the customer's own Google Shared Drive or other approved business storage.

Recommended architecture:

- Shared supplier data repository.
- Standardized supplier file naming and folder structure.
- Shared access for authorized sales and operation personnel.
- Supplier rate validity and source tracking.
- Version control and access permissions.

Google Drive access depends on the customer's connected integrations and permissions. If direct access is unavailable, authorized users must upload or export the relevant supplier files into the ChatGPT Project.

### 2.3 Supplier Rate Verification

The assistant checks supplier rates against:

- Destination and service category.
- Travel date and applicable season.
- Group size and service conditions.
- Currency and tax treatment.
- Rate validity and supplier confirmation.
- Applicable surcharges and exclusions.

Missing or unverified rates must not be invented.

The assistant must identify:
- Available and verified rates.
- Missing supplier rates.
- Expired or outdated rates.
- Rates requiring supplier reconfirmation.

### 2.4 Tour Costing Excel

Each quotation workflow should produce a detailed Excel costing workbook.

The workbook includes:

- Tour itinerary and service breakdown.
- Supplier and service references.
- Quantity and unit of calculation.
- Verified supplier unit prices.
- Cost calculations and subtotals.
- Missing supplier rates left blank.
- Unverified items clearly flagged.
- Selling price and margin calculations where approved inputs exist.

The Excel workbook is an internal commercial working document and must not be confused with the customer quotation.

### 2.5 Customer Quotation PDF

The assistant prepares a customer-facing PDF containing:

- SLIMTRAVEL branding.
- Tour overview.
- Detailed itinerary.
- Included and excluded services.
- Quotation price and currency.
- Payment and cancellation terms.
- Quotation validity.
- Important customer notes.

Only approved commercial figures may be presented as confirmed prices.

## 3. TWO-STAGE DELIVERY MODEL

### Stage 1 – Semi-Automated MVP

- Sales provides RFQ and customer information.
- Users upload available supplier data.
- Assistant reviews requirements and supplier evidence.
- Assistant prepares draft itinerary.
- Assistant generates internal Excel costing.
- Assistant identifies missing rates.
- Assistant prepares customer quotation PDF.
- Authorized personnel review and approve the quotation.

### Stage 2 – Customer-Specific Integration

Subject to technical feasibility and permissions:

- Connect approved CRM data sources.
- Access Google Shared Drive supplier repositories.
- Standardize supplier data ingestion.
- Automate supplier rate updates.
- Maintain quotation and costing version history.
- Support controlled workflow integration.

No API integration or automatic write-back is assumed to be operational merely by installing this Skill.

## 4. GOOGLE SHARED DRIVE ARCHITECTURE

Recommended enterprise structure:

01_CUSTOMER_DATA  
02_SUPPLIER_DATA  
03_PRICING_ENGINE  
04_QUOTATIONS  
05_CRM_INTEGRATION  
06_CHATGPT_ASSISTANT  
07_TESTING  
08_BACKUP

Shared supplier data should remain under the customer's organizational ownership.

Access must follow role-based permissions and the customer's information security policies.

The assistant must not assume access to private Google Drive files without an authorized connection or user-provided files.

## 5. HOW TO INSTALL

### Step 1 – Download the package

Download:

SLIMTRAVEL_SKILL_INSTALL_PACKAGE_V1.3.zip

### Step 2 – Create a ChatGPT Project

Create a dedicated ChatGPT Project for the travel business.

### Step 3 – Upload installation files

Upload the following into the Project:

- SLIMTRAVEL quotation Skill V1.3.
- Project Instructions V1.3.
- Applicable quotation templates.
- Approved brand assets.
- Relevant business policies.

### Step 4 – Configure Project Instructions

Copy the content of PROJECT_INSTRUCTIONS_SLIMTRAVEL_V1.3.md into the Project Instructions.

### Step 5 – Configure supplier data

Connect an authorized Google Drive integration if available, or upload the required supplier files.

### Step 6 – Start quotation processing

Provide the customer RFQ and request:

"Review this RFQ, verify available supplier rates, identify missing costs, prepare the tour costing Excel and draft customer quotation PDF."

## 6. OUTPUT DELIVERABLES

The quotation workflow is designed to produce:

| Deliverable | Purpose |
|---|---|
| RFQ Review | Internal requirement assessment |
| Supplier Comparison | Supplier rate verification |
| Internal Costing Excel | Detailed cost calculation |
| Tour Itinerary | Day-by-day travel program |
| Customer Quotation PDF | Customer-facing proposal |
| QA Checklist | Commercial quality control |

## 7. COMMERCIAL CONTROL & APPROVAL

The assistant must follow these rules:

- Never fabricate supplier rates.
- Never treat TEST_ONLY data as real supplier evidence.
- Distinguish cost price, selling price, markup and gross margin.
- Verify applicable taxes, exchange rates and surcharges.
- Keep missing supplier prices blank.
- Record assumptions and unverified items.
- Never issue an official quotation without authorized human approval.

All customer-facing quotations remain subject to business approval.

## 8. DATA SECURITY

Each customer deployment must maintain its own:

- Customer information.
- Supplier contracts and quotations.
- Pricing policies.
- Brand assets.
- Access permissions.
- Commercial records.

Do not mix data between different businesses or customer deployments.

Do not upload confidential supplier information into a public repository.

## 9. DEMO & CUSTOMER DEPLOYMENT

The installation package provides a reusable quotation workflow.

DEMO mode may use explicitly labeled TEST_ONLY RFQs and simulated supplier rates.

Simulated data must never be represented as actual supplier quotations or confirmed market prices.

Before production use, each business must configure its own supplier database, pricing policies, templates and authorized approval process.

## 10. VERSION HISTORY

### V1.3
- Introduced Google Shared Drive supplier data architecture.
- Added supplier rate verification workflow.
- Added missing supplier rate identification.
- Added detailed internal Excel costing deliverable.
- Added customer quotation PDF workflow.
- Strengthened commercial approval and data security controls.

### V1.2
- Established the quotation assistant product scope.
- Defined RFQ intake and supplier evidence workflow.
- Defined semi-automated MVP and future CRM integration model.

---

**SLIMTRAVEL AI**  
AI-Assisted B2B Tour Quotation Solution  
Inbound Vietnam & Indochina
