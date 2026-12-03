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
     

    
