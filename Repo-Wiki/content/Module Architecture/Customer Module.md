# Customer Module

<cite>
**Referenced Files in This Document**   
- [Customer.php](file://application/modules/customer/controllers/Customer.php)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php)
- [Invoice.php](file://application/modules/invoice/controllers/Invoice.php)
- [Invoice_model.php](file://application/modules/invoice/models/Invoice_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Domain Model](#domain-model)
3. [Customer Lifecycle Management](#customer-lifecycle-management)
4. [Receivables Tracking](#receivables-tracking)
5. [Integration with Accounting and Invoice Modules](#integration-with-accounting-and-invoice-modules)
6. [Handling Partial Payments and Credit Limits](#handling-partial-payments-and-credit-limits)
7. [Customization and Extension](#customization-and-extension)
8. [Conclusion](#conclusion)

## Introduction
The Customer Module is a comprehensive system for managing customer relationships and receivables within the CAD_Account_Project. This module provides functionality for customer lifecycle management, including creation, ledger tracking, and payment processing. It integrates closely with the Accounting and Invoice modules to ensure accurate financial tracking and reporting. The module is implemented using a Model-View-Controller (MVC) architecture, with the Customer.php controller handling user interactions and the Customer_model.php managing data operations.

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L1-L309)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)

## Domain Model
The domain model for the Customer Module consists of several key components that represent customer profiles, credit terms, and receivables tracking. The primary entity is the customer, which contains comprehensive profile information including name, contact details, and address information. Each customer is associated with a financial account in the chart of accounts, enabling precise tracking of receivables.

The model includes methods for creating, updating, and deleting customer records, as well as retrieving customer data for various use cases. Customer profiles are stored in the customer_information table, while financial transactions are recorded in the acc_transaction table. The integration between customer data and accounting data is maintained through the customer_id field, which links customer records to their corresponding accounting entries.

```mermaid
classDiagram
class Customer {
+string customer_id
+string customer_name
+string customer_mobile
+string customer_email
+string customer_address
+string city
+string state
+string zip
+string country
+string status
+string create_by
+create()
+update()
+delete()
+getCustomerList()
}
class CustomerModel {
-CI_DB db
+create(data)
+update(data)
+delete(id)
+customer_dropdown()
+getCustomerList(postData)
+getCreditCustomerList(postData)
+bdtask_getPaidCustomerList(postData)
+individual_info(id)
+customer_ledgerdata(per_page, page)
+customerledger_searchdata(customer_id, start, end)
}
Customer --> CustomerModel : "uses"
```

**Diagram sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L1-L309)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L1-L309)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)

## Customer Lifecycle Management
The Customer Module implements a complete customer lifecycle management system, from initial creation through ongoing relationship management. The process begins with customer registration, which is handled by the Customer.php controller. When a new customer is created, the system validates input data including customer name, mobile number, email address, and address information. The form validation ensures data integrity by checking for required fields and validating email format.

The customer creation process involves several steps. First, the controller collects and validates the input data. Then, it calls the create method in the Customer_model.php to insert the customer record into the database. During creation, the system also generates a corresponding accounting code (HeadCode) for the customer, which is used for financial tracking. The HeadCode is generated based on the existing maximum HeadCode value, ensuring uniqueness across all customer accounts.

Customer updates follow a similar pattern, with the controller validating the updated information before calling the update method in the model. The update process not only modifies the customer information but also updates the corresponding accounting records to reflect any changes in the customer's name or other identifying information. This ensures consistency between customer data and financial records.

```mermaid
sequenceDiagram
participant User as "User Interface"
participant Controller as "Customer Controller"
participant Model as "Customer Model"
participant Database as "Database"
User->>Controller : Submit customer registration form
Controller->>Controller : Validate input data
Controller->>Model : Call create() method with customer data
Model->>Database : Insert customer into customer_information table
Database-->>Model : Return insert ID
Model->>Database : Generate and insert accounting code
Database-->>Model : Confirm creation
Model-->>Controller : Return success status
Controller-->>User : Display success message
```

**Diagram sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L92-L150)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L92-L150)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)

## Receivables Tracking
The Customer Module provides comprehensive receivables tracking through its ledger functionality. The system maintains a detailed record of all financial transactions related to each customer, allowing for accurate tracking of outstanding balances. The customer ledger is implemented in the Customer_model.php through methods that retrieve transaction data from the acc_transaction table and calculate the current balance for each customer.

The ledger data is displayed in the customer_ledger view, which shows a paginated list of transactions including the transaction date, description, debit amount, credit amount, and running balance. Users can filter the ledger by date range and specific customer, enabling detailed analysis of customer payment history. The balance calculation is performed using a SQL query that sums all debit and credit transactions for the customer's account code, providing an accurate representation of the current receivable amount.

For customers with outstanding balances, the system provides specialized views and functionality. The credit_customer method in the Customer_model.php identifies customers with positive balances (indicating amounts owed to the company) by calculating the difference between total debits and credits. This information is used to generate reports and manage collections activities. Similarly, the paid_customer functionality tracks customers who have fully paid their balances, with a balance less than or equal to zero.

```mermaid
flowchart TD
Start([Customer Ledger Request]) --> ValidateInput["Validate Customer and Date Parameters"]
ValidateInput --> InputValid{"Parameters Valid?"}
InputValid --> |No| ReturnError["Return Error Response"]
InputValid --> |Yes| QueryDatabase["Query acc_transaction Table"]
QueryDatabase --> CalculateBalance["Calculate Running Balance"]
CalculateBalance --> FormatResults["Format Results for Display"]
FormatResults --> Paginate["Apply Pagination"]
Paginate --> ReturnResults["Return Ledger Data"]
ReturnError --> End([Function Exit])
ReturnResults --> End
```

**Diagram sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L205-L233)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L505-L544)

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L205-L233)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L505-L544)

