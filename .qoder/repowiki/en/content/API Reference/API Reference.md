# API Reference

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
- [newApi_model.php](file://application/models/newApi_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Authentication Mechanism](#authentication-mechanism)
3. [API Endpoints](#api-endpoints)
4. [Request/Response Schema](#requestresponse-schema)
5. [Error Handling](#error-handling)
6. [Rate Limiting and Security](#rate-limiting-and-security)
7. [Client Implementation Guidelines](#client-implementation-guidelines)
8. [Performance Optimization](#performance-optimization)

## Introduction
The CAD_Account_Project provides a comprehensive RESTful API for managing accounting operations programmatically. The API is implemented through the `Api.php` controller and supported by two model classes: `Api_model.php` (current implementation) and `newApi_model.php` (newer implementation). This documentation covers all available endpoints for retrieving account balances, creating transactions, managing products and customers, generating reports, and performing administrative functions.

The API follows REST principles with JSON as the primary data format for requests and responses. It supports various operations including CRUD operations for products, customers, suppliers, categories, and units, as well as financial transactions, reporting, and system management functions.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L4-L25)

## Authentication Mechanism
The API uses a token-based authentication system implemented in the `Api.php` controller. Users authenticate by providing their email and password through the login endpoint, which returns a session token that must be included in subsequent requests.

The authentication process involves:
1. Client sends email and password to the `/login` endpoint
2. Server validates credentials against the database
3. Upon successful authentication, the server returns a user data object containing a CSRF token
4. Clients must include this token in subsequent requests for validation

The password is hashed using MD5 with a prefix 'gef' before comparison with stored values. The authentication system also includes password recovery functionality that sends temporary passwords via email.

```mermaid
sequenceDiagram
participant Client
participant ApiController
participant Database
Client->>ApiController : POST /login?email=user@example.com&password=secret
ApiController->>Database : Query user_login table
Database-->>ApiController : Return user record
ApiController->>ApiController : Validate password (md5('gef'+password))
ApiController-->>Client : {status : "ok", user_data : {...}, csrf_test_name : "token"}
```

**Diagram sources**
- [Api.php](file://application/controllers/Api.php#L160-L263)

## API Endpoints

### Company Information
Retrieves company information from the system.

**Endpoint**: `GET /companyinfo`  
**Response**: Company information including name, address, contact details, and logo.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L24-L38)
- [Api_model.php](file://application/models/Api_model.php#L9-L20)

### User Management
Handles user registration, login, profile management, and password changes.

#### User Registration
**Endpoint**: `GET /user_registration`  
**Parameters**: firstname, lastname, companyname, address, email, phone, password  
**Response**: Success or error message indicating registration status.

#### Login
**Endpoint**: `GET /login`  
**Parameters**: email, password  
**Response**: User data including session token on successful authentication.

#### User Profile Update
**Endpoint**: `POST /user_update`  
**Parameters**: id, firstname, lastname, email, old_password, company_name, address, logo  
**Response**: Updated user information or error message.

#### Password Change
**Endpoint**: `GET /change_password`  
**Parameters**: id, old_password, new_password  
**Response**: Success or error message indicating password change status.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L44-L388)

### Product Management
Provides endpoints for managing product information, including creation, retrieval, update, and deletion.

#### Product List
**Endpoint**: `GET /product_list`  
**Parameters**: start (pagination)  
**Response**: List of products with stock information, QR codes, and barcodes.

#### Insert Product
**Endpoint**: `POST /insert_product`  
**Parameters**: product details including name, category, price, supplier information  
**Response**: Success or error message indicating insertion status.

#### Product Update
**Endpoint**: `POST /Update_product`  
**Parameters**: product_id and updated product details  
**Response**: Success or error message indicating update status.

#### Delete Product
**Endpoint**: `GET /delete_product`  
**Parameters**: product_id  
**Response**: Success or error message indicating deletion status.

#### Product Search
**Endpoint**: `GET /search_product`  
**Parameters**: search query  
**Response**: List of products matching the search criteria.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L426-L729)
- [Api_model.php](file://application/models/Api_model.php#L23-L44)

### Category Management
Handles product category operations.

#### Category List
**Endpoint**: `GET /category_list`  
**Parameters**: start (pagination)  
**Response**: List of product categories.

#### Insert Category
**Endpoint**: `GET /insert_category`  
**Parameters**: category_name  
**Response**: Success or error message indicating insertion status.

#### Update Category
**Endpoint**: `GET /update_category`  
**Parameters**: id, category_name  
**Response**: Success or error message indicating update status.

#### Delete Category
**Endpoint**: `GET /delete_category`  
**Parameters**: id  
**Response**: Success or error message indicating deletion status.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L741-L872)

### Customer Management
Provides functionality for managing customer information and transactions.

#### Customer List
**Endpoint**: `GET /customer_list`  
**Parameters**: start (pagination)  
**Response**: List of customers with current balances.

#### Insert Customer
**Endpoint**: `GET /insert_customer`  
**Parameters**: customer_name, address, mobile, email, previous_balance  
**Response**: Success or error message indicating insertion status.

#### Customer Search
**Endpoint**: `GET /customer_search`  
**Parameters**: search query  
**Response**: List of customers matching the search criteria.

#### Customer Update
**Endpoint**: `GET /customer_update`  
**Parameters**: customer_id, customer_name, address, mobile, email  
**Response**: Success or error message indicating update status.

#### Delete Customer
**Endpoint**: `GET /delete_customer`  
**Parameters**: id  
**Response**: Success or error message indicating deletion status.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L873-L1199)

### Supplier Management
Handles supplier information and transactions.

#### Supplier List
**Endpoint**: `GET /supplier_list`  
**Parameters**: start (pagination)  
**Response**: List of suppliers with current balances.

#### Insert Supplier
**Endpoint**: `GET /insert_supplier`  
**Parameters**: supplier_name, address, mobile, details, previous_balance  
**Response**: Success or error message indicating insertion status.

#### Supplier Update
**Endpoint**: `GET /supplier_update`  
**Parameters**: supplier_id, supplier_name, address, mobile, details  
**Response**: Success or error message indicating update status.

#### Delete Supplier
**Endpoint**: `GET /delete_supplier`  
**Parameters**: id  
**Response**: Success or error message indicating deletion status.

#### Supplier Search
**Endpoint**: `GET /supplier_search`  
**Parameters**: search query  
**Response**: List of suppliers matching the search criteria.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1200-L1599)

### Unit Management
Manages measurement units for products.

#### Unit List
**Endpoint**: `GET /unit_list`  
**Parameters**: start (pagination)  
**Response**: List of available units.

#### Insert Unit
**Endpoint**: `GET /insert_unit`  
**Parameters**: unit_name  
**Response**: Success or error message indicating insertion status.

#### Update Unit
**Endpoint**: `GET /update_unit`  
**Parameters**: id, unit_name  
**Response**: Success or error message indicating update status.

#### Delete Unit
**Endpoint**: `GET /delete_unit`  
**Parameters**: id  
**Response**: Success or error message indicating deletion status.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1600-L1799)

### Inventory and Stock Management
Provides endpoints for inventory tracking and stock reports.

#### Product Stock
**Endpoint**: `GET /product_stock`  
**Parameters**: start (pagination)  
**Response**: Comprehensive stock report including purchase and sales quantities.

#### Supplier-wise Stock
**Endpoint**: `GET /stock_report_supplier_wise`  
**Parameters**: supplier_id  
**Response**: Stock report filtered by supplier.

#### Product-wise Stock
**Endpoint**: `GET /stock_product_wise`  
**Parameters**: product_id  
**Response**: Detailed stock information for a specific product.

#### Product Info by Barcode
**Endpoint**: `GET /productinfo_by_barcode`  
**Parameters**: product_id  
**Response**: Complete product information including stock levels and pricing.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1800-L2000)
- [Api_model.php](file://application/models/Api_model.php#L226-L289)

### Sales and Purchase Management
Handles sales and purchase transactions.

#### Insert Sale
**Endpoint**: `GET /insert_sale`  
**Parameters**: customer_id, detailsinfo (JSON array of products), grand_total_price, paid_amount, total_discount, total_tax  
**Response**: Success or error message indicating sale completion.

#### Sale List
**Endpoint**: `GET /sale_list`  
**Parameters**: start (pagination)  
**Response**: List of sales transactions with customer information.

#### Insert Purchase
**Endpoint**: `GET /insert_purchase`  
**Parameters**: Various purchase details including supplier_id, chalan_no, grand_total_amount  
**Response**: Success or error message indicating purchase completion.

#### Purchase List
**Endpoint**: `GET /purchase_list`  
**Parameters**: start (pagination)  
**Response**: List of purchase transactions.

#### Search Purchase List
**Endpoint**: `GET /search_purchase_list`  
**Parameters**: from_date, to_date, invoice_no  
**Response**: Filtered list of purchase transactions.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L2000-L2400)
- [Api_model.php](file://application/models/Api_model.php#L46-L57)

### Financial Transactions
Manages financial transactions including payments and receipts.

#### Supplier Payment Insert
**Endpoint**: `GET /supplier_payment_insert`  
**Parameters**: voucher_no, paymentdetails (JSON array), date, remarks  
**Response**: Success message indicating payment completion.

#### Customer Receive Insert
**Endpoint**: `GET /customer_receive_insert`  
**Parameters**: voucher_no, paymentdetails (JSON array), date, remarks  
**Response**: Success message indicating receipt completion.

#### Supplier Ledger
**Endpoint**: `GET /supplier_ledger`  
**Parameters**: supplier_id, from_date, to_date, start (pagination)  
**Response**: Detailed transaction ledger for a specific supplier.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L2400-L2800)

### Reporting
Provides various financial and operational reports.

#### Profit and Loss Report
**Endpoint**: `GET /profit_loss_report`  
**Parameters**: from_date, to_date  
**Response**: Profit and loss statement with income and expense details.

#### Product-wise Sales Report
**Endpoint**: `GET /product_wise_sales_report`  
**Parameters**: product_id, from_date, to_date  
**Response**: Sales report for a specific product.

#### Product-wise Purchase Report
**Endpoint**: `GET /product_wise_purchase_report`  
**Parameters**: product_id, from_date, to_date  
**Response**: Purchase report for a specific product.

#### Due Report
**Endpoint**: `GET /due_report`  
**Parameters**: from_date, to_date  
**Response**: Report of outstanding dues.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L2800-L3051)

