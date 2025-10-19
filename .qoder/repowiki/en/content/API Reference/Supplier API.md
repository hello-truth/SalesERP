# Supplier API

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
- [Supplier.php](file://application/modules/supplier/controllers/Supplier.php)
- [Supplier_model.php](file://application/modules/supplier/models/Supplier_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Supplier List Endpoint](#supplier-list-endpoint)
3. [Supplier Ledger Endpoint](#supplier-ledger-endpoint)
4. [Supplier Search Endpoint](#supplier-search-endpoint)
5. [Data Sources and Relationships](#data-sources-and-relationships)
6. [Examples](#examples)

## Introduction
This document provides comprehensive API documentation for supplier management endpoints in the CAD_Account_Project. It details the HTTP methods, URL patterns, request/response schemas, and underlying data logic for supplier listing, transaction history, and search functionality. The documentation covers the supplier_list, suppliers_ledger, and supplier_search endpoints, explaining their parameters, response structures, and business logic.

## Supplier List Endpoint

The `supplier_list` endpoint retrieves a paginated list of suppliers with their calculated account balances.

**HTTP Method**: GET  
**URL Pattern**: `/api/supplier_list?start={offset}`

### Request Parameters
- `start` (integer): Pagination offset. When 0 or not provided, starts from the beginning.

### Response Structure
The response contains a list of suppliers with their details and calculated balance:
- `supplier_id`: Unique identifier for the supplier
- `supplier_name`: Name of the supplier
- `mobile`: Mobile contact number
- `address`: Supplier's address
- `address2`: Secondary address line
- `emailnumber`: Email address
- `contact`: Contact person
- `phone`: Phone number
- `fax`: Fax number
- `city`: City
- `state`: State/province
- `zip`: ZIP/postal code
- `country`: Country
- `balance`: Calculated account balance (Debit - Credit)

### Balance Calculation Logic
The supplier balance is calculated by joining the `supplier_information` table with the `acc_coa` (account chart of accounts) table, then computing the difference between total debits and credits from the `acc_transaction` table:

```sql
SELECT 
    a.*,
    b.HeadCode,
    ((SELECT IFNULL(SUM(Debit),0) FROM acc_transaction WHERE COAID = b.HeadCode AND IsAppove = 1) - 
     (SELECT IFNULL(SUM(Credit),0) FROM acc_transaction WHERE COAID = b.HeadCode AND IsAppove = 1)) AS balance
FROM supplier_information a
LEFT JOIN acc_coa b ON a.supplier_id = b.supplier_id
GROUP BY a.supplier_id
```

The balance represents the outstanding amount owed to the supplier (positive balance) or advance payments made (negative balance).

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1139-L1183)
- [Api_model.php](file://application/models/Api_model.php#L245-L258)

## Supplier Ledger Endpoint

The `suppliers_ledger` endpoint retrieves the transaction history for a specific supplier within a date range.

**HTTP Method**: GET  
**URL Pattern**: `/api/supplier_ledger?supplier_id={id}&from_date={start}&to_date={end}&start={limit_start}`

### Request Parameters
- `supplier_id` (string): The unique identifier of the supplier
- `from_date` (date): Start date for transaction filtering (YYYY-MM-DD format)
- `to_date` (date): End date for transaction filtering (YYYY-MM-DD format)
- `start` (integer): Pagination offset for the results

### Response Structure
The response contains a list of transaction records:
- `VNo`: Voucher number
- `Vtype`: Transaction type
- `VDate`: Transaction date
- `COAID`: Chart of Accounts ID
- `Narration`: Transaction description
- `Debit`: Debit amount
- `Credit`: Credit amount
- `IsPosted`: Posting status
- `CreateBy`: Creator ID
- `CreateDate`: Creation timestamp
- `IsAppove`: Approval status
- `HeadName`: Account head name

### Query Logic
The endpoint joins the `acc_transaction` table with the `acc_coa` table to retrieve all approved transactions for the specified supplier within the date range:

```sql
SELECT a.*, b.HeadName, DATE(a.CreateDate) as CreateDate
FROM acc_transaction a
JOIN acc_coa b ON a.COAID = b.HeadCode
WHERE b.supplier_id = {supplier_id}
AND a.VDate >= {from_date}
AND a.VDate <= {to_date}
AND a.IsAppove = 1
ORDER BY a.VDate DESC
```

This ledger provides a complete financial history of transactions with the supplier, useful for reconciliation and financial reporting.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1550-L1593)
- [Api_model.php](file://application/models/Api_model.php#L345-L362)

## Supplier Search Endpoint

The `supplier_search` endpoint allows searching for suppliers by name or mobile number.

**HTTP Method**: GET  
**URL Pattern**: `/api/supplier_search?search={query}`

### Request Parameters
- `search` (string): Search query to match against supplier name or mobile number

### Response Structure
The response structure is identical to the supplier_list endpoint, containing supplier details and calculated balance for all matching suppliers.

### Matching Logic
The search functionality performs a case-insensitive pattern match against both the supplier name and mobile number fields:

```sql
SELECT 
    a.*,
    b.HeadCode,
    ((SELECT IFNULL(SUM(Debit),0) FROM acc_transaction WHERE COAID = b.HeadCode AND IsAppove = 1) - 
     (SELECT IFNULL(SUM(Credit),0) FROM acc_transaction WHERE COAID = b.HeadCode AND IsAppove = 1)) AS balance
FROM supplier_information a
LEFT JOIN acc_coa b ON a.supplier_id = b.supplier_id
WHERE a.supplier_name LIKE '%{search}%'
OR a.mobile LIKE '%{search}%'
ORDER BY a.supplier_name ASC
```

The search uses a "both" pattern match, meaning the query can match any part of the supplier name or mobile number. This allows for flexible searching when the complete supplier details are not known.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1589-L1628)
- [Api_model.php](file://application/models/Api_model.php#L365-L379)

## Data Sources and Relationships

The supplier management system relies on three primary data sources:

1. **supplier_information**: Contains core supplier details (name, contact information, address)
2. **acc_coa**: Accounting chart of accounts that links suppliers to their financial accounts
3. **acc_transaction**: Records all financial transactions with suppliers

### Database Relationships
The tables are related through the supplier_id field:
- `supplier_information.supplier_id` is the primary key
- `acc_coa.supplier_id` is a foreign key linking to supplier_information
- `acc_transaction.COAID` references `acc_coa.HeadCode` to identify the accounting entry

### Use Cases
- **Supplier Ledger**: Used for financial reconciliation, tracking payment history, and generating supplier statements
- **Supplier Search**: Used when quickly locating suppliers by partial name or contact information, particularly useful in point-of-sale or order entry scenarios

**Section sources**
- [Api_model.php](file://application/models/Api_model.php#L245-L258)
- [Api_model.php](file://application/models/Api_model.php#L345-L362)
- [Api_model.php](file://application/models/Api_model.php#L365-L379)

## Examples

### Supplier List Request
```
GET /api/supplier_list?start=0
```

### Supplier List Response
```json
{
  "response": {
    "status": "ok",
    "suppliers": [
      {
        "supplier_id": "SUP001",
        "supplier_name": "ABC Supplies",
        "mobile": "1234567890",
        "address": "123 Main St",
        "balance": 2500.00
      }
    ],
    "total_val": 15
  }
}
```

### Supplier Ledger Request
```
GET /api/supplier_ledger?supplier_id=SUP001&from_date=2023-01-01&to_date=2023-12-31&start=0
```

### Supplier Ledger Response
```json
{
  "response": {
    "status": "ok",
    "ledgers": [
      {
        "VNo": "V001",
        "Vtype": "Purchase",
        "VDate": "2023-06-15",
        "Narration": "Purchase of goods",
        "Debit": 1000.00,
        "Credit": 0,
        "HeadName": "SUP001-ABC Supplies"
      }
    ],
    "permission": "write"
  }
}
```

### Supplier Search Request
```
GET /api/supplier_search?search=ABC
```

### Supplier Search Response
```json
{
  "response": {
    "status": "ok",
    "suppliers": [
      {
        "supplier_id": "SUP001",
        "supplier_name": "ABC Supplies",
        "mobile": "1234567890",
        "address": "123 Main St",
        "balance": 2500.00
      }
    ]
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1139-L1628)
- [Api_model.php](file://application/models/Api_model.php#L245-L379)