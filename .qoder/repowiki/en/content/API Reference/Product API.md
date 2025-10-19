# Product API

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
- [Ciqrcode.php](file://application/libraries/Ciqrcode.php)
- [qrlib.php](file://application/libraries/qrcode/qrlib.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Product Listing](#product-listing)
3. [Product Creation](#product-creation)
4. [Product Update](#product-update)
5. [Product Deletion](#product-deletion)
6. [Retrieve Product Data](#retrieve-product-data)
7. [QR Code Generation](#qr-code-generation)
8. [Stock Calculation Logic](#stock-calculation-logic)
9. [Error Handling and Validation](#error-handling-and-validation)

## Introduction
This document provides comprehensive API documentation for the product management endpoints in the CAD_Account_Project. It details the HTTP methods, URL patterns, request and response schemas for product listing, creation, updating, and deletion operations. The documentation covers pagination parameters, response structures including product details, stock quantity, QR code, and barcode information. It also explains the QR code generation process and stock calculation logic used in the system.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L0-L3052)

## Product Listing
The product listing endpoint retrieves a paginated list of products with their details, stock quantities, QR codes, and barcodes.

### Endpoint
```
GET /api/product_list
```

### Parameters
- `start` (optional): Pagination start index (default: 0)

### Response Structure
```json
{
  "response": {
    "status": "ok",
    "product_list": [
      {
        "product_id": "string",
        "product_name": "string",
        "category_id": "string",
        "unit": "string",
        "price": "number",
        "product_model": "string",
        "product_details": "string",
        "image": "string",
        "status": "number",
        "stock_qty": "number",
        "qr_code": "string",
        "bar_code": "string",
        "product_info_bybarcode": {
          "stock": "number",
          "product_name": "string",
          "product_id": "string",
          "serial": "array",
          "price": "number",
          "unit": "string"
        }
      }
    ],
    "total_val": "number"
  }
}
```

### Pagination
The endpoint supports pagination with a default limit of 15 products per page. When the `start` parameter is provided, it returns products from that index. If no `start` parameter is provided, it returns all products sorted by product name.

### Example Response
```json
{
  "response": {
    "status": "ok",
    "product_list": [
      {
        "product_id": "12345678",
        "product_name": "Laptop",
        "category_id": "1",
        "unit": "Pcs",
        "price": 1200,
        "product_model": "X123",
        "product_details": "High-performance laptop",
        "image": "https://example.com/my-assets/image/product.png",
        "status": 1,
        "stock_qty": 25,
        "qr_code": "https://example.com/my-assets/image/qr/12345678.png",
        "bar_code": "https://example.com/Cbarcode/barcode_generator/12345678",
        "product_info_bybarcode": {
          "stock": 25,
          "product_name": "Laptop",
          "product_id": "12345678",
          "serial": [],
          "price": 1200,
          "unit": "Pcs"
        }
      }
    ],
    "total_val": 1
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L345-L398)
- [Api_model.php](file://application/models/Api_model.php#L25-L36)

## Product Creation
The product creation endpoint allows adding new products to the system with all required details and supplier information.

### Endpoint
```
POST /api/insert_product
```

### Request Parameters
- `product_id` (optional): Unique product identifier (auto-generated if not provided)
- `product_name`: Name of the product
- `category_id`: Category identifier
- `unit`: Unit of measurement
- `price`: Price per unit
- `model`: Product model number
- `description`: Product description
- `supplierdata`: JSON string containing supplier information

### Supplier Data Format
The `supplierdata` parameter must be a JSON string containing an array of supplier objects with the following structure:
```json
[
  {
    "supplier_id": "string",
    "supplier_price": "number"
  }
]
```

### Example Request Payload
```json
{
  "product_name": "Desktop Computer",
  "category_id": "1",
  "unit": "Pcs",
  "price": 800,
  "model": "D456",
  "description": "Powerful desktop computer",
  "supplierdata": "[{\"supplier_id\":\"S001\",\"supplier_price\":700}]"
}
```

### Response Structure
```json
{
  "response": {
    "status": "ok",
    "message": "Successfully Added"
  }
}
```

### Validation Rules
- All required fields must be provided
- Product ID must be unique
- Price and supplier price must be numeric values
- Category ID must exist in the system

**Section sources**
- [Api.php](file://application/controllers/Api.php#L447-L535)
- [Api_model.php](file://application/models/Api_model.php#L148-L151)

## Product Update
The product update endpoint modifies existing product information including details and supplier relationships.

### Endpoint
```
POST /api/Update_product
```

### Request Parameters
- `product_id`: Unique identifier of the product to update
- `product_name`: Updated product name
- `category_id`: Updated category identifier
- `unit`: Updated unit of measurement
- `price`: Updated price per unit
- `model`: Updated product model number
- `description`: Updated product description
- `supplierdata`: JSON string containing updated supplier information

### Update Process
1. The system validates the product ID
2. Updates the product information in the `product_information` table
3. Deletes existing supplier-product relationships
4. Creates new supplier-product relationships based on the provided supplier data
5. Returns success confirmation

### Example Request Payload
```json
{
  "product_id": "12345678",
  "product_name": "Updated Laptop",
  "category_id": "1",
  "unit": "Pcs",
  "price": 1300,
  "model": "X123",
  "description": "Updated high-performance laptop",
  "supplierdata": "[{\"supplier_id\":\"S001\",\"supplier_price\":1100}]"
}
```

### Response Structure
```json
{
  "response": {
    "status": "ok",
    "message": "Successfully Updated",
    "permission": "write"
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L584-L658)
- [Api_model.php](file://application/models/Api_model.php#L148-L151)

## Product Deletion
The product deletion endpoint removes a product and its associated data from the system.

### Endpoint
```
GET /api/delete_product
```

### Parameters
- `product_id`: Unique identifier of the product to delete

### Deletion Process
1. The system deletes the product record from the `product_information` table
2. Removes all associated supplier-product relationships from the `supplier_product` table
3. Returns success or error status

### Example Request
```
GET /api/delete_product?product_id=12345678
```

### Response Structure
```json
{
  "response": {
    "status": "ok",
    "message": "Successfully Deleted"
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L425-L445)
- [Api_model.php](file://application/models/Api_model.php#L135-L145)

## Retrieve Product Data
The retrieve product data endpoint fetches comprehensive information about a specific product including stock availability.

### Endpoint
```
GET /api/retrieve_product_data
```

### Parameters
- `product_id`: Unique identifier of the product to retrieve

### Response Structure
```json
{
  "response": {
    "status": "ok",
    "product_data": {
      "stock": "number",
      "product_name": "string",
      "product_id": "string",
      "serial": "array",
      "price": "number",
      "unit": "string",
      "taxdta": "array"
    }
  }
}
```

### Example Request
```
GET /api/retrieve_product_data?product_id=12345678
```

### Example Response
```json
{
  "response": {
    "status": "ok",
    "product_data": {
      "stock": 25,
      "product_name": "Laptop",
      "product_id": "12345678",
      "serial": [],
      "price": 1200,
      "unit": "Pcs",
      "taxdta": []
    }
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L759-L773)
- [Api_model.php](file://application/models/Api_model.php#L42-L79)

## QR Code Generation
The system automatically generates QR codes for products when they are listed or created.

### Implementation
The QR code generation uses the PHP QR Code library integrated through the CIQRCode library. The process is handled in the `product_list` method of the Api controller.

### Configuration
```php
$config['cacheable'] = true;
$config['cachedir'] = '';
$config['errorlog'] = '';
$config['quality'] = true;
$config['size'] = '1024';
$config['black'] = array(224, 255, 255);
$config['white'] = array(70, 130, 180);
```

### Generation Process
1. The system initializes the QR code library with configuration settings
2. Sets the product ID as the data to encode
3. Configures the error correction level to 'H' (high)
4. Sets the size to 10
5. Saves the QR code image with the product ID as the filename
6. Stores the QR code in the `my-assets/image/qr/` directory

### Access URL
The generated QR code can be accessed via:
```
https://example.com/my-assets/image/qr/{product_id}.png
```

```mermaid
flowchart TD
A[Product Listing Request] --> B{Start Parameter?}
B --> |Yes| C[Fetch Paginated Products]
B --> |No| D[Fetch All Products]
C --> E[Calculate Stock for Each Product]
D --> E
E --> F[Initialize QR Code Library]
F --> G[Set Product ID as Data]
G --> H[Configure QR Code Settings]
H --> I[Generate QR Code Image]
I --> J[Save Image to Server]
J --> K[Build Response with QR Code URL]
K --> L[Return JSON Response]
```

**Diagram sources**
- [Api.php](file://application/controllers/Api.php#L345-L398)
- [Ciqrcode.php](file://application/libraries/Ciqrcode.php#L0-L107)
- [qrlib.php](file://application/libraries/qrcode/qrlib.php#L0-L44)

**Section sources**
- [Api.php](file://application/controllers/Api.php#L345-L398)
- [Ciqrcode.php](file://application/libraries/Ciqrcode.php#L0-L107)

## Stock Calculation Logic
The system calculates product stock by comparing purchase and sales quantities.

### Calculation Formula
```
Stock Quantity = Total Purchase Quantity - Total Sales Quantity
```

### Data Sources
- **Purchase Quantity**: Sum of quantities from `product_purchase_details` table
- **Sales Quantity**: Sum of quantities from `invoice_details` table

### Implementation
The stock calculation is performed in multiple locations:

1. **Product Listing**: For each product in the list, the system calculates stock by:
```php
$s = $this->db->select('sum(quantity) as totalSalesQnty')
    ->where('product_id', $v['product_id'])
    ->get('invoice_details')->row();
    
$p = $this->db->select('sum(quantity) as totalBuyQnty')
    ->where('product_id', $v['product_id'])
    ->get('product_purchase_details')->row();
    
$stokqty = $p->totalBuyQnty - $s->totalSalesQnty;
```

2. **Retrieve Product Data**: The `get_total_product` method in Api_model calculates available quantity:
```php
$available_quantity = ($total_purchase->total_purchase - $total_sale->total_sale);
```

### Example Calculation
For a product with:
- Total Purchase Quantity: 100 units
- Total Sales Quantity: 75 units
- Stock Quantity: 25 units

```mermaid
flowchart LR
A[Product Information] --> B[Query Purchase Details]
A --> C[Query Sales Details]
B --> D[Sum Purchase Quantities]
C --> E[Sum Sales Quantities]
D --> F[Calculate Stock]
E --> F
F --> G[Stock = Purchase - Sales]
G --> H[Return Stock Quantity]
```

**Diagram sources**
- [Api.php](file://application/controllers/Api.php#L345-L398)
- [Api_model.php](file://application/models/Api_model.php#L42-L79)

**Section sources**
- [Api.php](file://application/controllers/Api.php#L345-L398)
- [Api_model.php](file://application/models/Api_model.php#L42-L79)

## Error Handling and Validation
The API implements comprehensive error handling and validation for all product operations.

### Common Error Responses
```json
{
  "response": {
    "status": "error",
    "message": "error_description"
  }
}
```

### Validation Rules by Endpoint

#### Product Listing
- No specific validation required
- Returns empty array if no products found

#### Product Creation
- All required fields must be present
- Product name, category ID, unit, price, model, and description are mandatory
- Supplier data must be valid JSON format
- Product ID must be unique
- Returns "This product already added" if duplicate product ID is detected

#### Product Update
- Product ID must exist
- All required fields must be provided
- Returns appropriate error messages for validation failures

#### Product Deletion
- Product ID must be provided
- Returns success status if deletion is successful
- Returns error if deletion fails

#### Retrieve Product Data
- Product ID must be provided
- Returns product data if found
- Returns error if product not found

### Error Messages
- "No Product Found": When no products exist in the system
- "This product already added": When attempting to create a duplicate product
- "please_try_again": When an operation fails
- "Data not found!": When required data is missing in requests

**Section sources**
- [Api.php](file://application/controllers/Api.php#L345-L773)
- [Api_model.php](file://application/models/Api_model.php#L25-L145)