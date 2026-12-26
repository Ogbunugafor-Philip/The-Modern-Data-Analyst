
# Project 1: Retail Sales Data Cleaning and Analysis

**Difficulty Level:** Beginner  
**Dataset Size:** 250 sales transaction records  
**Industry:** Retail

## Business Background

You have been employed as a Business Analyst by a retail company operating across Lagos, Kano, Enugu, Rivers, Niger and Bauchi States.

Management has provided a raw sales dataset containing duplicate records, missing values, inconsistent text entries, incorrect data types and formatting errors.

Your responsibility is to clean, organize and analyse the dataset to produce accurate and meaningful business information.

## Project Tasks

### Task 1: Workbook Organisation

1. Create an Excel workbook.
2. Create three worksheets: Raw Data, Cleaned Data and Analysis.
3. Import the dataset into the Raw Data worksheet.
4. Preserve the original dataset and prepare a separate copy for data cleaning.

### Task 2: Data Cleaning and Quality Control

1. Identify and remove genuine duplicate records.
2. Identify and appropriately handle missing values.
3. Remove unnecessary spaces and unwanted characters.
4. Correct inconsistent text entries and spelling errors.
5. Identify and correct incorrect data types.
6. Standardize date, currency and numerical formats.
7. Apply sorting and filtering.
8. Establish appropriate data validation rules.
9. Apply conditional formatting to identify potential data quality issues.

### Task 3: Data Transformation and Calculations

1. Calculate revenue for each transaction.
2. Calculate sales commissions using a fixed commission rate of 5%.
3. Apply relative and absolute cell references.
4. Format all calculated monetary values appropriately.

### Task 4: Exploratory Data Analysis

Using the Analysis worksheet, answer the following business questions:

1. What is the total sales revenue?
2. What is the average transaction revenue?
3. What is the highest transaction revenue?
4. What is the lowest transaction revenue?
5. How many valid transactions were recorded?
6. What is the total quantity of products sold?
7. What is the total sales commission payable?

### Expected Deliverable

A professionally organised Excel workbook containing the original dataset, cleaned data, transaction calculations and a summary of key sales performance metrics.

---

# Project 1 Implementation

## 1.1 Project Overview

### Business background

**Business Background**

A retail company operates across six Nigerian states: Lagos, Kano, Enugu, Rivers, Niger and Bauchi. Management has provided a dataset containing 250 sales transaction records to evaluate its sales activities. As a Business Analyst, you are responsible for cleaning, organising and analysing the data to produce accurate and meaningful sales information.

### Business problem

The company's sales dataset contains duplicate records, missing values, inconsistent text entries, incorrect data types and formatting errors. These issues affect the accuracy and reliability of sales reports, making it difficult for management to obtain accurate sales performance information.

### Project Objectives

- Organize the raw sales dataset within a structured Excel workbook.
- Identify and correct data quality issues.
- Ensure data accuracy, consistency and reliability.
- Establish appropriate data management and quality control measures.
- Apply basic Excel formulas and cell references.
- Calculate transaction revenue and sales commissions.
- Perform foundational exploratory data analysis.
- Summarize key sales performance metrics.

### Expected deliverables

- A professionally organised Excel workbook.
- Preserved original and cleaned sales datasets.
- Appropriate data validation and conditional formatting rules.
- Calculated transaction revenue and sales commissions.
- An Analysis worksheet containing key sales performance metrics.
- A project summary documenting the outcomes and skills demonstrated.

---

## 1.2 Dataset Generation and Understanding

### Dataset description

The dataset is a synthetic retail sales dataset containing 250 transaction records across six Nigerian states. It includes transaction IDs, transaction dates, customer names, states, products, quantities sold, unit prices and payment methods.

The dataset intentionally contains duplicate records, missing values, spelling errors, inconsistent text entries, incorrect data types and formatting errors to simulate real-world data quality challenges.

### Generating the dataset using AI

For this project, we will use ChatGPT to generate a synthetic retail sales dataset. The dataset will intentionally contain common data quality issues to simulate a real-world business scenario.

Copy and submit the following prompt to ChatGPT:

