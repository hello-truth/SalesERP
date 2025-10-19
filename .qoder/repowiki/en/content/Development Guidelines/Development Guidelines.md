# Development Guidelines

<cite>
**Referenced Files in This Document**   
- [MY_Loader.php](file://application/core/MY_Loader.php)
- [MY_Router.php](file://application/core/MY_Router.php)
- [ai_helper.php](file://application/helpers/ai_helper.php)
- [lang_helper.php](file://application/helpers/lang_helper.php)
- [Generate.php](file://application/libraries/Generate.php)
- [Permission.php](file://application/libraries/Permission.php)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [autoload.php](file://application/config/autoload.php)
- [routes.php](file://application/config/routes.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Coding Standards and Conventions](#coding-standards-and-conventions)
3. [Extended Core Classes](#extended-core-classes)
4. [Helper Functions](#helper-functions)
5. [Library Architecture](#library-architecture)
6. [Module Development Guidelines](#module-development-guidelines)
7. [Testing and Debugging](#testing-and-debugging)
8. [Performance Optimization](#performance-optimization)
9. [Feature Implementation Best Practices](#feature-implementation-best-practices)

## Introduction
This document provides comprehensive development guidelines for extending the CAD_Account_Project application. It covers coding standards, architectural patterns, and best practices for implementing new features while maintaining compatibility with existing systems. The guidelines are designed to ensure consistency, maintainability, and scalability across the codebase.

## Coding Standards and Conventions

### PHP Syntax Conventions
The codebase follows standard PHP coding conventions with specific patterns implemented throughout the application. All PHP files use the opening tag `<?php` without the closing tag to prevent whitespace issues. The code follows PSR-2 style guidelines with 4-space indentation and proper brace placement. Error reporting is controlled through the `defined('BASEPATH') OR exit('No direct script access allowed')` pattern at the beginning of each file to prevent direct script access.

### Naming Conventions
The application uses consistent naming patterns across different components:
- **Controllers**: PascalCase with descriptive names (e.g., Accounts.php)
- **Models**: PascalCase ending with "Model" (e.g., Accounts_model.php)
- **Views**: snake_case with descriptive names (e.g., opening_balance.php)
- **Database tables**: snake_case with plural names (e.g., acc_coa, financial_year)
- **Variables**: camelCase for local variables and snake_case for database field names

### Code Organization Principles
The application follows the HMVC (Hierarchical Model-View-Controller) pattern through the MX modules extension. The project structure is organized into logical modules (account, dashboard, invoice, etc.), each containing its own controllers, models, views, and configuration files. This modular approach allows for better code organization and reusability.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L1-L50)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L30)

## Extended Core Classes

### MY_Loader.php
The MY_Loader class extends the MX_Loader class to provide enhanced loading capabilities for the modular HMVC architecture. It enables the loading of module-specific components and maintains compatibility with CodeIgniter's core loading mechanism.

```mermaid
classDiagram
class CI_Loader {
+initialize()
+library()
+helper()
+model()
}
class MX_Loader {
+module()
+modules_path()
}
class MY_Loader {
+__construct()
}
CI_Loader <|-- MX_Loader : "extends"
MX_Loader <|-- MY_Loader : "extends"
```

**Diagram sources**
- [MY_Loader.php](file://application/core/MY_Loader.php#L1-L6)

### MY_Router.php
The MY_Router class extends MX_Router to handle routing in the modular HMVC structure. It processes URI requests and maps them to the appropriate controller methods within modules. The router supports both default CodeIgniter routing and module-specific routing configurations.

```mermaid
classDiagram
class CI_Router {
+set_default_controller()
+set_404_override()
+class_exists()
}
class MX_Router {
+routes_path()
+modules()
}
class MY_Router {
+__construct()
}
CI_Router <|-- MX_Router : "extends"
MX_Router <|-- MY_Router : "extends"
```

**Diagram sources**
- [MY_Router.php](file://application/core/MY_Router.php#L1-L6)

## Helper Functions

### ai_helper.php
The ai_helper.php file serves as a placeholder for dynamic style generation and PDF generation utilities. It includes dependencies for the Dompdf library, which is used for generating PDF documents from HTML content. The helper is designed to be extended with AI-related functionality for dynamic content generation.

**Section sources**
- [ai_helper.php](file://application/helpers/ai_helper.php#L1-L17)

### lang_helper.php
The lang_helper.php provides internationalization support through several key functions:
- **display()**: Retrieves translated text from the database based on the current language setting
- **addActivityLog()**: Logs user activities with contextual information
- **financial_year()**: Determines the current financial year based on date ranges

The language system stores translations in the 'language' database table and retrieves them based on the user's selected language, falling back to English if translations are missing.

```mermaid
sequenceDiagram
participant View as "View Layer"
participant Helper as "lang_helper.php"
participant DB as "Database"
View->>Helper : display('helloworld')
Helper->>Helper : Get current language
Helper->>DB : SELECT language FROM web_setting
DB-->>Helper : Return language
Helper->>DB : SELECT $language FROM language WHERE phrase='helloworld'
DB-->>Helper : Return translation
Helper-->>View : Return translated text or false
```

**Diagram sources**
- [lang_helper.php](file://application/helpers/lang_helper.php#L1-L125)

## Library Architecture

### Generate.php
The Generate library provides unique ID generation functionality with environment detection. It creates identifiers based on microtime and appends a suffix indicating whether the application is running in a local ('L') or server ('S') environment.

```mermaid
classDiagram
class Generate {
-ip : array
-suffix()
+id()
}
Generate : Generates unique IDs
Generate : Detects environment (local/server)
Generate : Uses microtime for uniqueness
```

**Diagram sources**
- [Generate.php](file://application/libraries/Generate.php#L1-L23)

### Permission.php
The Permission library implements a comprehensive access control system with hierarchical permissions. It supports module-level and method-level access control, allowing fine-grained permission management.

```mermaid
classDiagram
class Permission {
-permission : bool
-module : string
-label : string
-redirect : string
-ci : object
+access()
+redirect()
+module()
+method()
+create()
+read()
+update()
+delete()
-checkModule()
-checkMethod()
-checkLebel_permission_type()
}
Permission : Manages user permissions
Permission : Supports module-level access
Permission : Supports CRUD operations
Permission : Handles redirection on denied access
```

**Diagram sources**
- [Permission.php](file://application/libraries/Permission.php#L1-L409)

## Module Development Guidelines

### Creating New Modules
To create a new module, follow the established directory structure:
1. Create a directory under `application/modules/[module_name]`
2. Create subdirectories for controllers, models, views, and config
3. Implement the module controller extending MX_Controller
4. Create a routes.php file in the config directory
5. Register the module in the main routes.php file

### Controllers
New controllers should extend MX_Controller and follow the naming convention [ModuleName].php. They should implement proper permission checks using the Permission library and follow the established pattern for handling form validation and database operations.

### Models
Models should extend CI_Model and follow the naming convention [ModuleName]_model.php. They should encapsulate database operations and business logic, providing clean interfaces to controllers. The model layer should handle data validation and return appropriate status indicators.

### Views
Views should be organized in a logical hierarchy within the module's views directory. They should use the display() function for internationalization and follow the established HTML/CSS patterns. JavaScript functionality should be separated into external files when possible.

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L1-L100)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L50)

## Testing and Debugging

### Debugging Techniques
The application provides several debugging utilities:
- **dd() function**: A helper function for dumping variable contents and terminating execution
- **Activity logging**: Comprehensive logging of user actions through addActivityLog()
- **Form validation**: Built-in form validation with clear error messaging
- **Database error handling**: Proper error handling in database operations

### Testing Strategies
While the codebase does not include automated tests, the following testing practices are recommended:
1. Manual testing of all user interactions
2. Database integrity verification after operations
3. Permission boundary testing
4. Cross-browser compatibility testing
5. Performance testing for data-intensive operations

**Section sources**
- [lang_helper.php](file://application/helpers/lang_helper.php#L110-L115)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L100-L200)

## Performance Optimization

### Database Optimization
The application should implement the following performance optimizations:
- Use indexing on frequently queried database fields
- Implement proper pagination for large datasets
- Optimize SQL queries to minimize joins and subqueries
- Use caching for frequently accessed data
- Implement database connection pooling when possible

### Code-Level Optimizations
- Minimize database queries in loops
- Use efficient algorithms for data processing
- Implement proper error handling to prevent resource leaks
- Optimize file operations and memory usage
- Use appropriate data structures for specific use cases

**Section sources**
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L300-L400)

## Feature Implementation Best Practices

### Maintaining Compatibility
When implementing new features, ensure compatibility with existing systems by:
1. Following established coding patterns and conventions
2. Using existing libraries and helpers where appropriate
3. Maintaining backward compatibility with database schemas
4. Preserving existing API contracts
5. Documenting changes and their impact on other components

### Security Considerations
All new features should implement proper security measures:
- Input validation and sanitization
- CSRF protection using the built-in security helper
- Proper authentication and authorization checks
- Secure database queries to prevent SQL injection
- Appropriate error handling that doesn't expose sensitive information

### Internationalization
New features should support multiple languages by:
- Using the display() function for all user-facing text
- Adding new phrases to the language database table
- Supporting right-to-left languages if applicable
- Testing with different language settings

**Section sources**
- [lang_helper.php](file://application/helpers/lang_helper.php#L15-L100)
- [Permission.php](file://application/libraries/Permission.php#L100-L200)