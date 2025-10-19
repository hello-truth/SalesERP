# Invoices Database Model

<cite>
**Referenced Files in This Document**   
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php)
- [Invoice.php](file://application\modules\invoice\controllers\Invoice.php)
- [add_invoice_form.php](file://application\modules\invoice\views\add_invoice_form.php)
- [invoice.php](file://application\modules\invoice\views\invoice.php)
- [acc_transaction](file://application\modules\invoice\models\Invoice_model.php)
- [tax_collection](file://application\modules\invoice\models\Invoice_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Invoice Entity Structure](#invoice-entity-structure)
3. [Database Schema and Relationships](#database-schema-and-relationships)
4. [Business Rules for Invoice Management](#business-rules-for-invoice-management)
5. [Payment Processing and Financial Accounting](#payment-processing-and-financial-accounting)
6. [Query Patterns and Reporting](#query-patterns-and-reporting)
7. [Data Validation and Security](#data-validation-and-security)
8. [Sample Invoice Data](#sample-invoice-data)
9. [Conclusion](#conclusion)

## Introduction

The Invoices module in CAD_Account_Project serves as the central component for managing sales transactions, customer billing, and financial accounting. This document provides comprehensive documentation of the invoice data model, detailing the structure, relationships, business rules, and operational workflows that govern invoice creation, modification, and payment processing. The system integrates with customer management, product inventory, tax calculation, and general ledger accounting to ensure accurate financial record-keeping and reporting.

The invoice system supports multiple sales types including cash, credit card, credit sales, and multi-payment methods, with comprehensive tracking of invoice status, payment status, and financial impacts. The data model is designed to support various reporting requirements including aging reports, revenue analysis, and financial statements.

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L0-L1666)
- [Invoice.php](file://application\modules\invoice\controllers\Invoice.php#L0-L2066)

## Invoice Entity Structure

The invoice entity is the core of the sales and billing system, capturing all essential information about customer transactions. The primary invoice table contains the following fields with their respective data types and constraints:

| Field Name | Data Type | Constraints | Description |
|------------|---------|-----------|-------------|
| invoice_id | VARCHAR(20) | PRIMARY KEY, NOT NULL | Unique identifier for the invoice |
| customer_id | INT | FOREIGN KEY, NOT NULL | Reference to customer_information table |
| date | DATE | NOT NULL | Date when the invoice was created |
| total_amount | DECIMAL(10,2) | NOT NULL | Total amount of the invoice including taxes |
| total_tax | DECIMAL(10,2) | | Amount of tax applied to the invoice |
| invoice | VARCHAR(20) | UNIQUE, NOT NULL | Invoice number displayed to customers |
| invoice_details | TEXT | | Additional notes or terms for the invoice |
| invoice_discount | DECIMAL(10,2) | DEFAULT 0 | Discount applied at invoice level |
| total_discount | DECIMAL(10,2) | | Total discount amount (item + invoice level) |
| total_vat_amnt | DECIMAL(10,2) | | VAT amount if applicable |
| paid_amount | DECIMAL(10,2) | DEFAULT 0 | Amount already paid against the invoice |
| due_amount | DECIMAL(10,2) | | Remaining balance to be paid |
| prevous_due | DECIMAL(10,2) | DEFAULT 0 | Previous outstanding balance from customer |
| shipping_cost | DECIMAL(10,2) | DEFAULT 0 | Cost of shipping/delivery |
| sales_by | INT | FOREIGN KEY | User ID of the salesperson |
| status | TINYINT | DEFAULT 1 | Invoice status (1=active, 0=draft) |
| payment_type | TINYINT | | Type of payment (1=cash, 2=card, 3=credit, 4=multi, 5=draft) |
| bank_id | INT | FOREIGN KEY | Reference to bank account for payment |
| is_online | TINYINT | DEFAULT 0 | Flag indicating online transaction |
| is_draft | ENUM('yes','no') | DEFAULT 'no' | Draft status indicator |
| is_fixed | TINYINT | | Flag for fixed tax calculation |
| is_dynamic | TINYINT | | Flag for dynamic tax calculation |
| delivery_note | TEXT | | Delivery instructions or notes |

The invoice_details table captures line item information for each invoice:

| Field Name | Data Type | Constraints | Description |
|------------|---------|-----------|-------------|
| invoice_details_id | VARCHAR(15) | PRIMARY KEY | Unique identifier for the line item |
| invoice_id | INT | FOREIGN KEY, NOT NULL | Reference to the invoice table |
| product_id | INT | FOREIGN KEY, NOT NULL | Reference to product_information table |
| batch_id | VARCHAR(50) | | Batch or serial number for the product |
| quantity | DECIMAL(10,2) | NOT NULL | Quantity of the product sold |
| rate | DECIMAL(10,2) | NOT NULL | Unit price of the product |
| discount | DECIMAL(10,2) | DEFAULT 0 | Discount amount for this line item |
| discount_per | DECIMAL(5,2) | | Discount percentage for this line item |
| vat_amnt | DECIMAL(10,2) | | VAT amount for this line item |
| vat_amnt_per | DECIMAL(5,2) | | VAT percentage for this line item |
| tax | DECIMAL(10,2) | | Additional tax amount for this line item |
| total_price | DECIMAL(10,2) | NOT NULL | Total price for this line item (quantity × rate - discount + tax) |
| status | TINYINT | DEFAULT 1 | Line item status |

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L424-L453)
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L580-L620)

## Database Schema and Relationships

The invoice data model is integrated with multiple related entities to support comprehensive financial management. The following diagram illustrates the relationships between invoices, line items, payments, and financial accounts.

```mermaid
erDiagram
INVOICE {
varchar(20) invoice_id PK
int customer_id FK
date date
decimal(10,2) total_amount
decimal(10,2) total_tax
varchar(20) invoice
text invoice_details
decimal(10,2) invoice_discount
decimal(10,2) total_discount
decimal(10,2) total_vat_amnt
decimal(10,2) paid_amount
decimal(10,2) due_amount
decimal(10,2) prevous_due
decimal(10,2) shipping_cost
int sales_by FK
tinyint status
tinyint payment_type
int bank_id FK
tinyint is_online
enum('yes','no') is_draft
tinyint is_fixed
tinyint is_dynamic
}
INVOICE_DETAILS {
varchar(15) invoice_details_id PK
int invoice_id FK
int product_id FK
varchar(50) batch_id
decimal(10,2) quantity
decimal(10,2) rate
decimal(10,2) discount
decimal(5,2) discount_per
decimal(10,2) vat_amnt
decimal(5,2) vat_amnt_per
decimal(10,2) tax
decimal(10,2) total_price
tinyint status
}
CUSTOMER_INFORMATION {
int customer_id PK
varchar(255) customer_name
text customer_address
varchar(50) customer_mobile
varchar(100) customer_email
tinyint status
}
PRODUCT_INFORMATION {
int product_id PK
varchar(255) product_name
varchar(100) product_model
decimal(10,2) price
varchar(20) unit
decimal(10,2) product_vat
text image
}
ACC_TRANSACTION {
int id PK
varchar(20) VNo
varchar(10) Vtype
varchar(20) referenceNo
date VDate
int COAID FK
text Narration
decimal(10,2) Debit
decimal(10,2) Credit
tinyint IsPosted
int CreateBy
datetime CreateDate
tinyint IsAppove
}
TAX_COLLECTION {
int id PK
int customer_id FK
date date
varchar(20) relation_id FK
decimal(10,2) tax0
decimal(10,2) tax1
decimal(10,2) tax2
decimal(10,2) tax3
decimal(10,2) tax4
decimal(10,2) tax5
decimal(10,2) tax6
decimal(10,2) tax7
decimal(10,2) tax8
decimal(10,2) tax9
}
INVOICE ||--o{ INVOICE_DETAILS : "contains"
INVOICE ||--|| CUSTOMER_INFORMATION : "billed to"
INVOICE ||--o{ ACC_TRANSACTION : "generates"
INVOICE ||--o{ TAX_COLLECTION : "includes"
INVOICE_DETAILS ||--|| PRODUCT_INFORMATION : "references"
```

**Diagram sources **
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L424-L453)
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L580-L620)

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L424-L453)
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L580-L620)

## Business Rules for Invoice Management

The invoice system implements several business rules to ensure data integrity and proper financial controls:

### Invoice Creation Rules
- Invoices must have a valid customer reference
- At least one product line item must be included
- The invoice date defaults to the current date if not specified
- Invoice numbers are automatically generated using a sequential numbering system
- Draft invoices can be saved without payment information and completed later
- Credit sales require approval based on customer credit limits

### Invoice Modification Rules
- Approved invoices cannot be directly modified; corrections require credit/debit notes
- Draft invoices can be edited until they are finalized
- Line items can be added or removed from draft invoices
- Price changes to products do not affect existing invoices (historical pricing is maintained)
- Discounts can be applied at both line item and invoice levels

### Status Management
- **Draft (status=0, is_draft='yes')**: Incomplete invoice that can be modified
- **Active (status=1, is_draft='no')**: Finalized invoice ready for payment
- **Paid**: When paid_amount equals total_amount + prevous_due
- **Partially Paid**: When paid_amount is greater than zero but less than total balance
- **Overdue**: When due_date has passed and payment is not complete

The system supports different sales types through the payment_type field:
- **1 (Cash)**: Full payment at time of sale
- **2 (Card)**: Payment via credit/debit card
- **3 (Credit Sale)**: Invoice created with zero paid amount, full amount due later
- **4 (Multi-Pay)**: Combination of cash, card, and other payment methods
- **5 (Draft)**: Temporary invoice that can be completed later

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L424-L453)
- [Invoice.php](file://application\modules\invoice\controllers\Invoice.php#L658-L682)

## Payment Processing and Financial Accounting

The invoice system integrates with the general ledger to ensure proper financial accounting for all transactions. When an invoice is created or paid, corresponding entries are made in the acc_transaction table to maintain double-entry accounting principles.

### Accounting Workflow
When an invoice is created, the system generates the following accounting entries:

```mermaid
sequenceDiagram
participant Invoice as Invoice Creation
participant GL as General Ledger
participant Customer as Customer Account
participant Revenue as Revenue Account
participant Tax as Tax Payable
participant Inventory as Inventory
participant COGS as Cost of Goods Sold
Invoice->>GL : Create Sales Voucher
GL->>Customer : Debit Customer Account (Total Invoice Amount)
GL->>Revenue : Credit Sales Revenue Account
GL->>Tax : Debit Tax Collected Account
GL->>Inventory : Credit Inventory Account
GL->>COGS : Debit Cost of Goods Sold Account
GL-->>Invoice : Confirmation
```

For payment processing, the system creates additional entries:

```mermaid
sequenceDiagram
participant Payment as Payment Processing
participant GL as General Ledger
participant Customer as Customer Account
participant Cash as Cash/Bank Account
Payment->>GL : Create Receipt Voucher
GL->>Customer : Credit Customer Account (Payment Amount)
GL->>Cash : Debit Cash/Bank Account
GL-->>Payment : Confirmation
```

The accounting entries are structured as follows:
- **Customer Receivable**: Debited for the total invoice amount
- **Sales Revenue**: Credited for the net sales amount (after discounts)
- **Tax Payable**: Debited for the tax amount collected
- **Inventory**: Credited for the cost of goods sold
- **Cost of Goods Sold**: Debited for the cost of goods sold
- **Cash/Bank**: Debited when payment is received
- **Customer Receivable**: Credited when payment is applied

The system uses predefined account codes from the acc_predefine_account table to ensure consistency in accounting entries. The Vtype field in acc_transaction distinguishes between different voucher types:
- **INV**: Invoice voucher
- **CV**: Cash voucher (for payments)
- **JV**: Journal voucher (for credit sales)

**Diagram sources **
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L580-L620)
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L613-L651)

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L580-L620)
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L613-L651)

## Query Patterns and Reporting

The invoice system supports various query patterns for operational and analytical purposes. The following are common query patterns used for invoice generation, aging reports, and revenue analysis.

### Invoice Generation Queries
```sql
-- Retrieve invoice details with line items
SELECT i.*, id.*, p.product_name, p.product_model 
FROM invoice i 
JOIN invoice_details id ON id.invoice_id = i.id 
JOIN product_information p ON p.product_id = id.product_id 
WHERE i.invoice_id = ?;

-- Get sales summary by date
SELECT DATE(i.date) as sale_date, 
       COUNT(DISTINCT i.id) as total_sales, 
       SUM(id.quantity) as total_qty, 
       SUM(id.total_price) as total_sales_amount
FROM invoice i
JOIN invoice_details id ON i.id = id.invoice_id
WHERE DATE(i.date) BETWEEN ? AND ?
GROUP BY DATE(i.date)
ORDER BY sale_date DESC;
```

### Aging Report Queries
```sql
-- Customer outstanding balances
SELECT c.customer_name, 
       SUM(i.due_amount) as total_due,
       SUM(CASE WHEN DATEDIFF(CURDATE(), i.date) <= 30 THEN i.due_amount ELSE 0 END) as current,
       SUM(CASE WHEN DATEDIFF(CURDATE(), i.date) BETWEEN 31 AND 60 THEN i.due_amount ELSE 0 END) as '31-60',
       SUM(CASE WHEN DATEDIFF(CURDATE(), i.date) BETWEEN 61 AND 90 THEN i.due_amount ELSE 0 END) as '61-90',
       SUM(CASE WHEN DATEDIFF(CURDATE(), i.date) > 90 THEN i.due_amount ELSE 0 END) as '90+'
FROM invoice i
JOIN customer_information c ON c.customer_id = i.customer_id
WHERE i.due_amount > 0
GROUP BY c.customer_id, c.customer_name;
```

### Revenue Analysis Queries
```sql
-- Monthly revenue by product category
SELECT p.product_name,
       YEAR(i.date) as year,
       MONTH(i.date) as month,
       SUM(id.quantity) as quantity_sold,
       SUM(id.total_price) as revenue,
       AVG(id.rate) as average_price
FROM invoice i
JOIN invoice_details id ON i.id = id.invoice_id
JOIN product_information p ON p.product_id = id.product_id
WHERE i.status = 1
GROUP BY p.product_id, p.product_name, YEAR(i.date), MONTH(i.date)
ORDER BY year DESC, month DESC, revenue DESC;

-- Sales performance by salesperson
SELECT u.first_name, u.last_name,
       COUNT(i.invoice_id) as total_invoices,
       SUM(i.total_amount) as total_sales,
       SUM(i.paid_amount) as collected,
       SUM(i.due_amount) as outstanding
FROM invoice i
JOIN users u ON u.user_id = i.sales_by
GROUP BY i.sales_by
ORDER BY total_sales DESC;
```

The system also supports filtered queries for invoice listing with search capabilities:
- Search by invoice number, customer name, or date range
- Filter by salesperson for user-specific views
- Sort by various columns including date, amount, and customer
- Pagination for large result sets

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L150-L190)
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L250-L350)