> Generate a synthetic retail sales dataset containing exactly 250 transaction records with the following columns:
>
> - Transaction ID
> - Transaction Date
> - Customer Name
> - State
> - Product
> - Quantity Sold
> - Unit Price (NGN)
> - Payment Method
>
> Use Lagos, Kano, Enugu, Rivers, Niger and Bauchi as the operating states. Include realistic Nigerian customer names, retail products, prices and payment methods. Use transaction dates between January and December 2026.
>
> Intentionally introduce the following data quality issues:
>
> - Duplicate transaction records
> - Missing values
> - Unnecessary spaces and unwanted characters
> - Spelling errors
> - Inconsistent text capitalization
> - Numbers stored as text
> - Inconsistent date formats
> - Unusual transaction quantities and prices
>
> Ensure that most records are accurate and that the errors are distributed randomly throughout the dataset.
>
> Do not clean the data or perform any calculations. Generate the raw dataset as a downloadable Excel (.xlsx) file.

Once generated, download the dataset and save it as `Retail_Sales_Raw_Data.xlsx`.

**Note:** Since AI-generated datasets may vary, learners may obtain different analytical results. However, the cleaning procedures and analytical methods remain the same.

### Column descriptions and data dictionary

A data dictionary describes the columns in a dataset, their expected data types and the information they represent.

| Column | Data Type | Description |
|---|---|---|
| Transaction ID | Text | Unique identifier for each transaction. |
| Transaction Date | Date | Date the transaction occurred. |
| Customer Name | Text | Name of the customer. |
| State | Text | State where the transaction occurred. |
| Product | Text | Name of the product purchased. |
| Quantity Sold | Whole Number | Number of units purchased. |
| Unit Price (NGN) | Number | Selling price per unit in Nigerian naira. |
| Payment Method | Text | Method used to pay for the transaction. |

The data dictionary serves as a reference during data cleaning, validation and analysis.

### Initial data quality assessment

Before cleaning the dataset, conduct a preliminary inspection to understand its structure and identify potential data quality issues.

Check the dataset for the following:

- **Completeness:** Identify missing values and incomplete records.
- **Uniqueness:** Identify duplicate transaction records.
- **Consistency:** Check for spelling errors, inconsistent capitalization and unnecessary spaces.
- **Data types:** Identify numbers or dates incorrectly stored as text.
- **Formatting:** Check for inconsistent date, currency and numerical formats.
- **Validity:** Identify unusual quantities, prices and invalid entries.

Document the identified issues before making any corrections. This assessment will guide the data cleaning process in the subsequent sections.

---

## 1.3 Workbook Organisation

### Creating and naming worksheets

1. Launch Microsoft Excel and select Blank Workbook.
<img width="975" height="365" alt="image" src="https://github.com/user-attachments/assets/0d3d4031-e84b-4e09-9dd6-bfb202d4fbbd" />

2. Press Shift + S to open the Save As window, or select File → Save As.
<img width="880" height="469" alt="image" src="https://github.com/user-attachments/assets/86e34c52-c3f0-440f-8c5e-f25340bac88c" />

3. Choose your preferred storage location.
4. Enter the file name `Retail_Sales_Analysis.xlsx`.
5. Ensure the file type is Excel Workbook (.xlsx).
6. Click Save.
<img width="975" height="654" alt="image" src="https://github.com/user-attachments/assets/d2587b53-4714-41cd-bd07-3b6fb3f76599" />


### Importing the Raw Dataset and Creating Excel Tables

1. Open the `Retail_Sales_Analysis.xlsx` workbook.
2. Create and name three worksheets: Raw Data, Cleaned Data and Analysis.
<img width="974" height="228" alt="image" src="https://github.com/user-attachments/assets/53595742-aeae-4cb3-aa86-41c591ee5ab7" />

3. Open the AI-generated retail sales dataset.
4. Select the entire dataset, including the column headers.
5. Press Ctrl + C to copy the dataset.
6. Navigate to the Raw Data worksheet, select cell A1 and press Ctrl + V.
<img width="975" height="711" alt="image" src="https://github.com/user-attachments/assets/e85dd1a2-5458-48e5-987b-eed3eb1fac21" />

---

