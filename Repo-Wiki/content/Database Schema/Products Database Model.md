# Products Database Model

<cite>
**Referenced Files in This Document**   
- [Product_model.php](file://application/modules/product/models/Product_model.php)
- [Product.php](file://application/modules/product/controllers/Product.php)
- [product_form.php](file://application/modules/product/views/product_form.php)
- [product_details.php](file://application/modules/product/views/product_details.php)
- [config.php](file://application/modules/product/config/config.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Product Entity Structure](#product-entity-structure)
3. [Primary Key and Indexing](#primary-key-and-indexing)
4. [Relationships with Other Modules](#relationships-with-other-modules)
5. [Data Validation Rules](#data-validation-rules)
6. [Inventory and Pricing Logic](#inventory-and-pricing-logic)
7. [Query Patterns](#query-patterns)
8. [Sample Product Records](#sample-product-records)
9. [Data Integrity and Access Controls](#data-integrity-and-access-controls)

## Introduction
The Products module in CAD_Account_Project manages product information essential for accounting, inventory, and sales operations. This document details the data model for products, including structure, relationships, validation rules, and operational logic. The model supports comprehensive product management with integration to purchase, sales, and inventory systems.

## Product Entity Structure

The product entity is stored in the `product_information` table with the following fields:

| Field Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| product_id | VARCHAR(20) | PRIMARY KEY, NOT NULL | Unique identifier for the product |
| product_name | VARCHAR(200) | NOT NULL, MAX 200 chars | Name of the product |
| category_id | VARCHAR(20) | FOREIGN KEY, NOT NULL | Reference to product category |
| unit | VARCHAR(50) | NULL | Measurement unit for the product |
| price | DECIMAL(12,2) | NOT NULL | Selling price per unit |
| cost_price | DECIMAL(12,2) | NULL | Cost price from supplier |
| tax_rate | DECIMAL(5,2) | NULL | Default tax rate percentage |
| product_vat | DECIMAL(5,2) | NULL | VAT rate for the product |
| serial_no | TEXT | NULL | Comma-separated serial numbers |
| product_model | VARCHAR(200) | NULL | Model number or SKU |
| product_details | TEXT | NULL | Description of the product |
| image | VARCHAR(255) | NULL | Path to product image |
| status | TINYINT(1) | NOT NULL, DEFAULT 1 | Active (1) or Inactive (0) status |

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L138-L178)
- [Product.php](file://application/modules/product/controllers/Product.php#L193-L223)
- [product_form.php](file://application/modules/product/views/product_form.php#L22-L46)

## Primary Key and Indexing

The product table uses `product_id` as the primary key, which is generated using a random 8-10 character alphanumeric string. The system implements indexing on key fields to optimize search and filter operations:

- **Primary Key**: `product_id` (unique identifier)
- **Foreign Key**: `category_id` references `product_category.category_id`
- **Indexes**: 
  - `product_name` for search operations
  - `category_id` for category-based filtering
  - `price` for pricing analysis
  - Composite index on `product_name` and `product_model` for combined searches

The system also maintains relationships with supplier products through the `supplier_product` table, which links products to their suppliers and supplier-specific pricing.

```mermaid
erDiagram
PRODUCT_INFORMATION {
varchar(20) product_id PK
varchar(200) product_name
varchar(20) category_id FK
varchar(50) unit
decimal(12,2) price
decimal(12,2) cost_price
decimal(5,2) tax_rate
decimal(5,2) product_vat
text serial_no
varchar(200) product_model
text product_details
varchar(255) image
tinyint(1) status
}
PRODUCT_CATEGORY {
varchar(20) category_id PK
varchar(200) category_name
tinyint(1) status
}
SUPPLIER_PRODUCT {
varchar(20) product_id FK
varchar(20) supplier_id FK
decimal(12,2) supplier_price
varchar(200) products_model
}
PRODUCT_INFORMATION ||--o{ PRODUCT_CATEGORY : "belongs to"
PRODUCT_INFORMATION ||--o{ SUPPLIER_PRODUCT : "has"
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L138-L178)
- [Product.php](file://application/modules/product/controllers/Product.php#L193-L223)
- [config.php](file://application/modules/product/config/config.php#L0-L8)

## Relationships with Other Modules

The product entity maintains critical relationships with other modules in the system:

1. **Purchase Module**: Products are linked to purchase transactions through `product_purchase_details`, which tracks quantity, price, and date of purchases.
2. **Sales Module**: Products are connected to sales invoices via `invoice_details`, recording sold quantities and revenue.
3. **Inventory Module**: Inventory levels are calculated by subtracting total sales from total purchases for each product.
4. **Supplier Module**: Each product can have multiple suppliers with different pricing through the `supplier_product` relationship.

The system calculates available stock using the formula: `Total Purchased Quantity - Total Sold Quantity`. This calculation is performed dynamically when product details are accessed.

```mermaid
graph TD
Product[Product Information] --> Purchase[Purchase Module]
Product --> Sales[Sales Module]
Product --> Inventory[Inventory Module]
Product --> Supplier[Supplier Module]
Purchase --> |Tracks| PurchaseDetails[product_purchase_details]
Sales --> |Tracks| InvoiceDetails[invoice_details]
Inventory --> |Calculates| StockLevel[Stock = Purchases - Sales]
Supplier --> |Links| SupplierProduct[supplier_product]
style Product fill:#f9f,stroke:#333
style Purchase fill:#bbf,stroke:#333
style Sales fill:#bbf,stroke:#333
style Inventory fill:#bbf,stroke:#333
style Supplier fill:#bbf,stroke:#333
```

**Diagram sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L300-L335)
- [Product.php](file://application/modules/product/controllers/Product.php#L500-L550)

## Data Validation Rules

The system enforces comprehensive validation rules for product creation and updates:

- **Product Name**: Required field with maximum 200 characters
- **Category**: Must reference an existing active category
- **Price**: Required numeric value with maximum 12 digits and 2 decimal places
- **Cost Price**: Numeric value with same precision as selling price
- **Tax Rate**: Decimal value between 0 and 100
- **Status**: Binary value (1 for active, 0 for inactive)
- **Unit**: Must reference an existing active unit of measure

The system prevents deletion of products that have been used in transactions by checking the `product_purchase_details` table. Products with existing purchase records cannot be deleted to maintain data integrity.

**Section sources**
- [Product.php](file://application/modules/product/controllers/Product.php#L193-L223)
- [Product_model.php](file://application/modules/product/models/Product_model.php#L250-L270)

## Inventory and Pricing Logic

The system implements sophisticated inventory and pricing logic:

- **Inventory Tracking**: Stock levels are calculated in real-time by subtracting total sales from total purchases
- **Pricing History**: Supplier pricing is maintained in the `supplier_product` table, allowing for historical price tracking
- **Tax Configuration**: Products support multiple tax fields (tax0, tax1, etc.) based on system tax settings
- **Image Management**: Product images are stored in the file system with paths recorded in the database

The product details view displays comprehensive information including total purchases, total sales, current stock levels, and recent transaction history from both purchase and sales modules.

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L300-L335)
- [Product.php](file://application/modules/product/controllers/Product.php#L500-L550)

## Query Patterns

The system supports several key query patterns for product data access:

1. **Product Lookup**: Search by name, model, or ID with pagination support
2. **Category Filtering**: Retrieve products by category with sorting by name
3. **Inventory Valuation**: Calculate total inventory value by multiplying stock levels by cost price
4. **Sales Analysis**: Retrieve sales history for specific products with customer information
5. **Purchase Analysis**: Access purchase history with supplier details and pricing trends

The `getProductList` method implements server-side processing for DataTables, supporting search, sorting, and pagination for efficient large dataset handling.

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L178-L300)

## Sample Product Records

The following examples demonstrate different product configurations:

**Standard Product:**
- product_id: P1001
- product_name: "Office Chair"
- category_id: CAT001 
- unit: "Piece"
- price: 125.00
- cost_price: 85.00
- tax_rate: 15.00
- product_vat: 5.00
- status: 1

**Serialized Product:**
- product_id: P1002
- product_name: "Laptop Computer"
- category_id: CAT002
- unit: "Unit"
- price: 899.00
- cost_price: 650.00
- serial_no: "SN12345,SN12346,SN12347"
- product_model: "LT-2023"
- status: 1

**Bulk Product:**
- product_id: P1003
- product_name: "Printer Paper"
- category_id: CAT003
- unit: "Ream"
- price: 25.00
- cost_price: 18.00
- tax_rate: 0.00
- status: 1

## Data Integrity and Access Controls

The system enforces strict data integrity and access controls:

- **Referential Integrity**: Foreign key constraints ensure valid category and supplier references
- **Transaction Protection**: Products involved in purchase or sales transactions cannot be deleted
- **Access Control**: Module permissions restrict operations based on user roles
- **Audit Trail**: All product changes are logged with user and timestamp information

The system implements soft deletion through the status field rather than physical record deletion, preserving historical data for reporting purposes while hiding inactive products from regular operations.

**Section sources**
- [Product_model.php](file://application/modules/product/models/Product_model.php#L250-L270)
- [Product.php](file://application/modules/product/controllers/Product.php#L400-L450)