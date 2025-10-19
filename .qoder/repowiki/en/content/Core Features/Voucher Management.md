# Voucher Management

<cite>
**Referenced Files in This Document**   
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php)
- [credit_voucher.php](file://application/modules/account/views/credit_voucher.php)
- [contra_voucher.php](file://application/modules/account/views/contra_voucher.php)
- [journal_voucher.php](file://application/modules/account/views/journal_voucher.php)
- [account.js](file://my-assets/js/admin_js/account.js)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Voucher Types and Business Rules](#voucher-types-and-business-rules)
3. [Data Model for Voucher Storage](#data-model-for-voucher-storage)
4. [Voucher Creation and Validation](#voucher-creation-and-validation)
5. [Double-Entry Accounting Implementation](#double-entry-accounting-implementation)
6. [Voucher Approval and Posting](#voucher-approval-and-posting)
7. [Voucher Numbering and Reversal](#voucher-numbering-and-reversal)
8. [UI Implementation for Dynamic Forms](#ui-implementation-for-dynamic-forms)
9. [Audit Trails and Data Integrity](#audit-trails-and-data-integrity)
10. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)

## Introduction

The Voucher Management system is a core component of the accounting module, designed to handle various types of financial transactions through different voucher types. This system implements double-entry accounting principles to ensure data integrity and accurate financial reporting. The system supports debit, credit, contra, and journal vouchers, each serving specific business purposes in the accounting workflow. The implementation follows a Model-View-Controller (MVC) architecture with clear separation between the user interface, business logic, and data storage layers.

The system is built on the CodeIgniter PHP framework and follows standard accounting practices for voucher management. It provides comprehensive functionality for creating, validating, approving, and posting vouchers to the general ledger. The design emphasizes data integrity, auditability, and user accessibility, with features like automatic voucher numbering, approval workflows, and reversal procedures.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

## Voucher Types and Business Rules

The system implements four primary voucher types, each with specific business rules and use cases:

**Debit Voucher (DV)**: Used to record transactions where funds are withdrawn from a bank or cash account. The debit voucher form requires selection of a credit account head (typically a bank or cash account) and one or more debit accounts. The system validates that the total debit amount equals the credit amount, maintaining the double-entry principle. Debit vouchers may include check details when transactions involve checks.

**Credit Voucher (CV)**: Used to record transactions where funds are deposited into a bank or cash account. The credit voucher form requires selection of a debit account head (typically a bank or cash account) and one or more credit accounts. Similar to debit vouchers, credit vouchers support check details and follow the same validation rules to ensure accounting balance.

**Contra Voucher (CT)**: Used to record transfers between bank and cash accounts within the same organization. Contra vouchers allow movement of funds from one account to another without affecting the overall cash position. The form requires specification of both the source and destination accounts, with equal debit and credit amounts.

**Journal Voucher (JV)**: Used for complex accounting entries that don't involve cash or bank accounts directly. Journal vouchers support multiple debit and credit entries across various accounts, enabling adjustment entries, accruals, and other non-cash transactions. This voucher type provides the most flexibility for accounting adjustments and corrections.

Each voucher type follows specific business rules regarding account selection, amount validation, and required documentation. The system enforces these rules through both client-side JavaScript validation and server-side PHP validation to prevent invalid entries.

```mermaid
flowchart TD
A[Voucher Types] --> B[Debit Voucher]
A --> C[Credit Voucher]
A --> D[Contra Voucher]
A --> E[Journal Voucher]
B --> F[Withdrawal from Bank/Cash]
C --> G[Deposit to Bank/Cash]
D --> H[Transfer between Accounts]
E --> I[Complex Accounting Entries]
```

**Diagram sources**
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)
- [credit_voucher.php](file://application/modules/account/views/credit_voucher.php#L1)
- [contra_voucher.php](file://application/modules/account/views/contra_voucher.php#L1)
- [journal_voucher.php](file://application/modules/account/views/journal_voucher.php#L1)

**Section sources**
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)
- [credit_voucher.php](file://application/modules/account/views/credit_voucher.php#L1)
- [contra_voucher.php](file://application/modules/account/views/contra_voucher.php#L1)
- [journal_voucher.php](file://application/modules/account/views/journal_voucher.php#L1)

## Data Model for Voucher Storage

The voucher data model is centered around the `acc_vaucher` database table, which stores all voucher transactions. Each voucher record contains essential information including voucher number (VNo), voucher type (Vtype), transaction date (VDate), chart of accounts ID (COAID), narration, ledger comments, debit and credit amounts, reverse account code (RevCodde), subtype information, approval status, and audit fields.

The data model supports double-entry accounting by storing each transaction as separate debit and credit entries linked by the same voucher number. This approach allows for flexible transaction structures while maintaining the fundamental accounting equation. The system uses the COAID field to reference the chart of accounts, ensuring all transactions are posted to valid accounts.

Subtype functionality is implemented through the `subType` and `subCode` fields, allowing vouchers to be associated with specific entities like customers, suppliers, or employees. This enables detailed reporting and analysis by entity type. The referenceNo field provides traceability to source documents, while the isApproved field controls the workflow state of each voucher.

The data model also includes relationships with other key tables:
- `acc_coa`: Chart of Accounts for account validation and lookup
- `financial_year`: Financial year information for period control
- `acc_subtype`: Subtype definitions for entity categorization
- `acc_subcode`: Subcode details for specific entity instances

This relational structure ensures data integrity and enables comprehensive financial reporting across multiple dimensions.

```mermaid
erDiagram
acc_vaucher {
string VNo PK
string Vtype
date VDate
string COAID FK
text Narration
text ledgerComment
decimal Debit
decimal Credit
string RevCodde FK
int subType
int subCode FK
boolean isApproved
string CreateBy
datetime CreateDate
string UpdateBy
datetime UpdateDate
int status
}
acc_coa {
string HeadCode PK
string HeadName
string PHeadCode FK
int HeadLevel
string HeadType
boolean IsActive
boolean IsTransaction
}
financial_year {
int id PK
string yearName
date startDate
date endDate
boolean status
}
acc_subtype {
int id PK
string subtypeName
}
acc_subcode {
int id PK
int subTypeId FK
string name
string referenceNo
}
acc_vaucher ||--o{ acc_coa : "COAID references HeadCode"
acc_vaucher ||--o{ financial_year : "fyear references id"
acc_vaucher ||--o{ acc_subtype : "subType references id"
acc_vaucher ||--o{ acc_subcode : "subCode references id"
acc_vaucher }|--|| acc_coa : "RevCodde references HeadCode"
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

## Voucher Creation and Validation

The voucher creation process follows a standardized workflow across all voucher types, with specific variations based on the voucher type. The process begins with the user accessing the appropriate voucher form through the accounting module interface. Each voucher type has a dedicated view file that renders the form with fields specific to that voucher type's requirements.

When creating a new voucher, the system automatically generates a unique voucher number based on the voucher type and a sequential counter. For example, debit vouchers are numbered with the prefix "DV-" followed by an incrementing number. This numbering scheme ensures uniqueness and provides immediate identification of the voucher type.

The validation process occurs at multiple levels:
1. **Client-side validation**: JavaScript functions validate form inputs in real-time, checking for required fields, numeric values, and balanced entries.
2. **Server-side validation**: The PHP controller and model perform comprehensive validation, including account existence checks, financial period validation, and double-entry balance verification.
3. **Database constraints**: The underlying database enforces data integrity through foreign key relationships and field constraints.

For debit and credit vouchers, the system validates that the selected account is a valid transaction account (IsTransaction = 1) and, when applicable, a bank or cash account (isBankNature = 1 or isCashNature = 1). The system also validates that the transaction date falls within the current financial year.

The creation process involves collecting voucher details through a dynamic form that allows multiple line items. Users can add or remove line items as needed, with JavaScript functions updating the total amounts in real-time. When the form is submitted, the data is processed by the appropriate controller method, which then calls the model to insert the voucher records into the database.

```mermaid
sequenceDiagram
participant User as "Accountant"
participant UI as "Web Interface"
participant Controller as "Accounts Controller"
participant Model as "Accounts Model"
participant Database as "Database"
User->>UI : Access voucher form
UI->>User : Display form with fields
User->>UI : Enter voucher details
UI->>UI : Validate inputs (JavaScript)
User->>UI : Submit form
UI->>Controller : Send voucher data
Controller->>Controller : Validate data
Controller->>Model : Call insert method
Model->>Model : Generate voucher number
Model->>Model : Validate account and amounts
Model->>Database : Insert voucher records
Database-->>Model : Confirmation
Model-->>Controller : Success status
Controller-->>UI : Redirect with message
UI->>User : Display success message
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)

## Double-Entry Accounting Implementation

The system strictly implements double-entry accounting principles, ensuring that every financial transaction affects at least two accounts with equal debit and credit amounts. This fundamental accounting concept is enforced at multiple levels of the application, from the user interface to the database layer.

At the core of the implementation is the `acc_vaucher` table structure, which requires both Debit and Credit fields for each transaction line. The system ensures that for any given voucher, the sum of all debit amounts equals the sum of all credit amounts. This balance is validated both on the client side through JavaScript calculations and on the server side through PHP validation before database insertion.

The implementation follows the traditional accounting equation: Assets = Liabilities + Equity. Each transaction maintains this balance by ensuring that debits always equal credits. When a user creates a voucher, the system requires them to specify both the account to be debited and the account to be credited, along with the corresponding amounts.

For debit vouchers, the system designates one credit account (typically a bank or cash account) and allows multiple debit accounts. The total of the debit amounts must equal the single credit amount. Conversely, credit vouchers have one debit account and multiple credit accounts, with the total credit amounts equaling the single debit amount.

Contra vouchers represent transfers between accounts of the same type (e.g., from one bank account to another), with equal debit and credit amounts. Journal vouchers provide the most flexibility, allowing multiple debit and credit entries across various accounts, as long as the total debits equal the total credits.

The system also implements proper account classification through the HeadType field in the chart of accounts (acc_coa table), which distinguishes between Asset (A), Liability (L), Income (I), and Expense (E) accounts. This classification ensures that transactions are recorded in the appropriate account types according to accounting principles.

```mermaid
flowchart TD
A[Double-Entry Accounting] --> B[Debit = Credit]
A --> C[Every Transaction Affects Two Accounts]
B --> D[Client-Side Validation]
B --> E[Server-Side Validation]
B --> F[Database Integrity]
C --> G[Debit Voucher: One Credit, Multiple Debits]
C --> H[Credit Voucher: One Debit, Multiple Credits]
C --> I[Contra Voucher: Transfer Between Accounts]
C --> J[Journal Voucher: Multiple Debits and Credits]
D --> K[JavaScript Calculation]
E --> L[PHP Validation]
F --> M[Foreign Key Constraints]
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)

## Voucher Approval and Posting

The voucher approval and posting process implements a workflow that separates voucher creation from ledger posting, providing a control mechanism for financial transactions. When a voucher is created, it is initially marked as unapproved (isApproved = 0) and does not affect the account balances. This allows for review and verification before the transaction impacts the financial statements.

The approval process is managed through the `approve_voucher` method in the Accounts_model class, which retrieves all unapproved vouchers for review. Authorized users can then approve vouchers individually or in batches, which updates the isApproved status to 1. Once approved, the voucher is considered "posted" to the ledger, and the transaction amounts are included in account balance calculations.

The system supports an auto-approval feature that can be configured through the web settings. When enabled, certain voucher types (such as customer payment receipts) are automatically approved upon creation, streamlining the workflow for routine transactions. This feature is controlled by the is_autoapprove_v setting in the web_setting table.

The posting process involves several key steps:
1. Validation of the voucher details and account balances
2. Update of the voucher status to approved
3. Inclusion of the transaction amounts in account balance calculations
4. Creation of audit trail entries

The system also maintains a separation between voucher creation and modification privileges. Once a voucher is approved, it cannot be directly edited; instead, corrections must be made through reversal vouchers or adjustment entries, preserving the audit trail.

For customer payment receipts, the system integrates voucher approval with invoice management, automatically updating the paid_amount and due_amount fields in the invoice table when a payment voucher is approved. This integration ensures that customer account balances are always up-to-date.

```mermaid
sequenceDiagram
participant User as "Accountant"
participant Controller as "Accounts Controller"
participant Model as "Accounts Model"
participant Database as "Database"
participant Invoice as "Invoice System"
User->>Controller : Create voucher
Controller->>Model : Process voucher data
Model->>Database : Insert unapproved voucher
Database-->>Model : Confirmation
Model-->>Controller : Success status
Controller-->>User : Display voucher
User->>Controller : Approve voucher
Controller->>Model : Call approval method
Model->>Model : Validate voucher
Model->>Database : Update isApproved status
alt Auto-approval enabled
Model->>Invoice : Update invoice balances
end
Database-->>Model : Confirmation
Model-->>Controller : Success status
Controller-->>User : Display confirmation
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

## Voucher Numbering and Reversal

The voucher numbering system implements a structured approach to ensure uniqueness and provide immediate identification of voucher types. Each voucher type has a specific prefix:
- Debit Voucher: "DV-"
- Credit Voucher: "CV-"
- Contra Voucher: "CT-"
- Journal Voucher: "JV-"

The numbering sequence is maintained independently for each voucher type, with the system retrieving the maximum existing number for the voucher type and incrementing it by one. This approach prevents conflicts between different voucher types and allows for easy identification of the voucher type from its number.

The `getMaxFieldNumber` method in the Accounts_model class handles the retrieval of the maximum voucher number for a given type. This method queries the database for the highest voucher number with the specified prefix and returns the numeric portion for incrementing. The new voucher number is then constructed by combining the prefix with the incremented number.

Voucher reversal is implemented as a control mechanism for correcting erroneous entries while maintaining an audit trail. When a user needs to reverse a voucher, the system creates a new voucher with the same details but opposite debit and credit amounts. This approach preserves the original transaction in the system while effectively canceling its impact on account balances.

The reversal process is restricted to approved vouchers that have not been part of a closed financial year (isyearClosed = 0). This prevents alterations to historical financial data that has been finalized. The system provides a dedicated interface for reversing vouchers, accessible through the voucher list view.

For unapproved vouchers, users can directly delete them through the delete functionality. However, once a voucher is approved, it cannot be deleted; it must be reversed instead. This control ensures that all financial transactions are traceable, even those that have been corrected.

The system also includes safeguards against duplicate voucher numbers and ensures that the numbering sequence is not disrupted by deletions or system errors. The use of database transactions during voucher creation further enhances data integrity.

```mermaid
flowchart TD
A[Voucher Numbering] --> B[Prefix by Type]
A --> C[Sequential Numbering]
A --> D[Independent Sequences]
B --> E[DV- for Debit]
B --> F[CV- for Credit]
B --> G[CT- for Contra]
B --> H[JV- for Journal]
C --> I[Retrieve Max Number]
C --> J[Increment and Assign]
D --> K[No Cross-Type Conflicts]
L[Voucher Reversal] --> M[Create Opposite Entry]
L --> N[Preserve Original]
L --> O[Approval Required]
L --> P[Year Closure Check]
M --> Q[Same Details, Inverted Amounts]
N --> R[Audit Trail Integrity]
O --> S[Only Approved Vouchers]
P --> T[Prevent Historical Changes]
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

## UI Implementation for Dynamic Forms

The user interface for voucher management implements dynamic forms that adapt to the specific requirements of each voucher type. The forms are built using PHP templates that generate HTML markup with embedded JavaScript for interactive functionality. Each voucher type has a dedicated view file that defines the form structure and field requirements.

The dynamic nature of the forms is achieved through JavaScript functions that allow users to add or remove line items as needed. For example, the `addaccountDebt` function in the account.js file enables users to add additional debit entries to a debit voucher, while the `deleteRowDebtv` function allows removal of existing entries. These functions manipulate the DOM to insert or remove table rows containing the voucher line item fields.

The forms include real-time validation and calculation features. As users enter amounts in the debit or credit fields, JavaScript functions automatically update the total amounts and verify that debits equal credits. The `calculationDebtv` function, for instance, recalculates the grand total whenever an amount is changed, providing immediate feedback to the user.

Account selection is enhanced with dynamic dropdowns that load account options from the chart of accounts. The forms also support subtype functionality, with the `load_subtypeOpen` function dynamically loading subtypes based on the selected account. This ensures that users can only select valid subtypes for each account.

The UI also includes conditional fields that appear based on user selections. For example, when a bank account is selected for a debit or credit voucher, fields for check number and check date become visible. This is controlled by the `isbanknature` div element and associated JavaScript that shows or hides these fields based on the selected account's bank nature status.

Form submission is handled through standard HTML forms with CSRF protection. The forms include hidden fields for security tokens and base URLs, ensuring secure processing of voucher data. Success and error messages are displayed using the framework's session flash data mechanism, providing feedback to users after form submission.

```mermaid
flowchart TD
A[Dynamic Form Structure] --> B[Add/Remove Line Items]
A --> C[Real-Time Calculations]
A --> D[Conditional Fields]
A --> E[Dynamic Dropdowns]
B --> F[JavaScript DOM Manipulation]
C --> G[Automatic Total Updates]
D --> H[Show/Hide Based on Selection]
E --> I[Load Options from Database]
F --> J[addaccountDebt Function]
F --> K[deleteRowDebtv Function]
G --> L[calculationDebtv Function]
H --> M[isbanknature Element]
I --> N[load_subtypeOpen Function]
```

**Diagram sources**
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)
- [account.js](file://my-assets/js/admin_js/account.js#L1)

**Section sources**
- [debit_voucher.php](file://application/modules/account/views/debit_voucher.php#L1)
- [account.js](file://my-assets/js/admin_js/account.js#L1)

## Audit Trails and Data Integrity

The system implements comprehensive audit trails to ensure data integrity and provide accountability for all voucher transactions. Every voucher operation is logged through the `addActivityLog` function, which records details of create, update, and delete operations. The audit logs capture essential information including the operation type, affected record ID, table name, operation code (1=create, 2=update, 3=delete), and the data involved in the operation.

The audit trail system is integrated throughout the voucher management process. When a voucher is created, an activity log entry is generated with operation code 1. When a voucher is updated, the system first deletes the existing voucher records and creates new ones, generating both delete (code 3) and create (code 1) log entries. This approach preserves the history of changes while maintaining data consistency.

Data integrity is enforced through multiple mechanisms:
1. **Database constraints**: Foreign key relationships ensure that all voucher entries reference valid accounts in the chart of accounts.
2. **Application-level validation**: The system validates account existence, financial period, and double-entry balance before processing any transaction.
3. **Workflow controls**: The approval process separates voucher creation from posting, providing a review mechanism.
4. **Immutable audit trail**: Once recorded, audit log entries cannot be modified or deleted.

The system also implements financial period control by linking vouchers to specific financial years. This prevents transactions from being recorded in closed periods and ensures that all entries are properly categorized by accounting period. The financial year status is checked before allowing voucher creation or modification.

For sensitive operations like voucher deletion, the system requires additional verification through JavaScript confirmation dialogs. This prevents accidental deletion of financial records. Approved vouchers cannot be deleted directly; they must be reversed through a formal process that creates a new voucher with opposite entries.

The audit trail information is stored in a dedicated activity log table, which can be queried for reporting and compliance purposes. The logs include timestamps, user IDs, and operation details, providing a complete history of all changes to voucher data.

```mermaid
flowchart TD
A[Audit Trail System] --> B[Activity Logging]
A --> C[Data Validation]
A --> D[Workflow Controls]
A --> E[Immutable Records]
B --> F[Operation Type]
B --> G[Record ID]
B --> H[Table Name]
B --> I[Operation Code]
B --> J[Data Snapshot]
C --> K[Account Validation]
C --> L[Period Validation]
C --> M[Balance Validation]
D --> N[Approval Workflow]
D --> O[Reversal Process]
E --> P[No Deletion of Logs]
E --> Q[History Preservation]
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)

## Common Issues and Troubleshooting

The Voucher Management system may encounter several common issues that require troubleshooting. Understanding these issues and their solutions is essential for maintaining system reliability and data accuracy.

**Voucher Numbering Conflicts**: Occasionally, the system may generate duplicate voucher numbers due to concurrent access or database transaction issues. This can be resolved by ensuring proper database locking during the numbering process and implementing retry logic for failed operations. The `getMaxFieldNumber` method should be wrapped in a transaction to prevent race conditions.

**Approval Workflow Bottlenecks**: When many vouchers accumulate in the unapproved state, it can create bottlenecks in the accounting process. This issue can be mitigated by implementing the auto-approval feature for routine transactions and setting up regular approval schedules. The system should also provide reports to monitor the volume of unapproved vouchers.

**Financial Period Errors**: Users may attempt to create vouchers with dates outside the current financial year. The system should provide clear error messages and automatically default to the current financial year date. The financial year validation should be performed both on the client side and server side to prevent invalid entries.

**Account Balance Discrepancies**: In rare cases, account balances may not match expected values due to unapproved vouchers being included in calculations. This can be resolved by ensuring that balance calculations only include approved vouchers (isApproved = 1). Regular reconciliation reports should be run to identify and correct any discrepancies.

**Subtype Configuration Issues**: Problems may arise when subtypes are not properly configured for accounts that require them. The system should validate subtype requirements when accounts are selected and provide clear guidance to users. The `load_subtypeOpen` function should handle cases where no subtypes are available for an account.

**Performance Degradation**: As the volume of voucher data grows, performance may degrade, particularly for voucher listing and reporting functions. This can be addressed by implementing database indexing on key fields like VNo, Vtype, and VDate, and by optimizing the database queries used in the voucher listing methods.

**Integration Failures**: When the system fails to update related records (such as invoice balances when customer payments are approved), it can create data inconsistencies. This issue can be resolved by ensuring that all related updates are performed within database transactions, so that either all updates succeed or all are rolled back.

Regular system monitoring, comprehensive logging, and proactive maintenance can prevent many of these issues. The system should also include diagnostic tools and reports to help identify and resolve problems quickly.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2006)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L4)