## 1.4 Data Cleaning and Preparation

### Removing duplicates

1. Copy the entire dataset from the Raw Data worksheet.
2. Paste it into cell A1 of the Cleaned Data worksheet.
3. Select the entire dataset. Go to A1 and click Ctrl + A
4. Navigate to the Data tab and click Remove Duplicates.
<img width="975" height="155" alt="image" src="https://github.com/user-attachments/assets/223194be-a80b-488f-b56f-de46c400fd36" />

5. Select all columns to identify identical transaction records. Click OK.
<img width="547" height="458" alt="image" src="https://github.com/user-attachments/assets/6db5fcdc-d63f-4b26-95fd-9aabfa897425" />

6. Record the number of duplicate records removed and the number of remaining records.
<img width="634" height="363" alt="image" src="https://github.com/user-attachments/assets/b4bb8fcc-352d-4a5c-80b8-6436646efee1" />

**Note:** All data cleaning activities will take place in the Cleaned Data worksheet to preserve the original dataset.

### Handling missing values and errors

1. Select the entire dataset in the Cleaned Data worksheet.
2. Navigate to Home → Find & Select → Go To Special.
<img width="975" height="230" alt="image" src="https://github.com/user-attachments/assets/4dda20c7-7add-4f9c-8415-a5478315ec77" />

3. Select Blanks and click OK.
<img width="517" height="558" alt="image" src="https://github.com/user-attachments/assets/37f65e7d-a5d6-438a-a9a9-e7ec9f6470e4" />

4. Examine the identified missing values.
5. Replace missing information with verified values where available.
6. Remove records from the analysis where essential missing information cannot be recovered.

**Note:** Do not automatically replace missing numerical values with zero, as this may produce misleading analytical results.

### Cleaning and standardising text

1. Identify columns containing inconsistent text, particularly Customer Name, State, Product and Payment Method.
2. Create temporary columns beside the affected columns.
<img width="875" height="533" alt="image" src="https://github.com/user-attachments/assets/0c5da291-fc0b-4f04-8e91-b8facaf47ad4" />

3. Use TRIM to remove unnecessary spaces.
4. Use CLEAN to remove non-printable characters.
5. Use PROPER to standardise text capitalisation.

   For example, to clean Customer Name in cell C2: 

   ```excel
   =PROPER(TRIM(CLEAN(C2)))
   ```
<img width="975" height="534" alt="image" src="https://github.com/user-attachments/assets/92e67ac3-9393-4e0c-bdfb-d3d5d23ab61a" />

6. Apply the formula to the remaining records.
7. Use Find and Replace (Ctrl + H) to correct spelling errors and inconsistent entries.
<img width="648" height="340" alt="image" src="https://github.com/user-attachments/assets/e61dda87-a274-4d08-a515-f2a1d75652d3" />

8. Copy the corrected values and use Paste Special → Values to replace the original entries.
9. Delete the temporary columns.

**Note:** Due diligence is expected in data cleaning. You can go through it and use any other method that is better for you. Just understand that we are trying to clean the data and make it consistent

Ensure that names, locations, products and payment methods follow consistent naming conventions.

### Correcting data types and formats

1. Examine each column to identify incorrect data types and inconsistent formats.
2. Ensure Transaction ID, Customer Name, State, Product and Payment Method are stored as text.
<img width="975" height="343" alt="image" src="https://github.com/user-attachments/assets/f77abe75-82fc-415d-b459-e24c46e60be2" />

3. Use ISNUMBER to identify numerical values incorrectly stored as text.

   ```excel
   =ISNUMBER(F2)
   ```
<img width="975" height="368" alt="image" src="https://github.com/user-attachments/assets/29415f01-cf41-4788-9d6c-fbd724c3bf6c" />

4. Use the VALUE function to convert valid numbers stored as text into numerical values.

   ```excel
   =VALUE(F2)
   ```

5. Correct dates stored as text and verify that Excel recognises them as valid dates.
6. Select the relevant columns and press Ctrl + 1 to open Format Cells.
<img width="817" height="653" alt="image" src="https://github.com/user-attachments/assets/b37c7fec-5196-4398-ae9d-d47ea15fdb30" />

