# Core Features

<cite>
**Referenced Files in This Document**   
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [CAccount.php](file://application/modules/account/views/Class/CAccount.php)
- [CConManager.php](file://application/modules/account/views/Class/CConManager.php)
- [CResult.php](file://application/modules/account/views/Class/CResult.php)
- [Ccommon.php](file://application/modules/account/views/Class/Ccommon.php)
- [opening_balance_list.php](file://application/modules/account/views/opening_balance_list.php)
- [trial_balance_report.php](file://application/modules/account/views/trial_balance_report.php)
- [trial_balance_report_pdf.php](file://application/modules/account/views/trial_balance_report_pdf.php)
- [opening_balance.php](file://application/modules/account/views/opening_balance.php)
- [trial_balance.php](file://application/modules/account/views/trial_balance.php)
</cite>

## Table of Contents
1. [Chart of Accounts Management](#chart-of-accounts-management)
2. [Voucher Processing System](#voucher-processing-system)
3. [Financial Statement Generation](#financial-statement-generation)
4. [Opening Balance Management](#opening-balance-management)
5. [Audit Trails and Data Integrity](#audit-trails-and-data-integrity)
6. [User Interface and Programmatic Access](#user-interface-and-programmatic-access)

## Chart of Accounts Management

The CAD_Account_Project implements a hierarchical chart of accounts system that follows standard accounting principles with a multi-level structure. The system supports four levels of account hierarchy with parent-child relationships, enabling organizations to create a detailed and organized financial structure. Each account is identified by a unique HeadCode that follows a systematic numbering pattern, with asset accounts starting with "1", liabilities with "2", equity with "3", revenue with "4", and expenses with "5".

The chart of accounts supports various account attributes including HeadType (A=Asset, L=Liability, I=Income, E=Expense), HeadLevel (1-4), and transaction flags. Special account types can be designated as cash nature, bank nature, or fixed asset accounts with associated depreciation rates. The system allows for sub-type classification through the subType field, enabling additional categorization for reporting purposes. Accounts can be marked as active or inactive, and the system prevents deletion of accounts that have transaction history or child accounts.

The tree view interface provides a visual representation of the account hierarchy, allowing users to navigate through parent and child accounts. The system implements validation rules to prevent circular references and maintains referential integrity between parent and child accounts. When creating new accounts, the system automatically generates the next available HeadCode based on the parent account's code, ensuring sequential numbering within each branch of the hierarchy.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L100-L300)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L200-L300)
- [Ccommon.php](file://application/modules/account/views/Class/Ccommon.php#L1000-L1100)

## Voucher Processing System

The accounting system implements a comprehensive voucher processing system that supports four primary voucher types: debit vouchers, credit vouchers, contra vouchers, and journal vouchers. Each voucher type serves a specific accounting purpose and follows double-entry bookkeeping principles where every transaction affects at least two accounts with equal debit and credit amounts.

Debit vouchers (DV) are used to record transactions where funds are disbursed from an organization, with the debit amount posted to expense or asset accounts and the credit amount to cash or bank accounts. Credit vouchers (CV) record incoming funds, with credit amounts posted to income accounts and debit amounts to cash or bank accounts. Contra vouchers (CT) facilitate transfers between cash and bank accounts without affecting the organization's overall cash position. Journal vouchers (JV) provide flexibility for complex accounting entries that may involve multiple debit and credit accounts.

Each voucher contains essential information including voucher number (automatically generated with prefixes DV, CV, CT, or JV), transaction date, narration, ledger comments, and reference numbers. The system supports sub-accounting through the subType and subCode fields, allowing transactions to be linked to specific customers, suppliers, or other entities. Vouchers can include cheque information such as cheque number and date, and support both honour and non-honour transactions.

The voucher processing workflow includes creation, editing, and deletion functionality with appropriate permission controls. The system validates voucher entries to ensure debit and credit amounts balance before posting. Vouchers are stored in the acc_vaucher table with fields for VNo (voucher number), Vtype (voucher type), COAID (chart of accounts ID), Debit, Credit, and status indicators.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L800-L1200)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L800-L1200)
- [Ccommon.php](file://application/modules/account/views/Class/Ccommon.php#L2000-L2500)

## Financial Statement Generation

The CAD_Account_Project provides comprehensive financial statement generation capabilities including balance sheets, income statements, trial balances, and cash flow statements. These reports are generated based on the underlying transaction data and opening balances, providing accurate financial insights for decision-making.

The balance sheet report follows the standard accounting equation (Assets = Liabilities + Equity) and categorizes accounts into current assets, fixed assets, current liabilities, long-term liabilities, and equity. The system calculates net fixed assets by applying depreciation rates to asset accounts marked as fixed assets. The balance sheet can be generated for any date range, incorporating opening balances and all transactions within the period.

The income statement (profit and loss statement) categorizes revenue and expense accounts to calculate gross profit, operating profit, and net profit. Revenue accounts are typically at HeadLevel 4 with HeadType 'I', while expense accounts have HeadType 'E'. The system aggregates transaction amounts by account and presents them in a structured format showing total income, cost of goods sold, operating expenses, and net income.

The trial balance report provides a comprehensive listing of all ledger accounts with their debit and credit balances, serving as a fundamental tool for verifying the mathematical accuracy of the accounting system. The trial balance ensures that total debits equal total credits across all accounts. The system generates trial balances with and without opening balances, allowing users to view the current period's activity separately from beginning balances.

The cash flow statement categorizes cash movements into operating, investing, and financing activities. The system analyzes transactions involving cash and bank accounts to determine the net cash flow for each category. Opening and closing cash balances are calculated based on transaction history and opening balances.

All financial reports support PDF export functionality and can be customized with company branding elements such as logos and addresses. Reports include date filters, allowing users to generate statements for specific accounting periods.

```mermaid
flowchart TD
A[Transaction Entry] --> B[Voucher Processing]
B --> C[General Ledger]
C --> D[Trial Balance]
D --> E[Financial Statements]
E --> F[Balance Sheet]
E --> G[Income Statement]
E --> H[Cash Flow Statement]
C --> I[Sub-ledger Accounts]
I --> J[Customer Accounts]
I --> K[Supplier Accounts]
I --> L[Bank Accounts]
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2900-L3100)
- [trial_balance_report.php](file://application/modules/account/views/trial_balance_report.php#L50-L80)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2300-L3100)
- [trial_balance_report.php](file://application/modules/account/views/trial_balance_report.php#L1-L100)
- [trial_balance_report_pdf.php](file://application/modules/account/views/trial_balance_report_pdf.php#L1-L50)

## Opening Balance Management

The opening balance management system allows organizations to establish initial account balances when implementing the accounting system or at the beginning of a new financial year. Opening balances are critical for maintaining continuity in financial records and ensuring accurate reporting from the start of system usage.

The system stores opening balances in the acc_opening_balance table with fields for fyear (financial year ID), COAID (chart of accounts ID), subType, subCode, openDate, Debit, and Credit. Each opening balance entry is linked to a specific financial year, allowing organizations to maintain different opening balances for different accounting periods. The system prevents duplicate opening balances for the same account within the same financial year.

The user interface for opening balance management includes a form that allows users to select accounts from the chart of accounts, specify debit or credit amounts, and assign sub-accounts if applicable. The system validates that the total debits equal total credits before saving the opening balances, maintaining the fundamental accounting equation. Opening balances can be entered for all balance sheet accounts (assets, liabilities, and equity) but typically not for income and expense accounts, which are closed to retained earnings at year-end.

The system supports editing and deleting existing opening balances with appropriate permission controls. When deleting opening balances, the system records audit information including the user who performed the deletion and the timestamp. The opening balance list view displays all existing opening balances with pagination and filtering capabilities, showing the financial year, account name, sub-type, and debit/credit amounts.

Opening balances are integrated with ongoing accounting periods, serving as the starting point for all financial reports. When generating financial statements for a period, the system includes opening balances as the beginning balances and adds or subtracts transaction activity to calculate ending balances.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L600-L800)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1500-L1800)
- [opening_balance.php](file://application/modules/account/views/opening_balance.php#L1-L50)
- [opening_balance_list.php](file://application/modules/account/views/opening_balance_list.php#L1-L50)

## Audit Trails and Data Integrity

The CAD_Account_Project implements robust audit trails and data integrity controls to ensure the reliability and security of financial data. Every significant operation is logged through the addActivityLog function, which records the module, action type (create, update, delete), record ID, table name, action code, and the complete data payload.

The audit trail system captures all changes to financial records, including voucher creation, modification, and deletion, as well as changes to the chart of accounts and opening balances. Each log entry includes the user ID of the person who performed the action and the timestamp of when the action occurred. This comprehensive logging enables organizations to track the history of any financial record and identify who made changes and when.

Data integrity is maintained through multiple mechanisms including foreign key constraints, transaction validation, and permission controls. The system prevents deletion of accounts that have transaction history or child accounts, protecting the integrity of the chart of accounts. Voucher processing validates that debit and credit amounts balance before posting transactions. The system also implements financial year controls, preventing transactions from being posted to closed financial years.

The transaction posting mechanism follows a two-step process where vouchers are initially created with isApproved=0 and status=0, indicating they are pending approval. Authorized users can then approve vouchers, updating the isApproved flag to 1. This separation of duties enhances internal controls and prevents unauthorized transactions from affecting financial statements.

The system includes validation rules to prevent common data entry errors such as invalid dates, negative amounts where not permitted, and duplicate voucher numbers. Input validation is performed both at the client side through JavaScript and at the server side through CodeIgniter's form validation library.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L50-L100)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L100-L200)
- [Ccommon.php](file://application/modules/account/views/Class/Ccommon.php#L50-L100)

## User Interface and Programmatic Access

The CAD_Account_Project provides a comprehensive web interface for users to interact with the accounting features through an intuitive and responsive design. The system is built on the CodeIgniter PHP framework with modular architecture, allowing for organized code structure and easy maintenance. The user interface follows a consistent layout pattern with navigation menus, breadcrumbs, and action buttons that provide access to all accounting functions.

The chart of accounts is managed through a tree view interface that visually represents the hierarchical structure of accounts. Users can expand and collapse account groups, view account details, and perform CRUD operations directly from the tree view. The voucher entry forms provide dropdown selectors for accounts, date pickers for transaction dates, and input fields for amounts, narrations, and comments. The system includes client-side validation and feedback mechanisms to guide users through the data entry process.

Financial reports are presented in tabular formats with sorting, filtering, and pagination capabilities. Users can generate reports for custom date ranges and export them to PDF format for sharing and archiving. The system includes print-friendly versions of all reports with company branding elements.

For programmatic access, the system exposes functionality through the Accounts controller which extends MX_Controller, enabling module-based routing and access control. The controller methods handle HTTP requests for all accounting operations, validating user permissions before executing actions. While the current analysis does not reveal a formal API, the controller methods could be extended to provide RESTful endpoints for external integration.

The system implements role-based access control through the permission1 library, restricting access to accounting features based on user roles and permissions. This ensures that only authorized personnel can perform sensitive operations such as voucher approval, financial year closing, and account deletion.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L1-L50)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L50)
- [CConManager.php](file://application/modules/account/views/Class/CConManager.php#L1-L50)