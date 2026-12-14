# Lesson 01: BI Tools and Data Modeling

## Power BI Masterclass | Data Analyst Learning Path

Welcome to Lesson 01 of the Power BI Masterclass!

In this lesson, we introduce Business Intelligence (BI), explore the Power BI ecosystem, understand the data analysis workflow, and learn the fundamentals of data modeling.

The goal is to understand how raw data becomes meaningful business information and how Power BI organizes data to support analysis and reporting.

---

## Learning Objectives

By the end of this lesson, you should be able to:

- Understand what Business Intelligence means.
- Explain what Power BI is and what its main components do.
- Understand the typical Power BI workflow.
- Distinguish between Power Query and DAX.
- Understand what a data model is.
- Explain how relationships connect tables.
- Understand one-to-many, one-to-one, and many-to-many relationships.
- Distinguish between calculated columns and measures.
- Understand Import mode and DirectQuery.
- Import data into Power BI Desktop.
- Create basic relationships between tables.
- Create a calculated column and a simple measure.
- Build a basic report visual.

---

# PART 1 — Introduction to Business Intelligence

## 1. What Is Business Intelligence?

Business Intelligence (BI) is the process of transforming raw data into meaningful information that helps organizations make better business decisions.

Businesses collect data from many sources:

- Customers
- Orders
- Products
- Payments
- Marketing campaigns
- Website activity
- Sales transactions

However, raw data does not automatically provide useful insights.

Business Intelligence helps answer questions such as:

- How much revenue did we generate this month?
- Which products generate the most revenue?
- Which country has the highest sales?
- Are sales increasing or decreasing?
- Which customers haven't purchased recently?
- Which marketing campaign performs best?

The purpose of BI is to turn data into information that supports decisions.

## 2. What Is Power BI?

Power BI is Microsoft's Business Intelligence platform.

It allows analysts to:

1. Connect to data sources.
2. Clean and transform data.
3. Build data models.
4. Create calculations.
5. Analyze business performance.
6. Build interactive reports and dashboards.
7. Share insights with other users.

### Main Power BI Components

| Component | Purpose |
|---|---|
| Power BI Desktop | Build data models, calculations, and reports. |
| Power BI Service | Publish, share, and manage reports online. |
| Power BI Mobile | View reports on mobile devices. |
| Power Query | Connect to, clean, and transform data. |
| DAX | Create calculations and analytical measures. |
| Semantic Model | Organize tables, relationships, and calculations for reporting. |

For this course, we will primarily use **Power BI Desktop**.

---

# PART 2 — The Power BI Workflow

A typical Data Analyst workflow in Power BI consists of five main stages.

## 3. Understanding the Workflow

### Stage 1 — Connect to Data

Power BI can connect to many data sources:

- Excel files
- CSV files
- SQL Server
- PostgreSQL
- SharePoint
- Web sources
- APIs

Example:

An online store provides three files:

- `orders.csv`
- `customers.csv`
- `products.csv`

These files contain information about transactions, customers, and products.

### Stage 2 — Transform Data with Power Query

Power Query is the data preparation and transformation tool inside Power BI.

Typical operations include:

- Removing duplicates.
- Handling missing values.
- Changing data types.
- Renaming columns.
- Splitting columns.
- Combining columns.
- Filtering unnecessary records.
- Merging tables.
- Appending tables.

Power Query uses the **M language**.

Example:

If `order_date` is stored as text, Power Query can convert it into a proper Date data type.

### Stage 3 — Build the Data Model

A data model defines how tables relate to one another.

For example:

- Each order belongs to a customer.
- Each order contains a product.
- Each product belongs to a category.

Relationships allow Power BI to combine information from different tables.

### Stage 4 — Create Calculations with DAX

DAX stands for Data Analysis Expressions.

It is the formula language used in Power BI.

Example:

```dax
Total Revenue =
SUM(Orders[Revenue])
```

This creates a measure that calculates total revenue.

Another example:

```dax
Total Orders =
COUNTROWS(Orders)
```

We will study DAX in depth in Lesson 3.