## Data Validation and Security

The invoice system implements comprehensive data validation and security controls to ensure data integrity and protect financial transactions.

### Data Validation Rules
- **Mandatory Fields**: Customer, date, and at least one product line item are required
- **Numeric Validation**: All monetary fields are validated for proper decimal format
- **Quantity Validation**: Product quantities must be positive values
- **Date Validation**: Invoice dates must be within the current financial year
- **Unique Constraints**: Invoice numbers must be unique
- **Referential Integrity**: All foreign key relationships are enforced

### Audit Trail and Change Tracking
The system maintains an audit trail through the following mechanisms:
- **acc_transaction table**: Records all financial impacts of invoice creation and payments
- **CreateBy and CreateDate fields**: Track who created the invoice and when
- **IsAppove field**: Indicates whether the transaction has been approved
- **Status field**: Tracks the lifecycle of the invoice

The system does not directly track field-level changes to invoices, but the creation of credit/debit notes for corrections provides an audit trail for adjustments.

### Security Controls
- **Role-Based Access Control**: Users must have appropriate permissions to create, edit, or view invoices
- **Financial Year Validation**: Prevents transactions outside the active financial year
- **Approval Workflow**: Certain operations require approval based on system settings
- **Input Sanitization**: All user inputs are sanitized to prevent SQL injection and XSS attacks
- **Session Validation**: All operations require authenticated user sessions

