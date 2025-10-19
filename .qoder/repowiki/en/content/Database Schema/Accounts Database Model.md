# Accounts Database Model

<cite>
**Referenced Files in This Document**   
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [install.sql](file://install/sql/install.sql)
- [opening_balance.php](file://application/modules/account/views/opening_balance.php)
- [edit_opening_balance.php](file://application/modules/account/views/edit_opening_balance.php)
- [subaccount_list.js](file://my-assets/js/admin_js/subaccount_list.js)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Entity Structure of Chart of Accounts](#entity-structure-of-chart-of-accounts)
3. [Field Definitions](#field-definitions)
4. [Primary and Foreign Key Relationships](#primary-and-foreign-key-relationships)
5. [Indexing Strategies](#indexing-strategies)
6. [Business Rules for Account Management](#business-rules-for-account-management)
7. [Schema Diagram](#schema-diagram)
8. [Sample Data](#sample-data)
9. [Data Access Patterns](#data-access-patterns)
10. [Data Integrity and Audit Trail](#data-integrity-and-audit-trail)
11. [Security Controls](#security-controls)

## Introduction
This document provides comprehensive documentation for the Accounts module in the CAD_Account_Project, focusing on the database model for financial accounting. The system implements a hierarchical chart of accounts with support for financial periods, opening balances, and transaction tracking. The data model supports standard accounting practices including double-entry bookkeeping, financial reporting, and audit trails.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L50)

## Entity Structure of Chart of Accounts
The chart of accounts is implemented as a hierarchical structure with multiple levels of account classification. The primary entity is `acc_coa` (Chart of Accounts) which contains financial accounts organized in a tree structure. Each account has a parent-child relationship through the `pheadcode` field, enabling multi-level financial classification.

The entity supports four levels of account hierarchy with the `HeadLevel` field indicating the depth in the tree. Accounts are classified into major financial categories through the `HeadType` field, which includes Assets (A), Liabilities (L), Income (I), and Expenses (E). The hierarchical structure allows for aggregation of financial data from detailed accounts to summary accounts.

The system also supports sub-accounts through the `acc_subcode` entity, which provides additional dimensionality for financial tracking. Sub-accounts are linked to account types through the `acc_subtype` entity, enabling tracking of financial data by customer, supplier, or other business dimensions.

```mermaid
erDiagram
acc_coa {
varchar HeadCode PK
varchar HeadName
varchar pheadcode FK
varchar HeadType
int HeadLevel
tinyint IsActive
tinyint IsTransaction
varchar assetCode
decimal DepreciationRate
int subType
}
acc_subcode {
int id PK
int subTypeId FK
varchar name
varchar referenceNo
tinyint status
}
acc_subtype {
int id PK
varchar subtypeName
}
financial_year {
int id PK
varchar yearName
date startDate
date endDate
tinyint status
}
acc_opening_balance {
int id PK
int fyear FK
varchar COAID FK
int subType
int subCode
date openDate
decimal Debit
decimal Credit
}
acc_coa ||--o{ acc_coa : "parent-child"
acc_coa ||--o{ acc_opening_balance : "has"
acc_subtype ||--o{ acc_subcode : "defines"
financial_year ||--o{ acc_opening_balance : "contains"
acc_subtype ||--o{ acc_opening_balance : "categorizes"
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L248-L288)
- [install.sql](file://install/sql/install.sql#L29)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L248-L288)
- [install.sql](file://install/sql/install.sql#L29)

## Field Definitions
The chart of accounts entity (`acc_coa`) contains comprehensive fields for financial account management:

**acc_coa fields:**
- `HeadCode`: Primary identifier for the account (varchar, 50) - serves as primary key
- `HeadName`: Descriptive name of the account (varchar, 100)
- `pheadcode`: Reference to parent account code (varchar, 50) - enables hierarchical structure
- `HeadType`: Financial classification (varchar, 1) - A=Asset, L=Liability, I=Income, E=Expense
- `HeadLevel`: Depth in the account hierarchy (int) - 1 to 4 levels supported
- `IsActive`: Status indicator (tinyint) - 1=Active, 0=Inactive
- `IsTransaction`: Indicates if account can have transactions (tinyint) - 1=Yes, 0=No
- `IsGL`: Indicates if account is a general ledger account (tinyint)
- `assetCode`: Code for fixed asset tracking (varchar, 50)
- `DepreciationRate`: Percentage rate for asset depreciation (decimal, 18,2)
- `subType`: Reference to subtype classification (int)
- `noteNo`: Reference number for financial notes (varchar, 50)

**acc_opening_balance fields:**
- `id`: Auto-increment primary key (int)
- `fyear`: Financial year reference (int) - foreign key to financial_year.id
- `COAID`: Account reference (varchar, 50) - foreign key to acc_coa.HeadCode
- `subType`: Subtype classification (int)
- `subCode`: Sub-account code (int)
- `openDate`: Date of opening balance (date)
- `Debit`: Opening debit amount (decimal, 18,2)
- `Credit`: Opening credit amount (decimal, 18,2)
- `CreateBy`: User who created the record (int)
- `CreateDate`: Timestamp of creation (datetime)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L498-L527)
- [install.sql](file://install/sql/install.sql#L29)

## Primary and Foreign Key Relationships
The accounts database model implements several critical relationships to maintain data integrity and support financial reporting:

The `acc_coa` table has a self-referencing foreign key relationship through the `pheadcode` field, which references the `HeadCode` field within the same table. This enables the hierarchical tree structure of the chart of accounts, where summary accounts can contain multiple sub-accounts.

The `acc_opening_balance` table has foreign key relationships with multiple entities:
- `fyear` references `financial_year.id` - links opening balances to specific financial periods
- `COAID` references `acc_coa.HeadCode` - links opening balances to specific accounts
- `subType` references `acc_subtype.id` - categorizes opening balances by subtype
- `subCode` references `acc_subcode.id` - links to specific sub-accounts

The `acc_subcode` table has a foreign key relationship with `acc_subtype` through the `subTypeId` field, establishing which subtypes can have sub-codes.

These relationships ensure referential integrity and enable comprehensive financial reporting across accounts, sub-accounts, and financial periods.

```mermaid
erDiagram
acc_coa ||--o{ acc_coa : "parent-child"
acc_coa ||--o{ acc_opening_balance : "has_opening_balance"
financial_year ||--o{ acc_opening_balance : "contains_opening_balance"
acc_subtype ||--o{ acc_subcode : "defines_structure"
acc_subtype ||--o{ acc_opening_balance : "categorizes"
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L248-L288)
- [install.sql](file://install/sql/install.sql#L29)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L248-L288)
- [install.sql](file://install/sql/install.sql#L29)

## Indexing Strategies
The accounts database model implements several indexing strategies to optimize performance for financial reporting and transaction processing:

The `acc_coa` table has indexes on:
- `HeadCode` (primary key) - ensures fast lookup by account code
- `pheadcode` - optimizes hierarchical queries and parent-child traversals
- `HeadType` and `HeadLevel` - enables fast filtering by account type and level
- `IsActive` - optimizes queries for active accounts only

The `acc_opening_balance` table has indexes on:
- `fyear` - optimizes queries by financial year
- `COAID` - enables fast account-based queries
- Composite index on `fyear` and `COAID` - optimizes period and account filtering

The `financial_year` table has indexes on:
- `status` - enables fast lookup of current financial year
- `startDate` and `endDate` - optimizes date range queries

These indexing strategies support the primary data access patterns of the system, including financial statement generation, trial balance calculations, and period-end reporting, ensuring acceptable performance even with large volumes of financial data.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L248-L288)
- [install.sql](file://install/sql/install.sql#L29)

## Business Rules for Account Management
The system implements several business rules for account creation, modification, and deletion:

Account creation follows a hierarchical pattern where parent accounts must exist before child accounts can be created. The system automatically generates `HeadCode` values based on the parent account code and sequence numbers. Accounts can only be created at levels 2-4, with level 1 being reserved for system-defined major categories.

Account modification is restricted based on transaction history. Accounts that have existing transactions cannot be modified or deleted, as determined by the `check_istransation_account` method in the Accounts_model. This prevents data integrity issues in financial records.

Account deletion follows a cascading rule where deleting a parent account automatically deletes all child accounts. However, this operation is only permitted if no transactions exist for any of the accounts in the hierarchy. The system performs comprehensive checks before allowing deletion.

Opening balances can only be set for active financial years and must be entered before any transactions are recorded for that period. The system validates that opening balances are entered for all active accounts at the start of a financial year.

Sub-accounts can be created, modified, and deleted independently, but their usage in transactions is controlled by the account configuration in `acc_coa`.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L383-L422)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L462-L500)

## Schema Diagram
The following diagram illustrates the complete schema for the accounts module, showing all entities and their relationships:

```mermaid
erDiagram
acc_coa {
varchar HeadCode PK
varchar HeadName
varchar pheadcode FK
varchar HeadType
int HeadLevel
tinyint IsActive
tinyint IsTransaction
varchar assetCode
decimal DepreciationRate
int subType
varchar noteNo
}
acc_subcode {
int id PK
int subTypeId FK
varchar name
varchar referenceNo
tinyint status
datetime created_date
int created_by
datetime updated_date
int updated_by
}
acc_subtype {
int id PK
varchar subtypeName
}
financial_year {
int id PK
varchar yearName
date startDate
date endDate
tinyint status
tinyint isCloseReq
datetime created_date
int created_by
}
acc_opening_balance {
int id PK
int fyear FK
varchar COAID FK
int subType
int subCode
date openDate
decimal Debit
decimal Credit
datetime CreateDate
int CreateBy
}
acc_coa ||--o{ acc_coa : "parent-child"
acc_coa ||--o{ acc_opening_balance : "has_opening_balance"
financial_year ||--o{ acc_opening_balance : "contains_opening_balance"
acc_subtype ||--o{ acc_subcode : "defines_structure"
acc_subtype ||--o{ acc_opening_balance : "categorizes"
acc_subcode ||--o{ acc_opening_balance : "specifies"
```

**Diagram sources**
- [install.sql](file://install/sql/install.sql#L29)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L248-L288)

## Sample Data
The following sample data illustrates standard account entries in the system:

**Chart of Accounts (acc_coa):**
- HeadCode: "10101", HeadName: "Current Assets", HeadType: "A", HeadLevel: 1, IsActive: 1
- HeadCode: "1010101", HeadName: "Cash", HeadType: "A", HeadLevel: 2, IsActive: 1, IsTransaction: 1
- HeadCode: "1010102", HeadName: "Bank", HeadType: "A", HeadLevel: 2, IsActive: 1, IsTransaction: 1
- HeadCode: "20101", HeadName: "Current Liabilities", HeadType: "L", HeadLevel: 1, IsActive: 1
- HeadCode: "2010101", HeadName: "Accounts Payable", HeadType: "L", HeadLevel: 2, IsActive: 1, IsTransaction: 1

**Financial Year (financial_year):**
- id: 1, yearName: "FY2023", startDate: "2023-01-01", endDate: "2023-12-31", status: 1

**Opening Balance (acc_opening_balance):**
- id: 1, fyear: 1, COAID: "1010101", openDate: "2023-01-01", Debit: 5000.00, Credit: 0.00
- id: 2, fyear: 1, COAID: "1010102", openDate: "2023-01-01", Debit: 10000.00, Credit: 0.00
- id: 3, fyear: 1, COAID: "2010101", openDate: "2023-01-01", Debit: 0.00, Credit: 2500.00

This sample data represents a typical setup for a new financial year with opening balances for cash, bank, and accounts payable.

**Section sources**
- [opening_balance.php](file://application/modules/account/views/opening_balance.php#L0-L29)
- [edit_opening_balance.php](file://application/modules/account/views/edit_opening_balance.php#L0-L27)

## Data Access Patterns
The system implements several data access patterns for financial reporting and transaction posting:

Financial reporting queries typically traverse the account hierarchy from summary to detail levels. The `get_charter_accounts_by_pheadNae` method in Accounts_model retrieves accounts by parent head name, enabling hierarchical reporting. Balance sheet and income statement generation follows a pattern of retrieving all accounts of a specific type (A/L for balance sheet, I/E for income statement) and calculating balances by aggregating transaction data.

Transaction posting follows a pattern of validating account status and financial period before recording entries. The system checks that accounts are active and belong to the current financial year before allowing transactions. Opening balance entry uses a form-based pattern with client-side validation and server-side processing in the `create_opening_balance` method.

Hierarchical data access uses recursive queries to traverse the account tree. The `dfs` method in Accounts_model implements depth-first traversal for rendering the chart of accounts in tree view. This pattern supports both read operations for display and write operations for account management.

Sub-account access follows a pattern of filtering by subtype. The `getSubcode` method retrieves sub-accounts for a specific subtype, enabling dimension-based financial analysis. This pattern supports customer, supplier, and other business dimension reporting.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2412-L2440)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L417-L452)

## Data Integrity and Audit Trail
The system implements comprehensive data integrity constraints and audit trail mechanisms:

Data integrity is maintained through foreign key constraints, check constraints, and application-level validation. The database enforces referential integrity between accounts, financial periods, and sub-accounts. Application logic prevents modification or deletion of accounts with transaction history.

The audit trail is implemented through activity logging in critical operations. The `addActivityLog` function is called in all create, update, and delete operations on financial data, recording the operation type, affected entity, user, and timestamp. This provides a complete history of changes to the financial data.

Opening balance modifications are tracked with before and after values, enabling reconstruction of financial history. The system prevents retroactive changes to closed financial periods, maintaining the integrity of historical financial statements.

Data validation occurs at multiple levels: client-side validation in forms, server-side validation in controllers, and database constraints. This multi-layered approach ensures data quality and prevents invalid financial entries.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L498-L527)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L417-L452)

## Security Controls
The system implements several security controls for sensitive financial data:

Access control is enforced through role-based permissions. The `permission1` library checks user permissions before allowing access to financial functions. Critical operations like account deletion and financial year closing require specific permissions.

Sensitive financial data is protected through input validation and SQL injection prevention. The CodeIgniter framework's query builder and input filtering prevent common security vulnerabilities. All user inputs are validated and sanitized before processing.

Financial data modification is restricted based on transaction history and period status. Accounts with transactions cannot be modified, preventing tampering with recorded financial data. Closed financial periods cannot be modified, ensuring the integrity of historical records.

Audit logs record all changes to financial data, providing accountability and enabling forensic analysis. The activity log includes user identification, timestamp, and operation details for all critical financial operations.

Data encryption is applied to sensitive fields in transit, and access to financial data is logged for compliance purposes.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L383-L422)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L462-L500)