### Stage 5 — Build Reports

Finally, we present the results using:

- Bar charts
- Line charts
- KPI cards
- Tables and matrices
- Slicers
- Maps
- Filters

The purpose is not simply to create attractive visuals. The purpose is to communicate insights clearly and support business decisions.

### Power BI Workflow Summary

```text
DATA SOURCES
     |
     v
POWER QUERY
(Clean and transform)
     |
     v
DATA MODEL
(Tables and relationships)
     |
     v
DAX
(Measures and calculations)
     |
     v
REPORTS
(Visualizations and insights)
```

---

# PART 3 — Power Query vs DAX

## 4. Understanding the Difference

Power Query and DAX are both essential in Power BI, but they serve different purposes.

| Power Query | DAX |
|---|---|
| Prepares data before loading it into the model. | Creates calculations in the semantic model. |
| Used for cleaning and transformation. | Used for business calculations and analysis. |
| Uses M language. | Uses DAX language. |
| Works during data preparation and refresh. | Evaluates calculations according to model and report context. |
| Example: Remove duplicate rows. | Example: Calculate total revenue. |

### Practical Example

Imagine the following dataset:

| order_id | quantity | unit_price |
|---:|---:|---:|
| 1001 | 1 | 1000 |
| 1002 | 2 | 500 |
| 1003 | 1 | 200 |

**Power Query task:**

Convert `quantity` and `unit_price` into numeric data types.

**DAX task:**

Calculate revenue:

```dax
Total Revenue =
SUMX(
    Orders,
    Orders[quantity] * Orders[unit_price]
)
```

Notice that `SUMX` evaluates an expression for each row and adds the results.

Expected result:

```text
1000 + 1000 + 200 = 2200
```

---

# PART 4 — Understanding Data Models

## 5. What Is a Data Model?

A data model is the organized structure of tables, columns, and relationships that Power BI uses to analyze data.

Imagine an online store with three tables:

### Customers

| customer_id | customer_name | country |
|---:|---|---|
| 1 | Alice | Greece |
| 2 | Bob | Germany |
| 3 | Charlie | Greece |

### Products

| product_id | product_name | category |
|---:|---|---|
| 101 | Laptop | Electronics |
| 102 | Phone | Electronics |
| 103 | Desk | Furniture |

### Orders

| order_id | customer_id | product_id | quantity | unit_price |
|---:|---:|---:|---:|---:|
| 1001 | 1 | 101 | 1 | 1000 |
| 1002 | 2 | 102 | 2 | 500 |
| 1003 | 1 | 103 | 1 | 200 |
| 1004 | 3 | 101 | 1 | 1000 |
| 1005 | 2 | 103 | 2 | 200 |

Each table contains a different type of information.

- Customers describes who buys.
- Products describes what is sold.
- Orders records business transactions.

Together, these tables allow us to answer questions such as:

- Revenue by country.
- Revenue by product category.
- Quantity sold by customer.
- Number of orders by country.

---

## 6. What Are Relationships?

Relationships connect tables through related columns.

Example:

```text
Customers[customer_id]
          |
          |
          v
Orders[customer_id]
```

The customer ID appears once in the Customers table but can appear many times in Orders.

This is a **one-to-many relationship**.

### Types of Relationships

| Relationship | Meaning |
|---|---|
| One-to-many (1:*) | One row in a table can match multiple rows in another table. |
| One-to-one (1:1) | Each row matches at most one row on the other side. |
| Many-to-many (*:*) | Multiple rows on both sides can match each other. |

### One-to-Many Example

Customers:

| customer_id | customer_name |
|---:|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

Orders:

| order_id | customer_id |
|---:|---:|
| 1001 | 1 |
| 1002 | 2 |
| 1003 | 1 |
| 1004 | 3 |
| 1005 | 2 |

Customer 1 has two orders.

Customer 2 has two orders.

Customer 3 has one order.

Therefore:

- Customers is on the ONE side.
- Orders is on the MANY side.

### Important Rule

The column on the ONE side must contain unique values.

If `customer_id` appears multiple times in Customers, it cannot serve as the unique key for a standard one-to-many relationship.

