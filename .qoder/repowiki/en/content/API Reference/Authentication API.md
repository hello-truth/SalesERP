# Authentication API

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Offline.php](file://application/controllers/Offline.php)
- [routes.php](file://application/config/routes.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [User Registration](#user-registration)
3. [Login](#login)
4. [Change Password](#change-password)
5. [Security Considerations](#security-considerations)
6. [Error Handling](#error-handling)

## Introduction
This document provides comprehensive API documentation for the authentication endpoints in the CAD_Account_Project. It details the HTTP methods, URL patterns, request and response schemas, and authentication mechanisms for user registration, login, and password management. The API endpoints are designed to handle user account creation, authentication, and password updates with appropriate security measures including password hashing and CSRF protection.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L44-L424)
- [routes.php](file://application/config/routes.php#L39)

## User Registration
The user registration endpoint allows new users to create an account by providing their personal and company information.

### Endpoint
```
GET /Api/user_registration
```

### Request Parameters
The following parameters must be provided as GET parameters:

| Parameter | Type | Required | Description |
|---------|------|----------|-------------|
| firstname | string | Yes | User's first name |
| lastname | string | Yes | User's last name |
| companyname | string | Yes | Company name |
| address | string | Yes | Company address |
| email | string | Yes | User's email address |
| phone | string | Yes | User's phone number |
| password | string | Yes | User's password |

### Request Example
```
GET /Api/user_registration?firstname=John&lastname=Doe&companyname=ABC%20Corp&address=123%20Main%20St&email=john@example.com&phone=1234567890&password=secret123
```

### Response Format
#### Success Response (200 OK)
```json
{
  "response": {
    "status": "ok",
    "message": "Registration Successfull!"
  }
}
```

#### Error Response (200 OK with error status)
```json
{
  "response": {
    "status": "error",
    "message": "This user allredy exist"
  }
}
```

```json
{
  "response": {
    "status": "error",
    "message": "Data not found!"
  }
}
```

### Business Logic
- The system checks if a user with the same email, phone, company name, or device ID already exists
- If the user exists, registration is rejected with an appropriate error message
- Passwords are prefixed with 'gef' before MD5 hashing for storage
- A unique user ID is generated using the generator function
- User data is stored in both the users and user_login tables

**Section sources**
- [Api.php](file://application/controllers/Api.php#L51-L88)

## Login
The login endpoint authenticates users and provides session information including a CSRF token.

### Endpoint
```
GET /Api/login
```

### Request Parameters
The following parameters must be provided as GET parameters:

| Parameter | Type | Required | Description |
|---------|------|----------|-------------|
| email | string | Yes | User's email address |
| password | string | Yes | User's password |

### Request Example
```
GET /Api/login?email=john@example.com&password=secret123
```

### Response Format
#### Success Response (200 OK)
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
      "password": "string",
      "company_name": "string",
      "logo": "string",
      "csrf_test_name": "string"
    },
    "message": "Successfully login"
  }
}
```

#### Error Response (200 OK with error status)
```json
{
  "response": {
    "status": "error",
    "type": "required_field",
    "message": "required_field"
  }
}
```

```json
{
  "response": {
    "status": "error",
    "message": "no data found"
  }
}
```

### Authentication Flow
1. The system validates that both email and password parameters are provided
2. The password is prefixed with 'gef' and hashed using MD5
3. The system queries the user_login table joined with the users table to find a matching user
4. If authentication succeeds, a session data object is created containing user information and a CSRF token
5. The CSRF token is generated using CodeIgniter's security library

**Section sources**
- [Api.php](file://application/controllers/Api.php#L160-L231)
- [Offline.php](file://application/controllers/Offline.php#L1861-L1893)

## Change Password
The change password endpoint allows authenticated users to update their password.

### Endpoint
```
GET /Api/change_password
```

### Request Parameters
The following parameters must be provided as GET parameters:

| Parameter | Type | Required | Description |
|---------|------|----------|-------------|
| id | string | Yes | User ID |
| old_password | string | Yes | Current password |
| new_password | string | Yes | New password |

### Request Example
```
GET /Api/change_password?id=12345678&old_password=current123&new_password=newsecret456
```

### Response Format
#### Success Response (200 OK)
```json
{
  "response": {
    "status": "ok",
    "message": "Password change Successfully"
  }
}
```

#### Error Response (200 OK with error status)
```json
{
  "response": {
    "status": "error",
    "message": "Your current password are Invalid"
  }
}
```

```json
{
  "response": {
    "status": "error",
    "message": "Some field and empty, Please try again"
  }
}
```

### Business Logic
- The system verifies that all required parameters (id, old_password, new_password) are provided
- It checks the current password by querying the user_login table with the user ID and MD5-hashed old password (with 'gef' prefix)
- If the current password is valid, the system updates the password field with the MD5 hash of the new password (with 'gef' prefix)
- Appropriate success or error messages are returned based on the outcome

**Section sources**
- [Api.php](file://application/controllers/Api.php#L380-L424)

## Security Considerations
The authentication system implements several security measures to protect user accounts and data.

### Password Hashing
- All passwords are hashed using the MD5 algorithm before storage
- A 'gef' prefix is added to passwords before hashing, serving as a simple form of salt
- The password hashing is implemented consistently across all authentication endpoints
- Passwords are never stored in plain text in the database

### CSRF Protection
- The login endpoint includes a CSRF token in the successful response
- The token is generated using CodeIgniter's built-in security library: `$this->security->get_csrf_hash()`
- This token should be used in subsequent requests to prevent Cross-Site Request Forgery attacks
- The CSRF protection helps ensure that requests originate from legitimate sources

### Input Validation
- All endpoints perform validation of required parameters
- Empty or missing parameters are detected and rejected with appropriate error messages
- The system checks for existing users during registration to prevent duplicate accounts
- Email format validation is implied through the user existence check

**Section sources**
- [Api.php](file://application/controllers/Api.php#L51-L424)

## Error Handling
The authentication API uses a consistent error handling approach across all endpoints.

### HTTP Status Codes
All endpoints return HTTP 200 OK status, with error information conveyed through the response payload rather than HTTP status codes.

### Error Response Structure
All error responses follow the same JSON structure:
```json
{
  "response": {
    "status": "error",
    "message": "Descriptive error message"
  }
}
```

### Error Types
The API handles the following error conditions:

| Error Type | Message | Cause |
|-----------|--------|------|
| Missing Parameters | "Data not found!" | Required fields are empty in registration |
| Missing Parameters | "Some field and empty, Please try again" | Required fields are empty in password change |
| Missing Parameters | "required_field" | Required fields are empty in login |
| User Exists | "This user allredy exist" | User with same credentials already exists |
| Authentication Failed | "no data found" | Invalid email or password in login |
| Authentication Failed | "Your current password are Invalid" | Incorrect current password in change password |

### Error Handling Implementation
- Each endpoint validates input parameters before processing
- Database queries are checked for results before proceeding
- Meaningful error messages are provided to help clients understand the issue
- The response structure remains consistent regardless of success or failure

**Section sources**
- [Api.php](file://application/controllers/Api.php#L51-L424)