7. Apply the following formats:

   - Transaction Date: DD/MM/YYYY.
   - Quantity Sold: Number with zero decimal places.
   - Unit Price: Nigerian naira (₦) with two decimal places.

8. Verify that all values are correctly stored and consistently formatted.

**Note:** Changing the display format alone does not convert text into numbers or dates.

You may have noticed that all our activities so far have focused on cleaning and preparing the dataset rather than performing actual data analysis. Although there are more advanced tools and automation techniques for performing these tasks efficiently, we are deliberately doing them manually to help you understand the fundamentals of data cleaning. Understanding these processes is essential before progressing to automation and more advanced analytical techniques. Remember, the accuracy of your analysis depends largely on the quality of your data.

---

## 1.5 Data Management and Quality Control

### Sorting and filtering

1. Navigate to the Cleaned Data worksheet.
2. Navigate to the Data tab, to sort and filter, then to custom sort and perform the following activities:

   - Sort Transaction Date from oldest to newest.
     <img width="975" height="445" alt="image" src="https://github.com/user-attachments/assets/11908f01-9c74-47a5-9a43-0555ee5b7b3f" />

   - Sort State alphabetically from A to Z.
   - Sort Quantity Sold from largest to smallest to identify unusual quantities.

3. To add a filter button, highlight the headers, go to Data tab, to sort and filter and then click filter. When you do that, you would notice that a dedicated filter button appears at all the headers.
<img width="975" height="254" alt="image" src="https://github.com/user-attachments/assets/910a5baf-5c95-46a6-8a43-a6c4a7d90a45" />

4. Now perform these activities with the filter button just created:

   - Filter transactions by individual states. Click the filter on the state header and select any state that you want to see
     <img width="975" height="247" alt="image" src="https://github.com/user-attachments/assets/ec1cafd3-f7e5-4ec7-9b1d-097546dbfb3d" />

   - Filter transactions by product and payment method.
     <img width="975" height="263" alt="image" src="https://github.com/user-attachments/assets/770606a1-7eab-4673-9e74-77b21584f9fd" />

     

Examine unusual transaction values and verify their accuracy. Unusually high values are not necessarily errors.

**Note:** Make sure to unfilter every header before going to the next activity

### Data validation

Apply data validation to prevent incorrect entries during subsequent updates.

1. Select the data cells in the relevant column.
2. Navigate to Data → Data Validation.
<img width="975" height="201" alt="image" src="https://github.com/user-attachments/assets/d48aafd7-2a30-484b-85a9-2921c707a69c" />

3. Establish the following validation rules: Make sure you highlight the cells needed before the data validation
<img width="975" height="252" alt="image" src="https://github.com/user-attachments/assets/992bce60-f475-4515-832f-392e38e84844" />

   - **State:** Create a dropdown list containing Lagos, Kano, Enugu, Rivers, Niger and Bauchi.
      <img width="747" height="501" alt="image" src="https://github.com/user-attachments/assets/a9a58bb6-a68e-4d4c-8acc-6d1d9541f119" />

   You can see the small drop-down arrow that comes in every state cell. This would allow you to select only the data validated
  <img width="284" height="261" alt="image" src="https://github.com/user-attachments/assets/9a4f9500-38bc-4e5b-8639-731bc9ffb8ce" />

   - **Quantity Sold:** Allow only whole numbers greater than zero.
     <img width="656" height="432" alt="image" src="https://github.com/user-attachments/assets/060abba3-3d2b-45c1-9eb6-e46c3986718c" />

   - **Unit Price:** Allow only numerical values greater than zero.
   - **Transaction Date:** Restrict dates to January–December 2026.
    <img width="699" height="398" alt="image" src="https://github.com/user-attachments/assets/b85262b0-c416-44e2-b9eb-bd7034c78340" />

   - **Payment Method:** Create a dropdown list containing the approved payment methods.

### Conditional formatting

Use conditional formatting to visually identify potential data quality issues.

1. Select the relevant column.
2. Navigate to Home → Conditional Formatting.
<img width="975" height="185" alt="image" src="https://github.com/user-attachments/assets/47bd80fd-874e-417d-9711-db3330a7bca0" />

