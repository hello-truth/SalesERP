# Installation & Setup

<cite>
**Referenced Files in This Document**   
- [install/index.php](file://install/index.php)
- [install/php/Requirements.php](file://install/php/Requirements.php)
- [install/php/Validation.php](file://install/php/Validation.php)
- [install/php/Database.php](file://install/php/Database.php)
- [install/php/DbImport.php](file://install/php/DbImport.php)
- [install/php/FileWrite.php](file://install/php/FileWrite.php)
- [application/config/config.php](file://application/config/config.php)
- [install/sql/install.sql](file://install/sql/install.sql)
</cite>

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Web-Based Installation Process](#web-based-installation-process)
3. [Configuration File Setup](#configuration-file-setup)
4. [Manual Installation Procedure](#manual-installation-procedure)
5. [Common Installation Issues](#common-installation-issues)
6. [Post-Installation Configuration](#post-installation-configuration)

## Prerequisites

Before installing the CAD_Account_Project, ensure your server environment meets the following requirements:

### PHP Version Requirements
The application requires PHP version 5.3.7 or higher. The installer performs version checking during the setup process and will display an error if the installed PHP version is insufficient. Based on the code analysis, the system checks the current PHP version and compares it against the minimum required version during the installation validation phase.

### Database Configuration
The application supports MySQL databases with a minimum version of 4.1.13. The installer verifies MySQL availability and version compatibility through PHP's `phpinfo()` function and mysqli extension. The system is designed to work with the mysqli database driver, as specified in the database configuration template.

### Required PHP Extensions
The following PHP extensions must be enabled on your server:
- **mysqli**: Required for database connectivity
- **session**: Required for session management
- **mbstring**: Recommended for internationalization support
- **GD**: Required for image processing capabilities
- **dompdf dependencies**: Additional extensions may be needed for PDF generation functionality

### Web Server Setup
The application can run on any web server that supports PHP (such as Apache, Nginx, or IIS). The installer checks for proper server configuration and will alert users if critical settings are misconfigured. The system is designed to work in both HTTP and HTTPS environments, with automatic protocol detection.

### Directory Permissions
The following files and directories must be writable during installation:
- `application/config/database.php`
- `application/config/config.php`
- `install/php/Database.php`
- `install/sql/install.sql`

The installer performs a permission check on these files and provides detailed feedback about which files are writable and which require permission adjustments (typically chmod 777).

**Section sources**
- [install/php/Requirements.php](file://install/php/Requirements.php#L50-L130)
- [install/index.php](file://install/index.php#L249-L266)

## Web-Based Installation Process

The CAD_Account_Project includes a comprehensive web-based installer located in the `/install` directory that guides users through a four-step installation process.

### Step 1: Verification
Access the installer by navigating to your domain followed by `/install/` (e.g., `http://yourdomain.com/install/`). The first step requires verification through Envato user credentials:
- **Envato User ID**: Enter your Envato marketplace user ID or use 'bdtask' for non-Envato users
- **Purchase Key**: Enter the purchase key obtained from Envato or bdtask support

This verification step authenticates the license and ensures the software is being installed by a legitimate purchaser.

### Step 2: System Requirements Check
After successful verification, the installer performs an automated check of server requirements:
- PHP version compatibility
- Required PHP extensions availability
- Directory and file permissions
- Database server accessibility

The system displays a comprehensive report showing which requirements have been met (green success indicators) and which have not (red error indicators). If any requirements fail, the installer provides specific guidance on how to resolve the issues before proceeding.

### Step 3: Database Configuration
This step requires entering database connection details:
- **Database Name**: Name of the MySQL database to be used
- **Username**: Database user with appropriate privileges
- **Password**: Password for the database user
- **Host Name**: Database server hostname (defaults to 'localhost')

The installer validates these credentials by attempting to connect to the MySQL server and will create the database if it doesn't exist. It then imports the database structure and initial data from the `install.sql` file.

### Step 4: Administrator Credentials
Set up the initial administrator account by providing:
- **Email**: Administrative email address for login
- **Password**: Secure password for the administrative account

These credentials create the first user account with full administrative privileges in the system.

### Installation Completion
Upon successful completion of all steps, the installer displays a confirmation message and provides a "Finish Installation Process" button. Clicking this button:
- Creates environment flag files to prevent reinstallation
- Destroys the installation session
- Redirects to the main application

The entire process is designed to be completed in a single session without requiring manual intervention.

**Section sources**
- [install/index.php](file://install/index.php#L1-L409)
- [install/php/Validation.php](file://install/php/Validation.php#L10-L215)
- [install/php/DbImport.php](file://install/php/DbImport.php#L30-L85)

## Configuration File Setup

The installation process automatically generates and configures essential configuration files based on the provided settings.

### Database Configuration
The installer uses a template-based approach to create the database configuration file. It takes the `install/php/Database.php` file as a template and replaces placeholder values with the user-provided database credentials:
- `{HOSTNAME}`: Replaced with the database host name
- `{USERNAME}`: Replaced with the database username
- `{PASSWORD}`: Replaced with the database password  
- `{DATABASE}`: Replaced with the database name

The resulting configuration is written to `application/config/database.php` with mysqli as the database driver and appropriate connection settings.

### Application Configuration
The system automatically configures the base URL in `application/config/config.php` by detecting the server protocol (HTTP/HTTPS), hostname, and script path. This ensures the application functions correctly regardless of the deployment environment (development, staging, or production).

The configuration also sets appropriate values for:
- Session management
- Error logging
- Security settings
- URL routing
- Cache settings

The installer ensures these configuration files have the correct permissions and are properly formatted for the CodeIgniter framework on which the application is built.

**Section sources**
- [install/php/Database.php](file://install/php/Database.php#L0-L99)
- [install/php/FileWrite.php](file://install/php/FileWrite.php#L20-L60)
- [application/config/config.php](file://application/config/config.php#L0-L544)

## Manual Installation Procedure

For advanced users or environments where the web-based installer cannot be used, a manual installation process is available.

### Database Setup
1. Create a MySQL database and user with appropriate privileges
2. Import the `install/sql/install.sql` file using phpMyAdmin or the MySQL command line:
   ```sql
   mysql -u username -p database_name < install/sql/install.sql
   ```
3. Verify that all tables have been created successfully

### Configuration File Creation
1. Copy `install/php/Database.php` to `application/config/database.php`
2. Edit the database configuration with your specific credentials:
   ```php
   $db['default'] = array(
       'hostname' => 'your_hostname',
       'username' => 'your_username', 
       'password' => 'your_password',
       'database' => 'your_database_name',
       'dbdriver' => 'mysqli'
   );
   ```
3. Update the base URL in `application/config/config.php` to match your server environment

### Environment Initialization
1. Create a flag file at `install/flag/env` to indicate installation completion
2. Set appropriate file permissions (755 for directories, 644 for files)
3. Remove or restrict access to the install directory for security purposes

This manual process achieves the same result as the web-based installer but requires more technical knowledge and careful attention to detail.

**Section sources**
- [install/sql/install.sql](file://install/sql/install.sql#L0-L799)
- [install/php/DbImport.php](file://install/php/DbImport.php#L30-L85)
- [install/php/FileWrite.php](file://install/php/FileWrite.php#L110-L137)

## Common Installation Issues

### File Permission Errors
The most common installation issue is insufficient file permissions. The installer requires write access to specific configuration files. If you encounter permission errors:
- Set chmod 777 on `application/config/database.php` and `application/config/config.php`
- Ensure the web server user (e.g., www-data, apache) has write permissions
- On some systems, you may need to change file ownership: `chown -R www-data:www-data /path/to/project`

### Database Connection Failures
If the installer cannot connect to the database:
- Verify MySQL server is running
- Check that the database user has appropriate privileges
- Ensure the hostname is correct (use 'localhost' for local databases)
- Confirm firewall settings allow database connections
- Verify the database name doesn't contain special characters or spaces

### PHP Extension Requirements
Missing PHP extensions will prevent successful installation. If required extensions are not enabled:
- Install/enable mysqli and session extensions
- Consider enabling mbstring for better internationalization support
- Verify GD extension is available for image processing
- Check that DOM extension is enabled for XML/HTML processing

### Memory Limit Issues
Large database imports may exceed PHP's memory limit. If the installation fails during database import:
- Increase PHP memory limit in php.ini: `memory_limit = 256M`
- Adjust execution time: `max_execution_time = 300`
- Consider importing the SQL file manually through phpMyAdmin

### Security Considerations
After successful installation:
- Remove or rename the install directory
- Change file permissions on configuration files to 644
- Ensure database credentials are not exposed in version control
- Regularly update the application to patch security vulnerabilities

**Section sources**
- [install/php/Requirements.php](file://install/php/Requirements.php#L131-L255)
- [install/php/Validation.php](file://install/php/Validation.php#L100-L150)
- [install/index.php](file://install/index.php#L300-L350)

## Post-Installation Configuration

After successful installation, several configuration tasks should be completed to optimize the system for your organization.

### Initial User Creation
The first administrative user is created during installation. Additional users can be added through the administration panel with appropriate role-based permissions. User roles typically include:
- System Administrator
- Accountant
- Manager
- Viewer

### Company Information Setup
Configure your organization's details in the company information section:
- Company name and legal entity
- Contact information (address, phone, email)
- Website URL
- Tax identification numbers (VAT, CR, etc.)
- Logo and branding elements

### System Preferences
Customize the application to match your business requirements:
- Set default currency and number formatting
- Configure financial year settings
- Define invoice and document numbering sequences
- Set up email notifications and SMTP settings
- Configure backup schedules and data retention policies

### Integration Configuration
Connect the system to external services:
- Payment gateways for online transactions
- Email servers for automated notifications
- Cloud storage for document backups
- Third-party accounting or ERP systems

These post-installation steps ensure the CAD_Account_Project is fully configured for your specific business needs and ready for daily operations.

**Section sources**
- [install/index.php](file://install/index.php#L360-L409)
- [install/php/DbImport.php](file://install/php/DbImport.php#L110-L175)
- [application/config/config.php](file://application/config/config.php#L200-L300)