### System Management
Handles system-level operations and maintenance.

#### Database Backup
**Endpoint**: `GET /db_backup`  
**Parameters**: database  
**Response**: Download link for the database backup file.

#### Payment Duration Check
**Endpoint**: `GET /payment_duration_check`  
**Parameters**: device_id  
**Response**: Status indicating whether payment has expired.

#### Password Recovery
**Endpoint**: `POST /password_recovery`  
**Parameters**: email, device_id  
**Response**: Success or error message indicating recovery status.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L2800-L3051)

## Request/Response Schema

### Common Response Structure
All API endpoints return a consistent JSON response structure:

```json
{
  "response": {
    "status": "ok|error|bacup",
    "message": "Description of result",
    "data": { /* endpoint-specific data */ },
    "permission": "read|write|create"
  }
}
```

### Authentication Response
Successful login returns user data:

```json
{
  "response": {
    "status": "ok",
    "user_data": {
      "user_id": "string",
      "firstname": "string",
      "lastname": "string",
      "email": "string",
      "phone": "string",
      "address": "string",
      "company_name": "string",
      "logo": "URL",
      "csrf_test_name": "string"
    },
    "message": "Successfully login"
  }
}
```

### Product Response
Product listing includes comprehensive information:

```json
{
  "response": {
    "status": "ok",
    "product_list": [
      {
        "product_id": "string",
        "product_name": "string",
        "category_id": "string",
        "unit": "string",
        "price": "number",
        "product_model": "string",
        "stock_qty": "number",
        "qr_code": "URL",
        "bar_code": "URL"
      }
    ],
    "total_val": "number"
  }
}
```

