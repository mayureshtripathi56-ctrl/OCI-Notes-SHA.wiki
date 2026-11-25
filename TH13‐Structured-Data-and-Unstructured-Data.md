# Structured Data and Unstructured Data in Oracle Cloud Infrastructure (OCI)

Data is information stored and processed by an application. Its format determines how easily it can be organized, searched, and analyzed. Two important categories are **structured data** and **unstructured data**. Knowing the difference helps when selecting a database, a file format, or a cloud storage service.

## Understanding Structured and Unstructured Data

**Structured Data**

Structured data follows a **predefined schema**, meaning the fields, data types, and relationships are established before or when records are stored. It is commonly represented as rows and columns in relational database tables. Records can be searched, filtered, joined, and aggregated using SQL.

For example, a shopping application might store the following orders in a database table:

| Order ID | Customer | Product | Amount (INR) |
|---|---|---|---:|
| 1001 | Amit | Shirt | 1,200 |
| 1002 | Neha | Shoes | 2,500 |
| 1003 | Rahul | Bag | 950 |

In this example, each row represents one order and each column has a defined meaning. The application can retrieve orders above a certain amount using SQL:

```sql
SELECT order_id, customer, product, amount
FROM orders
WHERE amount > 1000;
```

This query would return the orders for **Amit** and **Neha**, assuming the database table uses the same column names and values.

Other structured-data examples include employee records, bank transactions, inventory tables, attendance records, and sensor readings stored in a consistent table.

**Unstructured Data**

Unstructured data does **not follow a predefined tabular schema for its main content**. It can still have a filename, format, creation date, or metadata, but the information inside is not organized as a fixed set of database fields and rows. Processing its contents may require text extraction, image recognition, speech recognition, or other analysis tools.

Examples include:

- **Images:** `product-photo.jpg`, `diagram.png`
- **Videos and audio:** `training.mp4`, `meeting-recording.mp3`
- **Documents:** `contract.pdf`, `letter.docx`
- **Free-form text:** notes, customer feedback, and narrative reports

A photograph of a product contains visual information such as color, design, and shape. Unlike an order table, that information is not automatically divided into fields such as `order_id` and `amount`.

**Diagram — Data categories**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/data-types-overview.png" alt="data types overview" width="900"></p>

**Where semi-structured data fits:** A third category, **semi-structured data**, has recognizable elements such as keys, tags, or nested objects without requiring every record to follow the same rigid table layout. JSON and XML are common examples. A CSV with a consistent column structure is generally treated as structured data, even though it is stored as a text file. File extensions alone do not determine whether data is structured or unstructured.

## Key Differences

| Feature | Structured data | Unstructured data |
|---|---|---|
| Organization | Fixed or predefined fields and relationships | No fixed tabular structure for the content |
| Common form | Relational tables, consistent tabular datasets | Images, audio, video, documents, free-form text |
| Typical processing | SQL queries, joins, aggregations | Search, content extraction, AI/ML analysis, media processing |
| Changes to the format | Often require schema management | Content formats vary without a shared table schema |
| Example in an online store | Customer order and payment records | Product photographs and demonstration videos |
| Common platforms | Relational databases | Object stores, document repositories, and file systems |

**Important observations**

1. Structured data is not limited to SQL databases. A consistently formatted CSV file also contains structured records.
2. Unstructured data can contain meaningful information. It is called unstructured because its content is not already arranged as a fixed table.
3. A PDF can contain tables, but the PDF document is not necessarily a relational dataset; its contents may need extraction and transformation before database queries are possible.
4. A TAR or ZIP archive is a **container format**. It may contain structured files, unstructured files, or both. The archive format does not determine the data category.

## How These Data Types Relate to OCI Storage

In OCI, **data classification** and **storage service** are different decisions:

- **OCI Database services** provide database capabilities for storing, querying, updating, and managing records. Relational tables are a common example of structured data.
- **OCI Object Storage** stores data as objects within buckets. It is well suited for images, videos, documents, backups, and other files; it can also hold structured files such as `.csv` datasets or database exports. Storing a CSV as an object does not automatically turn the bucket into a relational database.
- **OCI Block Volume** provides block-level storage that can be attached to a compute instance and used as a virtual disk. A mounted filesystem or database on that disk can store both structured and unstructured information. Block Volume itself does not classify files as structured or unstructured.

**Diagram — An application using OCI services**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/oci-data-storage-examples.png" alt="oci data storage examples" width="900"></p>

**Example: Online shopping application**

A shopping application may need to store both order records and product photographs:

| Application information | Classification | Suitable implementation |
|---|---|---|
| Order number, customer ID, price, quantity | Structured | Database table |
| Product photograph | Unstructured | Object in an Object Storage bucket |
| Promotional video | Unstructured | Object in an Object Storage bucket |
| Monthly sales report in a consistent CSV | Structured file | Database import/export or Object Storage |
| Invoice document as a PDF | Commonly handled as an unstructured document | Object Storage; extract fields if database analysis is needed |

For instance, an order record in the database could contain a reference to `product-images/shoes.jpg`, while the actual photograph is stored as an object in a bucket. The database manages the structured order information, and Object Storage holds the image.

**OCI Object Storage example**

The same `sample-bucket` can contain a file with structured records and a file containing unstructured media:

```text
sample-bucket
  orders.csv           → Structured data stored as a file
  product-photo.jpg    → Unstructured image data
  invoices/invoice.pdf → Unstructured document content
```

Here, `invoices/` is an **object-name prefix** used to display a folder-like arrangement, not necessarily a traditional filesystem directory.

For an OCI CLI already configured with a valid user identity and the required IAM permissions, an existing local CSV file can be uploaded using:

```bash
oci os object put -bn sample-bucket --file orders.csv
```

Likewise, an existing image file can be uploaded using:

```bash
oci os object put -bn sample-bucket --file product-photo.jpg
```

Both commands upload an **object**; neither command transforms the file content or creates a database table. These are examples only: the named files must exist on the computer or server, and the user must be authorized to upload to the bucket.

## Summary

**Structured data** is organized according to a defined schema and is suitable for record-based queries and operations. **Unstructured data** contains information without a fixed tabular schema, such as images, videos, and documents. **Semi-structured data** lies between the two and commonly uses formats such as JSON or XML.

OCI databases, Object Storage, and Block Volume perform different storage and processing roles. **Choose the service according to how the application needs to access and process the data—not merely whether the data is structured or unstructured.**

