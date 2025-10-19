# Product Module

<cite>
**Referenced Files in This Document**   
- [Product.php](file://application/modules/product/controllers/Product.php)
- [Product_model.php](file://application/modules/product/models/Product_model.php)
- [config.php](file://application/modules/product/config/config.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Domain Model](#domain-model)
3. [Product Lifecycle Management](#product-lifecycle-management)
4. [Inventory Tracking](#inventory-tracking)
5. [Integration with Other Modules](#integration-with-other-modules)
6. [Common Issues and Solutions](#common-issues-and-solutions)
7. [Customization and Extension](#customization-and-extension)

## Introduction
The Product Module is a core component of the accounting system responsible for managing inventory and product information. It provides comprehensive functionality for product lifecycle management, including creation, categorization, and inventory tracking. The module supports complex product attributes such as variants, units of measure, and pricing structures, while maintaining accurate stock levels across transactions.

**Section sources**
- [config.php](file://application/modules/product/config/config.php#L1-L8)

## Domain Model
The Product Module implements a robust domain model that captures essential product information and relationships. The core entity is the product, which contains attributes such as product name, model, category, unit of measure, price, and status. Products are organized into categories and can be associated with multiple suppliers through the supplier_product relationship.

Each product can have tax configurations applied through dynamic tax fields stored in the product record. The module supports product variants through serial numbers, allowing for tracking of individual items within a product type. Units of measure are managed through a separate units table, enabling flexible inventory management across different measurement systems.

Pricing structures include both retail price and supplier price, facilitating margin calculations. The model also supports product images and detailed descriptions, enhancing the user experience when managing products.

```mermaid
erDiagram
PRODUCT_INFORMATION {
string product_id PK
string product_name
string category_id FK
string unit
decimal price
string product_model
string product_details
string product_vat
string image
int status
}
PRODUCT_CATEGORY {
string category_id PK
string category_name
int status
}
UNITS {
string unit_id PK
string unit_name
int status
}
SUPPLIER_PRODUCT {
string product_id PK,FK
string supplier_id PK,FK
decimal supplier_price
string products_model
}
PRODUCT_INFORMATION ||--o{ PRODUCT_CATEGORY : "belongs_to"
PRODUCT_INFORMATION ||--o{ UNITS : "measured_in"
PRODUCT_INFORMATION ||--o{ SUPPLIER_PRODUCT : "supplied_by"
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)
- [Product.php](file://application/modules/product/controllers/Product.php#L20-L628)

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)

## Product Lifecycle Management
The Product Module provides comprehensive lifecycle management for products through the Product.php controller. The module supports creation, editing, and deletion of products, categories, and units through dedicated controller methods.

Product creation is handled by the `bdtask_product_form` method, which validates input data including product name, category, unit, price, and supplier information. The method supports image uploads for product identification and allows for tax configuration through dynamic form fields. When creating a new product, the system generates a unique product ID and establishes relationships with suppliers through the supplier_product table.

Category and unit management are implemented as separate but related functionalities. The `bdtask_category_form` and `bdtask_unit_form` methods handle creation and updates for these entities, ensuring data consistency across the product catalog. The module enforces referential integrity by preventing deletion of categories or units that are in use by existing products.

```mermaid
sequenceDiagram
participant User as "User Interface"
participant Controller as "Product Controller"
participant Model as "Product Model"
participant Database as "Database"
User->>Controller : Submit product form
Controller->>Controller : Validate input data
Controller->>Controller : Process image upload
Controller->>Model : create_product(data)
Model->>Database : INSERT product_information
Database-->>Model : Success/Failure
Model->>Database : INSERT supplier_product relationships
Database-->>Model : Success/Failure
Model-->>Controller : Return result
Controller->>Controller : Set session message
Controller->>User : Redirect to product list
```

**Diagram sources**
- [Product.php](file://application/modules/product/controllers/Product.php#L20-L628)
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)

**Section sources**
- [Product.php](file://application/modules/product/controllers/Product.php#L20-L628)

## Inventory Tracking
The Product Module implements comprehensive inventory tracking through integration with purchase and sales transactions. Stock levels are calculated dynamically by comparing total purchases against total sales for each product. The system maintains accurate inventory counts by aggregating quantities from product_purchase_details and invoice_details tables.

The `product_purchase_info` and `invoice_data` methods in the Product_model.php retrieve historical purchase and sales data for products, enabling detailed inventory analysis. The module calculates available stock as the difference between total purchased quantity and total sold quantity, providing real-time visibility into inventory levels.

Inventory tracking extends to product variants through serial number management. The system supports batch tracking and expiration dates, which are particularly important for perishable goods. The barcode and QR code generation features enhance inventory management by enabling quick product identification and scanning.

The module includes safeguards to prevent deletion of products that have transaction history, ensuring data integrity. The `check_product` method verifies whether a product has been used in any transactions before allowing deletion, protecting against accidental data loss.

```mermaid
flowchart TD
Start([Product Information]) --> PurchaseData["Retrieve Purchase Data"]
PurchaseData --> SalesData["Retrieve Sales Data"]
SalesData --> CalculateStock["Calculate Stock: Total Purchase - Total Sales"]
CalculateStock --> DisplayStock["Display Available Stock"]
DisplayStock --> ProductDetails["Show in Product Details Page"]
subgraph Data Sources
PurchaseData --> ProductPurchaseDetails[(product_purchase_details)]
SalesData --> InvoiceDetails[(invoice_details)]
end
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L285-L320)
- [Product.php](file://application/modules/product/controllers/Product.php#L520-L570)

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L285-L320)

## Integration with Other Modules
The Product Module integrates seamlessly with the Invoice, Purchase, and Report modules to provide a cohesive inventory management system. When products are sold through the Invoice module, the system automatically updates inventory levels by recording the transaction in the invoice_details table. Similarly, when purchases are recorded in the Purchase module, inventory levels are increased through entries in the product_purchase_details table.

The integration with the Report module enables comprehensive inventory analysis, including stock reports, sales performance by product, and cost of goods sold calculations. The module provides data to financial reports by tracking the flow of inventory and associated costs, which is essential for accurate accounting.

The Product Module shares data with the Invoice module through the product_information table, allowing invoice creation to reference product details such as price, tax, and availability. This integration ensures consistency between product catalog data and transaction records. The Purchase module uses the same product information to maintain supplier pricing and product specifications.

These integrations enable automatic cost of goods sold calculations by linking purchase costs with sales transactions. The system can track the profitability of individual products by comparing supplier costs with sales prices, providing valuable insights for business decision-making.

```mermaid
graph TB
subgraph "Product Module"
Product[Product Information]
Inventory[Inventory Tracking]
end
subgraph "Transaction Modules"
Purchase[Purchase Module]
Invoice[Invoice Module]
end
subgraph "Reporting Module"
Report[Report Module]
end
Purchase --> |Updates| Inventory
Invoice --> |Updates| Inventory
Product --> |Provides Data| Purchase
Product --> |Provides Data| Invoice
Inventory --> |Provides Data| Report
Product --> |Provides Data| Report
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L285-L320)
- [Product.php](file://application/modules/product/controllers/Product.php#L520-L570)

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L285-L320)

## Common Issues and Solutions
The Product Module addresses several common inventory management challenges through its design and implementation. Managing product variants is handled through the serial number field, which supports multiple serial numbers separated by commas. This approach allows for tracking of individual items while maintaining a single product record for pricing and categorization.

Inventory adjustments are managed through the integration with purchase and sales transactions rather than direct stock modifications. This approach ensures an audit trail for all inventory changes and maintains data integrity. The system prevents deletion of products with transaction history through the `check_product` method, avoiding data inconsistencies.

Handling units of measure is implemented through a dedicated units table that can be referenced by products. This allows for flexible inventory management across different measurement systems while maintaining consistency in reporting. The module supports conversion between units through business logic in the application layer.

The system addresses the challenge of supplier-specific pricing through the supplier_product table, which stores different prices for the same product from various suppliers. This enables accurate cost tracking and margin analysis based on the actual purchase source.

```mermaid
flowchart TD
Issue1[Managing Product Variants] --> Solution1["Use serial_no field with comma-separated values"]
Issue2[Preventing Data Inconsistency] --> Solution2["Implement check_product validation before deletion"]
Issue3[Handling Multiple Units of Measure] --> Solution3["Maintain units table with references to products"]
Issue4[Supplier-Specific Pricing] --> Solution4["Use supplier_product table for price relationships"]
Issue5[Inventory Accuracy] --> Solution5["Calculate stock from transaction history rather than manual adjustments"]
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)
- [Product.php](file://application/modules/product/controllers/Product.php#L20-L628)

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)

## Customization and Extension
The Product Module can be extended to support additional inventory management features through its modular design. Custom product attributes can be added by modifying the product_information table and updating the form validation rules in the Product.php controller. The module's use of dynamic tax fields demonstrates an extensible approach to handling variable product characteristics.

To extend inventory functionality, developers can add new methods to the Product_model.php that implement specific business rules or calculations. The existing pattern of retrieving and aggregating data from transaction tables can be followed to create new inventory reports or analytics features.

The module's integration with other components through shared database tables provides opportunities for extending functionality across the system. For example, adding warehouse management features could be implemented by extending the inventory tracking logic to support multiple locations.

Customization of the user interface can be achieved by modifying the views in the product module directory, such as product_form.php and product_list.php. The use of CodeIgniter's modular structure allows for clean separation between presentation and business logic, making it easier to adapt the interface to specific business requirements.

```mermaid
classDiagram
class Product_model {
+category_list() List
+create_category(data) Boolean
+update_category(data) Boolean
+delete_category(id) Boolean
+unit_list() List
+create_unit(data) Boolean
+update_unit(data) Boolean
+delete_unit(id) Boolean
+create_product(data) Boolean
+update_product(data) Boolean
+delete_product(id) Boolean
+getProductList(postData) Array
+check_product(id) Integer
+bdtask_barcode_productdata(id) Array
+product_purchase_info(product_id) Array
+invoice_data(product_id) Array
}
class Product {
+bdtask_category_list() void
+bdtask_category_form(id) void
+bdtask_deletecategory(id) void
+bdtask_unit_list() void
+bdtask_unit_form(id) void
+bdtask_deleteunit(id) void
+bdtask_product_form(id) void
+bdtask_product_list() void
+CheckProductList() void
+bdtask_deleteproduct(id) void
+bdtask_csv_product() void
+uploadCsv() void
+qrgenerator(product_id) void
+barcode_print(product_id) void
+bdtask_product_details(product_id) void
+generator(lenth) String
}
Product --> Product_model : "uses"
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)
- [Product.php](file://application/modules/product/controllers/Product.php#L20-L628)

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L20-L335)
- [Product.php](file://application/modules/product/controllers/Product.php#L20-L628)