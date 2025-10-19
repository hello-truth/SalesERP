# Technology Stack & Dependencies

<cite>
**Referenced Files in This Document**   
- [composer.json](file://composer.json)
- [config.php](file://application/config/config.php)
- [Modules.php](file://application/third_party/MX/Modules.php)
- [IOFactory.php](file://application/libraries/PHPExcel/IOFactory.php)
- [dompdf_helper.php](file://system/helpers/dompdf_helper.php)
- [qrlib.php](file://application/libraries/qrcode/qrlib.php)
- [js.php](file://application/modules/template/views/includes/js.php)
</cite>

## Table of Contents
1. [CodeIgniter Framework Foundation](#codeigniter-framework-foundation)
2. [Third-Party Libraries](#third-party-libraries)
3. [MX Modular Extensions](#mx-modular-extensions)
4. [Dependency Management](#dependency-management)
5. [Frontend Libraries](#frontend-libraries)
6. [Configuration Settings](#configuration-settings)
7. [Practical Implementation Example](#practical-implementation-example)
8. [Version Compatibility and Requirements](#version-compatibility-and-requirements)
9. [Performance Considerations](#performance-considerations)

## CodeIgniter Framework Foundation

The CAD_Account_Project is built on the CodeIgniter PHP framework, leveraging its Model-View-Controller (MVC) architecture to enable organized and maintainable development. CodeIgniter provides a lightweight and efficient foundation for web applications with its minimal configuration requirements and extensive library system. The MVC pattern separates application logic into three interconnected components: models handle data and business logic, views manage presentation and user interface, and controllers coordinate the interaction between models and views. This separation promotes code reusability, simplifies testing, and enhances maintainability by isolating concerns within the application architecture.

**Section sources**
- [config.php](file://application/config/config.php#L1-L544)

## Third-Party Libraries

### PHPExcel for Excel File Handling

PHPExcel is integrated into the application for comprehensive Excel file manipulation capabilities. This library enables the creation, reading, and modification of spreadsheet files in various formats including XLSX, XLS, CSV, and others. The IOFactory class serves as the primary entry point for working with Excel files, automatically detecting file types and instantiating appropriate reader and writer objects. This functionality is essential for financial reporting features that require exporting data to Excel format for analysis and record-keeping purposes.

```mermaid
classDiagram
class PHPExcel_IOFactory {
+getSearchLocations() array
+setSearchLocations(array $value) void
+addSearchLocation(string $type, string $location, string $classname) void
+createWriter(PHPExcel $phpExcel, string $writerType) PHPExcel_Writer_IWriter
+createReader(string $readerType) PHPExcel_Reader_IReader
+load(string $pFilename) PHPExcel
+identify(string $pFilename) string
+createReaderForFile(string $pFilename) PHPExcel_Reader_IReader
}
PHPExcel_IOFactory --> PHPExcel_Writer_IWriter : "creates"
PHPExcel_IOFactory --> PHPExcel_Reader_IReader : "creates"
```

**Diagram sources**
- [IOFactory.php](file://application/libraries/PHPExcel/IOFactory.php#L0-L289)

**Section sources**
- [IOFactory.php](file://application/libraries/PHPExcel/IOFactory.php#L0-L289)

### dompdf for PDF Generation

The dompdf library is utilized for generating PDF documents from HTML content within the application. Integrated through a helper function, dompdf converts HTML markup into professional-quality PDF files suitable for financial reports, invoices, and official documentation. The pdf_create helper function simplifies the generation process by encapsulating the initialization, rendering, and output streaming logic, allowing developers to convert any HTML content to PDF with minimal code.

```mermaid
sequenceDiagram
participant Controller
participant Helper as "pdf_create()"
participant Dompdf as "DOMPDF"
Controller->>Helper : Call pdf_create(html, filename)
Helper->>Dompdf : Initialize DOMPDF instance
Helper->>Dompdf : Load HTML content
Helper->>Dompdf : Render PDF
Dompdf-->>Helper : PDF ready
Helper-->>Controller : Stream PDF to browser
```

**Diagram sources**
- [dompdf_helper.php](file://system/helpers/dompdf_helper.php#L0-L14)

**Section sources**
- [dompdf_helper.php](file://system/helpers/dompdf_helper.php#L0-L14)

### PHP QR Code for QR Code Creation

The PHP QR Code library enables the generation of QR codes within the application for various purposes such as payment processing, document verification, and mobile access. The library is structured with a modular approach where the main qrlib.php file includes all necessary components like encoding algorithms, error correction, and image rendering. This functionality supports modern accounting practices that require quick data access through mobile devices by encoding financial information into scannable QR codes.

```mermaid
classDiagram
class QR_Code {
+QR_BASEDIR string
+include qrconst.php
+include qrconfig.php
+include qrtools.php
+include qrspec.php
+include qrimage.php
+include qrinput.php
+include qrbitstream.php
+include qrsplit.php
+include qrrscode.php
+include qrmask.php
+include qrencode.php
}
QR_Code --> qrconst.php : "includes"
QR_Code --> qrconfig.php : "includes"
QR_Code --> qrtools.php : "includes"
QR_Code --> qrspec.php : "includes"
QR_Code --> qrimage.php : "includes"
QR_Code --> qrinput.php : "includes"
QR_Code --> qrbitstream.php : "includes"
QR_Code --> qrsplit.php : "includes"
QR_Code --> qrrscode.php : "includes"
QR_Code --> qrmask.php : "includes"
QR_Code --> qrencode.php : "includes"
```

**Diagram sources**
- [qrlib.php](file://application/libraries/qrcode/qrlib.php#L0-L43)

**Section sources**
- [qrlib.php](file://application/libraries/qrcode/qrlib.php#L0-L43)

## MX Modular Extensions

The MX Modular Extensions enhance the native CodeIgniter framework by enabling true module-based development. This extension allows the application to be organized into discrete modules such as account, bank, customer, and invoice, each with their own controllers, models, views, and configuration files. The Modules.php file implements an autoloading mechanism and routing system that locates and loads module components on demand. This modular architecture improves code organization, enables feature isolation, and facilitates team development by allowing different modules to be developed and maintained independently.

```mermaid
classDiagram
class Modules {
+$routes array
+$registry array
+$locations array
+run(string $module) mixed
+load(string $module) object
+autoload(string $class) void
+load_file(string $file, string $path, string $type, bool $result) mixed
+find(string $file, string $module, string $base) array
+parse_routes(string $module, string $uri) array
}
Modules --> MX_ : "autoloads"
Modules --> Core : "loads"
Modules --> Libraries : "loads"
```

**Diagram sources**
- [Modules.php](file://application/third_party/MX/Modules.php#L0-L241)

**Section sources**
- [Modules.php](file://application/third_party/MX/Modules.php#L0-L241)

## Dependency Management

Dependency management in CAD_Account_Project is handled through Composer, the de facto standard for PHP package management. The composer.json file specifies the project's dependencies, including the dompdf library version 3.0 or higher. Composer's autoloading functionality is integrated with CodeIgniter through the configuration setting 'composer_autoload' which points to the vendor/autoload.php file. This integration allows seamless usage of Composer-managed packages alongside CodeIgniter's native loading mechanisms, providing a modern dependency management workflow while maintaining compatibility with the framework's architecture.

**Section sources**
- [composer.json](file://composer.json#L0-L24)

## Frontend Libraries

The frontend technology stack combines several established JavaScript libraries to create a rich user interface. jQuery serves as the foundation for DOM manipulation and event handling, while Bootstrap 3.3.7 provides responsive design components and styling. Additional libraries enhance specific functionality: Summernote offers a WYSIWYG editor for rich text input, toastr enables notification messages, and Chart.js supports data visualization. These libraries are loaded through the template's js.php file, which references assets from the project's directory structure, ensuring consistent loading across different application modules.

```mermaid
flowchart TD
A["jQuery Core"] --> B["Bootstrap Components"]
A --> C["Summernote Editor"]
A --> D["toastr Notifications"]
A --> E["Chart.js Visualizations"]
A --> F["jstree Hierarchical Data"]
A --> G["sweetalert Alerts"]
B --> H["Responsive UI"]
C --> I["Rich Text Editing"]
D --> J["User Notifications"]
E --> K["Financial Charts"]
F --> L["Account Tree Views"]
G --> M["Enhanced Dialogs"]
style A fill:#f9f,stroke:#333
style B fill:#bbf,stroke:#333
style C fill:#bbf,stroke:#333
style D fill:#bbf,stroke:#333
style E fill:#bbf,stroke:#333
style F fill:#bbf,stroke:#333
style G fill:#bbf,stroke:#333
```

**Section sources**
- [js.php](file://application/modules/template/views/includes/js.php#L0-L35)

## Configuration Settings

The config.php file contains critical application settings that govern database connectivity, session management, and security parameters. Database configuration is implicitly defined through CodeIgniter's configuration system, while session handling is configured to use file-based storage with a 7200-second expiration period. Security features include CSRF protection (currently disabled), XSS filtering (enabled), and an encryption key for data protection. The base URL is dynamically determined based on the server request, allowing the application to function correctly across different deployment environments without manual configuration changes.

**Section sources**
- [config.php](file://application/config/config.php#L1-L544)

## Practical Implementation Example

A practical example of these technologies working together is the generation of financial reports in both PDF and Excel formats. When a user requests a financial report, the controller retrieves data from the model, formats it as HTML for display, and then uses dompdf to convert the same HTML to PDF for download. Simultaneously, PHPExcel creates an Excel version of the report by populating a spreadsheet object with the financial data and applying appropriate formatting. QR codes can be generated for document verification, with all frontend interactions enhanced by jQuery and Bootstrap components. This integrated approach provides users with multiple output options from a single data source, demonstrating the cohesive technology stack.

## Version Compatibility and Requirements

The application requires PHP 5.2.4 or higher as specified in the composer.json file, ensuring compatibility with the CodeIgniter framework. The dompdf library version 3.0+ has specific PHP requirements including the mbstring extension for character encoding and the GD library for image processing. Bootstrap 3.3.7 requires jQuery 1.9.1 or higher but lower than version 4, creating a constrained dependency range that must be maintained. The MX Modular Extensions are compatible with CodeIgniter 3.x versions, and the PHPExcel library has been tested with PHP versions up to 5.6. These compatibility requirements must be considered when deploying or upgrading the application to ensure all components function correctly together.

## Performance Considerations

Performance optimization is critical when handling large financial datasets, particularly for Excel and PDF generation. PHPExcel can consume significant memory when processing large spreadsheets, necessitating server configuration with adequate memory limits. Similarly, dompdf performance depends on the complexity of the HTML content being converted, with complex layouts requiring more processing time. The modular architecture helps by allowing lazy loading of components, while the MX autoloader minimizes unnecessary file inclusion. Frontend performance is optimized through minified JavaScript files and efficient DOM manipulation practices, ensuring responsive user interfaces even with complex accounting data.