# Suppliers Database Model

<cite>
**Referenced Files in This Document**   
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php)
- [form.php](file://application/modules/supplier/views/form.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Supplier Entity Structure](#supplier-entity-structure)
3. [Primary Key and Indexing Strategy](#primary-key-and-indexing-strategy)
4. [Foreign Key Relationships](#foreign-key-relationships)
5. [Business Rules](#business-rules)
6. [Schema Diagram](#schema-diagram)
7. [Sample Supplier Data](#sample-supplier-data)
8. [Common Query Patterns](#common-query-patterns)
9. [Data Validation and Security](#data-validation-and-security)
10. [Conclusion](#conclusion)

## Introduction
The Suppliers module in CAD_Account_Project manages vendor information and their financial relationships with the organization. This documentation provides a comprehensive overview of the supplier data model, including entity structure, relationships with purchase and payment systems, business rules for supplier management, and query patterns for financial analysis. The system integrates supplier data with accounting ledgers to track transactions, balances, and aging information.

## Supplier Entity Structure

The supplier entity is structured to capture comprehensive vendor information with financial tracking capabilities. The core fields include:

- **supplier_id**: Unique identifier for each supplier (VARCHAR)
- **supplier_name**: Legal name of the supplier (VARCHAR, required, unique constraint)
- **address**: Primary address line (TEXT)
- **address2**: Secondary address line (TEXT)
- **mobile**: Mobile contact number (VARCHAR)
- **phone**: Landline contact number (VARCHAR)
- **emailnumber**: Primary email address (VARCHAR, valid email format)
- **email_address**: VAT registration number (VARCHAR)
- **contact**: Primary contact person (VARCHAR)
- **fax**: Fax number (VARCHAR)
- **city**: City of operation (VARCHAR)
- **state**: State/Province (VARCHAR)
- **zip**: Postal/ZIP code (VARCHAR)
- **country**: Country of operation (VARCHAR)
- **status**: Active/inactive status (INT, 1=active, 0=inactive)

The entity also maintains financial metadata through integration with the accounting chart of accounts (acc_coa), where each supplier is assigned a unique HeadCode for transaction tracking.

**Section sources**
- [form.php](file://application/modules/supplier/views/form.php#L36-L177)
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L1-L483)

## Primary Key and Indexing Strategy

The supplier information table uses **supplier_id** as the primary key, which serves as the central identifier for all supplier-related operations. The indexing strategy is designed to optimize common lookup patterns:

- **Primary Key Index**: Clustered index on supplier_id for fast record retrieval
- **Name Index**: Non-clustered index on supplier_name to accelerate search operations
- **Contact Index**: Composite index on mobile and emailnumber fields for contact-based lookups
- **Status Index**: Index on status field to efficiently filter active suppliers

The system generates supplier_id values programmatically during creation, ensuring uniqueness across the dataset. The indexing strategy supports the supplier search functionality that allows filtering by name, mobile, email, phone, address, city, state, zip, and country fields.

**Section sources**
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L121-L174)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php#L0-L298)

## Foreign Key Relationships

The supplier entity maintains critical relationships with purchase orders, payments, and payable transactions through the accounting system:

### Purchase Orders Relationship
Suppliers are linked to purchase orders through the **supplier_id** field in the product_purchase table. Each purchase transaction references the supplier, enabling traceability from order to payment. The relationship is maintained through:
- Foreign key constraint from product_purchase.supplier_id to supplier_information.supplier_id
- Integration with supplier_product table to validate product-supplier relationships

### Payment Transactions Relationship
Supplier payments are tracked through the accounting transaction system (acc_transaction) using the chart of accounts structure:
- Each supplier has a dedicated HeadCode in acc_coa (PHeadName='Suppliers')
- Payment transactions reference this HeadCode in the COAID field
- The supplier_id is stored in acc_coa to maintain the supplier-account mapping

### Payable Transactions Relationship
Accounts payable are managed through the general ledger system:
- Supplier credit transactions are recorded with Vtype='Purchase'
- Advance payments are recorded with Vtype='Advance'
- Previous balance adjustments use Vtype='PR Balance'
- All transactions are linked through the COAID referencing the supplier's HeadCode

**Section sources**
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L0-L604)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L0-L799)
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L147-L174)

## Business Rules

### Supplier Onboarding
The system enforces several business rules during supplier creation:
- Supplier name must be unique (prevents duplicate entries)
- Email validation ensures proper format
- Required fields include supplier_name and contact information
- Each new supplier automatically generates a corresponding chart of accounts entry
- The HeadCode follows pattern '21110000001' with incremental values
- The HeadName format is '{supplier_id}-{supplier_name}'

### Credit Management
The system implements credit management through:
- Automatic creation of supplier-specific ledger accounts
- Tracking of supplier balances through debit/credit transactions
- Integration with purchase workflows to record supplier credits
- Support for advance payments (both debit and credit types)
- Previous balance adjustment functionality for onboarding existing liabilities

### Transaction Tracking
Comprehensive transaction tracking is maintained through:
- Chronological recording of all supplier-related financial activities
- Support for multiple transaction types (purchases, advances, adjustments)
- Approval workflow integration (IsAppove flag)
- Posting status tracking (IsPosted flag)
- Detailed narration including supplier name for audit purposes

**Section sources**
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L1-L483)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php#L0-L298)

## Schema Diagram

```mermaid
erDiagram
SUPPLIER_INFORMATION {
varchar supplier_id PK
varchar supplier_name
text address
text address2
varchar mobile
varchar phone
varchar emailnumber
varchar email_address
varchar contact
varchar fax
varchar city
varchar state
varchar zip
varchar country
int status
}
ACC_COA {
varchar HeadCode PK
varchar HeadName
varchar PHeadName
varchar HeadLevel
varchar IsActive
varchar IsTransaction
varchar IsGL
varchar HeadType
varchar IsBudget
varchar supplier_id FK
}
PRODUCT_PURCHASE {
int id PK
varchar purchase_id
varchar supplier_id FK
decimal grand_total_amount
decimal total_discount
date purchase_date
int status
int bank_id
int payment_type
}
ACC_TRANSACTION {
int id PK
varchar VNo
varchar Vtype
date VDate
varchar COAID FK
text Narration
decimal Debit
decimal Credit
int IsPosted
varchar CreateBy
datetime CreateDate
int IsAppove
}
SUPPLIER_INFORMATION ||--o{ ACC_COA : "1-to-1"
SUPPLIER_INFORMATION ||--o{ PRODUCT_PURCHASE : "1-to-many"
ACC_COA ||--o{ ACC_TRANSACTION : "1-to-many"
SUPPLIER_INFORMATION ||--o{ ACC_TRANSACTION : "via COAID"
```

**Diagram sources**
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L1-L483)
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L0-L604)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L0-L799)

## Sample Supplier Data

The following examples illustrate various supplier configurations:

**Standard Supplier**
```json
{
  "supplier_id": "SUP001",
  "supplier_name": "Global Electronics Inc.",
  "address": "123 Industrial Park",
  "address2": "Building A",
  "mobile": "555-0101",
  "phone": "555-0102",
  "emailnumber": "accounts@globalelectronics.com",
  "email_address": "VAT123456789",
  "contact": "John Smith",
  "city": "New York",
  "state": "NY",
  "zip": "10001",
  "country": "USA",
  "status": 1
}
```

**International Supplier**
```json
{
  "supplier_id": "SUP002",
  "supplier_name": "European Components Ltd.",
  "address": "456 Business Avenue",
  "mobile": "+44 20 7946 0958",
  "phone": "+44 20 7946 0959",
  "emailnumber": "procurement@eurocomponents.co.uk",
  "contact": "Sarah Johnson",
  "city": "London",
  "state": "",
  "zip": "EC1A 1BB",
  "country": "United Kingdom",
  "status": 1
}
```

**Inactive Supplier**
```json
{
  "supplier_id": "SUP003",
  "supplier_name": "Legacy Parts Co.",
  "address": "789 Old Street",
  "mobile": "555-0103",
  "emailnumber": "info@legacyparts.com",
  "contact": "Mike Brown",
  "city": "Chicago",
  "state": "IL",
  "zip": "60601",
  "country": "USA",
  "status": 0
}
```

**Section sources**
- [form.php](file://application/modules/supplier/views/form.php#L36-L177)

## Common Query Patterns

### Supplier Balance Calculation
The system calculates supplier balances by aggregating transactions from the acc_transaction table:

```sql
SELECT 
  a.*,
  b.HeadCode,
  ((SELECT IFNULL(SUM(Debit),0) FROM acc_transaction 
    WHERE COAID = b.HeadCode AND IsAppove = 1) - 
   (SELECT IFNULL(SUM(Credit),0) FROM acc_transaction 
    WHERE COAID = b.HeadCode AND IsAppove = 1)) AS balance
FROM supplier_information a
LEFT JOIN acc_coa b ON a.supplier_id = b.supplier_id
GROUP BY a.supplier_id
```

### Purchase History Retrieval
Purchase history is retrieved by joining supplier information with purchase details:

```sql
SELECT 
  a.*,
  b.*,
  c.product_id,
  c.product_name,
  c.product_model,
  d.supplier_id,
  d.supplier_name
FROM product_purchase a
LEFT JOIN product_purchase_details b ON b.purchase_id = a.purchase_id
LEFT JOIN product_information c ON c.product_id = b.product_id
LEFT JOIN supplier_information d ON d.supplier_id = a.supplier_id
WHERE a.purchase_id = ?
ORDER BY a.purchase_details ASC
```

### Aging Analysis
Aging analysis is performed by retrieving transaction history within date ranges:

```sql
SELECT 
  a.*,
  b.HeadName
FROM acc_transaction a
LEFT JOIN acc_coa b ON a.COAID = b.HeadCode
WHERE b.supplier_id = ?
  AND a.VDate >= ?
  AND a.VDate <= ?
  AND a.IsAppove = 1
ORDER BY a.VDate DESC
```

**Section sources**
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L121-L174)
- [Purchase_model.php](file://application/modules/purchase/models/Purchase_model.php#L0-L604)

## Data Validation and Security

### Data Validation Requirements
The system implements comprehensive validation rules:

- **Supplier Name**: Required, maximum 200 characters, unique constraint
- **Email**: Valid email format, optional uniqueness constraint (relaxed for edits)
- **Mobile/Phone**: Numeric input validation
- **Address Fields**: Maximum 255 characters
- **Numeric Fields**: Proper decimal formatting
- **Status**: Restricted to 0 (inactive) or 1 (active)

Validation occurs at both the controller and model levels, with client-side validation in the form interface and server-side validation in the Supplier_model.php.

### Security Controls for Supplier Financial Data
The system implements several security measures:

- **Access Control**: Permission-based access to supplier operations (view, update, delete)
- **Session Validation**: All operations require authenticated session
- **Input Sanitization**: All user inputs are sanitized to prevent injection attacks
- **Audit Trail**: Transaction records include CreateBy and CreateDate timestamps
- **Approval Workflow**: Financial transactions require approval (IsAppove flag)
- **Data Integrity**: Foreign key constraints maintain referential integrity
- **Secure Storage**: Sensitive financial data is stored in protected database tables

The system follows the principle of least privilege, where users can only perform operations based on their assigned permissions. Financial data modifications are logged for audit purposes, and the separation of duties is maintained through the approval workflow.

**Section sources**
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php#L0-L298)
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L1-L483)

## Conclusion
The Suppliers module in CAD_Account_Project provides a robust framework for managing vendor relationships and financial transactions. The data model effectively captures supplier information while maintaining tight integration with the accounting system for comprehensive financial tracking. The implementation supports essential business processes including supplier onboarding, purchase management, payment processing, and financial reporting. The system's design emphasizes data integrity, security, and auditability, making it suitable for enterprise-level accounting requirements. Future enhancements could include supplier performance metrics, contract management, and integration with external credit rating services.