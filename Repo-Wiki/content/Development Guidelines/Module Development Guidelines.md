# Module Development Guidelines

<cite>
**Referenced Files in This Document**   
- [routes.php](file://application/config/routes.php)
- [MY_Router.php](file://application/core/MY_Router.php)
- [Modules.php](file://application/third_party/MX/Modules.php)
- [account](file://application/modules/account)
- [customer](file://application/modules/customer)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php)
- [customer_list.php](file://application/modules/customer/views/customer_list.php)
- [menu.php](file://application/modules/account/config/menu.php)
- [routes.php](file://application/modules/account/config/routes.php)
- [routes.php](file://application/modules/customer/config/routes.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Module Directory Structure](#module-directory-structure)
3. [Configuration Files](#configuration-files)
4. [Component Organization](#component-organization)
5. [Route Definition and Integration](#route-definition-and-integration)
6. [Creating a New Module](#creating-a-new-module)
7. [Best Practices from Existing Modules](#best-practices-from-existing-modules)
8. [Common Pitfalls and Solutions](#common-pitfalls-and-solutions)

## Introduction
This document provides comprehensive guidelines for creating new modules using MX Modular Extensions for CodeIgniter. The system implements a modular architecture that allows for organized, scalable application development. The documentation covers the complete module creation process, including directory structure requirements, configuration files, component organization, routing integration, and best practices demonstrated by existing modules such as account and customer. The guidelines are designed to be accessible to beginners while providing sufficient technical depth for experienced developers.

## Module Directory Structure
The module system follows a standardized directory structure that ensures consistency across all modules. Each module resides in the `application/modules` directory and contains a specific set of subdirectories for different components.

```mermaid
graph TB
Modules[application/modules] --> Account[account]
Modules --> Customer[customer]
Modules --> Dashboard[dashboard]
Modules --> Invoice[invoice]
Account --> Assets[assets]
Account --> Config[config]
Account --> Controllers[controllers]
Account --> Libraries[libraries]
Account --> Models[models]
Account --> Views[views]
Customer --> AssetsC[assets]
Customer --> ConfigC[config]
Customer --> ControllersC[controllers]
Customer --> ModelsC[models]
Customer --> ViewsC[views]
Assets --> CSS[css]
Assets --> Data[data]
Assets --> Images[images]
Assets --> JS[js]
Config --> Menu[menu.php]
Config --> Routes[routes.php]
Controllers --> Accounts[Accounts.php]
Models --> AccountsModel[Accounts_model.php]
Views --> BalanceSheet[balance_sheet.php]
Views --> CustomerList[customer_list.php]
```

**Diagram sources**
- [account](file://application/modules/account)
- [customer](file://application/modules/customer)

**Section sources**
- [account](file://application/modules/account)
- [customer](file://application/modules/customer)

## Configuration Files
Module configuration is managed through specific configuration files that control module behavior, routing, and menu integration. The primary configuration files are located in the module's config directory.

### Module Configuration (config.php)
Each module can have its own configuration file, though in this implementation, the primary configuration files are routes.php and menu.php. The system uses MX Modular Extensions which automatically recognizes the module structure without requiring a separate config.php file for basic module functionality.

### Routes Configuration (routes.php)
The routes.php file defines URL routing for the module, mapping URLs to specific controller methods. The global routes.php file includes a mechanism to automatically load module-specific routes:

```php
// Global routes.php - automatic module route loading
$modules_path = APPPATH.'modules/';     
$modules = scandir($modules_path);

foreach($modules as $module)
{
    if($module === '.' || $module === '..') continue;
    if(is_dir($modules_path) . '/' . $module)
    {
       $routes_path = $modules_path . $module . '/config/routes.php';
       
        if(file_exists($routes_path))
        {
            require($routes_path);
        }
        else
        {
            continue;
        }
    }
}
```

**Section sources**
- [routes.php](file://application/config/routes.php)
- [routes.php](file://application/modules/account/config/routes.php)
- [routes.php](file://application/modules/customer/config/routes.php)

## Component Organization
Modules are organized into distinct components following the MVC (Model-View-Controller) pattern. Each component has a specific responsibility and location within the module directory structure.

### Controllers
Controllers handle user requests and coordinate between models and views. They are located in the controllers directory and extend MX_Controller:

```php
class Accounts extends MX_Controller {
    public function __construct()
    {
        parent::__construct();
        $this->load->model(array('accounts_model'));
        if (! $this->session->userdata('isLogIn'))
          redirect('login');	
    }
}
```

### Models
Models manage data operations and business logic. They are located in the models directory and typically extend CI_Model:

```php
class Accounts_model extends CI_Model {
    public function get_voucher($type = null)
    {
      return $this->db->select("av.*, fy.yearName , ac.HeadName, st.subtypeName, sc.name, rc.HeadName as reverseHead")
            ->from('acc_vaucher av') 
            ->join('financial_year fy','av.fyear = fy.id', 'left')
            ->join('acc_coa ac','av.COAID = ac.HeadCode', 'left')  
            ->where('Vtype', $type)  
            ->order_by('av.id', 'DESC')
            ->get()
            ->result();
    }
}
```

### Views
Views handle the presentation layer and are located in the views directory. They contain HTML and PHP code for rendering the user interface:

```php
<div class="row">
    <div class="col-sm-12">
        <div class="panel panel-bd">
            <div class="panel-heading">
                <div class="panel-title">
                    <h4><strong><?php echo display('balance_sheet'); ?></strong></h4>
                </div>
            </div>
```

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php)
- [customer_list.php](file://application/modules/customer/views/customer_list.php)

## Route Definition and Integration
The routing system integrates module-specific routes with the global routing system through a hierarchical loading mechanism.

### Module-Specific Routes
Each module can define its own routes in the config/routes.php file. For example, the account module defines routes for financial operations:

```php
$route['financial_year'] = "account/accounts/financial_year/";
$route['opening_balance'] = "account/accounts/opening_balance";
$route['debit_voucher'] = "account/accounts/debit_voucher";
$route['create_debit_voucher'] = "account/accounts/create_debit_voucher";
```

### Route Integration Process
The global routes.php file automatically includes all module routes through a scanning process:

1. Scan the modules directory for all subdirectories
2. For each module directory, check for a config/routes.php file
3. If the file exists, include it to load the module's routes
4. The routes are then available globally

This approach allows modules to define their own routing rules while maintaining a centralized routing system.

```mermaid
sequenceDiagram
participant GlobalRoutes as Global routes.php
participant ModuleScanner as Module Scanner
participant AccountRoutes as account/routes.php
participant CustomerRoutes as customer/routes.php
GlobalRoutes->>ModuleScanner : Scan modules directory
ModuleScanner->>GlobalRoutes : Return module list
loop For each module
GlobalRoutes->>ModuleScanner : Check for routes.php
ModuleScanner->>GlobalRoutes : Confirm file exists
GlobalRoutes->>AccountRoutes : Include file
GlobalRoutes->>CustomerRoutes : Include file
end
GlobalRoutes->>Application : Routes available globally
```

**Diagram sources**
- [routes.php](file://application/config/routes.php)
- [routes.php](file://application/modules/account/config/routes.php)
- [routes.php](file://application/modules/customer/config/routes.php)

**Section sources**
- [routes.php](file://application/config/routes.php)
- [routes.php](file://application/modules/account/config/routes.php)
- [routes.php](file://application/modules/customer/config/routes.php)

## Creating a New Module
Creating a new module involves several steps that follow the established patterns in the codebase.

### Step 1: Create Module Directory Structure
Create the basic directory structure for the new module:

```
application/modules/[module_name]/
├── assets/
│   ├── css/
│   ├── images/
│   └── js/
├── config/
│   ├── menu.php
│   └── routes.php
├── controllers/
├── models/
└── views/
```

### Step 2: Create Main Controller
Create the main controller in the controllers directory that extends MX_Controller:

```php
class [ModuleName] extends MX_Controller {
    public function __construct()
    {
        parent::__construct();
        $this->load->model(array('[module_name]_model'));
        if (! $this->session->userdata('isLogIn'))
          redirect('login');	
    }
    
    public function index()
    {
        $data['title'] = display('[module_name]_list');
        $data['module'] = "[module_name]";
        $data['page'] = "[module_name]_list"; 
        echo modules::run('template/layout', $data);
    }
}
```

### Step 3: Create Model
Create the model file in the models directory that extends CI_Model:

```php
class [ModuleName]_model extends CI_Model {
    public function get_list($offset = null, $limit = null)
    {
        return $this->db->select("*")
            ->from('[table_name]')
            ->order_by('name', 'asc')
            ->limit($offset, $limit)
            ->get()
            ->result();
    }
}
```

### Step 4: Create Views
Create the necessary view files in the views directory:

```php
<div class="row">
    <div class="col-sm-12">
        <div class="panel panel-bd">
            <div class="panel-heading">
                <div class="panel-title">
                    <h4><?php echo $title ?> </h4>
                </div>
            </div>
```

### Step 5: Configure Routes
Create the routes.php file in the config directory:

```php
$route['[module_name]'] = "[module_name]/[module_name]/index";
$route['[module_name]/create'] = "[module_name]/[module_name]/create";
$route['[module_name]/edit/(:any)'] = "[module_name]/[module_name]/edit/$1";
```

### Step 6: Add Menu Configuration
Create the menu.php file to integrate the module into the application menu:

```php
$HmvcMenu["[module_name]"] = array(
    "icon" => "<i class='ti-bag'></i>",
    "[module_name]_list" => array( 
        "controller" => "[module_name]",
        "method" => "index",
        "permission" => "read"
    ),
    "create_[module_name]" => array( 
        "controller" => "[module_name]",
        "method" => "create",
        "permission" => "create"
    )
);
```

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)
- [balance_sheet.php](file://application/modules/account/views/balance_sheet.php)
- [customer_list.php](file://application/modules/customer/views/customer_list.php)
- [menu.php](file://application/modules/account/config/menu.php)
- [routes.php](file://application/modules/account/config/routes.php)
- [routes.php](file://application/modules/customer/config/routes.php)

## Best Practices from Existing Modules
The existing modules demonstrate several best practices that should be followed when creating new modules.

### Account Module Best Practices
The account module demonstrates comprehensive financial functionality with proper organization:

- **Clear separation of concerns**: Different financial operations (debit, credit, journal vouchers) are handled by separate methods
- **Proper error handling**: Form validation and error messaging are implemented consistently
- **Security considerations**: Session validation and access control are implemented in the constructor
- **Database transactions**: Related database operations are grouped appropriately

### Customer Module Best Practices
The customer module demonstrates effective data management patterns:

- **AJAX integration**: Data tables use AJAX for dynamic loading and searching
- **Permission-based access control**: UI elements are shown or hidden based on user permissions
- **Data validation**: Input validation is implemented for both create and update operations
- **Responsive design**: Views are designed to work across different screen sizes

```mermaid
classDiagram
class MX_Controller {
+__construct()
+__get($class)
}
class Accounts {
+__construct()
+payment_type()
+add_paymenttype()
+show_tree()
+selectedform()
+newform()
+deleteaccount()
+insert_coa()
}
class Customer {
+__construct()
+index()
+bdtask_CheckCustomerList()
+bdtask_credit_customer()
+bdtask_form()
+bdtask_delete()
}
class Accounts_model {
+get_accountList()
+paytype()
+dfs()
+AssetLiabilities()
+Transacc()
+get_voucher()
+opening_balance()
+financial_year()
}
class Customer_model {
+create()
+customer_dropdown()
+getCustomerList()
+singledata()
+allcustomer()
+update()
+delete()
+headcode()
}
MX_Controller <|-- Accounts
MX_Controller <|-- Customer
Accounts --> Accounts_model
Customer --> Customer_model
```

**Diagram sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)

## Common Pitfalls and Solutions
When working with MX Modular Extensions, several common issues may arise. Understanding these pitfalls and their solutions is crucial for successful module development.

### Module Loading Issues
**Problem**: Module not loading or routes not working
**Solution**: Ensure the module directory structure is correct and the routes.php file is properly configured. Verify that the module directory is in the correct location (application/modules/[module_name]).

### Autoloading Dependencies
**Problem**: Models or libraries not automatically loading
**Solution**: Explicitly load dependencies in the controller constructor:

```php
public function __construct()
{
    parent::__construct();
    $this->load->model(array('accounts_model'));
    $this->load->library('form_validation');
}
```

### Cross-Module Communication
**Problem**: Difficulty sharing data or functionality between modules
**Solution**: Use CodeIgniter's built-in methods for cross-module communication:

1. **Using Modules::run()**: Execute methods from other modules
```php
$output = Modules::run('module/controller/method', $param1, $param2);
```

2. **Shared models**: Place commonly used models in a shared location or use the load->model() method to access models from other modules

3. **Events and hooks**: Implement a pub/sub pattern using CodeIgniter hooks for module communication

### Routing Conflicts
**Problem**: Route conflicts between modules or with global routes
**Solution**: Use unique route patterns and follow the naming convention:
- Prefix module routes with the module name
- Use descriptive route names
- Avoid generic route patterns that might conflict

### Permission Issues
**Problem**: Access control not working properly
**Solution**: Implement consistent permission checking in controller methods:

```php
public function edit_financial_year($id=null)
{
    $this->permission1->method('financiall_year','update')->access();
    // Method logic here
}
```

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)
- [MY_Router.php](file://application/core/MY_Router.php)
- [Modules.php](file://application/third_party/MX/Modules.php)