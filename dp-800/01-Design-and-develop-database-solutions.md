# First Module : 11 Units : Design and implement database objects with SQL
-- This module covers designing and implementing various database objects including tables with different data types, specialized table types, indexes, constraints, and partitioning strategies. You'll learn how to create and optimize database objects for modern SQL platforms.

# Exercise 
## You are a database designer for an e-commerce platform. You must create a database schema that includes standard tables with appropiate constraints, a temporary for tracking price changes, JSON storage for product metadata, and partitioning for efficient management of historical data.

* <span style="color: #ff4d4d; font-weight: bold;">Important!:</span> This exercise requierements Server SQL 2025 or a later version.
##  Create and USE the database before creating the tables and data types.
 ```sql
 CREATE DATABASE EcommerceDB;
GO

USE EcommerceDB;
GO
```
## Create core tables with constraints
 -- Create the foundational tables for the e-commerce system.
```sql
 USE EcommerceDB -- Make sure to use the appropriate database.
 CREATE TABLE Supplier (
     Supplier ID    INT PRIMARY KEY    IDENTITY(1,1)
     SupplierName   NVARCHAR(100)      NOT NULL UNIQUE,
     Country        VARCHAR (100)      NOT NULL,
     Email          NVARCHAR(50),
     Phone          NVARCHAR(20),
     CreatedDate    DATETIME2 DEFAULT  GETUTCDATE() 
 );

 -- Create Category table
 CREATE TABLE CATEGORY (
    CategoryID      INT PRIMARY KEY    IDENTITY(1,1),
    CategoryName    NVARCHAR(100)      NOT NULL UNIQUE,
    Description     NVARCHAR(500)      -- Here the object can be NULL(empty)
 );

 --Create Product table with constraints
CREATE TABLE product(
    ProductID        INT PRIMARY KEY IDENTITY(1,1),
    ProductName      NVARCHAR(100) NOT NULL,
    CategoryID       INT NOT NULL,
    SupplierID       INT NOT NULL,
    BasePrice        DECIMAL(10,2) NOT NULL,
    StockQuantity    INT NOT NULL DEFAULT 0,
    CratedDate       DATETIME2 DEFAULT GETUTCDATE(),
 CHECK (BasePrice > 0),
 CHECK (StockQuantity >=0),
 FOREIGN KEY (CategoryID)  REFERENCES Category(CategoryID),
 FOREIGN KEY (SupplierID)  REFERENCES Supplier(SupplierID),
);

-- Create indexes
CREATE INDEX  IX_Category ON product(CategoryID);
CREATE INDEX  X_Supplier  ON product(SupplierID);
 -- A INDEX is key to find and sort data faster, avoid reading entire tables, enforce uniqueness, and reduce the workload on the engine (at the cost of consuming space and taking slightly longer when perfoming INSERT, UPDATE, or DELETE operations)

 GO
```
* <span style="color: #6875ee; font-weight: bold;">Data types:</span> 
 * <span style="color: #4da6ff; font-weight: bold;">NVARCHAR:</span> Use NVARCHAR(n) by default for names, titles, descriptions, or text fields that may contain diacritics, symbols, or content in various languages.
 * <span style="color: #4da6ff; font-weight: bold;">VARCHAR:</span> Use VARCHAR(n) when the data is technical, short, or strictly standard alphanumeric, and you want to save space.
  * <span style="color: #4da6ff; font-weight: bold;">DATETIME2:</span> Date and time wiht precision.
  * <span style="color: #4da6ff; font-weight: bold;">DEFAULT GETUTCDATE():</span> If you dont't provide a value for a column when inserting a row (or if you omit it entirely), SQL Server automatically populates the field with the current date and time in UTC (Coordinated Universal Time—without local time zone offsets or daylight saving time adjustments). This is commonly used for auditing purposes (e.g., `CreatedAt`) when you have users or servers located in different time zones.