3. Apply appropriate formatting rules to highlight:

   - Duplicate transaction IDs.
     <img width="742" height="447" alt="image" src="https://github.com/user-attachments/assets/3cee6084-e8f1-4fa8-87b5-d0b797f02696" />

   - Missing values.
   - Zero or negative quantities and prices.
   - Unusually high transaction quantities and unit prices.

Investigate highlighted records before making corrections.

**Note:** Data validation helps prevent invalid new entries, while conditional formatting helps identify potential issues in existing records. Both contribute to maintaining dataset quality and analytical reliability.

---

## 1.6 Data Transformation and Calculations

Having cleaned, organised and validated the dataset, we can now proceed to data transformation and calculations. This stage involves creating new variables from existing data to generate information that supports business analysis and decision-making.

### Transaction revenue

Transaction revenue represents the total monetary value generated from an individual sales transaction.

**Transaction Revenue = Quantity Sold × Unit Price**

1. Navigate to the Cleaned Data worksheet.
2. Create a new column (Column I) and name it Transaction Revenue (NGN).
<img width="870" height="178" alt="image" src="https://github.com/user-attachments/assets/8c5966c2-541d-43fe-ac6d-4439a781cc87" />

3. In cell I2, enter the following formula:

   ```excel
   =F2*G2
   ```

   Where:

   - F2 represents Quantity Sold.
   - G2 represents Unit Price.

4. Press Enter.
5. Apply the formula to all remaining records. Hold the one calculated and drag down
<img width="936" height="213" alt="image" src="https://github.com/user-attachments/assets/1e9b3ca4-f58e-4195-b63c-5441456decfe" />

6. Format the column as Nigerian naira (₦) with two decimal places.

   - Select all the values in the Transaction Revenue (NGN) column.
     <img width="907" height="162" alt="image" src="https://github.com/user-attachments/assets/19937e72-677f-4460-88f5-5c622856c238" />

   - Press Ctrl + 1 to open the Format Cells window.
   - Navigate to the Number tab. Set Decimal places to 2.
    <img width="842" height="424" alt="image" src="https://github.com/user-attachments/assets/df5e8812-f0c3-4b8e-8d83-6813f321a850" />

   - Select Currency under Category.
   - Click the Symbol dropdown and select ₦ (Nigerian Naira).
   - Click OK.
  <img width="872" height="558" alt="image" src="https://github.com/user-attachments/assets/edac9d8c-2a58-410e-8325-a0f47828266a" />

### Sales commissions

Sales commission is a financial reward paid to sales representatives based on the value of sales they generate. It is usually calculated as a percentage of sales revenue.

For this project, assume the company pays a 5% commission on every sales transaction.

**Sales Commission = Transaction Revenue × Commission Rate**

To calculate sales commission:

1. Create a new column (Column J) immediately after the Transaction Revenue column.
2. Name the column Sales Commission (NGN).
<img width="975" height="257" alt="image" src="https://github.com/user-attachments/assets/1253eb13-a3bf-41a5-a1ac-5cdc62934e7d" />

3. Navigate to cell P1 and enter Commission Rate.
4. Enter 5% in cell P2.
<img width="886" height="213" alt="image" src="https://github.com/user-attachments/assets/9e96ae78-b28d-4063-82fa-e95af8a9131f" />

5. Select cell J2 and enter the following formula:
<img width="858" height="309" alt="image" src="https://github.com/user-attachments/assets/c31181ee-9116-426f-98d6-bc3694f2a410" />

   ```excel
   =I2*$P$2
   ```

   Where:

   - I2: Transaction Revenue.
   - $P$2: Fixed commission rate of 5%.

6. Press Enter.

   Apply the formula to all remaining records by dragging to populate all empty cells

7. Format the Sales Commission column as Nigerian naira (₦) with two decimal places.

For example, if a transaction generates ₦1,900 in revenue, the sales commission will be:

**₦1,900 × 5% = ₦95.00**

By storing the commission rate in a separate cell rather than entering it directly into the formula, we enable Excel to automatically recalculate all sales commissions whenever the commission rate changes.

This calculation introduces the practical application of relative and absolute cell references, which we will examine in the next section.