## Integration with Accounting and Invoice Modules
The Customer Module integrates seamlessly with the Accounting and Invoice modules to ensure accurate financial tracking and reporting. This integration is achieved through shared data models and coordinated business logic across the modules. When a customer makes a payment or receives an invoice, the system creates corresponding journal entries in the accounting system, maintaining the integrity of the double-entry accounting model.

The integration with the Invoice module is particularly important for receivables management. When an invoice is created for a customer, the system records a debit entry in the customer's account and a credit entry in the sales revenue account. This is implemented in the Invoice_model.php through the insert_sale_creditvoucher method, which creates the appropriate accounting entries based on the invoice amount. The customer's account code is retrieved from the predefined accounts configuration, ensuring consistency across all financial transactions.

Similarly, when a customer makes a payment, the system creates a credit entry in the customer's account and a debit entry in the cash or bank account. This process is handled by the Accounts_model.php in the create_customer_receive method, which processes customer payments and updates both the customer's balance and the company's cash position. The integration ensures that all financial transactions are properly recorded and that the customer's ledger is updated in real-time.

```mermaid
graph TB
subgraph "Customer Module"
CM[Customer Controller]
CMM[Customer Model]
end
subgraph "Invoice Module"
IM[Invoice Controller]
IMM[Invoice Model]
end
subgraph "Accounting Module"
AM[Accounts Controller]
AMM[Accounts Model]
end
CM --> CMM
IM --> IMM
AM --> AMM
CMM --> AMM : "Customer ID"
IMM --> AMM : "Invoice Data"
AMM --> Database[(Database)]
```

