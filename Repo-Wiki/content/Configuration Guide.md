# Configuration Guide

<cite>
**Referenced Files in This Document**   
- [config.php](file://application/config/config.php)
- [autoload.php](file://application/config/autoload.php)
- [routes.php](file://application/config/routes.php)
- [constants.php](file://application/config/constants.php)
- [DemoRestriction.php](file://application/hooks/DemoRestriction.php)
- [MY_Router.php](file://application/core/MY_Router.php)
- [MY_Loader.php](file://application/core/MY_Loader.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Core Configuration Files](#core-configuration-files)
3. [Application-Wide Constants](#application-wide-constants)
4. [Component Autoloading](#component-autoloading)
5. [URL Routing System](#url-routing-system)
6. [Session and Security Configuration](#session-and-security-configuration)
7. [Database and Email Settings](#database-and-email-settings)
8. [Hook System and Demo Mode Restrictions](#hook-system-and-demo-mode-restrictions)
9. [Extended Core Classes](#extended-core-classes)
10. [Environment-Specific Configuration Best Practices](#environment-specific-configuration-best-practices)
11. [Securing Sensitive Configuration Data](#securing-sensitive-configuration-data)

## Introduction
This guide provides comprehensive documentation for configuring the CAD_Account_Project application built on the CodeIgniter framework. It covers all essential configuration files, their purposes, available options, and practical usage examples. The document explains how to customize application behavior through configuration settings, implement security measures, manage environment-specific configurations, and extend functionality using hooks and core class overrides. Special attention is given to the demo mode restriction system and best practices for securing sensitive data.

## Core Configuration Files

The CAD_Account_Project application utilizes several key configuration files located in the `application/config/` directory that control various aspects of the application's behavior. These files follow CodeIgniter's configuration pattern and are loaded during the application bootstrap process.

### config.php: Main Application Configuration
The `config.php` file serves as the primary configuration file for the application, containing settings that affect the core behavior of the CodeIgniter framework. Key configuration options include:

- **Base URL**: Automatically detected using server variables to support multiple environments
- **Session Management**: Configured to use file-based storage with a 2-hour expiration
- **Security Settings**: Includes CSRF protection (disabled by default) and XSS filtering
- **Error Logging**: Configurable logging threshold with date formatting options
- **Encryption**: Requires an encryption key for use with the Encryption library

The configuration also includes settings for URI protocol handling, URL suffixes, character sets, and cookie parameters that affect both general application behavior and session management.

**Section sources**
- [config.php](file://application/config/config.php#L1-L544)

### constants.php: Application-Wide Constants
The `constants.php` file defines global constants used throughout the application for consistent error handling, file permissions, and exit status codes. These constants provide a standardized way to reference important values across different components of the application.

Key constant groups include:
- **File and Directory Modes**: Octal values for read/write permissions
- **File Stream Modes**: Constants for different file opening modes
- **Exit Status Codes**: Standardized exit codes for different error conditions
- **Debug Settings**: Configuration for debug backtrace display

These constants ensure consistency in file operations, error reporting, and application termination across the codebase.

```mermaid
classDiagram
class Constants {
+int FILE_READ_MODE 0644
+int FILE_WRITE_MODE 0666
+int DIR_READ_MODE 0755
+int DIR_WRITE_MODE 0755
+int FOPEN_READ "rb"
+int FOPEN_WRITE_CREATE_DESTRUCTIVE "wb"
+int EXIT_SUCCESS 0
+int EXIT_ERROR 1
+int EXIT_DATABASE 8
+bool SHOW_DEBUG_BACKTRACE true
}
```

**Diagram sources**
- [constants.php](file://application/config/constants.php#L1-L86)

**Section sources**
- [constants.php](file://application/config/constants.php#L1-L86)

## Component Autoloading

### autoload.php: Automatic Component Loading
The `autoload.php` file configures which components are automatically loaded for every request, eliminating the need to manually load commonly used libraries, helpers, and other resources in individual controllers.

The current configuration automatically loads the following components:

**Libraries**
- `database`: Database connectivity and query builder
- `email`: Email sending functionality
- `session`: Session management
- `form_validation`: Form validation utilities
- `permission1`: Custom permission management
- `fileupload`: File upload handling
- `pagination`: Pagination utilities
- `generate`: Data generation utilities
- `numbertowords`: Number to words conversion
- `occational`: Occasional utilities
- `smsgateway`: SMS gateway integration

**Helpers**
- `url`: URL generation and manipulation
- `file`: File system operations
- `html`: HTML generation utilities
- `form`: Form creation helpers
- `text`: Text processing functions
- `lang`: Language file utilities
- `directory`: Directory traversal functions
- `dompdf`: PDF generation utilities

This autoloading strategy optimizes performance by ensuring essential components are available throughout the application without requiring explicit loading in each controller.

```mermaid
flowchart TD
A["Request Initiation"] --> B["Autoload Configuration"]
B --> C["Load Libraries"]
C --> D["database"]
C --> E["email"]
C --> F["session"]
C --> G["form_validation"]
C --> H["permission1"]
C --> I["fileupload"]
C --> J["pagination"]
C --> K["generate"]
C --> L["numbertowords"]
C --> M["occational"]
C --> N["smsgateway"]
B --> O["Load Helpers"]
O --> P["url"]
O --> Q["file"]
O --> R["html"]
O --> S["form"]
O --> T["text"]
O --> U["lang"]
O --> V["directory"]
O --> W["dompdf"]
D --> X["Ready for Controller Execution"]
E --> X
F --> X
G --> X
H --> X
I --> X
J --> X
K --> X
L --> X
M --> X
N --> X
P --> X
Q --> X
R --> X
S --> X
T --> X
U --> X
V --> X
W --> X
```

**Diagram sources**
- [autoload.php](file://application/config/autoload.php#L1-L136)

**Section sources**
- [autoload.php](file://application/config/autoload.php#L1-L136)

## URL Routing System

### routes.php: URL Routing Configuration
The `routes.php` file defines how URLs are mapped to controller methods, providing clean and user-friendly URLs while maintaining the underlying MVC structure. The routing system supports both direct route definitions and dynamic module-based routing.

**Primary Routes**
- `default_controller`: Set to `dashboard/auth` for application entry point
- `login`: Maps to `dashboard/auth/index` for authentication
- `logout`: Maps to `dashboard/auth/logout` for session termination
- `opening_balance`: Maps to `account/accounts/opening_balance` for account management

**Dynamic Module Routing**
The application implements a modular architecture where each module can define its own routes. The system automatically scans the `application/modules/` directory and includes route configurations from each module's `config/routes.php` file, enabling extensible and organized URL management.

This approach allows for decentralized route management while maintaining a centralized routing system, making it easier to add new modules without modifying the main routing configuration.

```mermaid
graph TD
A["URL Request"] --> B{"Route Match?"}
B --> |Yes| C["Execute Controller Method"]
B --> |No| D["Check Module Routes"]
D --> E["Scan modules/ directory"]
E --> F["Include module-specific routes.php"]
F --> G{"Module Route Match?"}
G --> |Yes| C
G --> |No| H["404 Override"]
H --> I["Display Error Page"]
subgraph "Primary Routes"
J["/"] --> K["dashboard/auth"]
L["/login"] --> M["dashboard/auth/index"]
N["/logout"] --> O["dashboard/auth/logout"]
P["/opening_balance"] --> Q["account/accounts/opening_balance"]
end
```

**Diagram sources**
- [routes.php](file://application/config/routes.php#L1-L67)

**Section sources**
- [routes.php](file://application/config/routes.php#L1-L67)

## Session and Security Configuration

The application's session and security configuration is primarily managed through the `config.php` file, with settings that balance security requirements with user experience.

### Session Configuration
- **Driver**: File-based session storage (`files`)
- **Cookie Name**: `ci_session`
- **Expiration**: 7200 seconds (2 hours)
- **Save Path**: `APPPATH.'cache/temp/'` for session data storage
- **Regeneration**: Session ID regenerated every 300 seconds
- **IP Matching**: Disabled for broader compatibility

### Security Settings
- **CSRF Protection**: Disabled by default but configured with a 2-hour token expiration
- **XSS Filtering**: Enabled globally for input data
- **Cookie Security**: Configurable secure and HTTP-only flags
- **Encryption**: Requires a valid encryption key for secure data operations

The configuration also includes options for cookie prefixes, domains, and paths to support different deployment scenarios and subdomain configurations.

**Section sources**
- [config.php](file://application/config/config.php#L345-L420)

## Database and Email Settings

While specific database and email configurations are not visible in the provided files, the autoloading configuration indicates that both the database and email libraries are automatically loaded for every request.

### Database Configuration
The application is configured to use CodeIgniter's database library, which typically requires a separate database configuration file (`database.php`) containing:
- Database hostname and port
- Database name, username, and password
- Database driver (MySQL, PostgreSQL, etc.)
- Connection charset and DSN settings

### Email Configuration
The email library is automatically loaded, suggesting that the application has email functionality for notifications, user registration, or other communication purposes. Typical email configuration would include:
- SMTP server settings
- Authentication credentials
- From address and name
- Email protocol (SMTP, mail, sendmail)
- Character set and word wrap settings

These configurations would typically be environment-specific and stored in separate configuration files or environment variables for security.

**Section sources**
- [autoload.php](file://application/config/autoload.php#L50-L51)

## Hook System and Demo Mode Restrictions

### DemoRestriction.php: Demo Mode Hook
The `DemoRestriction.php` hook implements a comprehensive demo mode system that prevents data modification while allowing data viewing and retrieval. This hook is designed to protect demonstration instances of the application from unauthorized changes.

**Key Features**
- **Demo Mode Detection**: Checks for `DEMO_MODE` constant defined in `config.php`
- **Request Method Filtering**: Allows GET requests and blocks POST, PUT, DELETE operations
- **URL-Based Whitelisting**: Maintains a list of allowed URLs for data retrieval
- **AJAX Response Handling**: Returns JSON error responses for AJAX requests
- **Standard Request Handling**: Uses session flash messages and redirects for regular requests

The hook intercepts requests before they reach the controller and evaluates whether the operation should be permitted based on the request method, URL, and demo mode status.

```mermaid
flowchart TD
A["Incoming Request"] --> B{"DEMO_MODE = true?"}
B --> |No| C["Process Normally"]
B --> |Yes| D["Check Request Method"]
D --> E{"Method = POST/PUT/DELETE?"}
E --> |Yes| F["Block Request"]
E --> |No| G{"URL in Allowed List?"}
G --> |Yes| H["Allow Request"]
G --> |No| F
F --> I{"AJAX Request?"}
I --> |Yes| J["Return JSON Error"]
I --> |No| K["Set Flash Message"]
K --> L["Redirect to Referrer"]
H --> M["Process Request"]
C --> N["Execute Controller"]
M --> N
J --> O["Exit"]
L --> O
```

**Diagram sources**
- [DemoRestriction.php](file://application/hooks/DemoRestriction.php#L1-L122)

**Section sources**
- [DemoRestriction.php](file://application/hooks/DemoRestriction.php#L1-L122)

## Extended Core Classes

The application extends CodeIgniter's core functionality through custom classes that inherit from third-party MX components.

### MY_Router.php: Custom Router
The `MY_Router.php` class extends the MX_Router class to provide enhanced routing capabilities beyond the default CodeIgniter router. This extension enables:
- Modular route management
- Advanced route parsing
- Custom routing logic
- Integration with the HMVC (Hierarchical Model-View-Controller) pattern

The class serves as a wrapper that loads the MX Router functionality while maintaining compatibility with CodeIgniter's core structure.

### MY_Loader.php: Custom Loader
The `MY_Loader.php` class extends the MX_Loader class to enhance the resource loading system with:
- Modular resource loading
- Enhanced autoloading capabilities
- Custom library and helper loading
- Support for the HMVC architecture

These extended core classes enable the application to support a modular architecture where functionality can be organized into discrete modules with their own controllers, models, and views.

```mermaid
classDiagram
class CI_Router
class MX_Router
class MY_Router
class CI_Loader
class MX_Loader
class MY_Loader
MX_Router --|> CI_Router : extends
MY_Router --|> MX_Router : extends
MX_Loader --|> CI_Loader : extends
MY_Loader --|> MX_Loader : extends
class MY_Router {
+__construct()
}
class MY_Loader {
+__construct()
}
```

**Diagram sources**
- [MY_Router.php](file://application/core/MY_Router.php#L1-L6)
- [MY_Loader.php](file://application/core/MY_Loader.php#L1-L6)

**Section sources**
- [MY_Router.php](file://application/core/MY_Router.php#L1-L6)
- [MY_Loader.php](file://application/core/MY_Loader.php#L1-L6)

## Environment-Specific Configuration Best Practices

While the current configuration shows a single set of settings, best practices for environment-specific configuration include:

### Configuration Strategies
- **Environment Constants**: Define environment-specific constants (development, staging, production)
- **Separate Configuration Files**: Maintain different configuration files for each environment
- **Environment Detection**: Automatically detect the current environment based on domain or server variables
- **Configuration Overrides**: Allow environment-specific overrides of default settings

### Recommended Environment Settings
**Development**
- Error reporting: Maximum detail
- Logging: Verbose (level 4)
- Caching: Disabled
- Debug mode: Enabled
- CSRF: Disabled for easier testing

**Production**
- Error reporting: Minimal (display generic errors)
- Logging: Errors only (level 1)
- Caching: Enabled for performance
- Debug mode: Disabled
- CSRF: Enabled for security
- Display errors: Off

The application could implement environment detection by checking server variables or using a dedicated environment file that sets the appropriate configuration context.

## Securing Sensitive Configuration Data

To protect sensitive configuration data such as database credentials and API keys, the following best practices should be implemented:

### Security Measures
- **Environment Variables**: Store sensitive data in environment variables rather than configuration files
- **Configuration File Permissions**: Set restrictive file permissions (600 or 640) on configuration files
- **Git Ignore**: Exclude sensitive configuration files from version control
- **External Configuration**: Use external configuration services or vaults for production environments
- **Encryption**: Encrypt sensitive configuration values at rest

### Implementation Example
For database credentials, instead of hardcoding values in `database.php`:
```php
// Instead of this:
'db_password' => 'mysecretpassword'

// Use environment variables:
'db_password' => getenv('DB_PASSWORD') ?: config_item('default_db_password')
```

This approach ensures that sensitive data is not exposed in the codebase and can be managed separately for each deployment environment.