The system also includes business-level security controls:
- **Credit Limit Enforcement**: Prevents excessive credit sales to customers
- **Payment Validation**: Ensures payment amounts do not exceed invoice balances
- **Double Payment Prevention**: Prevents the same payment from being applied twice

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L424-L453)
- [Invoice.php](file://application\modules\invoice\controllers\Invoice.php#L658-L682)

## Sample Invoice Data

The following examples illustrate various invoice types and states in the system:

### Cash Sale Invoice
```json
{
  "invoice_id": "INV-2024-0001",
  "customer_id": 1001,
  "date": "2024-01-15",
  "total_amount": 1250.00,
  "total_tax": 125.00,
  "invoice": "0001",
  "paid_amount": 1250.00,
  "due_amount": 0.00,
  "prevous_due": 0.00,
  "payment_type": 1,
  "status": 1,
  "is_draft": "no",
  "line_items": [
    {
      "product_id": 5001,
      "product_name": "Office Chair",
      "quantity": 2,
      "rate": 500.00,
      "total_price": 1000.00
    },
    {
      "product_id": 5002,
      "product_name": "Desk Lamp",
      "quantity": 1,
      "rate": 250.00,
      "total_price": 250.00
    }
  ]
}
```

### Credit Sale Invoice
```json
{
  "invoice_id": "INV-2024-0002",
  "customer_id": 1002,
  "date": "2024-01-16",
  "total_amount": 800.00,
  "total_tax": 80.00,
  "invoice": "0002",
  "paid_amount": 0.00,
  "due_amount": 880.00,
  "prevous_due": 80.00,
  "payment_type": 3,
  "status": 1,
  "is_draft": "no",
  "line_items": [
    {
      "product_id": 5003,
      "product_name": "Printer",
      "quantity": 1,
      "rate": 800.00,
      "total_price": 800.00
    }
  ]
}
```

### Draft Invoice
```json
{
  "invoice_id": "DRAFT-2024-0001",
  "customer_id": 1003,
  "date": "2024-01-17",
  "total_amount": 1500.00,
  "total_tax": 150.00,
  "invoice": "0003",
  "paid_amount": 0.00,
  "due_amount": 0.00,
  "prevous_due": 0.00,
  "payment_type": 5,
  "status": 0,
  "is_draft": "yes",
  "line_items": [
    {
      "product_id": 5004,
      "product_name": "Conference Table",
      "quantity": 1,
      "rate": 1500.00,
      "total_price": 1500.00
    }
  ]
}
```

### Multi-Payment Invoice
```json
{
  "invoice_id": "INV-2024-0004",
  "customer_id": 1004,
  "date": "2024-01-18",
  "total_amount": 2000.00,
  "total_tax": 200.00,
  "invoice": "0004",
  "paid_amount": 2000.00,
  "due_amount": 0.00,
  "prevous_due": 0.00,
  "payment_type": 4,
  "status": 1,
  "is_draft": "no",
  "line_items": [
    {
      "product_id": 5005,
      "product_name": "Projector",
      "quantity": 1,
      "rate": 2000.00,
      "total_price": 2000.00
    }
  ],
  "payments": [
    {
      "method": "Cash",
      "amount": 1000.00
    },
    {
      "method": "Credit Card",
      "amount": 1000.00
    }
  ]
}
```

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L424-L453)
- [Invoice.php](file://application\modules\invoice\controllers\Invoice.php#L658-L682)

## Conclusion

The Invoices module in CAD_Account_Project provides a comprehensive solution for managing sales transactions and customer billing. The data model is designed to support the full lifecycle of invoice management from creation through payment, with robust integration to financial accounting systems. The entity structure captures all essential information about customer transactions, including detailed line items, tax calculations, and payment information.

Key strengths of the system include:
- Support for multiple payment types and sales scenarios
- Integration with general ledger accounting for double-entry bookkeeping
- Comprehensive business rules for invoice creation and modification
- Flexible query patterns for reporting and analysis
- Security controls and audit trails for financial transactions

The system effectively balances operational efficiency with financial control, providing a reliable foundation for sales and accounts receivable management. Future enhancements could include more detailed audit logging, automated credit limit checks, and integration with external payment gateways for online transactions.

**Section sources**
- [Invoice_model.php](file://application\modules\invoice\models\Invoice_model.php#L0-L1666)
- [Invoice.php](file://application\modules\invoice\controllers\Invoice.php#L0-L2066)