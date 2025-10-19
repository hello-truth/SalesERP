# Purchases Database Model

<cite>
**Referenced Files in This Document**   
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php)
- [config.php](file://application/modules/purchase/config/config.php)
- [add_purchase_form.php](file://application/modules/purchase/views/add_purchase_form.php)
- [edit_purchase_form.php](file://application/modules/purchase/views/edit_purchase_form.php)
- [purchase_detail.php](file://application/modules/purchase/views/purchase_detail.php)
- [product_purchase.js.php](file://my-assets/js/admin_js/json/product_purchase.js.php)
- [purchase.js](file://my-assets/js/admin_js/purchase.js)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Purchase Entity Structure](#purchase-entity-structure)
3. [Primary Key and Indexing](#primary-key-and-indexing)
4. [Foreign Key Relationships](#foreign-key-relationships)
5. [Business Rules for Purchase Processing](#business-rules-for-purchase-processing)
6. [Relationship with Inventory and Accounts Payable](#relationship-with-inventory-and-accounts-payable)
7. [Schema Diagram](#schema-diagram)
8. [Sample Purchase Data](#sample-purchase-data)
9. [Query Patterns for Analysis](#query-patterns-for-analysis)
10. [Data Validation and Audit Controls](#data-validation-and-audit-controls)

## Introduction
The Purchases module in CAD_Account_Project manages procurement transactions, tracking purchases from suppliers with comprehensive details including products, pricing, taxes, and payment information. This document details the data model for purchases, focusing on the structure, relationships, business rules, and integration points within the accounting system. The model supports purchase order creation, receipt processing, payment scheduling, and integration with inventory and accounts payable systems.

## Purchase Entity Structure

The purchase entity is primarily stored in the `product_purchase` table with the following fields:

- **purchase_id**: Unique identifier for the purchase transaction (string)
- **purchase_date**: Date when the purchase was made (date)
- **supplier_id**: Reference to the supplier information (string)
- **total_amount**: Total amount of the purchase including all items (decimal)
- **tax_amount**: Total tax amount applied to the purchase (decimal)
- **status**: Status of the purchase (integer, 1=active)
- **chalan_no**: Invoice/challan number from supplier (string)
- **grand_total_amount**: Final total after all calculations (decimal)
- **total_discount**: Total discount applied (decimal)
- **total_vat_amnt**: Total VAT amount (decimal)
- **paid_amount**: Amount paid (decimal)
- **due_amount**: Remaining amount due (decimal)
- **purchase_details**: Additional details/notes about the purchase (text)
- **is_credit**: Flag indicating if it's a credit purchase (integer)

The purchase details are stored in the `product_purchase_details` table with fields including purchase_detail_id, purchase_id, product_id, quantity, rate, total_amount, discount, and tax information.

**Section sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L117-L147)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L166-L190)
- [add_purchase_form.php](file://application/modules/purchase/views/add_purchase_form.php#L71-L93)

## Primary Key and Indexing

The purchase system implements the following key and indexing strategy:

- **Primary Key**: The `purchase_id` field serves as the primary identifier for purchase records. It is generated sequentially using the `number_generator()` method in the Purchase_model.
- **Unique Constraints**: The `chalan_no` field has a unique constraint to prevent duplicate invoice numbers from suppliers.
- **Indexing Strategy**: 
  - Index on `purchase_date` for efficient date-range queries and reporting
  - Index on `supplier_id` for quick supplier-based lookups and performance analysis
  - Composite index on `purchase_date` and `supplier_id` for combined filtering operations
  - Index on `status` field to quickly filter active vs. inactive purchases

The system automatically generates purchase IDs by finding the maximum existing ID and incrementing it, ensuring uniqueness across transactions.

**Section sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L285-L305)
- [config.php](file://application/modules/purchase/config/config.php#L0-L8)

## Foreign Key Relationships

The purchase entity maintains relationships with multiple entities in the system:

```mermaid
erDiagram
PRODUCT_PURCHASE {
string purchase_id PK
date purchase_date
string supplier_id FK
decimal grand_total_amount
decimal total_discount
decimal total_vat_amnt
decimal paid_amount
decimal due_amount
string chalan_no UK
string purchase_details
integer status
integer is_credit
}
PRODUCT_PURCHASE_DETAILS {
string purchase_detail_id PK
int purchase_id FK
string product_id FK
decimal quantity
decimal rate
string batch_id
date expiry_date
decimal total_amount
decimal discount
decimal discount_amnt
decimal vat_amnt_per
decimal vat_amnt
integer status
}
SUPPLIER_INFORMATION {
string supplier_id PK
string supplier_name
string address
string mobile
string email_address
integer status
}
PRODUCT_INFORMATION {
string product_id PK
string product_name
string product_model
decimal price
decimal supplier_price
string unit
decimal product_vat
integer status
}
ACC_VAUCHER {
int id PK
string VNo
string Vtype
string referenceNo FK
date VDate
string COAID
string Narration
string ledgerComment
string RevCodde
decimal Debit
decimal Credit
integer isApproved
integer status
}
PRODUCT_PURCHASE ||--o{ PRODUCT_PURCHASE_DETAILS : "contains"
PRODUCT_PURCHASE ||--|| SUPPLIER_INFORMATION : "supplied_by"
PRODUCT_PURCHASE_DETAILS ||--|| PRODUCT_INFORMATION : "items"
PRODUCT_PURCHASE ||--o{ ACC_VAUCHER : "generates"
```

**Diagram sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L117-L147)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L400-L450)

## Business Rules for Purchase Processing

The system enforces several business rules during purchase processing:

1. **Purchase Order Creation**:
   - Supplier must be selected before adding products
   - Products must be associated with the selected supplier (validated via `product_supplier_check`)
   - Each product line requires quantity and rate inputs
   - Purchase must have at least one product item
   - Challan/invoice number must be unique

2. **Receipt Processing**:
   - Quantity received cannot exceed ordered quantity
   - Batch and expiry information must be recorded for inventory items
   - System validates that received products belong to the supplier
   - Inventory levels are updated upon successful receipt

3. **Payment Scheduling**:
   - Payment methods are restricted to cash, bank, or credit options
   - For credit purchases, accounts payable is automatically created
   - Multiple payment methods can be used for a single purchase
   - Paid amount must equal the sum of all payment method amounts
   - Due amount is calculated as grand total minus paid amount

4. **Financial Year Validation**:
   - Purchases cannot be created without an active financial year
   - System validates financial year before processing any purchase transaction
   - Error message prompts user to create financial year if missing

**Section sources**
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L166-L190)
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L307-L400)

## Relationship with Inventory and Accounts Payable

The purchase system integrates with inventory management and accounts payable through the following mechanisms:

1. **Inventory Updates**:
   - When a purchase is recorded, inventory levels are automatically updated
   - The system maintains batch-wise inventory tracking with expiry dates
   - Available quantity is calculated as total purchases minus total sales
   - Real-time stock availability is displayed during purchase entry

2. **Accounts Payable Integration**:
   - For credit purchases, journal vouchers (JV) are created in the accounting system
   - For cash/bank payments, debit vouchers (DV) are generated
   - Each purchase transaction creates corresponding accounting entries
   - Supplier ledger is updated with purchase amounts and payment status
   - Automatic approval of vouchers if system setting is enabled

3. **Accounting Entries**:
   - Inventory account is debited for the purchase amount
   - Supplier account is credited for the same amount
   - For cash payments, cash account is credited
   - For bank payments, bank account is credited
   - VAT/tax amounts are recorded separately for compliance

The integration ensures that every purchase transaction maintains double-entry accounting principles and keeps inventory records synchronized with financial records.

**Section sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L400-L500)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L400-L500)

## Schema Diagram

```mermaid
graph TD
A[Purchase Transaction] --> B[Supplier Information]
A --> C[Product Details]
A --> D[Payment Information]
A --> E[Accounting Records]
B --> F[Supplier ID]
B --> G[Supplier Name]
B --> H[Contact Details]
C --> I[Product ID]
C --> J[Quantity]
C --> K[Rate]
C --> L[Batch/Expiry]
C --> M[Discount/VAT]
D --> N[Payment Method]
D --> O[Paid Amount]
D --> P[Due Amount]
D --> Q[Bank/Cash]
E --> R[Journal Voucher]
E --> S[Debit Voucher]
E --> T[General Ledger]
E --> U[Trial Balance]
A --> V[Inventory System]
V --> W[Stock Update]
V --> X[Batch Tracking]
V --> Y[Expiry Management]
A --> Z[Accounts Payable]
Z --> AA[Supplier Ledger]
Z --> AB[Outstanding Invoices]
Z --> AC[Payment Scheduling]
style A fill:#f9f,stroke:#333
style E fill:#bbf,stroke:#333
style V fill:#f96,stroke:#333
style Z fill:#6f9,stroke:#333
```

**Diagram sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L400-L500)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L400-L500)

## Sample Purchase Data

The following examples demonstrate different purchase scenarios:

**Standard Purchase with Cash Payment:**
```json
{
  "purchase_id": "PUR-00001",
  "purchase_date": "2023-12-01",
  "supplier_id": "SUP-001",
  "chalan_no": "CH-2023-001",
  "grand_total_amount": 15000.00,
  "total_discount": 500.00,
  "total_vat_amnt": 1800.00,
  "paid_amount": 15000.00,
  "due_amount": 0.00,
  "purchase_details": "Office supplies purchase",
  "status": 1,
  "is_credit": 0,
  "payment_type": 1,
  "bank_id": null,
  "purchase_items": [
    {
      "product_id": "PROD-001",
      "quantity": 10,
      "rate": 1000.00,
      "total_amount": 10000.00
    },
    {
      "product_id": "PROD-002",
      "quantity": 5,
      "rate": 1000.00,
      "total_amount": 5000.00
    }
  ]
}
```

**Credit Purchase with Partial Payment:**
```json
{
  "purchase_id": "PUR-00002",
  "purchase_date": "2023-12-02",
  "supplier_id": "SUP-002",
  "chalan_no": "CH-2023-002",
  "grand_total_amount": 25000.00,
  "total_discount": 0.00,
  "total_vat_amnt": 3000.00,
  "paid_amount": 10000.00,
  "due_amount": 15000.00,
  "purchase_details": "Equipment purchase",
  "status": 1,
  "is_credit": 1,
  "payment_type": 1,
  "bank_id": null,
  "purchase_items": [
    {
      "product_id": "PROD-003",
      "quantity": 2,
      "rate": 12500.00,
      "total_amount": 25000.00
    }
  ]
}
```

**Purchase with Multiple Payment Methods:**
```json
{
  "purchase_id": "PUR-00003",
  "purchase_date": "2023-12-03",
  "supplier_id": "SUP-003",
  "chalan_no": "CH-2023-003",
  "grand_total_amount": 8000.00,
  "total_discount": 0.00,
  "total_vat_amnt": 960.00,
  "paid_amount": 8000.00,
  "due_amount": 0.00,
  "purchase_details": "Raw materials purchase",
  "status": 1,
  "is_credit": 0,
  "payment_type": 1,
  "bank_id": "BNK-001",
  "payment_methods": [
    {
      "method": "Cash",
      "amount": 3000.00
    },
    {
      "method": "Bank Transfer",
      "amount": 5000.00
    }
  ],
  "purchase_items": [
    {
      "product_id": "PROD-004",
      "quantity": 100,
      "rate": 80.00,
      "total_amount": 8000.00
    }
  ]
}
```

**Section sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L307-L400)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L200-L300)

## Query Patterns for Analysis

The system supports various query patterns for purchase analysis:

1. **Purchase Analysis Queries**:
   - Date range queries for purchase volume and value
   - Supplier-wise purchase summaries
   - Product category analysis
   - Monthly/quarterly/yearly trends
   - Average purchase value analysis

2. **Supplier Performance Queries**:
   - Total purchase amount per supplier
   - Number of transactions per supplier
   - Average payment terms analysis
   - On-time delivery performance (when integrated with receipt dates)
   - Supplier concentration analysis

3. **Expense Reporting Queries**:
   - Department-wise expense analysis (when integrated with cost centers)
   - Category-wise expense breakdown
   - Budget vs. actual spending
   - Top spending categories
   - Recurring vs. one-time purchases

4. **Performance Optimization**:
   - Indexed queries on purchase_date and supplier_id
   - Aggregated views for summary reporting
   - Caching of frequently accessed supplier and product data
   - Pagination for large result sets

The `getPurchaseList` method in Purchase_model implements server-side processing for DataTables, supporting search, filtering, sorting, and pagination for efficient data retrieval.

**Section sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L150-L280)
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L100-L150)

## Data Validation and Audit Controls

The system implements comprehensive data validation and audit controls:

1. **Data Validation Rules**:
   - Mandatory field validation (supplier, products, quantities, rates)
   - Numeric validation for amounts, quantities, and rates
   - Date format validation
   - Unique constraint on challan/invoice numbers
   - Supplier-product relationship validation
   - Payment amount validation (paid amount must equal sum of payment methods)

2. **Audit Controls**:
   - Creation timestamp for all purchase records
   - User tracking (CreateBy field) for accountability
   - Status tracking for purchase lifecycle management
   - Voucher creation with approval workflow
   - Financial year validation to prevent period errors
   - Automatic voucher numbering with audit trail

3. **Security Measures**:
   - Session-based user authentication
   - Input sanitization to prevent injection attacks
   - CSRF protection for form submissions
   - Permission-based access control
   - Data integrity checks through foreign key relationships

4. **Error Handling**:
   - Comprehensive validation error messages
   - User-friendly error notifications
   - Transaction rollback on validation failure
   - Logging of critical errors
   - Graceful degradation for system errors

The system ensures data integrity through server-side validation, even when client-side validation is bypassed, maintaining the reliability of procurement transactions.

**Section sources**
- [Purchase.php](file://application/modules/purchase/controllers/Purchase.php#L166-L190)
- [add_purchase_form.php](file://application/modules/purchase/views/add_purchase_form.php#L319-L338)
- [purchase.js](file://my-assets/js/admin_js/purchase.js#L0-L45)