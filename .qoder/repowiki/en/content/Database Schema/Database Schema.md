# Database Schema

<cite>
**Referenced Files in This Document**   
- [install.sql](file://install/sql/install.sql)
- [database.php](file://application/config/database.php)
- [supplier_model.php](file://application/modules/supplier/models/Supplier_model.php)
- [Api_model.php](file://application/models/Api_model.php)
- [Offline_model.php](file://application/models/Offline_model.php)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
The CAD_Account_Project database schema is designed to manage core accounting functions including accounts, customers, suppliers, products, invoices, and transactions. The system follows a double-entry accounting model with comprehensive chart of accounts (COA) structure. This documentation provides a detailed analysis of the data model, entity relationships, business logic, and data access patterns used throughout the application.

## Project Structure
The project follows a modular MVC (Model-View-Controller) architecture with CodeIgniter framework. The database schema is primarily defined in SQL installation files, with business logic implemented in model classes. The application organizes functionality into modules such as accounts, customer, supplier, invoice, and HRM, each with their own controllers, models, and views.

```mermaid
graph TB
subgraph "Application"
A[Controllers]
B[Models]
C[Views]
end
subgraph "Database"
D[acc_coa]
E[acc_transaction]
F[customer_information]
G[supplier_information]
H[invoice]
I[product_information]
end
A --> B
B --> D
B --> E
B --> F
B --> G
B --> H
B --> I
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [database.php](file://application/config/database.php#L1-L99)

## Core Components
The core components of the database schema include the chart of accounts (acc_coa), transaction management (acc_transaction), customer and supplier information tables, and financial documents like invoices and purchase records. The system uses a hierarchical account structure with multiple levels of account classification.

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [Api_model.php](file://application/models/Api_model.php#L1-L545)

## Architecture Overview
The database architecture follows a traditional accounting system design with a central chart of accounts that serves as the foundation for all financial transactions. Each transaction is recorded with proper accounting principles including double-entry bookkeeping, voucher types, and approval workflows.

```mermaid
erDiagram
acc_coa ||--o{ acc_transaction : "has"
customer_information ||--o{ acc_coa : "linked"
supplier_information ||--o{ acc_coa : "linked"
invoice ||--o{ acc_transaction : "generates"
product_purchase ||--o{ acc_transaction : "generates"
acc_coa {
int id PK
int HeadCode
varchar HeadName
varchar PHeadName
int HeadLevel
tinyint IsActive
char HeadType
varchar customer_id
varchar supplier_id
varchar bank_id
varchar service_id
}
acc_transaction {
int ID PK
varchar VNo
varchar Vtype
date VDate
varchar COAID FK
text Narration
decimal Debit
decimal Credit
char IsAppove
int subType
int subCode
}
customer_information {
bigint customer_id PK
varchar customer_name
varchar customer_address
varchar customer_mobile
varchar customer_email
int status
}
supplier_information {
bigint supplier_id PK
varchar supplier_name
varchar address
varchar mobile
varchar email
int status
}
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)

## Detailed Component Analysis

### Chart of Accounts Analysis
The chart of accounts (acc_coa) table serves as the foundation of the accounting system, defining all financial accounts used in the organization. It supports a hierarchical structure with parent-child relationships and various account types.

```mermaid
classDiagram
class AccCoa {
+int id
+int HeadCode
+varchar HeadName
+varchar PHeadName
+varchar PHeadCode
+int HeadLevel
+tinyint IsActive
+tinyint IsTransaction
+tinyint IsGL
+int isCashNature
+int isBankNature
+char HeadType
+tinyint IsBudget
+tinyint IsDepreciation
+varchar customer_id
+varchar supplier_id
+varchar bank_id
+varchar service_id
+decimal DepreciationRate
+varchar CreateBy
+datetime CreateDate
+varchar UpdateBy
+datetime UpdateDate
+int isSubType
+int subType
+int isStock
+int isFixedAssetSch
+varchar noteNo
+varchar assetCode
+varchar depCode
}
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)

### Transaction Management Analysis
The transaction system (acc_transaction) implements double-entry accounting principles with proper voucher management, posting status, and approval workflows. Each transaction is linked to a chart of accounts entry and maintains audit trail information.

```mermaid
flowchart TD
Start([Transaction Entry]) --> ValidateInput["Validate Transaction Data"]
ValidateInput --> InputValid{"Input Valid?"}
InputValid --> |No| ReturnError["Return Validation Error"]
InputValid --> |Yes| CheckApproval["Check Approval Required"]
CheckApproval --> |Yes| SetPending["Set IsAppove=0"]
CheckApproval --> |No| SetApproved["Set IsAppove=1"]
SetPending --> PostTransaction
SetApproved --> PostTransaction
PostTransaction --> RecordTransaction["Insert into acc_transaction"]
RecordTransaction --> UpdateBalance["Update Account Balance"]
UpdateBalance --> End([Transaction Complete])
ReturnError --> End
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [Api_model.php](file://application/models/Api_model.php#L1-L545)

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [Api_model.php](file://application/models/Api_model.php#L1-L545)

### Customer and Supplier Management Analysis
The system manages customer and supplier information with integrated accounting functionality. The relationship between parties and accounts is established through foreign key references in the chart of accounts.

```mermaid
erDiagram
customer_information }|--|| acc_coa : "customer_id"
supplier_information }|--|| acc_coa : "supplier_id"
customer_information {
bigint customer_id PK
varchar customer_name
varchar customer_address
varchar customer_mobile
varchar customer_email
int status
}
supplier_information {
bigint supplier_id PK
varchar supplier_name
varchar address
varchar mobile
varchar email
int status
}
acc_coa {
int id PK
int HeadCode
varchar HeadName
varchar customer_id FK
varchar supplier_id FK
}
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L1-L481)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php#L1-L234)

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [supplier_model.php](file://application/modules/supplier/models/Supplier_model.php#L1-L481)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php#L1-L234)

## Dependency Analysis
The database schema shows clear dependencies between core entities. The chart of accounts serves as the central hub, with customer, supplier, and other business entities linking to it. Transactions depend on account codes, and financial documents generate transaction records.

```mermaid
graph TD
A[acc_coa] --> B[acc_transaction]
C[customer_information] --> A
D[supplier_information] --> A
E[invoice] --> B
F[product_purchase] --> B
G[financial_year] --> B
H[acc_subtype] --> A
I[acc_subcode] --> A
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)

## Performance Considerations
The database design includes several performance considerations:
- Indexes on frequently queried fields like COAID, VDate, and IsAppove in the acc_transaction table
- Normalized structure to reduce data redundancy
- Use of appropriate data types for storage efficiency
- Partitioning of financial data by fiscal year

The system could benefit from additional indexes on foreign keys and commonly searched fields to improve query performance, especially for reporting functions.

## Troubleshooting Guide
Common issues in the database schema include:
- Orphaned records when deleting suppliers/customers without proper cascade cleanup
- Transaction approval status inconsistencies
- Account balance calculation errors due to unposted transactions
- Foreign key constraint violations during data entry

The system provides audit trails through CreateBy, CreateDate, UpdateBy, and UpdateDate fields in most tables, which can help in troubleshooting data integrity issues.

**Section sources**
- [install.sql](file://install/sql/install.sql#L1-L4120)
- [Api_model.php](file://application/models/Api_model.php#L1-L545)
- [Offline_model.php](file://application/models/Offline_model.php#L1-L883)

## Conclusion
The CAD_Account_Project database schema provides a comprehensive foundation for accounting operations with well-defined entities for accounts, transactions, customers, suppliers, and financial documents. The design follows accounting best practices with double-entry bookkeeping and proper audit trails. The modular structure allows for extensibility while maintaining data integrity through referential constraints.

## Appendices
### Sample Data
**acc_coa sample:**
- HeadCode: 50202, HeadName: "Accounts Payable", HeadType: "L", IsActive: 1
- HeadCode: 10201, HeadName: "Cash", HeadType: "A", IsActive: 1

**customer_information sample:**
- customer_id: 1, customer_name: "Walking Customer", status: 1

**supplier_information sample:**
- supplier_id: 1, supplier_name: "Ahmed LLC", status: 1

### Data Access Patterns
Common queries include:
- Account balance calculations using SUM(Debit) - SUM(Credit) from acc_transaction
- Transaction history with joins between acc_transaction and acc_coa
- Customer/supplier ledger reports with date filtering
- Financial statement generation using account type filtering