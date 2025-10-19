# Authentication and Access Issues

<cite>
**Referenced Files in This Document**   
- [Auth.php](file://application/modules/dashboard/controllers/Auth.php)
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php)
- [config.php](file://application/config/config.php)
- [Session.php](file://system/libraries/Session/Session.php)
- [Session_files_driver.php](file://system/libraries/Session/drivers/Session_files_driver.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Login Failures and Authentication Process](#login-failures-and-authentication-process)
3. [Session Management and Expiration](#session-management-and-expiration)
4. [Password Reset and Account Recovery](#password-reset-and-account-recovery)
5. [Role-Based Access Control and Permissions](#role-based-access-control-and-permissions)
6. [Session Security and Protection Mechanisms](#session-security-and-protection-mechanisms)
7. [Cookie and Cross-Domain Authentication Issues](#cookie-and-cross-domain-authentication-issues)
8. [Troubleshooting Common Authentication Problems](#troubleshooting-common-authentication-problems)
9. [Administrator Password Reset and Account Lockout Recovery](#administrator-password-reset-and-account-lockout-recovery)

## Introduction
This document provides comprehensive guidance on authentication and access issues within the CAD_Account_Project system. It covers the complete authentication workflow, session management, role-based access control, and security mechanisms implemented across the application. The documentation focuses on troubleshooting common issues related to login failures, session expiration, password resets, and permission errors, with specific attention to the implementation details in the Auth.php, Auth_model.php, and session management components.

## Login Failures and Authentication Process

The authentication process in CAD_Account_Project is handled by the Auth.php controller and Auth_model.php model in the dashboard module. When a user attempts to log in, the system validates credentials through a multi-step process that includes email validation, password verification, and optional reCAPTCHA validation.

The login process begins with form validation rules that require a valid email address and password. The system then queries the database to verify user credentials by joining the users and user_login tables. Passwords are stored with MD5 hashing combined with a salt value ('gef') for additional security.

When reCAPTCHA is enabled in the system settings, the login process includes additional validation to prevent automated login attempts. If the reCAPTCHA validation fails, the system returns an appropriate error message to the user.

```mermaid
sequenceDiagram
participant User as "User Browser"
participant Auth as "Auth Controller"
participant Model as "Auth_model"
participant DB as "Database"
User->>Auth : Submit login form
Auth->>Auth : Validate form input
Auth->>Auth : Check reCAPTCHA (if enabled)
Auth->>Model : call checkUser() with credentials
Model->>DB : Query users and user_login tables
DB-->>Model : Return user data
Model-->>Auth : Return query result
Auth->>Auth : Check user type and permissions
Auth->>Auth : Create session data
Auth->>User : Redirect to appropriate dashboard
```

**Diagram sources**
- [Auth.php](file://application/modules/dashboard/controllers/Auth.php#L40-L150)
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L20-L40)

**Section sources**
- [Auth.php](file://application/modules/dashboard/controllers/Auth.php#L1-L165)
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L1-L158)

## Session Management and Expiration

Session management in CAD_Account_Project is configured through the config.php file and implemented using CodeIgniter's session library. The system uses file-based session storage with configurable expiration times and security settings.

The session configuration in config.php sets the session driver to 'files', with a default expiration time of 7200 seconds (2 hours). Sessions are stored in the application/cache/temp/ directory, and the system regenerates session IDs every 300 seconds to enhance security. The session cookie is configured with HTTP-only protection to prevent JavaScript access.

Session expiration can occur due to several factors:
- Inactivity exceeding the sess_expiration time
- Session ID regeneration frequency (sess_time_to_update)
- Browser closure (when sess_expiration is set to 0)
- Manual session destruction during logout

The Session.php class initializes the session handler based on the configured driver and manages session start, regeneration, and destruction. It also handles temporary variables and flash data that are automatically cleared after use.

```mermaid
classDiagram
class CI_Session {
+userdata
-_driver
-_config
-_sid_regexp
+__construct(params)
+sess_destroy()
+sess_regenerate(destroy)
+set_userdata(data, value)
+userdata(key)
}
class CI_Session_files_driver {
-_save_path
-_file_handle
-_file_path
-_file_new
-_sid_regexp
+open(save_path, name)
+read(session_id)
+write(session_id, session_data)
+close()
+destroy(session_id)
+gc(maxlifetime)
}
CI_Session --> CI_Session_files_driver : "uses"
CI_Session_files_driver ..|> SessionHandlerInterface : "implements"
```

**Diagram sources**
- [config.php](file://application/config/config.php#L400-L430)
- [Session.php](file://system/libraries/Session/Session.php#L1-L100)
- [Session_files_driver.php](file://system/libraries/Session/drivers/Session_files_driver.php#L1-L50)

**Section sources**
- [config.php](file://application/config/config.php#L400-L450)
- [Session.php](file://system/libraries/Session/Session.php#L1-L986)
- [Session_files_driver.php](file://system/libraries/Session/drivers/Session_files_driver.php#L1-L407)

## Password Reset and Account Recovery

The password reset functionality in CAD_Account_Project is integrated with the authentication system and follows secure practices to prevent unauthorized access. While the specific password reset controller is not directly visible in the provided files, the authentication model contains the necessary components for user verification and session management during the reset process.

The system stores passwords with MD5 hashing combined with a salt value, which provides a basic level of security against password leaks. When implementing password reset functionality, the system should generate time-limited reset tokens stored in the database and sent to the user's registered email address.

Account recovery processes should include verification steps to confirm the user's identity before allowing password changes. This may involve security questions, email verification, or multi-factor authentication depending on the system configuration.

The Auth_model.php contains methods for user verification and permission checking that would be utilized during the password reset workflow. After a successful password reset, the system should invalidate all existing sessions for the user to prevent simultaneous access with old credentials.

**Section sources**
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L20-L40)
- [config.php](file://application/config/config.php#L430-L450)

## Role-Based Access Control and Permissions

Role-based access control (RBAC) in CAD_Account_Project is implemented through a comprehensive permission system that manages user access to different modules and functions. The system supports multiple user roles with granular permissions for create, read, update, and delete operations on various sub-modules.

The permission system is managed through three key database tables:
- users: Stores user account information
- sec_userrole: Associates users with roles
- role_permission: Defines permissions for each role on specific modules

When a user logs in, the system queries their assigned roles and aggregates permissions from all assigned roles. For administrator users (user_type = 1), the system uses the userPermissionadmin() method to retrieve permissions, while regular users use the userPermission() method which combines permissions from multiple roles.

The permission data is stored in the session as a JSON-encoded array, with each module directory as a key and an object containing create, read, update, and delete permissions as values. This allows for efficient permission checking throughout the application.

```mermaid
flowchart TD
Start([User Login]) --> CheckUserType{"User Type?"}
CheckUserType --> |Admin| GetAdminPermissions["Get permissions via userPermissionadmin()"]
CheckUserType --> |Regular User| GetUserRoles["Get user roles from sec_userrole"]
GetUserRoles --> GetRolePermissions["Get permissions for each role"]
GetRolePermissions --> CombinePermissions["Combine permissions using SUM()"]
CombinePermissions --> StoreInSession["Store permissions in session"]
GetAdminPermissions --> StoreInSession
StoreInSession --> End([Permission check complete])
```

**Diagram sources**
- [Auth.php](file://application/modules/dashboard/controllers/Auth.php#L80-L120)
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L40-L110)

**Section sources**
- [Auth.php](file://application/modules/dashboard/controllers/Auth.php#L70-L130)
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L40-L112)
- [Permission_model.php](file://application/modules/dashboard/models/Permission_model.php#L42-L84)

## Session Security and Protection Mechanisms

CAD_Account_Project implements several security mechanisms to protect against common web application vulnerabilities, including session hijacking, cross-site request forgery (CSRF), and concurrent login attempts.

The system includes CSRF protection through token validation, although it is currently disabled in the configuration (csrf_protection = FALSE). When enabled, the system generates a CSRF token stored in a cookie and validates it on form submissions. The token is regenerated based on the csrf_regenerate setting and expires after the configured csrf_expire time.

Session hijacking protection is implemented through several measures:
- Session ID regeneration every 300 seconds
- Optional IP address matching (sess_match_ip)
- HTTP-only session cookies to prevent JavaScript access
- Secure cookie flag for HTTPS connections

The system also includes protection against concurrent logins through session management. When a user logs in from a new location, the system can optionally destroy previous sessions based on the sess_regenerate_destroy setting.

```mermaid
sequenceDiagram
participant Browser as "User Browser"
participant CI as "CodeIgniter Core"
participant Security as "Security Class"
Browser->>CI : Request page with form
CI->>Security : Generate CSRF token
Security->>CI : Return token
CI->>Browser : Include token in form
Browser->>CI : Submit form with token
CI->>Security : Verify CSRF token
Security->>Security : Check token validity
Security->>CI : Return verification result
CI->>Browser : Process request or show error
```

**Diagram sources**
- [config.php](file://application/config/config.php#L440-L450)
- [Security.php](file://system/core/Security.php#L190-L300)

**Section sources**
- [config.php](file://application/config/config.php#L440-L450)
- [Security.php](file://system/core/Security.php#L80-L350)

## Cookie and Cross-Domain Authentication Issues

Cookie configuration in CAD_Account_Project is managed through the config.php file and affects both session management and CSRF protection. The system uses cookies for session identification and CSRF token storage, with configurable settings for domain, path, security, and HTTP-only access.

The cookie settings include:
- cookie_prefix: Empty by default, allowing multiple applications on the same domain
- cookie_domain: Empty, making cookies available to the current domain only
- cookie_path: Set to '/' for site-wide availability
- cookie_secure: FALSE, allowing cookies over HTTP connections
- cookie_httponly: FALSE, allowing JavaScript access to cookies

Cross-domain authentication issues may arise when the application is accessed from different subdomains or domains. To resolve these issues, administrators can configure the cookie_domain setting to include the parent domain (e.g., '.example.com') to allow cookie sharing across subdomains.

Cookie-related problems commonly include:
- Cookies not being set due to incorrect path or domain settings
- Secure cookies not being sent over HTTP connections
- HTTP-only cookies preventing necessary JavaScript access
- Cookie size limitations causing truncation of session data

**Section sources**
- [config.php](file://application/config/config.php#L430-L440)

## Troubleshooting Common Authentication Problems

This section provides solutions for common authentication and access issues encountered in CAD_Account_Project.

### Login Failures
When users experience login failures, check the following:
1. Verify that the email and password are entered correctly
2. Confirm that the user account is active (status = 1 in the database)
3. Check if reCAPTCHA is properly configured and accessible
4. Verify that the database connection is working correctly
5. Ensure that the password hashing method matches the stored passwords

### Session Expiration Issues
For session expiration problems:
1. Verify the sess_expiration setting in config.php
2. Check server time synchronization
3. Ensure the session save path is writable
4. Confirm that the session cookie is being set correctly
5. Check for JavaScript errors that might interfere with session handling

### Permission Errors
When users encounter permission errors:
1. Verify that the user is assigned to the correct role
2. Check that the role has the necessary permissions configured
3. Confirm that the module directory names match in the permissions
4. Ensure that the session permissions are being updated after role changes
5. Verify that the userPermission() methods are correctly aggregating permissions

### Concurrent Login Issues
For problems with concurrent logins:
1. Check the sess_regenerate_destroy setting
2. Verify session ID regeneration frequency
3. Ensure proper session cleanup on logout
4. Check for session file permission issues
5. Monitor session storage space

**Section sources**
- [Auth.php](file://application/modules/dashboard/controllers/Auth.php#L1-L165)
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L1-L158)
- [config.php](file://application/config/config.php#L400-L450)

## Administrator Password Reset and Account Lockout Recovery

The system provides mechanisms for safely resetting administrator passwords and recovering locked accounts. These processes should follow strict security protocols to prevent unauthorized access.

To reset an administrator password:
1. Access the database directly using administrative credentials
2. Locate the user record in the users and user_login tables
3. Update the password field with a new MD5 hash combined with the salt ('gef')
4. Invalidate all existing sessions for the user
5. Notify the administrator of the password change

For account lockout recovery:
1. Check the database for the user's status field
2. If the account is locked, update the status to active (1)
3. Clear any failed login attempt counters
4. Reset the account lockout timer
5. Notify the user that their account has been unlocked

The system should maintain audit logs of all password reset and account recovery activities, including the administrator who performed the action, the timestamp, and the affected user account.

**Section sources**
- [Auth_model.php](file://application/modules/dashboard/models/Auth_model.php#L20-L40)
- [User.php](file://application/modules/dashboard/controllers/User.php)
- [Recoverydata.php](file://application/modules/dashboard/controllers/Recoverydata.php)