# GHL Custom Fields Setup

The pipeline stores extracted data in GoHighLevel custom fields. You need to create these fields in your GHL location before the pipeline can populate them.

---

## How to Create Custom Fields

1. Go to **Settings** > **Custom Fields** in your GHL location
2. Click **Add Custom Field** for each field below
3. Set the **Field Name** and **Field Type** exactly as shown
4. After creating all fields, let us know you're done — we'll handle the rest

---

## Fields to Create

### Business Information

| # | Field Name | Field Type |
|---|-----------|-----------|
| 1 | EIN | Single Line |
| 2 | DBA | Single Line |
| 3 | Business Start Date | Single Line |
| 4 | State of Incorporation | Single Line |
| 5 | Industry | Single Line |
| 6 | Business Phone | Phone |

### Owner 2 (Second Owner/Partner)

| # | Field Name | Field Type |
|---|-----------|-----------|
| 7 | Owner 2 Name | Single Line |
| 8 | Owner 2 Phone | Phone |

### Financial Information

| # | Field Name | Field Type |
|---|-----------|-----------|
| 9 | Monthly Revenue | Single Line |
| 10 | Avg Daily Balance | Single Line |
| 11 | True Revenue Avg 3mo | Single Line |

### Credit Information

| # | Field Name | Field Type |
|---|-----------|-----------|
| 12 | FICO Owner 1 | Single Line |
| 13 | FICO Owner 2 | Single Line |

### Statement Numbers

| # | Field Name | Field Type |
|---|-----------|-----------|
| 14 | Statement Number | Single Line |

### Owner 1 Home Address

| # | Field Name | Field Type |
|---|-----------|-----------|
| 15 | Owner 1 Address | Single Line |
| 16 | Owner 1 City | Single Line |
| 17 | Owner 1 State | Single Line |
| 18 | Owner 1 Zip | Single Line |

### Pipeline Metadata

| # | Field Name | Field Type |
|---|-----------|-----------|
| 19 | Batch Date | Single Line |

### Source Documents

| # | Field Name | Field Type |
|---|-----------|-----------|
| 20 | Source Documents | **File Upload** |

> **Important:** The Source Documents field MUST be **File Upload** type. Only credit scrub images are attached here — other document types are extracted but not uploaded.

**Total: 20 custom fields**

---

## After Creating Fields

Once you've created all 20 fields, just let us know — we'll pull the field IDs on our end and configure the pipeline for your location. No extra steps needed from you.

---

## Auto-Generated Tags

These are added automatically — no custom field setup needed:

| Tag | When Applied |
|-----|-------------|
| `telegram-lead` | Every contact from the pipeline |
| `doc-credit_scrub` | Credit scrub document detected |
| `doc-mca_application` | MCA application detected |
| `doc-bank_statement` | Bank statement detected |
| `doc-credit_report` | Credit report detected |
| `existing-mca` | Lead has existing MCA positions |
| `high-revenue` | Monthly revenue >= $50,000 |
| `fico-700+` | Owner FICO score 700+ |
| `fico-sub550` | Owner FICO score below 550 |