---

## 1.7 Exploratory Data Analysis

Having cleaned, organised and transformed the dataset, we can now begin analysing the data to obtain meaningful business information. In this section, we will use basic mathematical and statistical functions to calculate key sales performance metrics.

All analytical calculations will be performed in the Analysis worksheet.

### Total sales revenue (SUM)

Total sales revenue represents the combined monetary value of all sales transactions recorded in the cleaned dataset.

To calculate total sales revenue:

1. Navigate to the Analysis worksheet.
2. In cell A1, enter Performance Metric.
3. In cell B1, enter Result.
4. In cell A2, enter Total Sales Revenue
<img width="505" height="154" alt="image" src="https://github.com/user-attachments/assets/b0802cdf-0965-4633-896a-789e01d87c8c" />

5. Select cell B2 and enter the following formula:

   ```excel
   =SUM('Cleaned Data'!I:I)
   ```

   Where:

   - SUM: Adds all numerical values within the specified range.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - I:I: References the Transaction Revenue column, which should contain only individual transaction revenues.
      <img width="734" height="300" alt="image" src="https://github.com/user-attachments/assets/9465915d-69f9-45ed-8560-20bba6f514dd" />

6. Press Enter.
7. Format the result as Nigerian naira (₦) with two decimal places.
<img width="548" height="220" alt="image" src="https://github.com/user-attachments/assets/1cf3a313-9014-48cc-9f04-320723381a0e" />

**Note:** This calculation demonstrates how Excel allows us to retrieve and summarize data from another worksheet within the same workbook.

The calculated result represents the total revenue generated by the company from all valid sales transactions within the dataset.

### Average transaction revenue (AVERAGE)

Average transaction revenue represents the average monetary value generated per sales transaction. It helps the business understand how much revenue is typically generated from each transaction.

**Average Transaction Revenue = Total Sales Revenue ÷ Number of Transactions**

To calculate average transaction revenue:

1. Navigate to the Analysis worksheet.
2. In cell A3, enter Average Transaction Revenue.
3. Select cell B3 and enter the following formula:

   ```excel
   =AVERAGE('Cleaned Data'!I:I)
   ```

   Where:

   - AVERAGE: Calculates the arithmetic mean of numerical values.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - I:I: References the Transaction Revenue column.

4. Press Enter.
5. Format the result as Nigerian naira (₦) with two decimal places.
<img width="769" height="284" alt="image" src="https://github.com/user-attachments/assets/948ac535-19c3-4745-bf07-e890faeccc90" />

The calculated result provides management with an understanding of the average revenue generated from each sales transaction.

### Highest transaction revenue (MAX)

The highest transaction revenue represents the largest monetary value generated from a single sales transaction within the dataset.

To calculate the highest transaction revenue:

1. Navigate to the Analysis worksheet
2. In cell A4, enter Highest Transaction Revenue.
3. Select cell B4 and enter the following formula:

   ```excel
   =MAX('Cleaned Data'!I:I)
   ```

   Where:

   - MAX: Returns the largest numerical value within a specified range.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - I:I: References the Transaction Revenue column.

4. Press Enter.
5. Format the result as Nigerian naira (₦) with two decimal places.
<img width="716" height="324" alt="image" src="https://github.com/user-attachments/assets/8e2614ab-796b-4e3b-a9b4-9b6ccf7ad12e" />

The calculated result allows management to identify the highest revenue generated from an individual sales transaction.

### Lowest transaction revenue (MIN)

The lowest transaction revenue represents the smallest monetary value generated from a single sales transaction within the dataset.

To calculate the lowest transaction revenue:

1. Navigate to the Analysis worksheet.
2. In cell A5, enter Lowest Transaction Revenue.
3. Select cell B5 and enter the following formula:

   ```excel
   =MIN('Cleaned Data'!I:I)
   ```

   Where:

   - MIN: Returns the smallest numerical value within a specified range.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - I:I: References the Transaction Revenue column.

4. Press Enter.
5. Format the result as Nigerian naira (₦) with two decimal places.
<img width="794" height="303" alt="image" src="https://github.com/user-attachments/assets/ff4af7d4-f63b-4d76-bd3d-b8e216a8a10a" />

