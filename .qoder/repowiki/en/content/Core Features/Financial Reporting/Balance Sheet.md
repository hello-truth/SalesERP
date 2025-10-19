# Balance Sheet

<cite>
**Referenced Files in This Document**   
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php)
- [balance_sheet_pdf.php](file://application/modules/account/views/balance_sheet_pdf.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Balance Sheet Calculation Logic](#balance-sheet-calculation-logic)
3. [Account Categorization and Hierarchy](#account-categorization-and-hierarchy)
4. [Period-Based Filtering and Opening Balances](#period-based-filtering-and-opening-balances)
5. [Currency Handling](#currency-handling)
6. [Accounting Principle Validation](#accounting-principle-validation)
7. [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
8. [Report Customization and Extension](#report-customization-and-extension)
9. [Data Flow and Implementation](#data-flow-and-implementation)

## Introduction
The Balance Sheet feature provides a comprehensive financial statement that presents the financial position of an organization at a specific point in time. It follows the fundamental accounting equation where total assets equal the sum of liabilities and equity. The implementation supports multi-period comparison, hierarchical account presentation, and proper handling of opening balances across financial years. The system retrieves ledger data through structured SQL queries and processes it through PHP logic to generate both web and PDF representations of the balance sheet.

## Balance Sheet Calculation Logic
The balance sheet calculations are implemented through a hierarchical aggregation process that sums account balances by category and subcategory. The system distinguishes between asset, liability, and equity accounts, applying appropriate calculation logic based on account type. For asset accounts (HeadType 'A'), the balance is calculated as debit minus credit, while for liability and equity accounts (HeadType 'L' and 'E'), the balance is calculated as credit minus debit. The calculations consider both transactional data within the specified period and opening balances from the beginning of the financial year.

```mermaid
flowchart TD
Start([Balance Sheet Generation]) --> FilterPeriod["Apply Period Filter"]
FilterPeriod --> GetOpening["Retrieve Opening Balances"]
GetOpening --> FetchTransactions["Fetch Ledger Transactions"]
FetchTransactions --> CalculateSubtotals["Calculate Subcategory Totals"]
CalculateSubtotals --> AggregateCategories["Aggregate by Category"]
AggregateCategories --> ValidateEquation["Validate A = L + E"]
ValidateEquation --> GenerateReport["Generate Report Output"]
GenerateReport --> End([Report Ready])
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2412-L2440)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2692-L2719)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2412-L2440)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2692-L2719)

## Account Categorization and Hierarchy
The balance sheet organizes accounts in a hierarchical structure based on the chart of accounts. Accounts are categorized into three main sections: Assets, Liabilities, and Equity. Each section contains multiple levels of subcategories, with the system supporting up to four levels of account hierarchy. The hierarchical presentation is implemented through recursive processing of account relationships, where parent accounts aggregate the balances of their child accounts. The system uses the HeadLevel field to determine the account's position in the hierarchy and applies appropriate indentation in the presentation layer.

```mermaid
erDiagram
ACCOUNT {
string HeadCode PK
string HeadName
string PHeadCode FK
int HeadLevel
string HeadType
boolean IsActive
}
FINANCIAL_YEAR {
int id PK
string yearName
date startDate
date endDate
boolean status
}
OPENING_BALANCE {
int id PK
int fyear FK
string COAID FK
int subType
int subCode
date openDate
decimal Debit
decimal Credit
}
ACCOUNT ||--o{ OPENING_BALANCE : "has"
FINANCIAL_YEAR ||--o{ OPENING_BALANCE : "belongs to"
```

**Diagram sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2976-L3019)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L3291-L3330)

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2976-L3019)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L3291-L3330)

## Period-Based Filtering and Opening Balances
The balance sheet supports period-based filtering through date range parameters that allow users to generate reports for specific time periods. The system retrieves opening balances from the acc_opening_balance table, which stores the beginning balances for each financial year. When calculating period-end balances, the system combines the opening balance with all transactions that occurred within the specified period. For comparative reporting across multiple periods, the system retrieves opening balances and transaction data for each financial year, enabling side-by-side comparison of balance sheet positions.

```mermaid
sequenceDiagram
participant User as "User"
participant Controller as "Accounts Controller"
participant Model as "Accounts Model"
participant Database as "Database"
User->>Controller : Request Balance Sheet (Date Range)
Controller->>Model : get_balancedheet_summery(type, phead, fromDate, toDate)
Model->>Database : SELECT from acc_opening_balance
Database-->>Model : Opening Balances
Model->>Database : SELECT from acc_transaction (filtered by date)
Database-->>Model : Transaction Data
Model->>Model : Calculate Period Changes
Model->>Model : Aggregate by Category
Model-->>Controller : Hierarchical Balance Data
Controller-->>User : Render Balance Sheet
```

**Diagram sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L2060-L2087)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2947-L2979)

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L2060-L2087)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2947-L2979)

## Currency Handling
The balance sheet implementation includes currency handling through the system's configuration settings. The currency symbol is retrieved from the company settings and applied consistently across all monetary values in the report. All amounts are formatted with two decimal places and displayed with the appropriate currency symbol. The system does not currently support multi-currency conversion within the balance sheet, operating under the assumption that all transactions are recorded in the organization's base currency. The currency formatting is applied during the presentation layer, ensuring consistent display across web, PDF, and Excel outputs.

**Section sources**
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php#L100-L105)
- [balance_sheet_pdf.php](file://application/modules/account/views/balance_sheet_pdf.php#L50-L55)

## Accounting Principle Validation
The balance sheet implementation ensures adherence to fundamental accounting principles, particularly the accounting equation where total assets must equal the sum of liabilities and equity. The system validates this equation by calculating the totals for each section and comparing the sum of liabilities and equity against total assets. Any discrepancy would indicate potential data integrity issues. The hierarchical structure follows standard accounting practices with assets listed in order of liquidity, liabilities by maturity, and equity components in accordance with financial reporting standards. The system also maintains the integrity of opening and closing balances across financial year boundaries.

```mermaid
flowchart TD
A[Assets] --> |Calculate Total| A1[Total Assets]
L[Liabilities] --> |Calculate Total| L1[Total Liabilities]
E[Equity] --> |Calculate Total| E1[Total Equity]
L1 --> |Add| LE[Liabilities + Equity]
E1 --> LE
A1 --> |Compare| Validation[Validate A = L + E]
LE --> Validation
Validation --> |Match| Report[Generate Balance Sheet]
Validation --> |Mismatch| Alert[Data Integrity Alert]
```

**Diagram sources**
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php#L200-L210)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L2152-L2173)

**Section sources**
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php#L200-L210)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L2152-L2173)

## Common Issues and Troubleshooting
Common issues with the balance sheet typically involve misclassified accounts, incorrect period filtering, and data integrity problems. Misclassified accounts occur when accounts are assigned to the wrong category (asset, liability, or equity) in the chart of accounts, leading to incorrect balance sheet presentation. Period filtering issues can arise from incorrect date range selection or timezone handling. Performance optimization is critical for large datasets, as the balance sheet query must aggregate potentially thousands of transactions across multiple account levels. The system addresses performance through indexed database queries and efficient hierarchical processing algorithms.

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2835-L2855)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L2770-L2793)

## Report Customization and Extension
The balance sheet report can be customized and extended through several mechanisms. The current implementation supports comparative reporting across multiple financial years, allowing users to view balance sheet trends over time. The report layout can be modified by adjusting the view templates for web, PDF, and Excel outputs. Additional sections can be incorporated by extending the account hierarchy in the chart of accounts. Comparative periods are implemented through the financialyears array in the view layer, which allows for side-by-side comparison of balance sheet positions across different time periods.

**Section sources**
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php#L60-L65)
- [balance_sheet_pdf.php](file://application/modules/account/views/balance_sheet_pdf.php#L30-L35)

## Data Flow and Implementation
The balance sheet data flow begins with user input for the date range, which is processed by the Accounts controller. The controller invokes the Accounts_model to retrieve and aggregate the necessary financial data. The model executes SQL queries to fetch opening balances and transaction data, then processes this data to calculate period-end balances for each account. The hierarchical structure is built by recursively processing parent-child relationships in the chart of accounts. The final data structure is passed to the view layer, which renders the balance sheet in the appropriate format (web, PDF, or Excel).

```mermaid
graph TB
subgraph "Presentation Layer"
Web[Web Interface]
PDF[PDF Generator]
Excel[Excel Export]
end
subgraph "Application Layer"
Controller[Accounts Controller]
Model[Accounts Model]
end
subgraph "Data Layer"
DB[(Database)]
end
Web --> Controller
PDF --> Controller
Excel --> Controller
Controller --> Model
Model --> DB
DB --> Model
Model --> Controller
Controller --> Web
Controller --> PDF
Controller --> Excel
```

**Diagram sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)