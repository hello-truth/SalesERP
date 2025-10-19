# Customer API

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Customer List Endpoints](#customer-list-endpoints)
3. [Customer Balance Calculation](#customer-balance-calculation)
4. [Response Examples](#response-examples)
5. [Data Sources](#data-sources)

## Introduction
This document provides comprehensive API documentation for customer management endpoints in the CAD_Account_Project. The API enables retrieval of customer information with calculated balances from accounting transactions. The endpoints support pagination and filtering based on customer financial status (credit vs. paid customers). The system integrates customer information with accounting data to provide real-time balance calculations.

## Customer List Endpoints

### customer_list
Retrieves a paginated list of all customers with their calculated balances.

**HTTP Method**: GET  
**URL Pattern**: `/api/customer_list`  
**Parameters**:
- `start` (optional): Pagination offset (default: 0)
- `limit` (optional): Number of records to return (default: 15)

**Request Example**:  
`GET /api/customer_list?start=0&limit=15`

**Response Structure**:
- `status`: Response status ("ok" or "error")
- `customers`: Array of customer objects with balance information
- `total_val`: Total number of customers
- `csrf_test_name`: CSRF token for security

The endpoint supports three modes:
1. With `start=0`: Returns first page of customers
2. With `start>0`: Returns subsequent pages of customers
3. Without `start` parameter: Returns all customers without pagination

**Section sources**
- [Api.php](file://application/controllers/Api.php#L873-L895)
- [Api_model.php](file://application/models/Api_model.php#L262-L278)

### credit_customer_list
Retrieves customers with positive balances (credit customers).

**HTTP Method**: GET  
**URL Pattern**: `/api/credit_customers`  
**Parameters**:
- `start` (optional): Pagination offset

**Filtering Logic**:  
The endpoint filters customers where `customer_balance > 0`, indicating customers who owe money to the business.

**Use Case**:  
This endpoint is used to identify customers with outstanding payments, helping businesses manage accounts receivable and follow up on overdue invoices.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1013-L1028)
- [Api_model.php](file://application/models/Api_model.php#L737-L754)

### paid_customer_list
Retrieves customers with zero or negative balances (paid customers).

**HTTP Method**: GET  
**URL Pattern**: `/api/paid_customers`  
**Parameters**:
- `start` (optional): Pagination offset

**Filtering Logic**:  
The endpoint filters customers where `customer_balance <= 0`, indicating customers who have paid their dues (zero balance) or have credit balances (negative balance).

**Use Case**:  
This endpoint helps identify customers with settled accounts, useful for analyzing customer payment behavior and identifying loyal customers who consistently pay on time.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1041-L1058)
- [Api_model.php](file://application/models/Api_model.php#L770-L786)

## Customer Balance Calculation

### SQL Join with acc_coa Table
The customer balance is calculated by joining the `customer_information` table with the `acc_coa` (Account Chart of Accounts) table using the customer_id as the join key. This relationship allows linking customer records to their corresponding accounting ledger entries.

```sql
SELECT a.*, 
       ((SELECT IFNULL(SUM(Debit),0) FROM acc_transaction WHERE COAID = b.HeadCode AND IsAppove = 1) - 
        (SELECT IFNULL(SUM(Credit),0) FROM acc_transaction WHERE COAID = b.HeadCode AND IsAppove = 1)) AS customer_balance
FROM customer_information a
LEFT JOIN acc_coa b ON a.customer_id = b.customer_id
GROUP BY a.customer_id
```

**Diagram sources**
- [Api_model.php](file://application/models/Api_model.php#L262-L278)

### Balance Calculation Logic
The customer balance is calculated using the following formula:

**Customer Balance = Total Debits - Total Credits**

Where:
- **Debits**: Represent amounts the customer owes (invoices, charges)
- **Credits**: Represent payments made by the customer

The calculation considers only approved transactions (`IsAppove = 1`) to ensure data integrity. The balance is calculated by:
1. Summing all debit entries in the `acc_transaction` table for the customer's account
2. Summing all credit entries in the `acc_transaction` table for the customer's account
3. Subtracting total credits from total debits

For credit customers (positive balance), the total debits exceed total credits, indicating outstanding amounts owed. For paid customers (zero or negative balance), the total credits equal or exceed total debits, indicating settled accounts.

**Section sources**
- [Api_model.php](file://application/models/Api_model.php#L262-L278)
- [Api_model.php](file://application/models/Api_model.php#L737-L786)

## Response Examples

### Customer List Response
```json
{
  "response": {
    "status": "ok",
    "customers": [
      {
        "customer_id": "CUST001",
        "customer_name": "John Doe",
        "customer_address": "123 Main St",
        "customer_mobile": "555-1234",
        "customer_email": "john@example.com",
        "status": 1,
        "customer_balance": 250.00
      },
      {
        "customer_id": "CUST002",
        "customer_name": "Jane Smith",
        "customer_address": "456 Oak Ave",
        "customer_mobile": "555-5678",
        "customer_email": "jane@example.com",
        "status": 1,
        "customer_balance": 0.00
      }
    ],
    "total_val": 2,
    "csrf_test_name": "abc123xyz"
  }
}
```

### Credit Customers Response
```json
{
  "response": {
    "status": "ok",
    "customers": [
      {
        "customer_id": "CUST001",
        "customer_name": "John Doe",
        "customer_address": "123 Main St",
        "customer_mobile": "555-1234",
        "customer_email": "john@example.com",
        "status": 1,
        "customer_balance": 250.00
      },
      {
        "customer_id": "CUST003",
        "customer_name": "Bob Johnson",
        "customer_address": "789 Pine Rd",
        "customer_mobile": "555-9012",
        "customer_email": "bob@example.com",
        "status": 1,
        "customer_balance": 175.50
      }
    ],
    "total_val": 2
  }
}
```

### Paid Customers Response
```json
{
  "response": {
    "status": "ok",
    "customers": [
      {
        "customer_id": "CUST002",
        "customer_name": "Jane Smith",
        "customer_address": "456 Oak Ave",
        "customer_mobile": "555-5678",
        "customer_email": "jane@example.com",
        "status": 1,
        "customer_balance": 0.00
      },
      {
        "customer_id": "CUST004",
        "customer_name": "Alice Brown",
        "customer_address": "321 Elm St",
        "customer_mobile": "555-3456",
        "customer_email": "alice@example.com",
        "status": 1,
        "customer_balance": -50.00
      }
    ],
    "toal_val": 2
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L873-L1058)

## Data Sources
The customer management endpoints retrieve data from two primary sources:

1. **customer_information table**: Contains core customer details including:
   - Customer ID
   - Name
   - Address
   - Contact information
   - Status

2. **acc_transaction table**: Contains accounting transactions used for balance calculation, including:
   - Debit amounts
   - Credit amounts
   - Transaction approval status
   - Account identifiers (COAID)

The data integration occurs through the `acc_coa` (Chart of Accounts) table, which serves as a bridge between customer records and their financial transactions. Each customer has a corresponding account in the chart of accounts, allowing the system to calculate real-time balances by aggregating approved transactions.

The API combines these data sources to provide a comprehensive view of customers with their financial status, enabling effective customer relationship and accounts receivable management.

**Section sources**
- [Api_model.php](file://application/models/Api_model.php#L262-L278)
- [Api_model.php](file://application/models/Api_model.php#L737-L786)