The calculated result allows management to identify the lowest revenue generated from an individual sales transaction.

### Total valid transactions (COUNT)

Total valid transactions represents the number of sales transactions retained in the dataset after completing the data cleaning and quality control processes.

To calculate the total number of valid transactions:

1. Navigate to the Analysis worksheet.
2. In cell A6, enter Total Valid Transactions.
3. Select cell B6 and enter the following formula:

   ```excel
   =COUNT('Cleaned Data'!I:I)
   ```

   Where:

   - COUNT: Counts cells containing numerical values within a specified range.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - I:I: References the Transaction Revenue column.

4. Press Enter.
5. Format the result as a whole number with zero decimal places.
<img width="722" height="309" alt="image" src="https://github.com/user-attachments/assets/fb6cf654-b3b5-4e20-9d83-6b91ab57158f" />

**Note:** We use the Transaction Revenue column because each valid transaction has a numerical revenue value. This assumes that invalid transactions have already been corrected or excluded during data cleaning.

The calculated result represents the total number of valid sales transactions available for analysis.

### Total sales volume (SUM)

Total sales volume represents the total number of product units sold across all valid sales transactions within the dataset.

To calculate total sales volume:

1. Navigate to the Analysis worksheet.
2. In cell A7, enter Total Sales Volume.
3. Select cell B7 and enter the following formula:

   ```excel
   =SUM('Cleaned Data'!F:F)
   ```

   Where:

   - SUM: Adds all numerical values within a specified range.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - F:F: References the Quantity Sold column.

4. Press Enter.
5. Format the result as a whole number with zero decimal places.
<img width="698" height="338" alt="image" src="https://github.com/user-attachments/assets/cf62e601-4be6-4e95-a289-96597d04f041" />

**Note:** Sales volume measures the number of product units sold, while sales revenue measures the monetary value generated from those sales.

The calculated result enables management to determine the total quantity of products sold during the period under analysis.

### Total sales commission (SUM)

Total sales commission represents the combined amount payable to sales representatives based on the revenue generated from all valid sales transactions.

To calculate total sales commission:

1. Navigate to the Analysis worksheet.
2. In cell A8, enter Total Sales Commission.
3. Select cell B8 and enter the following formula:

   ```excel
   =SUM('Cleaned Data'!J:J)
   ```

   Where:

   - SUM: Adds all numerical values within a specified range.
   - `'Cleaned Data'!`: References the Cleaned Data worksheet.
   - J:J: References the Sales Commission column.

4. Press Enter.
5. Format the result as Nigerian naira (₦) with two decimal places.
<img width="814" height="393" alt="image" src="https://github.com/user-attachments/assets/a9b32500-5fd1-473d-a5e0-7695cfddd258" />

The calculated result enables management to determine the total commission payable to sales representatives based on the company's established commission rate of 5%.

**Note:** If the commission rate changes in cell P2 of the Cleaned Data worksheet, the individual sales commissions and total sales commission will automatically recalculate.

---

## 1.8 Project Summary

### Project outcomes

- Organised and preserved the original sales dataset.
- Identified and corrected data quality issues.
- Established data validation and quality control measures.
- Calculated transaction revenue and sales commissions.
- Developed an analytical summary of key sales performance metrics.

### Skills demonstrated

- Workbook and worksheet management.
- Data cleaning and standardization.
- Sorting and filtering.
- Data validation and conditional formatting.
- Relative and absolute cell references.
- Mathematical and statistical functions.
- Cross-worksheet calculations.
- Foundational exploratory data analysis.

### Key analytical findings

The completed analysis provides management with essential information about total sales revenue, average transaction revenue, highest and lowest transaction revenue, valid transaction count, sales volume and total sales commission.

These metrics establish a reliable foundation for understanding the company's overall sales performance.

### Conclusion

Having completed this project, you have successfully demonstrated the fundamental stages of data analysis using Microsoft Excel. The knowledge and practical skills acquired will serve as a foundation for more advanced analytical techniques in Project 2, where we will introduce data integration, lookup functions, conditional calculations and automated performance reporting.