---

# PART 5 — Calculated Columns vs Measures

## 7. Calculated Columns

A calculated column produces a value for every row in a table.

Example:

```dax
Revenue =
Orders[quantity] * Orders[unit_price]
```

Expected result:

| order_id | quantity | unit_price | Revenue |
|---:|---:|---:|---:|
| 1001 | 1 | 1000 | 1000 |
| 1002 | 2 | 500 | 1000 |
| 1003 | 1 | 200 | 200 |
| 1004 | 1 | 1000 | 1000 |
| 1005 | 2 | 200 | 400 |

Each row receives its own revenue value.

## 8. Measures

A measure calculates an aggregate based on the current report context.

Example:

```dax
Total Revenue =
SUM(Orders[Revenue])
```

Expected result:

```text
1000 + 1000 + 200 + 1000 + 400 = 3600
```

If the report is filtered to Greece, the measure recalculates using the relevant orders.

### Main Differences

| Calculated Column | Measure |
|---|---|
| Produces a value for each row. | Produces an aggregated result when evaluated. |
| Stored in the model. | Evaluated when needed. |
| Useful for row-level attributes. | Useful for KPIs and business calculations. |
| Example: Revenue per order. | Example: Total Revenue. |

**Practical recommendation:** Prefer measures for dynamic aggregations and KPIs. Use calculated columns when you genuinely need a row-level value or category.

---

# PART 6 — Import Mode vs DirectQuery

## 9. Data Storage Modes

Power BI supports different ways to access data.

### Import Mode

Data is loaded into the Power BI semantic model.

Advantages:

- Often faster report interactions.
- Data is stored in the model.
- Supports many analytical features.
- Straightforward for learning and typical reporting.

Disadvantage:

- Data must be refreshed to reflect source changes.

### DirectQuery Mode

Data remains in the underlying source system. Power BI sends queries to that source when needed.

Advantages:

- Can provide access to more current source data.
- Useful when data should remain in the source system.
- Can support scenarios where importing the full dataset is impractical.

Disadvantages:

- Performance depends on the source system and queries.
- Some modeling and transformation capabilities have limitations.
- Requires careful performance management.

### Comparison

| Feature | Import | DirectQuery |
|---|---|---|
| Data storage | Loaded into the model. | Remains in the source. |
| Performance | Often faster. | Depends on source performance. |
| Refresh | Required for updated source data. | Queries the source as needed. |
| Best for | Many typical analytical reports. | Specific source-access and freshness requirements. |

For this course, we will primarily use **Import mode**.

---

# PART 7 — Report vs Dashboard

## 10. Understanding the Difference

These terms are often used interchangeably, but they have specific meanings in Power BI.

### Report

- Can contain multiple pages.
- Includes interactive charts and tables.
- Supports slicers and filters.
- Built primarily in Power BI Desktop.

### Dashboard

- A single-page canvas.
- Combines pinned visuals.
- Created in Power BI Service.
- Useful for monitoring key business metrics.

For this course, we will mainly create interactive reports in Power BI Desktop.

---

# PART 8 — Practical Exercise: Your First Power BI Data Model

## 11. Project Objective

Create your first simple Power BI data model using three tables:

- Customers
- Products
- Orders

Your goal is to:

1. Import all three tables.
2. Check their data types.
3. Create relationships.
4. Create a calculated column.
5. Create a measure.
6. Build a basic report.

## Step 1 — Prepare Your Data

Create three CSV files or Excel sheets.

### Customers

| customer_id | customer_name | country |
|---:|---|---|
| 1 | Alice | Greece |
| 2 | Bob | Germany |
| 3 | Charlie | Greece |

### Products

| product_id | product_name | category |
|---:|---|---|
| 101 | Laptop | Electronics |
| 102 | Phone | Electronics |
| 103 | Desk | Furniture |

### Orders