## Inserting data into the database
 ```sql
      USE EcommerceDB -- Make sure to use the appropriate database.
      GO

-- Insert sample suppliers
    INSERT INTO Supplier (SupplierName, Country, Email, Phone)
    VALUES

    ('Contoso Supplies', 'USA', 'contact@contoso.com', '555-0100'),
    ('Fabrikam Inc', 'Canada', 'sales@fabrikam.com', '555-0200');

-- Insert sample Categories
    INSERT INTO Category (CategoryName, Description)
    VALUES
  ('Electronics', 'Electronic devices and accessories'),
  ('Clothing', 'Apparel and fashion items');

--Insert sample products
INSERT INTO Product (ProductName, CategoryID, SuppplierID, BasePrice, StockQuantity)
VALUES
     ('Wireless Mouse', 1, 1, 29.99, 100),
     ('Cotton T-Shirt', 2, 2, 19.99, 250);
GO
 ```



## Here we will to create a temporal table that save a historial about the changes, like in the price of a product.
## It is not a "draft" table (#table), but rather a historical table that automatically saves every previous version of your rows whenever you perform an UPDATE or DELETE operation.
  ```sql
    USE EcommerceDB;
    GO
CREATE TABLE ProductPrice (
   PriceID        INT PRIMARY KEY (1,1)
   ProductID      INT NOT NULL,
   CurrentPrice   DECIMAL(10,2) NOT NULL,
   EffectiveDate  DATE,
   SysStartTime DATETIME2 GENERATED ALWAYS AS ROW START HIDDEN,  -- It automatically stores the exact date and time when that v
                                                                 -- version of the row was created or modified. The HIDDEN
                                                                 -- attribute ensures it does not appear when you perform a SELECT * (so it doesn't get in the way), even though it still exists.
  SysEndTime DATETIME2 GENERATED ALWAYS AS ROW END HIDDEN,       -- It stores when that version ceased to be valid (in the current data, it is marked as 9999-12-31).
  PERIOD FOR SYSTEM_TIME (SysStartTime, SysEndTime),             -- It tells SQL Server which two columns define the validity range for each row.
  FOREIGN KEY (ProductID) REFERENCES Product(ProductID)          -- foreign key that points to a product's ID
  ) WITH (SYSTEM_VERSIONING = ON);                               -- It automatically creates a mirror table in SQL Server; if you do not provide a name, SQL Server assigns one. Each time you update or delete a record in the main table, SQL Server moves the previous version to the history table before saving the change.

-- Now we insert data into the temporal table
-- Insert initial price data
 INSERT INTO ProductPrice (ProductID, CurrentPrice, EffectiveDate)
 VALUES (1, 99.99, '2025-01-01'), (2, 149.99, '2025-01-01');

 -- Update price (creates history entry)
 UPDATE ProductPrice SET CurrentPrice = 109.99 WHERE ProductID = 1; -- In this part, we perform a price update; when querying with `SYSTEM_TIME` and selecting the table, the records of the updates should appear.
 GO

```
## Query the Price History to see changes over time
```sql
USE EcommerceDB;
 GO

 -- Query price history
```sql
 SELECT ProductID, CurrentPrice, SysStartTime, SysEndTime
 FROM ProductPrice
 FOR SYSTEM_TIME ALL
 WHERE ProductID = 1;
```

# Add JSON columns for metadata
## JSON columns store flexible, variable data that differs depending on the product type.
## This task adds metadata storage and creates an index on a frequently queried property.

```sql
USE EcommerceDB;
GO
-- Add metadata column to product (JSON type requires SQL Server 2025)
ALTER TABLE product ADD Metadata JSON; -- It's the actual column that stores the complete JSON.
GO
-- Add computed column for indexing
ALTER TABLE Product ADD MetadaColor AS JSON_VALUE (Metadata, '$.color'); -- It's a calculated column that extracts a specific piece of data from that JSON (in this case, the `color` property, using `$.color`) so that you can query or index it more easily.
GO

--Create index on the computed column
CREATE NONCLUSTERED INDEX IX_product_Metadata_Color ON Product (MetadataColor);  --  A unique index is created to speed up query lookups within the engine.
GO

--Update products with metadata
UPDATR Product SET Metadata = N '{"color":"blue","size":"large","material":"cotton"}'
 WHERE ProductID = 1;

 UPDATE Product SET Metadata = N'{"color":"red","size":"small","material":"silk"}'
 WHERE ProductID = 2;
 GO
```
-- Summary: Metadata, the column that saves the data, and MetadataColor It's a calculated column that extracts only the text from the color key ($.color) when you query or index.
