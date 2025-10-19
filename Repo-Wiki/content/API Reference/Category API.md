# Category API

<cite>
**Referenced Files in This Document**   
- [Api.php](file://application/controllers/Api.php)
- [Api_model.php](file://application/models/Api_model.php)
</cite>

## Table of Contents
1. [Category List Endpoint](#category-list-endpoint)
2. [Insert Category Endpoint](#insert-category-endpoint)
3. [Error Handling](#error-handling)

## Category List Endpoint

The `category_list` endpoint retrieves a paginated list of product categories from the system.

**HTTP Method**: `GET`  
**URL Pattern**: `/api/category_list`  

### Parameters
- `start` (integer, optional): Specifies the starting index for pagination. Defaults to 0. When provided, the system returns 15 records per page.

### Response Structure
The response is a JSON object containing the following fields:
- `status`: Indicates the success or failure of the request ("ok" or "error").
- `categories`: An array of category objects, each containing:
  - `category_id`: Unique identifier for the category.
  - `category_name`: Name of the category.
  - `status`: Status of the category (1 = active).
- `total_val`: Total count of categories in the system.

### Example Request
```
GET /api/category_list?start=0
```

### Example Success Response
```json
{
  "response": {
    "status": "ok",
    "categories": [
      {
        "category_id": "1",
        "category_name": "Electronics",
        "status": "1"
      },
      {
        "category_id": "2",
        "category_name": "Furniture",
        "status": "1"
      }
    ],
    "total_val": 2
  }
}
```

### Example Empty Response
```json
{
  "response": {
    "status": "error",
    "message": "No Record found"
  }
}
```

**Section sources**
- [Api.php](file://application/controllers/Api.php#L741-L768)
- [Api_model.php](file://application/models/Api_model.php#L131-L143)

## Insert Category Endpoint

The `insert_category` endpoint allows creation of a new product category in the system.

**HTTP Method**: `GET`  
**URL Pattern**: `/api/insert_category`  

### Parameters
- `category_name` (string, required): The name of the category to be created.

### Response Structure
The response is a JSON object with the following possible outcomes:

#### Success Response
- `status`: "ok"
- `message`: "Successfully Added"

#### Duplicate Category Error
- `status`: "error"
- `message`: "This category already exist"

#### Database Error
- `status`: "error"
- `message`: "Please try again"

### Example Request
```
GET /api/insert_category?category_name=Books
```

### Example Success Response
```json
{
  "response": {
    "status": "ok",
    "message": "Successfully Added"
  }
}
```

### Example Duplicate Category Response
```json
{
  "response": {
    "status": "error",
    "message": "This category already exist"
  }
}
```

### Validation Rule
The system prevents duplicate category names by checking the `product_category` table before insertion. If a category with the same name already exists, the request is rejected with an appropriate error message.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L769-L799)
- [Api_model.php](file://application/models/Api_model.php#L145-L150)

## Error Handling

The category management API implements comprehensive error handling for various scenarios:

### Empty Category Name
While the code does not explicitly check for empty category names, attempting to insert an empty name would result in a database-level validation failure, returning the generic "Please try again" error message.

### Duplicate Category
When attempting to insert a category with a name that already exists in the `product_category` table, the system returns a specific error message: "This category already exist". This validation is performed using a database query that checks for existing records with the same `category_name`.

### Database Errors
Any database operation failure (insertion, connection issues, etc.) results in a generic error response with "Please try again" message. The system relies on the underlying database driver to handle connection and query execution errors.

### Missing Parameters
If required parameters are missing from the request, the behavior depends on the endpoint:
- For `insert_category`, missing `category_name` parameter would result in an empty name being inserted, which may trigger database validation or result in a generic error.

**Section sources**
- [Api.php](file://application/controllers/Api.php#L769-L799)
- [Api_model.php](file://application/models/Api_model.php#L145-L150)