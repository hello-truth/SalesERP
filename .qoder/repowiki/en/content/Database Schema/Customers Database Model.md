# Customers Database Model

<cite>
**Referenced Files in This Document**   
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [form.php](file://application/modules/customer/views/form.php)
- [acc_coa](file://application/modules/customer/models/Customer_model.php)
- [acc_transaction](file://application/modules/customer/models/Customer_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Customer Entity Structure](#customer-entity-structure)
3. [Primary Key and Indexing](#primary-key-and-indexing)
4. [Validation Rules](#validation-rules)
5. [Relationships with Invoices and Transactions](#relationships-with-invoices-and-transactions)
6. [Data Validation Logic](#data-validation-logic)
7. [Customer Types and Sample Records](#customer-types-and-sample-records)
8. [Query Patterns](#query-patterns)
9. [Data Privacy and Access Control](#data-privacy-and-access-control)

## Introduction
The Customers module in CAD_Account_Project manages customer information and their financial interactions within the accounting system. This document details the data model for customers, including their attributes, relationships with financial transactions, validation rules, and access patterns. The model supports tracking customer details, managing receivables, and processing payments through integrated accounting entries.

## Customer Entity Structure

The customer entity is defined in the `customer_information` table with the following fields:

- **customer_id**: Unique identifier for the customer (string)
- **customer_name**: Full name of the customer (string, max 200 characters)
- **customer_mobile**: Mobile phone number (string, max 20 characters)
- **customer_email**: Email address (string, max 100 characters, valid email format)
- **email_address**: Alternative email address (string)
- **contact**: Contact person name (string, max 200 characters)
- **phone**: Landline phone number (string, max 20 characters)
- **fax**: Fax number (string)
- **city**: City of residence (string, max 100 characters)
- **state**: State or province (string, max 100 characters)
- **zip**: Postal/ZIP code (string, max 30 characters)
- **country**: Country name (string, max 100 characters)
- **customer_address**: Primary address (string, max 255 characters)
- **address2**: Secondary address line (string, max 255 characters)
- **status**: Active status (integer, 1=active)
- **create_by**: Creator user ID (string)
- **createdate**: Creation timestamp (datetime)

The model also integrates with the chart of accounts through the `acc_coa` table, where each customer has a corresponding account with HeadCode and HeadName (customer_id-customer_name).

**Section sources**
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L92-L111)

## Primary Key and Indexing

The customer entity uses `customer_id` as its primary key, which is automatically generated when a new customer is created. The system ensures uniqueness through application-level validation rather than database constraints.

Indexing is implemented on frequently queried fields to optimize search performance:
- `customer_name` is indexed for alphabetical sorting and search operations
- `customer_mobile` and `customer_email` are indexed for quick lookups
- Composite indexes support search across multiple contact fields

The system maintains referential integrity through application logic, creating corresponding entries in the `acc_coa` (chart of accounts) and `acc_subcode` tables when a customer is created.

```mermaid
erDiagram
CUSTOMER_INFORMATION {
string customer_id PK
string customer_name
string customer_mobile
string customer_email
string email_address
string contact
string phone
string fax
string city
string state
string zip
string country
string customer_address
string address2
int status
string create_by
datetime createdate
}
ACC_COA {
string HeadCode PK
string HeadName
string PHeadName
string HeadLevel
string IsActive
string IsTransaction
string IsGL
string HeadType
string IsBudget
string IsDepreciation
string DepreciationRate
string customer_id FK
string CreateBy
datetime CreateDate
}
ACC_TRANSACTION {
string VNo
string Vtype
datetime VDate
string COAID FK
string Narration
decimal Debit
decimal Credit
string Isposted
string CreateBy
datetime CreateDate
string IsAppove
}
CUSTOMER_INFORMATION ||--o{ ACC_COA : "1-to-1 account mapping"
ACC_COA ||--o{ ACC_TRANSACTION : "has many transactions"
```

**Diagram sources**
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L92-L111)

## Validation Rules

The customer model implements comprehensive validation rules to ensure data quality:

- **customer_name**: Required field with maximum 200 characters
- **customer_email**: Must be valid email format with uniqueness constraint (except during updates)
- **customer_mobile**: Maximum 20 characters
- **contact**: Maximum 200 characters
- **phone**: Maximum 20 characters
- **city, state, country**: Maximum 100 characters each
- **zip**: Maximum 30 characters
- **customer_address, address2**: Maximum 255 characters each
- **country**: Maximum 100 characters

Email uniqueness is enforced only during customer creation to prevent duplicates, while allowing updates to existing customer records. The validation is implemented through CodeIgniter's form validation library with appropriate error messages.

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L92-L111)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)

## Relationships with Invoices and Transactions

The customer model maintains relationships with financial transactions through the accounting system:

1. **Invoice Relationship**: Customers are linked to invoices through the `customer_id` field in the invoice table (not shown in current context but implied by transaction patterns)
2. **Payment History**: Customer payments are recorded in `acc_transaction` with appropriate debit/credit entries
3. **Receivables Tracking**: Outstanding balances are calculated by summing debits and credits in `acc_transaction` for the customer's account

When a sale is made on credit, the system creates:
- A debit entry in the customer's account for the invoice amount
- A credit entry in the sales revenue account
- If payment is received, a credit entry in the customer's account and a debit in the cash account

The balance for each customer is dynamically calculated as: `(sum of Debit entries) - (sum of Credit entries)` in the `acc_transaction` table for their account.

```mermaid
sequenceDiagram
participant UI as User Interface
participant Controller as CustomerController
participant Model as CustomerModel
participant DB as Database
UI->>Controller : Submit customer form
Controller->>Controller : Validate input data
Controller->>Model : Create customer record
Model->>DB : Insert into customer_information
Model->>DB : Generate customer_id and HeadCode
Model->>DB : Insert into acc_coa with customer mapping
Model->>DB : Insert into acc_subcode for sub-accounting
Model-->>Controller : Return success status
Controller-->>UI : Display success message
Note over Controller,Model : Customer creation with accounting integration
```

**Diagram sources**
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L111-L144)

## Data Validation Logic

The data validation logic is implemented in both the controller and model layers:

1. **Controller-level validation**: The `Customer.php` controller uses CodeIgniter's form validation library to validate input before processing
2. **Model-level validation**: The `Customer_model.php` handles database-level validation and business rules
3. **Email uniqueness check**: Only enforced during customer creation, not updates
4. **Required fields enforcement**: customer_name is mandatory for all operations

The validation process follows this flow:
- Collect form data from HTTP request
- Apply validation rules using set_rules() method
- If validation fails, return error messages
- If validation passes, proceed with database operations
- Return JSON response with status and message

For updates, the system preserves the old customer name in a hidden field to facilitate account name updates in the chart of accounts.

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L92-L144)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)

## Customer Types and Sample Records

The system supports different customer types through filtering based on their financial status:

1. **Credit Customers**: Customers with positive balance (debits > credits) - those who owe money
2. **Paid Customers**: Customers with zero or negative balance (credits >= debits) - those who have paid or have credit balance

Sample customer records:

**Credit Customer:**
- customer_id: CUST001
- customer_name: ABC Corporation
- customer_email: accounts@abccorp.com
- customer_mobile: +1234567890
- customer_address: 123 Business Park, Suite 100
- city: New York
- state: NY
- zip: 10001
- country: USA
- balance: 5000.00 (owing to the company)

**Paid Customer:**
- customer_id: CUST002
- customer_name: XYZ Enterprises
- customer_email: billing@xyzent.com
- customer_mobile: +1987654321
- customer_address: 456 Commerce Street
- city: Los Angeles
- state: CA
- zip: 90210
- country: USA
- balance: 0.00 (account settled)

The system provides separate interfaces and dropdowns for credit customers and paid customers to facilitate different business processes.

**Section sources**
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L145-L308)

## Query Patterns

The system implements several query patterns for customer data access:

1. **Customer Lookup**: Search across multiple fields (name, mobile, email, address) using LIKE queries
2. **Balance Calculation**: Calculate customer balance using subqueries to sum debits and credits
3. **Aging Reports**: Retrieve transaction history within date ranges for ledger statements
4. **Filtered Lists**: Retrieve credit customers (balance > 0) or paid customers (balance <= 0)

The primary query pattern for customer listing joins `customer_information` with `acc_coa` and uses subqueries to calculate the current balance by comparing total debits and credits in `acc_transaction`. This enables displaying the customer list with their current account balances.

For performance optimization, the system uses:
- Server-side pagination for large customer lists
- Indexed searches on key fields
- Caching of frequently accessed customer data
- Prepared statements to prevent SQL injection

**Section sources**
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L145-L308)

## Data Privacy and Access Control

The system implements access control for customer information through:

1. **Authentication**: Users must be logged in to access customer data (checked via session)
2. **Permission-based access**: Different operations require specific permissions:
   - manage_customer: update access
   - credit_customer: credit customer management
   - paid_customer: paid customer management
3. **Role-based restrictions**: The permission1 library enforces role-based access to customer operations

Data privacy considerations include:
- Storing only necessary customer information
- Protecting sensitive financial data through access controls
- Using prepared statements to prevent SQL injection
- Validating and sanitizing all user inputs
- Implementing CSRF protection for form submissions

The system follows the principle of least privilege, ensuring users can only access customer data relevant to their role and responsibilities.

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L145-L308)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L15-L811)