**Diagram sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L1-L309)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L3855-L3912)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L4690)
- [Invoice.php](file://application/modules/invoice/controllers/Invoice.php#L0-L2066)
- [Invoice_model.php](file://application/modules/invoice/models/Invoice_model.php#L0-L1666)

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L1-L309)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L3855-L3912)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L4690)
- [Invoice.php](file://application/modules/invoice/controllers/Invoice.php#L0-L2066)
- [Invoice_model.php](file://application/modules/invoice/models/Invoice_model.php#L0-L1666)

## Handling Partial Payments and Credit Limits
The Customer Module includes robust functionality for handling partial payments and managing credit limits. When a customer makes a partial payment, the system accurately updates the customer's ledger to reflect the payment while maintaining the outstanding balance. This is achieved through the customer payment processing workflow, which creates a credit entry in the customer's account for the payment amount while leaving the remaining balance as an outstanding receivable.

The system handles partial payments through the customer receive functionality in the Accounts module. When a payment is recorded, the system updates the invoice record to reflect the paid amount and recalculates the due amount. This ensures that the customer's ledger accurately reflects their current financial position. The payment processing logic is implemented in the Accounts_model.php, which coordinates the creation of accounting entries and updates to the invoice status.

For credit limit management, the system provides functionality to track customer balances and identify those exceeding their credit limits. The credit_customer method in the Customer_model.php identifies customers with outstanding balances by calculating the difference between total debits and credits in their account. This information can be used to implement credit control policies and manage collections activities. The system also provides views for credit customers and paid customers, allowing users to easily identify customers based on their payment status.

```mermaid
sequenceDiagram
participant User as "User Interface"
participant Accounts as "Accounts Controller"
participant Model as "Accounts Model"
participant Database as "Database"
User->>Accounts : Submit partial payment
Accounts->>Model : Call customer_receive_insert()
Model->>Database : Retrieve invoice details
Database-->>Model : Return invoice data
Model->>Model : Calculate new paid and due amounts
Model->>Database : Update invoice with new amounts
Database-->>Model : Confirm update
Model->>Database : Create accounting entries
Database-->>Model : Confirm entries
Model-->>Accounts : Return success status
Accounts-->>User : Display success message
```

**Diagram sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L3888-L3912)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L4690)

**Section sources**
- [Accounts.php](file://application/modules/account/controllers/Accounts.php#L3888-L3912)
- [Accounts_model.php](file://application/modules/account/models/Accounts_model.php#L1-L4690)

## Customization and Extension
The Customer Module is designed to be extensible, allowing for customization of customer fields and additional customer relationship features. The module's architecture supports the addition of custom fields through the database schema and corresponding updates to the user interface and business logic. Custom fields can be added to the customer_information table, and the Customer.php controller can be modified to include these fields in the form validation and data processing.

The module also supports the extension of customer relationship features through the addition of new functionality in the controller and model classes. For example, additional customer management features such as customer segmentation, loyalty programs, or advanced reporting can be implemented by adding new methods to the Customer_model.php and corresponding views in the module's views directory. The modular design of the system makes it relatively straightforward to add new features while maintaining the integrity of existing functionality.

Customization of the module can also be achieved through configuration files and settings. The module's behavior can be modified by updating configuration parameters, such as default values for customer fields or business rules for credit management. This allows organizations to tailor the module to their specific business processes and requirements without modifying the core codebase.

**Section sources**
- [Customer.php](file://application/modules/customer/controllers/Customer.php#L1-L309)
- [Customer_model.php](file://application/modules/customer/models/Customer_model.php#L1-L812)

## Conclusion
The Customer Module provides a comprehensive solution for managing customer relationships and receivables within the CAD_Account_Project. It implements a robust customer lifecycle management system, from initial creation through ongoing relationship management. The module's integration with the Accounting and Invoice modules ensures accurate financial tracking and reporting, while its support for partial payments and credit limit management enables effective receivables management.

The domain model is well-designed, with clear separation of concerns between customer data and financial transactions. The implementation follows MVC patterns, with clean separation between the controller, model, and view components. The module's extensibility allows for customization and enhancement to meet specific business requirements, making it a flexible solution for customer relationship management.

Overall, the Customer Module demonstrates a solid implementation of customer management functionality, with attention to data integrity, financial accuracy, and user experience. Its integration with other modules creates a cohesive financial management system that supports the organization's accounting and customer service needs.