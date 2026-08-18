# ERPNext Egypt Compliance — ETA Integration

[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Frappe v16](https://img.shields.io/badge/Frappe-v16-green.svg)](https://github.com/frappe/frappe)
[![Version](https://img.shields.io/badge/Version-16.1.168-blue.svg)](https://github.com/muhamed-metwaly/egypt_compliance)

---

## 📑 Table of Contents

1. [Introduction & Overview](#1-introduction--overview)
2. [What is ETA?](#2-what-is-eta)
3. [Key Concepts](#3-key-concepts)
4. [Prerequisites](#4-prerequisites)
5. [Installation & Setup](#5-installation--setup)
6. [Architecture & Components](#6-architecture--components)
7. [Configuration Guide](#7-configuration-guide)
8. [Working with E-Invoices](#8-working-with-e-invoices)
9. [Working with E-Receipts](#9-working-with-e-receipts)
10. [EGS Code Management](#10-egs-code-management)
11. [API Reference](#11-api-reference)
12. [Database Schema](#12-database-schema)
13. [Development Guide](#13-development-guide)
14. [Testing & Debugging](#14-testing--debugging)
15. [Troubleshooting](#15-troubleshooting)
16. [FAQ](#16-faq)
17. [External Sources](#17-external-sources)
18. [Contributing](#18-contributing)
19. [License](#19-license)

---

## 1. Introduction & Overview

### What is this app?

This is a Frappe/ERPNext v16 application that integrates with the Egyptian Tax Authority (ETA) for:
- **Electronic Invoices (e-Invoices)** - B2B transactions
- **Electronic Receipts (e-Receipts)** - B2C transactions
- **Document exchange** between taxpayers
- **Compliance** with Egyptian tax regulations

### Key Features

✅ Submit signed invoices to ETA portal  
✅ Generate electronic receipts for POS  
✅ Fetch EGS product codes from ETA  
✅ Track document status in real-time  
✅ Handle document rejections and cancellations  
✅ Exchange documents with other taxpayers  

### Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│              ERPNext Server (v16.x)                   │
│  ┌──────────────────────────────────────────────┐  │
│  │  ERPNext Egypt Compliance App                 │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ einvoice_schema.py                     │  │  │
│  │  │   → Builds JSON for e-Invoices        │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ ereceipt_schema.py                     │  │  │
│  │  │   → Builds JSON for e-Receipts        │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ eta_connector.py                       │  │  │
│  │  │   → OAuth2 & API calls                 │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ eta_signer.py                          │  │  │
│  │  │   → Desktop signature REST API         │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ main.py                                │  │  │
│  │  │   → Whitelisted API endpoints         │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ utils.py                               │  │  │
│  │  │   → Shared utilities                  │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ pre_validation.py                      │  │  │
│  │  │   → Before-submit hooks               │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ item_hooks.py                          │  │  │
│  │  │   → Item ↔ EGS Code Registry sync     │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ Doctype/ (11 DocTypes)                 │  │  │
│  │  │   → ETA Connector, EGS Registry, etc.  │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────┘  │
│                                                     │
│  ┌──────────────┐    ┌──────────────┐            │
│  │  Desktop     │    │  ETA Portal   │            │
│  │  Signer App  │◄──►│  (Official)   │            │
│  │  (Windows)   │    │  API          │            │
│  └──────────────┘    └──────────────┘            │
└─────────────────────────────────────────────────────┘
```

---

## 2. What is ETA?

### Egyptian Tax Authority e-Invoicing

The ETA is the official system in Egypt for:
- Tax compliance and monitoring
- Digital invoice archiving
- Document exchange between taxpayers
- Preventing tax evasion

### ETA Environments

| Environment | Base URL | Purpose |
|-------------|----------|---------|
| **Pre-Production** | `https://api.preprod.invoicing.eta.gov.eg` | Testing & Development |
| **Production** | `https://api.invoicing.eta.gov.eg` | Live Operations |

### Authentication Method

OAuth2 Client Credentials Grant
- Client ID: Provided by ETA Portal
- Client Secret: Provided by ETA Portal
- Token URL: `/connect/token`
- Token Validity: 1 hour (refresh before expiry)

---

## 3. Key Concepts

### e-Invoice (Electronic Invoice)

- **Purpose:** B2B transactions (Company → Company)
- **Requires:** Digital signature via USB token
- **Document Types:** Invoice, Credit Note, Debit Note, Export Invoice
- **Process:** Sign → Submit → Track Status

### e-Receipt (Electronic Receipt)

- **Purpose:** B2C transactions (Company → Individual)
- **No Signature Required:** Auto-generated UUID
- **Document Types:** 15+ receipt types (Retail, Coffee, Restaurant, etc.)
- **Process:** Submit → Track Status

### EGS Codes (Egyptian Global Standard)

- **Purpose:** Product/service code registry
- **Registration:** Must be registered on ETA Portal before use
- **Format:** `EG-XXXXXXXXXXXXX` (15 characters)
- **GS1 Alternative:** 13-14 digit GS1 codes

### UUID (Universal Unique Identifier)

- **e-Invoice:** Generated by ETA Portal after submission
- **e-Receipt:** Auto-generated SHA256 hash
- **Purpose:** Unique document identifier for tracking

### Document Status Flow

```
Submitted → Valid → [Accepted by receiver]
             ↓
         Invalid → [Rejected by receiver]
             ↓
         Rejected → [Decline or Accept]
             ↓
        Cancelled
```

---

## 4. Prerequisites

### System Requirements

- **Python:** 3.9 or higher
- **Frappe Framework:** v16.x
- **ERPNext:** v16.x
- **PostgreSQL:** 14 or higher
- **Redis:** 6 or higher
- **Node.js:** 16 or higher (for Frappe)

### ETA Portal Requirements

- **Taxpayer Registration:** Valid Egyptian tax ID
- **Company Registration:** On ETA Portal
- **Credentials:** Client ID & Client Secret
- **USB Token:** For e-Invoice signing (ePass2003 or compatible)
- **Desktop Signer App:** Windows application for signing

### Developer Tools

```bash
# Python dependencies
pip install -r requirements.txt

# Required packages
pydantic>=2.0.0
frappe>=16.0.0
erpnext>=16.0.0
requests>=2.28.0
```

---

## 5. Installation & Setup

### Step 1: Install Frappe Bench

```bash
# Clone Frappe Bench
git clone https://github.com/frappe/bench --depth 1 --branch v16 ~/bench
cd ~/bench

# Install Python dependencies
python3 -m venv venv
source venv/bin/activate
pip install -e .

# Install MariaDB, Redis, Node.js
sudo bench setup mariadb
sudo bench setup redis
sudo bench setup node
```

### Step 2: Create New Site

```bash
# Create new Frappe site
bench new-site my-erp --mariadb-root-password=your_password

# Install ERPNext
bench get-app erpnext --branch v16
bench --site my-erp install-app erpnext

# Install Egypt ETA Compliance App
cd ~/bench/apps
git clone https://github.com/muhamed-metwaly/egypt_compliance.git egypt_compliance
cd ~/bench
bench --site my-erp install-app egypt_compliance
```

### Step 3: Register on ETA Portal

1. Visit: https://profile.eta.gov.eg (PreProd)
2. Login with your tax credentials
3. Register your company
4. Get Client ID & Client Secret

### Step 4: Configure ETA Connector in ERPNext

```sql
-- Open Frappe Desk
-- Go to: ERPNext Egypt Compliance → ETA Connector
-- Click: New
```

**Required Fields:**

| Field Name              | Value Example |
|------------------------|------------------|
| **Company**             | My Company Ltd. |
| **Environment**         | Pre-Production |
| **Client ID**           | 1001 |
| **Client Secret**       | YourSecretHere123! |
| **Signature Start Date** | 2023-01-01 |
| **Is Default**          | Checked (if only one) |
| **Enable ETA Validation**| Checked |
| **Enable e-Receipt Validation** | Checked |

### Step 5: Configure Company ETA Details

```sql
-- Go to: Company → ETA Details
```

**Required Fields:**

| Field Name              | Value Example |
|------------------------|------------------|
| **ETA Tax ID**          | 100123456789 |
| **ETA Issuer Type**     | B (Business) / P (Person) / F (Foreign) |
| **ETA Issuer Name**     | My Company Ltd. |
| **Default Activity Code**| 0000 (or registered code) |
| **Default Branch**       | Main Branch |
| **Show Discount on Tax Invoice** | Checked |

### Step 6: Configure Branch ETA Details

```sql
-- Go to: Branch → ETA Details
```

**Required Fields:**

| Field Name      | Value Example |
|----------------|------------------|
| **ETA Branch ID** | 1000 |
| **Branch Address** | Select address with full details |

### Step 7: Configure Item EGS Codes

```sql
-- Go to: Item → [Your Item] → EGS Settings
```

**Options:**
1. **Individual Item:** Set `eta_item_code` on item level
2. **Global Default:** Set in ETA Settings
3. **Inheritance:** From Item Group (deprecated in v16.1.119)

**Valid Formats:**
- EGS: `EG-1001234567890` (15 chars)
- GS1: `6221001234567` (13-14 digits)

### Step 8: Configure Tax Types

```sql
-- Go to: Sales Taxes and Charges Template
-- Add tax lines with ETA types
```

**Required Fields:**

| Field Name          | Value Example |
|--------------------|------------------|
| **Account Head**    | Sales Tax - 14% |
| **ETA Tax Type**    | T1 |
| **ETA Tax Sub Type**| V001 |
| **Disable ETA**     | Unchecked |

---

## 6. Architecture & Components

### Component Overview

This section explains each component in detail.

#### 6.1 einvoice_schema.py (1008 lines)

**Purpose:** Build ETA-compliant JSON for e-Invoices

**Key Functions:**

```python
def get_invoice_asjson(docname: str, as_dict: bool=False):
    """
    Get the Sales Invoice data as JSON for ETA submission.
    
    Args:
        docname: The Sales Invoice document name
        as_dict: If True, returns dict instead of pydantic model
    
    Returns:
        dict or Invoice: The Invoice data formatted for ETA
    
    Example:
        >>> invoice = get_invoice_asjson("INV-001")
        >>> print(invoice['documentType'])
        'I'  # Invoice
    """
```

**Workflow:**
```
1. Fetch Sales Invoice from database
2. Fetch Company data
3. Build Issuer (company info)
4. Build Receiver (customer info)
5. Build Invoice Lines (items)
6. Build Tax Totals
7. Build Signature
8. Validate with Pydantic models
9. Return JSON
```

**Pydantic Models:**
```python
class Invoice(BaseModel):
    """Main invoice structure"""
    issuer: Issuer
    receiver: Receiver
    documentType: str  # I=Invoice, C=Credit Note, D=Debit Note
    documentTypeVersion: str  # 0.9 or 1.0
    dateTimeIssued: str
    taxpayerActivityCode: str
    internalID: str
    invoiceLines: List[InvoiceLine]
    taxTotals: List[TaxTotals]
    signatures: List[Signature]
```

**Validation:**
- Uses Pydantic v2.0 for schema validation
- Field validators for amounts, dates, codes
- Automatic error messages in Arabic/English

#### 6.2 ereceipt_schema.py (772 lines)

**Purpose:** Build ETA-compliant JSON for e-Receipts

**Key Difference from e-Invoices:**
- No signature required
- UUID is auto-generated (SHA256 hash)
- 15+ receipt document types

**Key Functions:**
```python
def get_pos_receipt_asjson(docname, pos_profile=None):
    """
    Get POS Invoice as JSON for e-Receipt submission.
    
    Returns:
        dict: Receipt data with auto-generated UUID
    """
```

**UUID Generation:**
```python
def validate_and_generate_uuid(receipt_data):
    """
    Generate SHA256-based UUID for e-receipts.
    
    Formula: SHA256(canonicalize(receipt without uuid))
    """
    receipt_json = json.dumps(receipt_data, ensure_ascii=False)
    receipt_hash = hashlib.sha256(receipt_json.encode()).hexdigest()
    return receipt_hash[:32]
```

#### 6.3 eta_connector.py (661 lines)

**Purpose:** OAuth2 client and API calls to ETA Portal

**Key Features:**
- OAuth2 token management
- Automatic token refresh
- Retry logic with exponential backoff
- Rate limiting compliance

**Authentication Flow:**
```python
def get_headers(self):
    """
    Get OAuth2 headers with access token.
    
    Token Management:
    - Token expires in 1 hour
    - Auto-refreshes 5 minutes before expiry
    - Handles race conditions
    """
    access_token = self.get_access_token()
    return {
        "Authorization": f"Bearer {access_token}",
        "Content-Type": "application/json"
    }
```

**Key Methods:**

```python
def get_my_egs_codes(self, page_size=100, max_pages=50,
                     status="Approved", active_only=True):
    """
    Fetch taxpayer's own EGS codes from ETA.
    
    Endpoint: GET /codetypes/requests/my
    Returns only codes created by the authenticated taxpayer
    (not the global catalog of all published codes).
    
    Rate Limit: 1 request per 5 seconds (ETA Governance)
    
    Returns:
        dict: {"items": [...], "error": "..."}
    
    Example:
        >>> result = connector.get_my_egs_codes()
        >>> print(f"Fetched {len(result['items'])} codes")
    """
```

**Rate Limiting Implementation:**
```python
# ETA API Governance Requirements
SEARCH_MY_EGS_RATE_LIMIT = 5     # seconds between requests
SEARCH_PUBLISHED_CODES_RATE_LIMIT = 10  # seconds between requests
GET_RECENT_DOCUMENTS_RATE_LIMIT = 0.33  # 3 requests per second
```

#### 6.4 einvoice_submitter.py (165 lines)

**Purpose:** Submit e-Invoices to ETA Portal

**Key Class:**
```python
class EInvoiceSubmitter:
    """Handles submission of e-invoices to ETA portal."""
    
    def submit_documents(self, einvoices):
        """
        Submit multiple signed e-invoices.
        
        Args:
            einvoices: List of invoice dictionaries
        
        Returns:
            dict: Submission response with submissionId
        
        Raises:
            Exception: If submission fails
        """
        url = self.eta_connector.DOCUMENT_SUBMISSION
        headers = self.eta_connector.get_headers()
        data = json.dumps({"documents": einvoices})
        
        response = self.eta_connector.session.post(
            url, headers=headers, data=data, timeout=60
        )
        
        # Validate response
        if not response.ok:
            raise Exception(f"Submission failed: {response.status_code}")
        
        result = response.json()
        if not result.get("submissionId"):
            raise Exception("Invalid response: missing submissionId")
        
        return result
```

**Cancel Document:**
```python
def cancel_document(self, uuid, reason):
    """
    Cancel a submitted document.
    
    Endpoint: PUT /documents/{uuid}/state
    Body: {"status": "cancelled", "reason": "..."}
    """
    url = f"{self.eta_connector.ETA_BASE}/documents/{uuid}/state"
    data = json.dumps({"status": "cancelled", "reason": reason})
    
    response = self.eta_connector.session.put(
        url, headers=self.eta_connector.get_headers(),
        data=data, timeout=60
    )
    
    return {"status_code": response.status_code}
```

#### 6.5 main.py (879 lines)

**Purpose:** Whitelisted API endpoints for Frappe

**Key Endpoints:**

```python
@frappe.whitelist()
def submit_eta_invoice(docname, submission_reason=None):
    """
    Submit signed invoice to ETA portal.
    
    Flow:
    1. Check for existing submissions
    2. Get invoice data
    3. Submit via EInvoiceSubmitter
    4. Update invoice with UUID, hashKey, longId
    5. Create ETA Log
    """
    # Implementation...

@frappe.whitelist()
def fetch_published_egs_codes():
    """
    Fetch taxpayer's own approved EGS codes from ETA portal.
    
    Uses: GET /codetypes/requests/my (returns only codes
          created by the authenticated taxpayer, not the
          global catalog).
    
    Default filters: Status=Approved, Active=true
    Rate Limit: 1 request per 5 seconds
    Fallbacks: active_from defaults to today, gpc_code
               defaults to "N/A" when ETA returns null
    """
    # Implementation...

@frappe.whitelist()
def cancel_eta_invoice(docname, reason):
    """
    Cancel submitted invoice on ETA portal.
    
    Args:
        docname: Sales Invoice name
        reason: Cancellation reason (required)
    """
    # Implementation...
```

**Document Exchange:**
```python
# Incoming documents (from other taxpayers)
@frappe.whitelist()
def fetch_incoming_documents(filters):
    """Fetch documents received from other taxpayers"""

@frappe.whitelist()
def accept_incoming_document(uuid):
    """Accept received document (mark as valid)"""

@frappe.whitelist()
def reject_incoming_document(uuid, reason=""):
    """Reject received document"""

# Outgoing documents (sent to other taxpayers)
@frappe.whitelist()
def fetch_outgoing_documents(filters):
    """Fetch documents sent to other taxpayers"""

@frappe.whitelist()
def cancel_outgoing_document(uuid, internal_id=None, reason=""):
    """Cancel sent document"""
```

#### 6.6 utils.py (403 lines)

**Purpose:** Shared utility functions

**Key Functions:**

```python
def eta_datetime_issued_format(posting_date, seconds):
    """
    Convert Frappe datetime to ETA UTC format.
    
    Input: "2023-01-01 14:30:00" (Egypt time)
    Output: "2023-01-01T12:30:00Z" (UTC)
    
    Timezone: Africa/Cairo (UTC+2/UTC+3)
    """
    date_time = datetime.strptime(
        frappe.utils.add_to_date(posting_date, seconds=seconds),
        "%Y-%m-%d %H:%M:%S"
    )
    
    date_utc = pytz.timezone("Africa/Cairo")\
        .localize(date_time)\
        .astimezone(pytz.utc)\
        .strftime("%Y-%m-%dT%H:%M:%SZ")
    
    return date_utc
```

```python
def eta_round(value: float, decimal: int = 5) -> float:
    """
    Round value per ETA specification.
    
    Maximum: 5 decimal places
    Default: From Sales Invoice Item net_rate precision
    
    ETA Requirement: Maximum 5 decimal places
    """
    precision = min(decimal, 5)
    return round(value, precision)
```

```python
def sanitize_input(value, max_length=None):
    """
    Sanitize user input to prevent injection attacks.
    
    Security: Removes dangerous characters, escapes HTML
    """
    # Implementation...
```

#### 6.7 pre_validation.py (224 lines)

**Purpose:** Validate data before submission

**Key Validation:**

```python
def validate_eta_before_submit(doc, method=None):
    """
    DocEvent hook: Runs before Sales/POS Invoice submit.
    Registered in hooks.py under doc_events.before_submit.
    
    Validates:
    - Company ETA configuration
    - Customer data
    - Item codes and UOM
    - Tax types
    """
    if doc.doctype == "Sales Invoice":
        validate_items_and_taxes(doc)
    elif doc.doctype == "POS Invoice":
        _validate_ereceipt_before_submit(doc)
```

**Example Validation:**
```python
def validate_items_and_taxes(doc):
    """Validate all items and taxes on invoice."""
    for item in doc.items:
        # Check item code
        if not item.eta_item_code:
            throw(f"Item {item.item_code}: ETA Item Code is required")
        
        # Check UOM
        if not item.eta_uom:
            throw(f"Item {item.item_code}: ETA UOM is required")
        
        # Check tax
        for tax in doc.taxes:
            if tax.item_code == item.item_code:
                if not tax.eta_tax_type:
                    throw(f"Item {item.item_code}: ETA Tax Type is required")
```

#### 6.8 eta_signer.py (165 lines)

**Purpose:** REST API for Desktop Signer App

**Key Endpoints:**

```python
@frappe.whitelist()
def get_invoice_names_to_sign():
    """
    Get list of unsigned invoices for desktop signer.
    
    Returns:
        list: Invoice names waiting for signature
    """

@frappe.whitelist()
def get_eta_invoice_for_signer(docname):
    """
    Get canonical JSON for signing.
    
    Canonical Format:
    - Uppercase keys
    - Double-quoted values
    - Sorted fields
    - No pretty-printing (minified)
    """

@frappe.whitelist()
def set_invoice_signature(docname, signature):
    """
    Store Base64 CMS signature from USB token.
    
    Signature Format: CAdES-BES (CMS/PKCS#7)
    Algorithm: SHA256
    Token: ePass2003 or compatible
    """
```

#### 6.9 item_hooks.py (55 lines)

**Purpose:** Bidirectional link between Item and EGS Code Registry

**Hook Registration:** ``Item.validate`` (via ``doc_events`` in hooks.py)

**Key Function:**

```python
def sync_egs_link(doc, method=None):
    """
    Synchronize the reverse link from EGS Code Registry → Item.

    Behaviour:
    - When Item selects an EGS code (eta_item_code Link field),
      updates EGS Code Registry.item_code accordingly.
    - Prevents linking the same EGS code to two different Items
      (throws validation error).
    - Clears the old link when the Item switches or clears its
      selected code.
    - No-op when the value hasn't changed.
    """
```

**Workflow:**
```
Item Form → Select EGS Code → Save
                              ↓
                    sync_egs_link() fires
                              ↓
              ┌───────────────────────────────┐
              │ EGS Code Registry.item_code   │
              │ ← set to Item.name            │
              │ (visible as "الصنف المرتبط")   │
              └───────────────────────────────┘
```

---

## 7. Configuration Guide

### 7.1 ETA Connector Configuration

**Complete Field Guide:**

| Field | Required | Format | Example | Description |
|-------|----------|--------|---------|-------------|
| **Company** | ✅ | Select | My Company Ltd | Company to configure |
| **Environment** | ✅ | Select | Pre-Production | Test or Live |
| **Client ID** | ✅ | String | 1001 | From ETA Portal |
| **Client Secret** | ✅ | String | secret123! | From ETA Portal |
| **Serial Number** | ❌ | String | POS-001 | For POS Connector only |
| **POS OS Version** | ❌ | String | Windows 11 | For POS Connector only |
| **Is Default** | ❌ | Boolean | Checked | If multiple connectors |
| **Signature Start Date** | ✅ | Date | 2023-01-01 | When to start signing |
| **Enable ETA Validation** | ❌ | Boolean | Checked | Validate before submit |
| **Enable e-Receipt Validation** | ❌ | Boolean | Checked | Validate receipts |

**Configuration Steps:**

1. **Register on ETA Portal:**
   ```
   PreProd: https://profile.preprod.eta.gov.eg
   Production: https://profile.eta.gov.eg
   ```

2. **Get Credentials:**
   - Login with tax credentials
   - Go to: My Profile → Integration
   - Copy Client ID & Secret

3. **Create Connector:**
   ```
   ERPNext Egypt Compliance → ETA Connector → New
   ```

4. **Test Connection:**
   - Click "Refresh Access Token"
   - Check "Connection Status"

### 7.2 Company ETA Configuration

**Required Fields:**

| Field | Required | Format | Validation |
|-------|----------|--------|------------|
| **ETA Tax ID** | ✅ | 9 digits | Must match registration |
| **ETA Issuer Type** | ✅ | B/P/F | Business/Person/Foreign |
| **ETA Issuer Name** | ✅ | String | Full company name |
| **Default Activity Code** | ✅ | 4-8 chars | From ETA Activity Code list |
| **Default Branch** | ✅ | Branch name | Must be created first |

**Configuration:**
```
Company → [Your Company] → ETA Details
```

### 7.3 Branch ETA Configuration

**Required Fields:**

| Field | Required | Format | Description |
|-------|----------|--------|-------------|
| **ETA Branch ID** | ✅ | String | From ETA Portal |
| **Branch Address** | ✅ | Address | Address with building number |

**Address Requirements:**
```
Address → [Branch Address]

Required Fields:
- Address Line 1 (Street)
- Building Number
- City/Region
- Governate/State
- Country
```

### 7.4 Item EGS Configuration

```
Item → [Your Item] → ETA Details
```

**Visible Fields:**

| Field | Required | Format | Description |
|-------|----------|--------|-------------|
| **ETA Item Code** | ✅ | Link → EGS Code Registry | Select an Active EGS code from the registry (filtered to Active only) |
| **ETA UOM** | ✅ | Link → ETA UOM | Select the ETA unit of measure (e.g. PCE, KGM, LTR) |

**Auto-populated (hidden):**
- **GPC Code:** Auto-filled from the selected EGS Code Registry entry's `gpc_code`
- **ETA Code Type:** Defaults to `"EGS"`
- **EGS Status:** Synced from ETA via the fetch/check status flow

**Bidirectional Link:** When the Item saves, the selected EGS Code Registry record's "الصنف المرتبط" field is updated automatically (via ``item_hooks.py``).

**Global Default:**
```
ERPNext Egypt Compliance → ETA Settings → Single

Fields:
- ETA Item Code: Default for all items
- ETA UOM: Default unit of measure
```

### 7.5 Tax Type Configuration

**Setup Tax Types:**
```
Sales Taxes and Charges Template → [Your Template]

For each tax line:
- Account Head: Sales Tax - 14%
- ETA Tax Type: T1
- ETA Tax Sub Type: V001
- Disable ETA: Unchecked
```

**Available Tax Types:**
- T1: Value Added Tax (VAT)
- T2: Stamp Tax
- T3: Property Tax
- T4: Service Tax
- T5: Building Tax

---

## 8. Working with E-Invoices

### 8.1 Complete e-Invoice Workflow

**Step 1: Create Sales Invoice**
```
Sales → Sales Invoice → New

Required Fields:
- Customer (must have address)
- Posting Date
- Items (with EGS codes and UOM)
- Taxes (with ETA types)
```

**Step 2: Validation (Automatic)**
```
Before Submit Hook validates:
✓ Company ETA configuration
✓ Customer tax ID (if >= 50,000 EGP)
✓ Item EGS codes
✅ Item UOM
✓ Tax types
```

**Step 3: Sign Invoice**
```
Open ETA Signer Desktop App → Load Invoices → Sign Selected

Process:
1. Fetch invoice JSON from ERPNext
2. Canonicalize JSON (uppercase keys, sorted)
3. Sign with USB token (SHA256)
4. Upload signature to ERPNext
```

**Step 4: Submit to ETA**
```
Sales Invoice → Submit to ETA

Automatic:
- Check for existing submissions
- Build complete JSON
- POST to ETA Portal
- Store UUID, hashKey, longId
- Create ETA Log
```

**Step 5: Track Status**
```
Sales Invoice → ETA Status

Status Flow:
Submitted → Valid (Accepted by ETA)
         → Invalid (Has errors)
         → Rejected (By receiver)
         → Cancelled
```

### 8.2 Example e-Invoice JSON Structure

```json
{
  "issuer": {
    "type": "B",
    "id": "100123456789",
    "name": "My Company Ltd.",
    "address": {
      "branchId": "1000",
      "country": "EG",
      "governate": "Cairo",
      "regionCity": "Nasr City",
      "street": "Street 123",
      "buildingNumber": "45"
    }
  },
  "receiver": {
    "type": "B",
    "id": "200987654321",
    "name": "Other Company",
    "address": { ... }
  },
  "documentType": "I",
  "documentTypeVersion": "1.0",
  "dateTimeIssued": "2023-01-01T12:30:00Z",
  "taxpayerActivityCode": "0000",
  "internalID": "INV-001",
  "invoiceLines": [
    {
      "description": "Product A",
      "itemType": "EGS",
      "itemCode": "EG-1001234567890",
      "internalCode": "PROD-001",
      "unitType": "PCE",
      "quantity": 10.0,
      "salesTotal": 100.0,
      "netTotal": 87.72,
      "total": 100.0,
      "discount": null,
      "taxableItems": [
        {
          "taxType": "T1",
          "subType": "V001",
          "amount": 12.28,
          "rate": 14.0
        }
      ]
    }
  ],
  "taxTotals": [
    {
      "taxType": "T1",
      "amount": 12.28
    }
  ],
  "totalSalesAmount": 100.0,
  "netAmount": 87.72,
  "totalAmount": 100.0,
  "signatures": [
    {
      "signatureType": "I",
      "value": "MIIC...base64...CMS...Q=="
    }
  ]
}
```

### 8.3 Handling Credit Notes (Return Invoices)

**Process:**
1. Create Sales Return (Credit Note)
2. Document type auto-set to "C" (Credit)
3. References array populated with original invoice UUID
4. Sign and submit same as regular invoice
5. ETA validates: Credit note amounts ≤ original invoice amounts

**Example JSON:**
```json
{
  "documentType": "C",
  "documentTypeVersion": "1.0",
  "references": [
    {
      "referenceUUID": "original-invoice-uuid-here",
      "issueDate": "2023-01-01",
      "purpose": "Return"
    }
  ],
  // ... rest of invoice data
}
```

---

## 9. Working with E-Receipts

### 9.1 e-Receipt Workflow

**Step 1: Create POS Invoice**
```
POS → POS Invoice → New

Required Fields:
- POS Profile (with ETA POS Connector)
- Customer (optional for B2C)
- Items (with EGS codes)
- Taxes
```

**Step 2: Automatic Submission**
```
POS Invoice Submit Hook:
1. Build receipt JSON
2. Generate UUID (SHA256)
3. Submit to ETA
4. Store response in ETA Log
```

**Step 3: Track Status**
```
POS Invoice → Custom ETA Status

Status Flow:
Submitted → Valid
         → Invalid (has errors)
         → Rejected
```

### 9.2 Receipt Document Types

**15+ Receipt Types:**

| Type | Code | Use Case |
|------|------|----------|
| **Retail Receipt** | 1 | General retail sales |
| **Coffee & Restaurant** | 2 | Food & beverage |
| **General Services** | 3 | Service providers |
| **Transportation** | 4 | Taxi, delivery |
| **Banking** | 5 | Financial services |
| **Education** | 6 | Schools, training |
| **Professional** | 7 | Legal, consulting |
| **Shipping** | 8 | Logistics |
| **Entertainment** | 9 | Events, tickets |
| **Utilities** | 10 | Water, electricity |
| **Return Receipt** | 11 | Item returns |
| **Return Without Ref** | 12 | Returns without reference |
| **Coffee Return** | 13 | Food returns |
| **General Return** | 14 | Service returns |
| **Retail Return** | 15 | Retail returns |

**Auto-Detection:**
```python
def get_pos_receipt_document_type(doc):
    """
    Auto-detect receipt document type.
    
    Based on:
    - POS Profile settings
    - Item types
    - Default from ETA Settings
    """
    # Implementation...
```

### 9.3 Example e-Receipt JSON

```json
{
  "receiptType": "1",
  "version": "1.2",
  "receiptId": {
    "uuid": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
    "longId": "long-id-from-eta"
  },
  "dateTimeIssued": "2023-01-01T12:30:00Z",
  "receiptSeller": {
    "branchId": "1000",
    "sellerName": "My Company Ltd.",
    "taxId": "100123456789",
    "address": { ... }
  },
  "receiptBuyer": {
    "taxId": "200987654321",
    "name": "Customer Name"
  },
  "singleItemData": [
    {
      "description": "Product A",
      "itemType": "EGS",
      "itemCode": "EG-1001234567890",
      "internalCode": "PROD-001",
      "quantity": 10.0,
      "unitType": "PCE",
      "salesTotal": 100.0,
      "netTotal": 88.59,
      "total": 100.0,
      "taxableItems": [
        {
          "taxType": "T1",
          "subType": "V001",
          "amount": 11.41,
          "rate": 14.0
        }
      ]
    }
  ],
  "singleTaxTotal": [
    {
      "taxType": "T1",
      "amount": 11.41
    }
  ],
  "totalSalesAmount": 100.0,
  "netAmount": 88.59,
  "totalAmount": 100.0,
  "singleSignature": {
    "signatureType": "I",
    "value": "ANY"
  }
}
```

---

## 10. EGS Code Management

### 10.1 What are EGS Codes?

EGS (Egyptian Global Standard) codes are product/service codes registered with ETA.

**Purpose:**
- Standardize product classification
- Prevent tax evasion
- Enable government monitoring

**Requirements:**
- Must be registered before use
- Each product/service needs unique code
- Valid for specific date range

### 10.2 Registration Process

**Step 1: Get EGS Code from Product**
```
Item → [Your Item] → View EGS Code (from manufacturer)
```

**Step 2: Register on ETA Portal**
```
ETA Portal → Codes → Request New Code
```

**Required Fields:**
- Code (from manufacturer)
- Code Name (English)
- Code Name Arabic
- GPC Code (Global Product Classification)

**Step 3: Track Status**
```
Status Flow:
Pending → Under Review → Active/Rejected

Duration: 3-7 business days
```

### 10.3 Fetch EGS Codes

**Mass Import:**
```
ERPNext Egypt Compliance → EGS Code Registry → List View

Click: Fetch Codes

Process:
- Fetch from ETA using GET /codetypes/requests/my
  (taxpayer's own approved codes — not the global catalog)
- Default filters: Status=Approved, Active=true
- Rate limit: 1 request every 5 seconds
- Max: 50 pages (up to 5000 codes)
- Auto-create/update records
- Robust fallbacks: nullable ETA fields (activeFrom, parentItemCode)
  default to today's date and "N/A" respectively
```

**Code Structure:**

| Field          | Description |
|---------------|------------|
| **EGS Code** | Unique identifier (EG-XXXXXXXXXXXXX) |
| **Code Name** | English name |
| **Code Name Arabic** | Arabic name |
| **Description** | English description |
| **Description Arabic** | Arabic description |
| **GPC Code** | Parent category (global product classification) |
| **Linked Code** | Related codes |
| **Status** | Active/Rejected/Pending |
| **Active From** | Valid start date |
| **Active To** | Valid end date |
| **الصنف المرتبط** | Linked ERP Item (synced bidirectionally) |
| **ETA Request ID** | Internal request tracking ID from ETA |

### 10.4 Search EGS Codes

**Search Options:**
```
ERPNext Egypt Compliance → Main → Search Published Codes

Filters:
- Code Type: EGS or GS1
- Code Name: Partial match
- GPC Code: Filter by category
- Status: Active only
```

**API Endpoint:**
```
GET /codes/search?codeType=EGS&pageSize=20&pageNo=1
```

### 10.5 Bidirectional EGS ↔ Item Linking

**Purpose:** Keep the EGS Code Registry and Item form in sync automatically.

**How it works:**

1. Open **Item** form → select an EGS code in the `ETA Item Code` field
2. Save the Item → ``sync_egs_link`` hook fires (``item_hooks.py``)
3. The matching **EGS Code Registry** record's "الصنف المرتبط" field is updated automatically
4. Opening the EGS Code Registry record shows which Item is using it

**Constraint:** One EGS code can only be linked to one Item. Attempting to link an already-used code throws a validation error.

**Field visibility:**
- **Item form:** ``ETA Item Code`` Link field (filtered to Active codes)
- **EGS Code Registry form:** ``الصنف المرتبط`` read-only display field (visible in Basic Information section)

---

## 11. API Reference

### 11.1 ETA Portal Endpoints

#### Authentication
```http
POST /connect/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&
client_id={client_id}&
client_secret={client_secret}

Response:
{
  "access_token": "string",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

#### Submit Documents
```http
POST /documentsubmissions
Authorization: Bearer {token}
Content-Type: application/json

{
  "documents": [
    {
      "issuer": {...},
      "receiver": {...},
      "documentType": "I",
      ...
    }
  ]
}

Response:
{
  "submissionId": "string",
  "acceptedDocuments": [
    {
      "documentId": "string",
      "uuid": "string",
      "longId": "string",
      "hashKey": "string"
    }
  ],
  "rejectedDocuments": [...]
}
```

**Rate Limit:** 3 requests per second per system

#### Cancel Document
```http
PUT /documents/{uuid}/state
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "cancelled",
  "reason": "Customer request"
}

Response:
{
  "status": "Cancelled"
}
```

#### Get Document Status
```http
GET /documents/{uuid}/raw
Authorization: Bearer {token}

Response:
{
  "uuid": "string",
  "internalId": "string",
  "status": "Valid",
  "submissionDate": "2023-01-01T12:30:00Z",
  ...
}
```

**Rate Limit:** 2 requests per second

#### Search Documents
```http
GET /documents/search?direction=Sent&pageSize=100&pageNo=1
Authorization: Bearer {token}

Query Parameters:
- direction: Sent/Received
- documentType: I/C/D
- status: Valid/Invalid/Rejected/Cancelled
- submissionDateFrom: YYYY-MM-DD
- submissionDateTo: YYYY-MM-DD
- pageSize: Max 100
- pageNo: Page number

Response:
{
  "result": [
    {
      "uuid": "string",
      "documentType": "I",
      "status": "Valid",
      ...
    }
  ],
  "totalCount": 500
}
```

**Rate Limit:** 2 requests per second

#### Search My EGS Codes (Taxpayer's Own)
```http
GET /codetypes/requests/my?Status=Approved&Active=true&Pn=1&Ps=100
Authorization: Bearer {token}

Query Parameters:
- Status: Approved/Submitted/Rejected
- Active: true/false
- Pn: Page number
- Ps: Page size (max 100)

Response:
[
  {
    "itemCode": "EG-1001234567890",
    "codeName": "Product Name",
    "codeNameSecondaryLang": "اسم المنتج",
    "description": "Description",
    "descriptionSecondaryLang": "الوصف",
    "parentItemCode": "GPC-CODE",
    "parentCodeNamePrimaryLang": "Category Name",
    "codeTypeLevelNamePrimaryLang": "Subcategory",
    "active": true,
    "status": "Approved",
    "activeFrom": "2023-01-01T00:00:00Z",
    "activeTo": "2099-12-31T00:00:00Z",
    "codeUsageRequestID": 12345
  }
]
```

**Rate Limit:** 1 request per 5 seconds  
**Note:** Returns only codes created by the authenticated taxpayer — NOT the global catalog.

#### Search Published Codes
```http
GET /codetypes/EGS/codes?OnlyActive=true&Pn=1&Ps=200
Authorization: Bearer {token}

Query Parameters:
- OnlyActive: true/false
- Pn: Page number
- Ps: Page size (max 200)

Response:
[
  {
    "CodeLookupValue": "EG-1001234567890",
    "codeName": "Product Name",
    "codeNameAr": "اسم المنتج",
    "codeDescription": "Description",
    "codeDescriptionAr": "الوصف",
    "parentCodeLookupValue": "GPC-CODE",
    "parentCodeName": "Category Name",
    "parentLevelName": "Subcategory",
    "active": true,
    "activeFrom": "2023-01-01",
    "activeTo": "2099-12-31"
  }
]
```

**Rate Limit:** 1 request per 10 seconds

#### Get Notifications
```http
GET /notifications/taxpayer?pageNo=1&pageSize=20
Authorization: Bearer {token}

Response:
{
  "result": [
    {
      "notificationId": "string",
      "notificationType": "Rejected",
      "receivedDatetime": "2023-01-01T12:30:00Z",
      "message": "Document rejected due to..."
    }
  ]
}
```

#### e-Receipt Endpoints

**Submit Receipt:**
```http
POST /receiptsubmissions
Authorization: Bearer {token}
Content-Type: application/json

{
  "receipts": [
    {
      "receiptType": "1",
      "version": "1.2",
      ...
    }
  ]
}
```

**Get Receipt Status:**
```http
GET /receipts/{uuid}/raw
Authorization: Bearer {token}
```

**Rate Limit:** 2 requests per second

### 11.2 Frappe API Endpoints

#### Submit e-Invoice
```python
POST /api/method/egypt_compliance.erpnext_eta.main.submit_eta_invoice

Request:
{
  "docname": "INV-001",
  "submission_reason": "Late submission"
}

Response:
{
  "status": "success",
  "message": "Submitted successfully",
  "uuid": "uuid-here",
  "submissionId": "submission-id-here"
}
```

#### Fetch EGS Codes
```python
POST /api/method/egypt_compliance.erpnext_eta.main.fetch_published_egs_codes

Response:
{
  "status": "success",
  "message": "Imported 500 codes"
}
```

#### Cancel Document
```python
POST /api/method/egypt_compliance.erpnext_eta.main.cancel_eta_invoice

Request:
{
  "docname": "INV-001",
  "reason": "Customer cancellation"
}

Response:
{
  "status": "success",
  "message": "Cancelled successfully"
}
```

#### Document Exchange
```python
# Fetch incoming documents
POST /api/method/egypt_compliance.erpnext_eta.main.fetch_incoming_documents

Request:
{
  "company": "My Company",
  "from_date": "2023-01-01",
  "to_date": "2023-01-31"
}

# Accept document
POST /api/method/egypt_compliance.erpnext_eta.main.accept_incoming_document

Request:
{
  "uuid": "document-uuid-here"
}
```

### 11.3 Rate Limiting Summary

| API | Rate Limit | Purpose |
|-----|------------|---------|
| Search My EGS Codes | 1 req/5 sec | Fetch taxpayer's own EGS codes |
| Search Published Codes | 1 req/10 sec | Search global EGS code catalog |
| Get Recent Documents | 3 req/sec | Fetch recent docs |
| Get Document Details | 2 req/sec | Get doc details |
| Get Document Raw | 2 req/sec | Get doc data |
| Search Documents | 2 req/sec | Search docs |
| Get Receipt Details | 2 req/sec | Get receipt data |
| Get Recent Receipts | 3 req/sec | Fetch recent receipts |
| Submit Documents | No limit | Submit invoices/receipts |
| Cancel Document | No limit | Cancel documents |

---

## 12. Database Schema

### 12.1 Core DocTypes

**ETA Connector**
```sql
CREATE TABLE `tabETA Connector` (
  `name` varchar(255) PRIMARY KEY,
  `company` varchar(255) NOT NULL,
  `environment` varchar(50) NOT NULL,
  `client_id` varchar(255) NOT NULL,
  `client_secret` varchar(255) NOT NULL,
  `access_token` text,
  `expires_in` datetime,
  `connection_status` varchar(50),
  `is_default` tinyint(1),
  `signature_start_date` date,
  `enable_eta_validation` tinyint(1),
  `enable_ereceipt_validation` tinyint(1),
  INDEX `idx_company` (`company`),
  INDEX `idx_is_default` (`is_default`)
);
```

> Note: `serial_number`, `pos_name`, and `pos_os_version` belong to the **ETA POS Connector** DocType, not the ETA Connector.

**ETA Log**
```sql
CREATE TABLE `tabETA Log` (
  `name` varchar(255) PRIMARY KEY,
  `from_doctype` varchar(255),
  `posting_date` date,
  `status_code` varchar(10),
  `submission_status` varchar(50),
  `submission_summary` text,
  `pos_profile` varchar(255),
  `submitted_by` varchar(255),
  `submission_reason` text,
  `creation` datetime,
  INDEX `idx_from_doctype` (`from_doctype`),
  INDEX `idx_posting_date` (`posting_date`),
  INDEX `idx_submission_status` (`submission_status`)
);
```

**ETA Log Documents** (Child Table)
```sql
CREATE TABLE `tabETA Log Documents` (
  `name` varchar(255) PRIMARY KEY,
  `parent` varchar(255) NOT NULL,
  `parenttype` varchar(255),
  `parentfield` varchar(255),
  `reference_doctype` varchar(255),
  `reference_document` varchar(255),
  `uuid` varchar(255),
  `long_id` varchar(255),
  `eta_status` varchar(50),
  `accepted` tinyint(1),
  `error` text,
  INDEX `idx_parent` (`parent`),
  INDEX `idx_uuid` (`uuid`)
);
```

### 12.2 Custom Fields

**Sales Invoice:**
```sql
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_status` varchar(50);
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_uuid` varchar(255);
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_submission_id` varchar(255);
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_hash_key` varchar(255);
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_long_key` text;
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_signature` text;
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_exchange_rate` decimal(10,4);
ALTER TABLE `tabSales Invoice` ADD COLUMN `eta_cancellation_reason` text;
ALTER TABLE `tabSales Invoice` ADD COLUMN `custom_eta_more_details` text;

ALTER TABLE `tabSales Invoice` ADD INDEX `idx_eta_status` (`eta_status`);
ALTER TABLE `tabSales Invoice` ADD INDEX `idx_eta_uuid` (`eta_uuid`);
```

**POS Invoice:**
```sql
ALTER TABLE `tabPOS Invoice` ADD COLUMN `custom_eta_status` varchar(50);
ALTER TABLE `tabPOS Invoice` ADD COLUMN `custom_eta_uuid` varchar(255);
ALTER TABLE `tabPOS Invoice` ADD COLUMN `custom_eta_submission_id` varchar(255);

ALTER TABLE `tabPOS Invoice` ADD INDEX `idx_custom_eta_status` (`custom_eta_status`);
ALTER TABLE `tabPOS Invoice` ADD INDEX `idx_custom_eta_uuid` (`custom_eta_uuid`);
```

**Company:**
```sql
ALTER TABLE `tabCompany` ADD COLUMN `eta_tax_id` varchar(9);
ALTER TABLE `tabCompany` ADD COLUMN `eta_issuer_type` varchar(1);
ALTER TABLE `tabCompany` ADD COLUMN `eta_issuer_name` varchar(255);
ALTER TABLE `tabCompany` ADD COLUMN `eta_default_activity_code` varchar(8);
ALTER TABLE `tabCompany` ADD COLUMN `eta_default_branch` varchar(255);
ALTER TABLE `tabCompany` ADD COLUMN `show_discount_on_tax_invoice` tinyint(1);
```

**Branch:**
```sql
ALTER TABLE `tabBranch` ADD COLUMN `eta_branch_id` varchar(255);
ALTER TABLE `tabBranch` ADD COLUMN `eta_branch_address` varchar(255);
ALTER TABLE `tabBranch` ADD COLUMN `is_eta_branch` tinyint(1);
```

**Item:**
```sql
ALTER TABLE `tabItem` ADD COLUMN `eta_code_type` varchar(10);
ALTER TABLE `tabItem` ADD COLUMN `eta_item_code` varchar(255);
ALTER TABLE `tabItem` ADD COLUMN `gpc` varchar(50);
ALTER TABLE `tabItem` ADD COLUMN `eta_uom` varchar(50);
ALTER TABLE `tabItem` ADD COLUMN `egs_status` varchar(50);
ALTER TABLE `tabItem` ADD COLUMN `egs_request_id` varchar(255);

ALTER TABLE `tabItem` ADD INDEX `idx_eta_item_code` (`eta_item_code`);
```

> **UI note:** Only ``eta_item_code`` and ``eta_uom`` are visible on the Item form.
> Other ETA fields (``eta_code_type``, ``gpc``, ``egs_status``, ``egs_request_id``)
> are hidden but still populated automatically by the backend.

**Sales Taxes and Charges:**
```sql
ALTER TABLE `tabSales Taxes and Charges` ADD COLUMN `eta_tax_type` varchar(10);
ALTER TABLE `tabSales Taxes and Charges` ADD COLUMN `eta_tax_sub_type` varchar(50);
ALTER TABLE `tabSales Taxes and Charges` ADD COLUMN `disable_eta` tinyint(1);
```

### 12.3 Master Data DocTypes

**EGS Code Registry:**
```sql
CREATE TABLE `tabEGS Code Registry` (
  `name` varchar(255) PRIMARY KEY,
  `egs_code` varchar(255) UNIQUE NOT NULL,
  `code_name` varchar(255),
  `code_name_ar` varchar(255),
  `description` text,
  `description_ar` text,
  `gpc_code` varchar(50),
  `linked_code` varchar(255),
  `egs_status` varchar(50),
  `active_from` date,
  `active_to` date,
  `item_code` varchar(255),
  `request_id` varchar(255),
  `category` varchar(255),
  `category_details` varchar(255),
  INDEX `idx_egs_code` (`egs_code`),
  INDEX `idx_egs_status` (`egs_status`)
);
```

**ETA Activity Code:**
```sql
CREATE TABLE `tabETA Activity Code` (
  `name` varchar(255) PRIMARY KEY,
  `code` varchar(8) UNIQUE NOT NULL,
  `description` varchar(255)
);
```

**ETA Tax Type:**
```sql
CREATE TABLE `tabETA Tax Type` (
  `name` varchar(255) PRIMARY KEY,
  `code` varchar(10) UNIQUE NOT NULL,
  `parent_eta_tax_type` varchar(255),
  `arabic_description` varchar(255),
  `english_description` varchar(255),
  `is_non_taxable` tinyint(1),
  `is_group` tinyint(1),
  INDEX `idx_parent` (`parent_eta_tax_type`)
);
```

**ETA UOM:**
```sql
CREATE TABLE `tabETA UOM` (
  `name` varchar(255) PRIMARY KEY,
  `code` varchar(50) UNIQUE NOT NULL,
  `description` varchar(255)
);
```

---

## 13. Development Guide

### 13.1 Setting Up Development Environment

**Step 1: Clone Repository**
```bash
cd ~/bench/apps
git clone https://github.com/muhamed-metwaly/egypt_compliance.git egypt_compliance
cd ~/bench
bench --site your-site install-app egypt_compliance
```

**Step 2: Configure Development Site**
```bash
# Activate virtual environment
source ~/bench/venv/bin/activate

# Run bench in development mode
bench use your-site

# Enable developer mode
bench set-config developer_mode 1
```

**Step 3: Restart Services**
```bash
bench restart
```

### 13.2 Running Tests

**Install test dependencies:**
```bash
cd ~/bench
pip install pytest-frappe
```

**Run all tests:**
```bash
cd ~/bench/apps/egypt_compliance
pytest tests/
```

**Run specific test:**
```bash
pytest tests/test_einvoice_schema.py
```

**Run with coverage:**
```bash
pytest --cov=egypt_compliance tests/
```

### 13.3 Code Style

**Format with Black:**
```bash
cd ~/bench/apps/egypt_compliance
black .
```

**Check with Ruff:**
```bash
ruff check .
```

**Auto-fix issues:**
```bash
ruff check --fix .
```

### 13.4 Adding New Features

**Example: Add new API endpoint**

1. **Create function in main.py:**
```python
@frappe.whitelist()
def my_new_function(param1, param2):
    """
    My new function description.
    
    Args:
        param1: Description
        param2: Description
    
    Returns:
        dict: Response
    """
    try:
        # Your logic here
        return {"status": "success", "data": {...}}
    except Exception as e:
        safe_msg = "My New Function Error"
        frappe.log_error(f"{safe_msg}: {str(e)}", safe_msg)
        return {"status": "error", "message": str(e)}
```

2. **Add input sanitization:**
```python
from egypt_compliance.erpnext_eta.utils import sanitize_input

@frappe.whitelist()
def my_new_function(param1, param2):
    param1 = sanitize_input(param1)
    param2 = sanitize_input(param2)
    # ...
```

3. **Add validation:**
```python
if not param1:
    frappe.throw(_("param1 is required"))
```

### 13.5 Debugging

**Enable logging:**
```python
import frappe

# Info level
frappe.logger().info("Processing document: {docname}")

# Error level
frappe.logger().error("Failed to submit: {error}")

# Debug level
frappe.logger().debug("Request data: {data}")
```

**View logs:**
```bash
bench logs --tail
tail -f logs/web.error.log
tail -f logs/web.log
```

**Enable debug mode:**
```bash
bench --site your-site set-config developer_mode 1
bench restart
```

### 13.6 Performance Monitoring

**Track API calls:**
```python
import time

def make_api_call():
    start_time = time.time()
    # API call
    end_time = time.time()
    duration = end_time - start_time
    frappe.logger().info(f"API call took {duration:.2f}s")
```

**Monitor memory usage:**
```python
import psutil

def check_memory():
    process = psutil.Process()
    mem_info = process.memory_info()
    frappe.logger().info(f"Memory: {mem_info.rss / 1024 / 1024:.2f} MB")
```

---

## 14. Testing & Debugging

### 14.1 Manual Testing

**Test e-Invoice Submission:**
1. Create Sales Invoice
2. Fill all required fields
3. Submit (should auto-validate)
4. Sign with ETA Signer
5. Submit to ETA
6. Check ETA Status
7. Download ETA PDF

**Test e-Receipt Submission:**
1. Create POS Invoice
2. Fill items
3. Submit (should auto-submit to ETA)
4. Check Custom ETA Status
5. View ETA Log

**Test EGS Code Fetch:**
1. Go to EGS Code Registry List View
2. Click "Fetch Codes"
3. Monitor logs for rate-limiting messages
4. Verify codes imported (check imported/updated/failed counts)

### 14.2 Automated Testing

**Example Test:**
```python
import pytest
from egypt_compliance.erpnext_eta.einvoice_schema import get_invoice_asjson

def test_invoice_generation():
    """Test invoice JSON generation"""
    invoice = get_invoice_asjson("TEST-INV-001")
    
    assert invoice is not None
    assert invoice["documentType"] == "I"
    assert invoice["issuer"]["type"] == "B"
    assert len(invoice["invoiceLines"]) > 0
    assert invoice["totalSalesAmount"] > 0
```

**Run test:**
```bash
pytest tests/test_einvoice_schema.py::test_invoice_generation -v
```

### 14.3 Testing with ETA PreProd

**Setup PreProd Connector:**
1. Register on PreProd Portal
2. Get Client ID & Secret
3. Create ETA Connector (Environment: Pre-Production)
4. Use PreProd for all testing

**Common PreProd Issues:**
- **SSL Certificate:** Download preprod-root-ca.crt
- **Test Data:** Use test tax IDs
- **Signature:** Sign with test token

### 14.4 Debugging Common Issues

**Authentication Error:**
```
Error: Invalid credentials

Solution:
1. Check Client ID & Secret
2. Verify environment (PreProd vs Production)
3. Check connector is active
```

**Validation Error:**
```
Error: Item missing ETA code

Solution:
1. Go to Item
2. Set eta_item_code or eta_code_type
3. Save and retry
```

**Submission Error:**
```
Error: Invalid document format

Solution:
1. Check invoice JSON structure
2. Verify all required fields
3. Check signature format
4. View ETA Log for details
```

**Rate Limit Error:**
```
Error: Too many requests (429)

Solution:
1. Wait for Retry-After header
2. Reduce request frequency
3. Implement exponential backoff
```

---

## 15. Troubleshooting

### 15.1 Common Errors & Solutions

#### Error 1: "No ETA Connector configured"

**Cause:** No connector created or not set as default

**Solution:**
```sql
1. Go to: ERPNext Egypt Compliance → ETA Connector
2. Click: New
3. Fill all required fields
4. Check "Is Default"
5. Save
```

#### Error 2: "Invalid Client ID or Secret"

**Cause:** Wrong credentials or wrong environment

**Solution:**
```sql
1. Verify credentials from ETA Portal
2. Check environment matches (PreProd vs Production)
3. Refresh access token
4. Check connection status
```

#### Error 3: "Item missing ETA code"

**Cause:** Item not configured with EGS code

**Solution:**
```sql
1. Go to: Item → [Your Item] → ETA Details
2. Set: ETA Item Code (select from Active EGS Code Registry entries)
3. Set: ETA UOM (select the correct ETA unit of measure)
4. Save
```

#### Error 4: "Unit of measure not configured"

**Cause:** Item UOM not mapped to ETA UOM

**Solution:**
```sql
Option 1: Item Level
1. Go to: Item → [Your Item]
2. Set: eta_uom = PCE

Option 2: UOM Level
1. Go to: UOM → [Your UOM]
2. Set: eta_uom = PCE

Option 3: Global
1. Go to: ETA Settings
2. Set: eta_uom = PCE
```

#### Error 5: "Tax ID is required"

**Cause:** Customer/Buyer tax ID missing (for >= 50,000 EGP)

**Solution:**
```sql
1. Go to: Customer → [Your Customer]
2. Set: tax_id = 100123456789
3. Save
```

#### Error 6: "Address missing building number"

**Cause:** Branch address incomplete

**Solution:**
```sql
1. Go to: Address → [Branch Address]
2. Set: address_line1 (Street)
3. Set: building_number
4. Set: city
5. Set: state (Governate)
6. Save
```

#### Error 7: "Document already submitted"

**Cause:** Trying to resubmit without reason

**Solution:**
```sql
1. Check if document was already submitted
2. If resubmitting: provide submission_reason
3. Or decline rejection first
```

#### Error 8: "Rate limit exceeded"

**Cause:** Too many API calls

**Solution:**
```python
# Implement rate limiting
import time

time.sleep(10)  # Wait 10 seconds between requests
```

#### Error 9: "Invalid signature"

**Cause:** Signature format incorrect or corrupted

**Solution:**
```sql
1. Check signature format (CAdES-BES)
2. Verify USB token is connected
3. Resign with ETA Signer
4. Check signature length (should be Base64)
```

#### Error 10: "SSL Certificate Error"

**Cause:** PreProd certificate not installed

**Solution:**
```bash
# Download PreProd Root CA
wget https://sdk.invoicing.eta.gov.eg/files/preprod-root-ca.crt

# Install in Trusted Root Certificates
# Windows: Double-click .crt → Install Certificate → Local Machine → Trusted Root Certification Authorities

# Linux:
sudo cp preprod-root-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

### 15.2 Log Locations

**Frappe Logs:**
```
~/bench/logs/
├── web.log                # Web server logs
├── web.error.log          # Web errors
├── worker.log             # Background worker logs
└── worker.error.log       # Worker errors
```

**ETA Logs:**
```
Desk → ERPNext Egypt Compliance → ETA Log
```

**Database Logs:**
```sql
SELECT * FROM `tabLog Error` WHERE `application` LIKE '%ETA%';
```

### 15.3 Performance Issues

**Slow submission:**
```python
# Check batch size
# Reduce batch size if needed
max_batch_size = 500  # ETA limit
```

**Memory issues:**
```python
# Clear global variables
import gc
gc.collect()
```

**Database slow:**
```sql
-- Add indexes
CREATE INDEX idx_eta_status ON `tabSales Invoice`(eta_status);
```

---

## 16. FAQ

### 16.1 General Questions

**Q: What is the difference between e-Invoice and e-Receipt?**
A: e-Invoice is for B2B transactions (requires signature), e-Receipt is for B2C (no signature, auto-UUID).

**Q: How long does token validity last?**
A: Access tokens are valid for 1 hour. The app auto-refreshes 5 minutes before expiry.

**Q: What is the rate limit for API calls?**
A: Depends on the API. Search codes: 1 req/10 sec, Submit documents: No limit.

**Q: Can I submit multiple invoices at once?**
A: Yes, up to 500 invoices in one submission.

**Q: How do I test without registering on ETA?**
A: Use PreProd environment with test credentials.

### 16.2 Technical Questions

**Q: How is UUID generated for e-Receipts?**
A: SHA256 hash of canonicalized receipt JSON (without UUID field).

**Q: What signature format is required?**
A: CAdES-BES (CMS/PKCS#7) with SHA256 algorithm.

**Q: How do I handle timezones?**
A: Egypt is UTC+2/UTC+3. The app auto-converts to UTC for ETA.

**Q: What is the maximum precision for amounts?**
A: 5 decimal places maximum.

**Q: How do I rollback a submission?**
A: You can cancel the document, but cannot rollback. Submit again with cancellation reason.

### 16.3 Configuration Questions

**Q: Do I need a USB token for e-Receipts?**
A: No, e-Receipts don't require signatures or USB tokens.

**Q: Can I use same connector for multiple companies?**
A: No, each company needs its own ETA Connector.

**Q: How do I configure for Production?**
A: Create new connector with environment "Production" and production credentials.

**Q: What happens if I lose my USB token?**
A: You cannot sign new invoices. Contact ETA to get new token.

---

## 17. External Sources

### 17.1 Official ETA Resources

| Resource | URL | Description |
|----------|-----|-------------|
| **ETA SDK** | https://sdk.invoicing.eta.gov.eg/ | Official SDK documentation |
| **ETA Main Portal** | https://www.eta.gov.eg/ | Official ETA website |
| **PreProd Portal** | https://preprod.invoicing.eta.gov.eg/ | Testing environment |
| **Prod Portal** | https://invoicing.eta.gov.eg/ | Live environment |
| **Registration** | https://profile.eta.gov.eg/ | Taxpayer registration |
| **POS Platform** | https://pos.eta.gov.eg/ | POS device registration |
| **Support Email** | einvoice_support@efinance.com.eg | Email support |
| **Support Phone** | 16395 | Phone support |
| **YouTube** | @EgyptianTaxAuthority | Video tutorials |
| **Facebook** | EgyptianTaxAuthority | Announcements |
| **LinkedIn** | egyptian-tax-authority | Corporate page |

### 17.2 ETA API Documentation

| Section | URL |
|---------|-----|
| **Getting Started** | https://sdk.invoicing.eta.gov.eg/start/ |
| **Common API** | https://sdk.invoicing.eta.gov.eg/api/ |
| **E-Invoicing API** | https://sdk.invoicing.eta.gov.eg/einvoicingapi/ |
| **E-Receipt API** | https://sdk.invoicing.eta.gov.eg/ereceiptapi/ |
| **Rate Limiting** | https://sdk.invoicing.eta.gov.eg/apigovernance/ |
| **Document Types** | https://sdk.invoicing.eta.gov.eg/types/ |
| **Code Tables** | https://sdk.invoicing.eta.gov.eg/codes/ |
| **FAQ** | https://sdk.invoicing.eta.gov.eg/faq/ |
| **Integration Practices** | https://sdk.invoicing.eta.gov.eg/integrationpractices/ |

### 17.3 ETA Document Schemas

| Document | URL |
|----------|-----|
| **Invoice v1.0** | https://sdk.invoicing.eta.gov.eg/documents/invoice-v1-0/ |
| **Credit Note v1.0** | https://sdk.invoicing.eta.gov.eg/documents/credit-note-v1-0/ |
| **Debit Note v1.0** | https://sdk.invoicing.eta.gov.eg/documents/debit-note-v1-0/ |
| **Export Invoice v1.0** | https://sdk.invoicing.eta.gov.eg/documents/export-invoice-v1-0/ |
| **Receipt v1.2** | https://sdk.invoicing.eta.gov.eg/documents/receipt-v1-2/ |

### 17.4 Open Source Implementations

| Project | Language | URL |
|---------|----------|-----|
| **ERPNext Egypt Compliance** | Python | https://github.com/muhamed-metwaly/egypt_compliance |
| **Egyptian-eInvoicing** | C# | https://github.com/mohamedelareeg/Egyptian-eInvoicing |
| **ETA.eReceipt.Toolkit** | C#/.NET | https://www.nuget.org/packages/ETA.eReceipt.IntegrationToolkit/ |
| **EgyptianEInvoice** | PHP | https://github.com/mrkindy/EgyptianEInvoice |
| **Odoo Egypt** | Python | https://github.com/OCA/l10n-egypt |

### 17.5 ERP Resources

| Resource | URL |
|----------|-----|
| **Frappe Framework** | https://docs.frappe.io/ |
| **ERPNext Docs** | https://docs.erpnext.com/ |
| **Frappe GitHub** | https://github.com/frappe/frappe |
| **ERPNext GitHub** | https://github.com/frappe/erpnext |
| **Frappe Python API** | https://frappe.io/docs/v16/user/en/api |

---

## 18. Contributing

### 18.1 How to Contribute

1. **Fork the repository**
2. **Create feature branch**
   ```bash
   git checkout -b feature/my-feature
   ```

3. **Make your changes**
4. **Run tests**
   ```bash
   pytest tests/
   ```

5. **Format code**
   ```bash
   black .
   ruff check --fix .
   ```

6. **Commit changes**
   ```bash
   git add .
   git commit -m "feat: add my new feature"
   ```

7. **Push and create PR**
   ```bash
   git push origin feature/my-feature
   ```

### 18.2 Commit Message Format

Follow Conventional Commits:
```
feat: add new feature
fix: fix bug in e-invoice submission
docs: update README
refactor: improve code structure
test: add tests for xyz
chore: update dependencies
```

### 18.3 Code Review Process

1. Submit Pull Request
2. Automated tests run
3. Manual review
4. Feedback and changes
5. Approval and merge

---

## 19. License

This project is licensed under GNU GPLv3.

**Full License:** See [LICENSE.txt](LICENSE.txt)

**Summary:**
- ✅ Free to use
- ✅ Free to modify
- ✅ Free to distribute
- ✅ Must disclose source
- ❌ Cannot redistribute with different license

---

## Summary

This README provides a comprehensive guide covering:
- ✅ Complete architecture overview
- ✅ Detailed component explanations
- ✅ Step-by-step installation
- ✅ Full API reference
- ✅ Complete database schema
- ✅ Development guide
- ✅ Testing instructions
- ✅ Troubleshooting guide
- ✅ FAQ section
- ✅ External sources

**Version:** v16.1.160  
**Last Updated:** 2026-06-15  
**Maintainer:** Muhamed Metwaly  

---

**Need Help?**
- 📧 Email: einvoice_support@efinance.com.eg
- 📞 Phone: 16395
- 💬 Discord: [Join Community](https://discord.gg/xyz)

**🎉 Happy Coding!**