| order_id | customer_id | product_id | quantity | unit_price |
|---:|---:|---:|---:|---:|
| 1001 | 1 | 101 | 1 | 1000 |
| 1002 | 2 | 102 | 2 | 500 |
| 1003 | 1 | 103 | 1 | 200 |
| 1004 | 3 | 101 | 1 | 1000 |
| 1005 | 2 | 103 | 2 | 200 |

## Step 2 — Import the Data

1. Open Power BI Desktop.
2. Select Home → Get Data.
3. Choose Excel or Text/CSV.
4. Import the three tables.
5. Select Transform Data.
6. Check the column data types.

### Suggested Data Types

| Column | Data Type |
|---|---|
| customer_id | Whole number |
| product_id | Whole number |
| order_id | Whole number |
| quantity | Whole number |
| unit_price | Decimal number |
| customer_name | Text |
| country | Text |
| category | Text |

Click Close & Apply.

## Step 3 — Create Relationships

Open Model view.

Create these relationships:

```text
Customers[customer_id] → Orders[customer_id]

Products[product_id] → Orders[product_id]
```

Expected configuration:

| Setting | Value |
|---|---|
| Cardinality | One-to-many (1:*) |
| One side | Customers or Products |
| Many side | Orders |
| Cross-filter direction | Single |
| Active relationship | Yes |

## Step 4 — Create a Calculated Column

In the Orders table, select New column.

Enter:

```dax
Revenue =
Orders[quantity] * Orders[unit_price]
```

Expected results:

| order_id | Revenue |
|---:|---:|
| 1001 | 1000 |
| 1002 | 1000 |
| 1003 | 200 |
| 1004 | 1000 |
| 1005 | 400 |

## Step 5 — Create a Measure

Select New measure.

Enter:

```dax
Total Revenue =
SUM(Orders[Revenue])
```

Expected result:

```text
Total Revenue = 3600
```

## Step 6 — Build Your First Report

1. Go to Report view.
2. Add a Card visual.
3. Drag Total Revenue into the visual.
4. Add a Table visual.
5. Include customer_name and Total Revenue.

Expected customer revenue:

| Customer | Revenue |
|---|---:|
| Alice | 1200 |
| Bob | 1400 |
| Charlie | 1000 |
| **Total** | **3600** |

Congratulations! You have created your first working Power BI data model and report.

---

# PART 9 — Common Beginner Mistakes

## 12. Mistakes to Avoid

| Mistake | Why It Is a Problem |
|---|---|
| Importing all data into one giant table | Makes the model harder to maintain and can create duplication. |
| Creating relationships using incorrect columns | Produces incorrect or missing results. |
| Using a non-unique key on the ONE side | Prevents a valid one-to-many relationship. |
| Mixing text and numbers in the same column | Can cause incorrect sorting and calculations. |
| Using calculated columns for every calculation | Can increase model size unnecessarily. |
| Creating measures without understanding relationships | Can produce unexpected results when filtering. |
| Treating reports and dashboards as identical | Misses important Power BI terminology. |
| Ignoring data types | Can cause incorrect calculations and unexpected behavior. |

---

# PART 10 — Practice Exercises

## 13. Exercises

Try to answer these questions before moving to Lesson 2.

### Part A — Understanding BI

**Exercise 1**

What is the main purpose of Business Intelligence?

**Exercise 2**

Which Power BI component is primarily responsible for cleaning and transforming data?

A. DAX

B. Power Query

C. Power BI Mobile

D. Report view

**Exercise 3**

What is DAX used for?

**Exercise 4**

Explain the difference between Power Query and DAX in your own words.

### Part B — Data Modeling

**Exercise 5**

What is a relationship in Power BI?

**Exercise 6**

In our example, why is `Customers[customer_id]` on the ONE side and `Orders[customer_id]` on the MANY side?

**Exercise 7**

What happens if the customer ID is duplicated in the Customers table?

**Exercise 8**

Which data storage mode loads data into the Power BI model?

A. DirectQuery

B. Import

C. Live connection only

### Part C — Practical Analysis

Use the five orders in our example.

**Exercise 9**

Calculate the revenue for each order using:

$$
Revenue = Quantity \times UnitPrice
$$

**Exercise 10**

