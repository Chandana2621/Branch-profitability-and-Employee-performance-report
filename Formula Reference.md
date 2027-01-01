## Technical Implementation

### 1. Advanced Excel Formulas

Advanced Excel functions were used to perform calculations, retrieve employee information, apply conditional logic and generate dynamic profitability reports.

| Function | Application |
|---|---|
| `LET` | Organising complex calculations using named variables |
| `FILTER` | Extracting non-blank Employee IDs from the input range |
| `XLOOKUP` | Retrieving employee names and branch information |
| `SUMIFS` | Aggregating employee-wise income and expenses based on selected criteria |
| `IF` | Applying conditional calculations based on month selection and overhead rate |
| `ROUND` | Rounding allocated overhead values |
| `IFERROR` | Handling errors in profitability and margin calculations |
| `HSTACK` | Combining calculated arrays into a consolidated dynamic report |

#### Key Profitability Calculations

| Metric | Calculation |
|---|---|
| Profit | Income − Expenses |
| Profit Margin | Profit / Income |
| Allocated Overhead | Income × Overhead Rate |
| Operating Profit | Profit − Allocated Overhead |
| Operating Profit Margin | Operating Profit / Income |

#### Dynamic Individual Resource P&L

A dynamic Excel formula was developed using `LET`, `FILTER`, `XLOOKUP`, `SUMIFS` and `HSTACK` to generate individual employee profitability reports.

The formula allows users to enter multiple Employee IDs and optionally select a reporting month.

**Calculation Process:**

1. Extracts non-blank Employee IDs from the input range.
2. Retrieves corresponding employee names and branch information.
3. Aggregates income and expenses for each employee.
4. Applies an optional month-based filter.
5. Calculates profit, profit margin and allocated overhead.
6. Calculates operating profit margin.
7. Combines the results into a consolidated dynamic array.

This eliminates the need to repeatedly filter the underlying dataset or manually construct individual employee profitability reports.

### 2. Power Query – Data Consolidation & Transformation

Power Query was used to consolidate and transform multiple source datasets into a structured reporting dataset.

Key activities included:

- Importing and consolidating source data.
- Cleaning and standardising data.
- Structuring datasets for profitability analysis.
- Preparing consolidated information for reporting and analysis.

### 3. Pivot Tables – Financial Reporting

Pivot Tables were used to summarise and analyse financial information across different dimensions.

The reporting dimensions included:

- Branch
- Project and customer
- Employee/resource
- Income and expenses

These summaries supported comparative profitability analysis and detailed financial reporting.

### 4. Power Pivot – Data Modelling

Power Pivot was used to load and organise data within the Excel Data Model.

Relationships were established between relevant tables to support analysis across the consolidated datasets.

The Data Model was also used alongside Pivot Tables to facilitate multi-dimensional financial reporting.

### 5. Reporting Methodology

The profitability reporting framework follows a consistent calculation methodology across the different reporting levels.


**Reporting Dimensions:**

- Company-level financial performance
- Branch-wise profitability
- Project and customer-wise profitability
- Employee/resource-wise profitability
- Individual resource P&L

### 6. Assumptions & Limitations

- The analysis is dependent on the completeness and accuracy of the underlying source datasets.
- Unbilled-project identification is an analytical indicator based on recorded income and expenses. Further investigation is required to establish the reason for any differences.
- Overhead allocation is based on a configured allocation rate and may not represent actual overhead consumption by individual employees.
- The reporting model uses synthetic data created exclusively for demonstration purposes.
