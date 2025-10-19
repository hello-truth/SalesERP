# Inventory API

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Product Stock Endpoint](#product-stock-endpoint)
3. [Supplier Wise Stock Endpoint](#supplier-wise-stock-endpoint)
4. [Stock Report Product Endpoint](#stock-report-product-endpoint)
5. [Stock Calculation Logic](#stock-calculation-logic)
6. [Response Examples](#response-examples)
7. [Use Cases](#use-cases)

## Introduction
The Inventory API provides endpoints for inventory management and stock reporting within the CAD_Account_Project system. These endpoints enable users to retrieve stock information at various levels of granularity, including overall product stock, supplier-specific stock, and detailed stock reports for individual products. The API supports inventory monitoring, reporting, and decision-making processes for business operations.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1607-L1806)
- [Api_model.php](file://application/models/Api_model.php#L573-L772)

## Product Stock Endpoint

### HTTP Method and URL
```
GET /api/product_stock
```

### Parameters
| Parameter | Type | Required | Description |
|---------|------|----------|-------------|
| start | integer | No | Pagination parameter indicating the starting record number (zero-based). Defaults to 0. |

### Response Schema
The response contains an array of product stock information with the following fields:

| Field | Type | Description |
|------|------|-------------|
| status | string | Response status ("ok" or "error") |
| stock | array | Array of product stock objects |
| total_val | integer | Total number of products in inventory |
| permission | string | User permission level |

Each product stock object contains:
- product_id: Unique identifier for the product
- product_name: Name of the product
- product_model: Model number of the product
- unit: Unit of measurement
- price: Unit price of the product
- totalPurchaseQnty: Total quantity purchased
- totalSalesQnty: Total quantity sold
- stock_qty: Current stock quantity (calculated)
- total_sale_price: Total value of current stock
- sl: Serial number in the response
- SubTotalIn: Cumulative total of purchases
- SubTotalOut: Cumulative total of sales
- SubTotalStock: Cumulative total of current stock

### Pagination
The endpoint supports pagination through the "start" parameter. When provided, it returns 15 records starting from the specified position. The total number of products is included in the "total_val" field to facilitate pagination implementation.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1607-L1629)
- [Api_model.php](file://application/models/Api_model.php#L573-L592)

## Supplier Wise Stock Endpoint

### HTTP Method and URL
```
GET /api/stock_report_supplier_wise
```

### Parameters
| Parameter | Type | Required | Description |
|---------|------|----------|-------------|
| supplier_id | string | Yes | Unique identifier of the supplier to filter stock by |

### Response Schema
The response contains supplier-specific stock information:

| Field | Type | Description |
|------|------|-------------|
| status | string | Response status ("ok" or "error") |
| stock | array | Array of product stock objects filtered by supplier |
| permission | string | User permission level |

Each product stock object includes all fields from the product stock response, with the addition of:
- supplier_id: Identifier of the supplier associated with the product

The endpoint retrieves all products associated with the specified supplier and calculates their current stock levels based on purchase and sales data.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1631-L1650)
- [Api_model.php](file://application/models/Api_model.php#L594-L622)

## Stock Report Product Endpoint

### HTTP Method and URL
```
GET /api/stock_product_wise
```

### Parameters
| Parameter | Type | Required | Description |
|---------|------|----------|-------------|
| product_id | string | Yes | Unique identifier of the product to retrieve detailed stock information for |

### Response Schema
The response contains detailed stock information for a specific product:

| Field | Type | Description |
|------|------|-------------|
| status | string | Response status ("ok" or "error") |
| stock | array | Array containing a single product stock object with detailed information |
| permission | string | User permission level |

The product stock object includes all standard stock fields with cumulative calculations (SubTotalIn, SubTotalOut, SubTotalStock) and sequential numbering (sl). This endpoint provides a comprehensive view of inventory movements for a specific product.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1652-L1699)
- [Api_model.php](file://application/models/Api_model.php#L624-L652)

## Stock Calculation Logic

### Core Formula
The current stock quantity is calculated using the formula:
```
stock_qty = totalBuyQnty - totalSalesQnty
```

Where:
- totalBuyQnty: Total quantity purchased from the product_purchase_details table
- totalSalesQnty: Total quantity sold from the invoice_details table

### Data Aggregation
The system aggregates stock data from two primary tables:

1. **product_purchase_details**: Contains records of all product purchases with:
   - product_id: Links to the product
   - quantity: Quantity purchased in each transaction
   - rate: Purchase price per unit

2. **invoice_details**: Contains records of all product sales with:
   - product_id: Links to the product
   - quantity: Quantity sold in each transaction
   - price: Selling price per unit

The API queries both tables to sum the total quantities purchased and sold for each product, then calculates the current stock by subtracting total sales from total purchases.

### Additional Calculations
The system also calculates:
- **total_sale_price**: Current stock value (stock_qty × price)
- **SubTotalIn**: Running total of all purchases
- **SubTotalOut**: Running total of all sales
- **SubTotalStock**: Running total of current stock across products

These calculations support inventory reporting and financial analysis.

**Section sources**
- [Api_model.php](file://application/models/Api_model.php#L580-L588)
- [Api_model.php](file://application/models/Api_model.php#L605-L613)
- [Api_model.php](file://application/models/Api_model.php#L637-L645)

## Response Examples

### Product Stock Response
```json
{
  "response": {
    "status": "ok",
    "stock": [
      {
        "sl": 1,
        "product_id": "P0000001",
        "product_name": "Laptop Computer",
        "product_model": "LAP-2023",
        "unit": "Pcs",
        "price": 1200,
        "totalPurchaseQnty": 50,
        "totalSalesQnty": 35,
        "stock_qty": 15,
        "total_sale_price": 18000,
        "SubTotalIn": 50,
        "SubTotalOut": 35,
        "SubTotalStock": 15
      }
    ],
    "total_val": 150,
    "permission": "read"
  }
}
```

### Supplier Wise Stock Response
```json
{
  "response": {
    "status": "ok",
    "stock": [
      {
        "product_id": "P0000001",
        "product_name": "Laptop Computer",
        "product_model": "LAP-2023",
        "unit": "Pcs",
        "price": 1200,
        "totalPurchaseQnty": 50,
        "totalSalesQnty": 35,
        "stock_qty": 15,
        "total_sale_price": 18000,
        "supplier_id": "S001"
      }
    ],
    "permission": "read"
  }
}
```

### Stock Report Product Response
```json
{
  "response": {
    "status": "ok",
    "stock": [
      {
        "sl": 1,
        "product_id": "P0000001",
        "product_name": "Laptop Computer",
        "product_model": "LAP-2023",
        "unit": "Pcs",
        "price": 1200,
        "totalPurchaseQnty": 50,
        "totalSalesQnty": 35,
        "stock_qty": 15,
        "total_sale_price": 18000,
        "SubTotalIn": 50,
        "SubTotalOut": 35,
        "SubTotalStock": 15
      }
    ],
    "permission": "read"
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1615-L1627)
- [Api.php](file://application/controllers/Api.php#L1637-L1648)
- [Api.php](file://application/controllers/Api.php#L1674-L1697)

## Use Cases

### Inventory Reporting
The inventory endpoints support comprehensive inventory reporting by providing:
- Complete product stock listings with current quantities
- Value calculations for inventory assets
- Historical movement tracking through purchase and sales totals
- Paginated results for large inventories

These reports help businesses understand their current inventory position, identify slow-moving items, and make informed purchasing decisions.

### Stock Level Monitoring
The API enables real-time stock level monitoring through:
- Current stock calculations based on actual transactions
- Supplier-specific stock views for vendor management
- Product-specific detailed reports for high-value items
- Cumulative totals for trend analysis

This monitoring capability helps prevent stockouts, optimize inventory levels, and improve supply chain efficiency.

### Business Intelligence
The aggregated data supports business intelligence activities such as:
- Inventory turnover analysis
- Stock valuation for financial reporting
- Supplier performance evaluation
- Demand forecasting based on sales patterns

By providing access to both purchase and sales data, the API enables comprehensive analysis of inventory performance and profitability.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L1607-L1806)
- [Api_model.php](file://application/models/Api_model.php#L573-L772)