What is the total revenue generated by customers from Greece?

Hint: Alice and Charlie are from Greece.

---

# PART 11 — Mini Project

## 14. Project: Build Your First Sales Report

### Business Scenario

You work as a Junior Data Analyst for an online store.

The management team wants a simple report that shows:

- Total revenue.
- Revenue by customer.
- Revenue by country.
- Revenue by product category.
- Number of orders.

### Your Tasks

1. Import Customers, Products, and Orders.
2. Check the data types.
3. Create the required relationships.
4. Create a Revenue calculated column.
5. Create a Total Revenue measure.
6. Create a Total Orders measure.
7. Create a Card visual for Total Revenue.
8. Create a chart for Revenue by Country.
9. Create a chart for Revenue by Product Category.
10. Create a table showing Revenue by Customer.

### Expected Results

Total Revenue:

$$
TotalRevenue = 3600
$$

Total Orders:

$$
TotalOrders = 5
$$

Revenue by Country:

| Country | Revenue |
|---|---:|
| Greece | 2200 |
| Germany | 1400 |
| **Total** | **3600** |

Revenue by Category:

| Category | Revenue |
|---|---:|
| Electronics | 2000 |
| Furniture | 1600 |
| **Total** | **3600** |

### Business Questions

After building the report, answer:

1. Which country generates the most revenue?
2. Which product category generates the most revenue?
3. Which customer generates the most revenue?
4. What percentage of total revenue comes from Greece?

The goal is not only to calculate numbers but also to explain what they mean.

---

# PART 12 — Cheat Sheet

## 15. Important Concepts

| Concept | Meaning |
|---|---|
| BI | Turns raw data into useful business information. |
| Power BI Desktop | Main environment for building models and reports. |
| Power BI Service | Online platform for publishing and sharing. |
| Power Query | Cleans and transforms data. |
| DAX | Creates calculations and measures. |
| Semantic Model | Tables, relationships, and calculations organized for analysis. |
| Relationship | Connects tables using related columns. |
| One-to-many | One row can match multiple rows in another table. |
| Calculated Column | Produces a value for each row. |
| Measure | Calculates results according to report context. |
| Import | Loads data into the model. |
| DirectQuery | Queries the underlying source. |
| Report | Interactive, potentially multi-page analytical content. |
| Dashboard | Single-page collection of pinned visuals in Power BI Service. |

### Important DAX Examples

Calculated column:

```dax
Revenue =
Orders[quantity] * Orders[unit_price]
```

Total revenue:

```dax
Total Revenue =
SUM(Orders[Revenue])
```

Total orders:

```dax
Total Orders =
COUNTROWS(Orders)
```

Revenue using SUMX without a calculated column:

```dax
Total Revenue =
SUMX(
    Orders,
    Orders[quantity] * Orders[unit_price]
)
```

---

# PART 13 — Lesson Completion Checklist

## 16. Before Moving to Lesson 2

- [ ] I understand what Business Intelligence means.
- [ ] I understand the main Power BI components.
- [ ] I can explain the Power BI workflow.
- [ ] I understand Power Query vs DAX.
- [ ] I understand what a data model is.
- [ ] I understand one-to-many relationships.
- [ ] I know why unique keys are important.
- [ ] I can import tables into Power BI Desktop.
- [ ] I can create basic relationships.
- [ ] I can create a calculated column.
- [ ] I can create a simple measure.
- [ ] I can build a basic Card or Table visual.
- [ ] I have completed the exercises.
- [ ] I have completed the mini project.

---

# What's Next?

## Lesson 2 — Star Schema: Fact vs Dimension Tables

In the next lesson, we will study one of the most important concepts in professional Power BI development: **Star Schema Data Modeling**.

Topics:

- What is a fact table?
- What is a dimension table?
- Star schema vs snowflake schema.
- Primary keys and foreign keys.
- One-to-many relationships.
- Fact table granularity.
- Why star schemas improve reporting.
- How to build a proper analytical model from a business dataset.

**Remember:** Good dashboards start with good data models. Before learning advanced DAX, you need to understand how data should be structured.
