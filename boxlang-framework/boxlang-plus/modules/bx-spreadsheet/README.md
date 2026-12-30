---
description: A comprehensive and fluent way to interact with spreadsheets with BoxLang
icon: file-excel
---

# 📊 BoxLang Spreadsheet Module

A powerful BoxLang module for creating, reading, and manipulating Excel spreadsheet files.

{% hint style="danger" %}
This module is only available to [+/++ subscribers only](https://www.boxlang.io/plans) but can be installed in conjunction with the [`bx-plus` Module](../bx-plus/) with a limited trial.
{% endhint %}

---

## 🎯 Three Ways to Work with Spreadsheets

The **BoxLang Spreadsheet Module** (`bx-spreadsheet`) offers three distinct APIs to suit different coding styles and migration scenarios:

| API Type | Entry Point | Status | Use Case | Documentation |
|----------|-------------|--------|----------|---------------|
| **Fluent API** ✨ | `Spreadsheet()` | **✅ Recommended** | Modern chainable interface for new code | [Fluent API Reference](reference/fluent-api/) |
| **BIF Functions** 📚 | `SpreadsheetNew()`, etc. | 🔄 CFML Compatibility | Migration from Adobe ColdFusion/Lucee | [BIF Reference](reference/built-in-functions/) |
| **Component Tag** 🏷️ | `<bx:spreadsheet>` | 🔄 CFML Compatibility | Legacy tag-based code migration | [Component Reference](reference/components/) |

> 💡 **For new code, we strongly recommend using the Fluent API** which provides better readability, maintainability, and modern method chaining.

---

## ✨ Features

- ✨ **Fluent Method Chaining** - Intuitive, readable code with chainable methods
- 📊 **Multiple Formats** - Support for `.xls` (binary) and `.xlsx` (XML) formats
- 🎨 **Rich Formatting** - Fonts, colors, borders, alignments, and cell styles
- 🔢 **Formula Support** - Set, evaluate, and recalculate Excel formulas
- 📈 **Data Import/Export** - Convert to/from JSON, CSV, Query, and Array formats
- 🖼️ **Image Embedding** - Add images to spreadsheets with positioning control
- 🔐 **Password Protection** - Secure spreadsheet files with passwords
- 📄 **Multi-Sheet Support** - Create, manage, copy, and manipulate multiple worksheets
- 🚀 **High Performance** - Built on Apache POI for reliable, efficient processing
- 🔧 **Comprehensive API** - 85+ BIF functions and full component support
- 🤖 **Automatic Resource Management** - Standard reads release the source file automatically; opt-in `SpreadsheetOpen()` / `action="open"` keeps a file-backed workbook open and requires `.close()`
- ❄️ **Freeze Panes** - Lock rows/columns for better viewing
- 📐 **Auto-sizing** - Automatically adjust column widths
- 🔗 **Hyperlinks** - Add and manage cell hyperlinks
- 💬 **Comments** - Add cell comments with rich formatting
- 📎 **Merge Cells** - Combine cells for better layout
- 🚀 **Large File Streaming** - Memory-efficient processing of large spreadsheets using Consumer callbacks

---

## 🤖 BoxLang AI Loader Integration

The spreadsheet module now includes a new loader for BoxLang AI document loading workflows:

- New `SpreadsheetLoader` in `src/main/bx/loaders/SpreadsheetLoader.bx` for BoxLang AI document loading workflows
- Loads spreadsheet content as AI `Document` objects
- Supports one document per sheet (default) or one document per row (`rowsAsDocuments`)
- Supports header-aware row formatting (`hasHeaders`) and sheet filtering (`sheets`)
- Inherits the `IDocumentLoader` contract via `BaseDocumentLoader`

---

## 📋 Requirements

- **BoxLang Runtime** 1.0.0 or higher
- **BoxLang+ License** - This module requires a BoxLang+ license

---

## 📦 Installation

Using CommandBox:

```bash
box install bx-spreadsheet@ortus
```

---

## 🚀 Quick Start

### Create Your First Spreadsheet (Fluent API)

```js
// Create a sales report
Spreadsheet( "sales-report.xlsx" )
    .createAndSelectSheet( "Q1 Sales" )
    .setRowData( 1, [ "Product", "Revenue", "Profit" ] )
    .addRow( [ "Widget A", 50000, 20000 ] )
    .addRow( [ "Widget B", 45000, 18000 ] )
    .setCellFormula( "B2-20000", 2, 3 )
    .formatRow( { bold: true, fgcolor: "blue", fontColor: "white" }, 1 )
    .autoSizeColumns()
    .save();

// Read and export data
data = Spreadsheet( "sales-report.xlsx" ).toArray();
json = Spreadsheet( "sales-report.xlsx" ).toJson();
```

### Quick Examples

```js
// Load existing file
sheet = Spreadsheet( "data.xlsx" );

// Chain multiple operations
Spreadsheet()
    .setCellValue( "Name", 1, 1 )
    .setCellValue( "Age", 1, 2 )
    .addRow( [ "John Doe", 30 ] )
    .addRow( [ "Jane Smith", 25 ] )
    .formatRow( { bold: true }, 1 )
    .save( "employees.xlsx" );

// Export to different formats
csvData = Spreadsheet( "report.xlsx" ).toCSV();
queryData = Spreadsheet( "report.xlsx" ).toQuery();
arrayData = Spreadsheet( "report.xlsx" ).toArray();
```

### Read vs Open: Choosing the Right Method

| Mode | APIs | Source file handle | Memory usage | When to use it |
|------|------|--------------------|--------------|----------------|
| **Read** (default) | `SpreadsheetRead( src )`, `Spreadsheet( path )`, `<bx:spreadsheet action="read" ...>` | Loaded into memory and **closed automatically** before returning | Entire workbook in memory | Normal reads, queries, and most day-to-day work. No close call is needed. |
| **Open** (opt-in) | `SpreadsheetOpen( src )`, `<bx:spreadsheet action="open" ...>` | **Stays open and locked** until `.close()` | File-backed — POI can read parts lazily | Large workbooks where avoiding a full in-memory load matters. You **must** close the spreadsheet when finished. |

**Read** (auto-releases the source file):

```js
// Loaded into memory; source file is already released
sheet = SpreadsheetRead( "products.xlsx" );
data = sheet.toArray();

// Fluent API equivalent
report = Spreadsheet( "report.xlsx" );
queryData = report.toQuery();
```

**Open** (file-backed; call `.close()` when done):

```js
// Files stay open and locked until .close()
largeSheet = SpreadsheetOpen( src="large-report.xlsx" );

try {
    value = largeSheet.getCellValue( 1, 1 );
    // ... work with the spreadsheet ...
} finally {
    // REQUIRED: release the file handle
    largeSheet.close();
}
```

```xml
<!-- Keeps the file open; name holds the file-backed spreadsheet -->
<bx:spreadsheet action="open" src="large-report.xlsx" name="largeSheet" />

<!-- REQUIRED: release the file handle when finished -->
<bx:set largeSheet.close() />
```

> ⚠️ **Remember:** `.close()` is required for spreadsheets opened with `SpreadsheetOpen()` or `<bx:spreadsheet action="open">`. It is not required for spreadsheets returned by `SpreadsheetRead()`, `Spreadsheet( path )`, or `action="read"` because those release the source file automatically (calling `.close()` on them is still safe and releases their in-memory workbook resources).

---

## 📚 Documentation

### Getting Started

{% content-ref url="quick-start.md" %}
[quick-start.md](quick-start.md)
{% endcontent-ref %}

{% content-ref url="user-guide.md" %}
[user-guide.md](user-guide.md)
{% endcontent-ref %}

### Guides

{% content-ref url="formatting.md" %}
[formatting.md](formatting.md)
{% endcontent-ref %}

{% content-ref url="formulas.md" %}
[formulas.md](formulas.md)
{% endcontent-ref %}

{% content-ref url="data-export.md" %}
[data-export.md](data-export.md)
{% endcontent-ref %}

{% content-ref url="advanced-features.md" %}
[advanced-features.md](advanced-features.md)
{% endcontent-ref %}

{% content-ref url="examples.md" %}
[examples.md](examples.md)
{% endcontent-ref %}

### API Reference

{% content-ref url="reference/" %}
[reference](reference/)
{% endcontent-ref %}

---

## 🔍 Quick Reference

### ✨ Fluent API (Recommended)

The modern, chainable interface for working with spreadsheets:

```js
Spreadsheet( "file.xlsx" )
    .setCellValue( "Hello", 1, 1 )
    .addRow( [ "Data", "Here" ] )
    .save();
```

**Complete Documentation:** [Fluent API Reference](reference/fluent-api/)

### 📚 Built-in Functions (CFML Migration)

Traditional function-based approach for migrating from Adobe ColdFusion or Lucee:

```js
sheet = SpreadsheetNew( "Report" );
SpreadsheetSetCellValue( sheet, "Hello", 1, 1 );
SpreadsheetWrite( sheet, "file.xlsx", true );
```

**Complete Documentation:** [BIF Reference](reference/built-in-functions/)

### 🏷️ Component Tag (Legacy Migration)

Tag-based approach for migrating legacy CFML code:

```xml
<bx:spreadsheet action="create" name="sheet" />
<bx:spreadsheet action="setCellValue" name="#sheet#" row="1" column="1" value="Hello" />
<bx:spreadsheet action="write" name="#sheet#" filename="file.xlsx" />
```

**Complete Documentation:** [Component Reference](reference/components/)

---

## 📖 API Documentation

Complete JavaDoc API documentation with detailed method signatures, parameters, and return types:

**📚 [BoxLang Spreadsheet Module API Docs](https://apidocs.ortussolutions.com/boxlang-modules/bx-spreadsheet/1.0.0/index.html)**

---

## 🎯 Key Concepts

### Fluent API Benefits

The Fluent API provides several advantages over traditional approaches:

- **Method Chaining** - Chain operations for readable, maintainable code
- **Automatic Resource Management** - No need to manually close workbooks
- **Modern Syntax** - Clean, intuitive interface
- **Better IDE Support** - Enhanced autocomplete and type hints

### File Formats

- **`.xlsx`** (XML Format) - Modern Excel format, default
- **`.xls`** (Binary Format) - Legacy Excel format for compatibility

### Common Operations

| Operation | Fluent API | BIF Equivalent |
|-----------|------------|----------------|
| Create new | `Spreadsheet()` | `SpreadsheetNew()` |
| Load file (auto-releases source) | `Spreadsheet("file.xlsx")` | `SpreadsheetRead()` |
| Open file-backed (requires `.close()`) | `Spreadsheet().open("file.xlsx")` | `SpreadsheetOpen()` |
| Set cell | `.setCellValue( "Value", 1, 1 )` | `SpreadsheetSetCellValue()` |
| Add row | `.addRow(["A", "B"])` | `SpreadsheetAddRow()` |
| Save | `.save("file.xlsx")` | `SpreadsheetWrite()` |
| Close opened spreadsheet | `.close()` | `SpreadsheetClose()` |
| Export | `.toArray()` | N/A |

---

## 💡 Migration Guide

### From Adobe ColdFusion / Lucee

If you're migrating from ACF or Lucee:

1. **Start with BIFs** - Use the [BIF Reference](reference/built-in-functions/) for drop-in compatibility
2. **Gradually adopt Fluent API** - Each BIF page shows the Fluent API equivalent
3. **Update incrementally** - No need to refactor everything at once

**Example Migration:**

```js
// Old CFML approach
sheet = SpreadsheetNew("Report");
SpreadsheetAddRow(sheet, "Name,Age");
SpreadsheetAddRow(sheet, "John,30");
SpreadsheetWrite(sheet, "output.xlsx", true);

// Modern Fluent API (Recommended)
Spreadsheet("output.xlsx")
    .addRow(["Name", "Age"])
    .addRow(["John", 30])
    .save();
```

---
