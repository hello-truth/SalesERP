# Company API

<cite>
**Referenced Files in This Document**  
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
- [install.sql](file://install/sql/install.sql)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [API Endpoint](#api-endpoint)
3. [Response Structure](#response-structure)
4. [Database Query](#database-query)
5. [Example Response](#example-response)
6. [Use Case](#use-case)
7. [Authentication](#authentication)

## Introduction
This document provides comprehensive API documentation for retrieving company information in the CAD_Account_Project. The company information endpoint allows client applications to retrieve company profile data that is stored in the company_information table. This data is used for displaying company details in various parts of the application including reports, invoices, and the user interface.

## API Endpoint

The company information endpoint provides a simple GET request to retrieve company profile data.

**HTTP Method**: GET  
**URL Pattern**: `/api/companyinfo`

This endpoint retrieves company information from the database and returns it in JSON format. The endpoint is designed to be lightweight and efficient, returning only the most recent company record.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L20-L35)

## Response Structure

The response structure contains company details retrieved from the company_information table. The response follows a standard JSON format with a status indicator and the company data.

```json
{
  "response": {
    "status": "ok",
    "company_info": [
      {
        "company_id": "string",
        "company_name": "string",
        "email": "string",
        "address": "string",
        "mobile": "string",
        "website": "string",
        "vat_no": "string",
        "cr_no": "string",
        "status": "integer"
      }
    ]
  }
}
```

The company_info array contains a single object with the following fields:
- `company_id`: Unique identifier for the company
- `company_name`: Legal name of the company
- `email`: Primary contact email address
- `address`: Physical address of the company
- `mobile`: Contact phone number
- `website`: Company website URL
- `vat_no`: VAT registration number
- `cr_no`: Commercial registration number
- `status`: Status indicator (1 = active)

**Section sources**
- [install.sql](file://install/sql/install.sql#L502-L517)
- [Api_model.php](file://application/models/Api_model.php#L8-L14)

## Database Query

The endpoint executes a database query that selects all columns from the company_information table with a limit of 1 record. This ensures that only the most recent company profile is returned, which is appropriate since the system appears to support only one active company profile at a time.

The SQL query executed by the API model is:
```sql
SELECT * FROM company_information LIMIT 1;
```

This query is implemented in the `retrieve_company()` method of the Api_model class, which uses CodeIgniter's Active Record pattern to build and execute the query. The method selects all columns from the company_information table and limits the result to a single record.

**Section sources**
- [Api_model.php](file://application/models/Api_model.php#L8-L14)

## Example Response

The following is an example of the response payload with company data:

```json
{
  "response": {
    "status": "ok",
    "company_info": [
      {
        "company_id": "1",
        "company_name": "Demo Company",
        "email": "demo@mail.com",
        "address": "Company Demo Address",
        "mobile": "123456",
        "website": "https://www.demo.com/",
        "vat_no": "",
        "cr_no": "",
        "status": 1
      }
    ]
  }
}
```

This example shows the default company information that is inserted during the installation process. In a production environment, these values would be replaced with the actual company details.

**Section sources**
- [install.sql](file://install/sql/install.sql#L521-L523)

## Use Case

The primary use case for this endpoint is retrieving company profile information for display in client applications. The company information is used throughout the application in various contexts:

- Displaying company details in reports and financial statements
- Showing company information on invoices and quotations
- Populating company profile forms for editing
- Providing company context in dashboard views
- Displaying company contact information in the application header

Client applications can call this endpoint during initialization to retrieve the company information and cache it for use throughout the session. The data can then be used to personalize the user interface and ensure that all documents contain the correct company information.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L20-L35)

## Authentication

The company information endpoint does not require authentication based on the current implementation. This is appropriate since the company information is considered public data that is needed for the proper functioning of the application interface and reporting features.

The lack of authentication allows client applications to retrieve company information without requiring user login, which is necessary for certain use cases such as displaying company information on public-facing reports or during the application initialization process before user authentication occurs.

However, this also means that company information is accessible to any client that can reach the API endpoint, so appropriate network-level security measures should be implemented to protect this data in production environments.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L20-L35)