### Error Response
Failed requests return error information:

```json
{
  "response": {
    "status": "error",
    "message": "Error description",
    "permission": "read|write|create"
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L14-L3051)

## Error Handling
The API implements comprehensive error handling with appropriate HTTP status codes and descriptive error messages.

### HTTP Status Codes
- **200 OK**: Successful request
- **400 Bad Request**: Invalid parameters or missing required fields
- **401 Unauthorized**: Authentication failed
- **404 Not Found**: Resource not found
- **500 Internal Server Error**: Server-side error

### Error Types
The API returns specific error types in the response:

- **required_field**: Missing required parameters
- **no data found**: No records match the query
- **please_try_again**: General error indicating retry may succeed
- **This user allredy exist**: Duplicate user registration attempt
- **Invalid Password**: Authentication failure due to incorrect password

### Error Response Format
All errors follow the standard response schema with status "error" and descriptive messages. Some endpoints include additional context such as permission levels to help clients understand the nature of the error.

```mermaid
flowchart TD
Start([Request Received]) --> ValidateInput["Validate Input Parameters"]
ValidateInput --> InputValid{"Input Valid?"}
InputValid --> |No| ReturnError400["Return 400 Bad Request"]
InputValid --> |Yes| CheckAuthentication["Check Authentication"]
CheckAuthentication --> AuthValid{"Authenticated?"}
AuthValid --> |No| ReturnError401["Return 401 Unauthorized"]
AuthValid --> |Yes| ProcessRequest["Process Request"]
ProcessRequest --> RequestSuccess{"Request Successful?"}
RequestSuccess --> |No| ReturnError500["Return 500 Internal Server Error"]
RequestSuccess --> |Yes| ReturnSuccess200["Return 200 OK with Data"]
ReturnError400 --> End([Response Sent])
ReturnError401 --> End
ReturnError500 --> End
ReturnSuccess200 --> End
```

**Diagram sources**
- [Api.php](file://application/controllers/Api.php#L14-L3051)

## Rate Limiting and Security
The API implements several security measures to protect against abuse and ensure system stability.

### Security Considerations
- **CSRF Protection**: The system generates and validates CSRF tokens for form submissions and sensitive operations.
- **Input Validation**: All user inputs are validated before processing to prevent injection attacks.
- **Password Hashing**: Passwords are hashed using MD5 with a prefix before storage and comparison.
- **SQL Injection Prevention**: The CodeIgniter framework's query builder helps prevent SQL injection attacks.

### Rate Limiting
While explicit rate limiting is not implemented in the current code, best practices recommend implementing rate limiting to prevent abuse. Recommended approach:
- Limit requests to 100 per hour per IP address
- Implement token bucket algorithm for fair distribution
- Return HTTP 429 Too Many Requests when limits are exceeded

### Data Validation
The API performs server-side validation of all inputs:
- Required fields are checked before processing
- Email format is validated using CodeIgniter's form validation library
- Duplicate entries are prevented (e.g., duplicate customers, suppliers)

**Section sources**
- [Api.php](file://application/controllers/Api.php#L14-L3051)

## Client Implementation Guidelines
The API can be consumed from various programming languages. Below are examples of common implementation patterns.

### JavaScript Example
```javascript
// Login example
fetch('/api/login?email=user@example.com&password=secret')
  .then(response => response.json())
  .then(data => {
    if (data.response.status === 'ok') {
      // Store CSRF token for subsequent requests
      const csrfToken = data.response.user_data.csrf_test_name;
    }
  });

// Retrieve products
fetch('/api/product_list?start=0')
  .then(response => response.json())
  .then(data => {
    if (data.response.status === 'ok') {
      // Process product list
      const products = data.response.product_list;
    }
  });
```

### Python Example
```python
import requests
import json

# Login and get session
session = requests.Session()
login_response = session.get('http://yourdomain.com/api/login', 
                           params={'email': 'user@example.com', 'password': 'secret'})
login_data = login_response.json()

if login_data['response']['status'] == 'ok':
    # Use the session for subsequent requests (cookies maintained)
    product_response = session.get('http://yourdomain.com/api/product_list', 
                                 params={'start': 0})
    products = product_response.json()
```

### Mobile App Integration
For mobile applications, consider:
- Implementing token-based authentication with refresh tokens
- Caching responses to reduce network usage
- Handling offline scenarios with local storage
- Using HTTPS for all communications

**Section sources**
- [Api.php](file://application/controllers/Api.php#L14-L3051)

## Performance Optimization
To ensure efficient API usage, follow these optimization tips:

### Pagination
Use the `start` parameter for large datasets to implement pagination:
- Limit results to 15 items per request
- Increment `start` by 15 for subsequent pages
- Display total count to enable proper pagination controls

### Batch Operations
Where possible, use endpoints that return multiple records rather than making individual requests:
- Use `product_list` instead of multiple `retrieve_product_data` calls
- Use `customer_list` instead of individual customer queries

### Caching
Implement client-side caching for frequently accessed but rarely changing data:
- Cache product lists for a short duration
- Cache category and unit information
- Invalidate cache when data modification operations succeed

### Connection Management
- Reuse HTTP connections when making multiple requests
- Compress request and response bodies when possible
- Minimize the number of round trips by batching related operations

### Error Handling Best Practices
- Implement retry logic for transient errors
- Provide user-friendly error messages
- Log errors for debugging and monitoring
- Handle authentication failures by prompting for re-login

**Section sources**
- [Api.php](file://application/controllers/Api.php#L14-L3051)