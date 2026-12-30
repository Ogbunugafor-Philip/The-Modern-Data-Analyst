
# Project 2: Bank Customer Reactivation and Portfolio Performance Analysis

**Difficulty Level:** Intermediate  
**Dataset Size:** 2,500 customer account records  
**Industry:** Banking and Financial Services

## Business Background

A commercial bank operating across Nigeria has identified a significant number of dormant business accounts.

Management has assigned these customers to Portfolio Managers across different states to contact them, identify reasons for account inactivity and reactivate their accounts.

As a Business Analyst, you have been assigned to integrate the available datasets, develop a customer reactivation tracker and analyse Portfolio Manager performance to evaluate the effectiveness of the reactivation campaign.

## Datasets Provided

1. Customer account records.
2. Portfolio Manager information and performance targets.
3. Customer contact and reactivation records.

## Project Tasks

### Task 1: Workbook Organisation

1. Create an Excel workbook.
2. Organize the three datasets into appropriate worksheets.
3. Preserve the original datasets.

### Task 2: Data Cleaning and Preparation

1. Identify and remove genuine duplicate records.
2. Identify and appropriately handle missing values.
3. Clean and standardize customer names and text entries.
4. Identify missing or invalid telephone numbers.
5. Correct inconsistent data types and formats.
6. Preserve account numbers and telephone numbers as text.

### Task 3: Data Integration

1. Match customers with their assigned Portfolio Managers.
2. Retrieve relevant Portfolio Manager information, including branch, state and region.
3. Apply VLOOKUP, XLOOKUP and INDEX with MATCH to retrieve information across worksheets.
4. Identify and investigate unmatched records.
5. Appropriately handle lookup errors.

### Task 4: Customer Reactivation Tracking

1. Develop a customer reactivation tracker containing one record per assigned account.
2. Create dropdown lists for contact and reactivation statuses.
3. Classify customer contact outcomes.
4. Identify customers requiring follow-up.
5. Apply IF, AND and OR functions to evaluate customer status.

### Task 5: Portfolio Manager Performance Analysis

Using appropriate mathematical, logical and conditional functions, calculate the following:

1. Total assigned accounts.
2. Total accounts contacted.
3. Successfully reached accounts.
4. Unsuccessful contacts.
5. Accounts not contacted.
6. Total reactivated accounts.
7. Contact success rate.
8. Account reactivation rate.
9. Reactivation target achievement.
10. Portfolio Manager performance classification.
11. Portfolio Manager performance ranking.
12. Reactivation performance by state.
13. Reasons for account inactivity.
14. Conditional formatting to highlight performance levels.

Ensure that the performance report automatically recalculates when customer tracking records are updated.

### Task 6: Business Questions

1. Which Portfolio Manager achieved the highest reactivation rate?
2. Which Portfolio Manager recorded the lowest reactivation target achievement?
3. Which state recorded the highest number of reactivated accounts?
4. How many customers have not been contacted?
5. What percentage of attempted contacts were successful?
6. What are the major reported reasons for account inactivity?
7. Which customers require follow-up?
8. What recommendations can management implement to improve customer reactivation performance?

## Expected Deliverable

A professionally organised Excel workbook containing the integrated datasets, customer reactivation tracker, automated Portfolio Manager performance report, key analytical findings and business recommendations.

---

## Project 2 Implementation

### 2.1 Project Overview

#### Business Background

A commercial bank operating across multiple states in Nigeria has a large portfolio of customers, including individuals and businesses. Over time, some customers have stopped actively using their accounts, resulting in reduced transaction volumes, declining deposit balances and lost revenue opportunities.

To address this situation, the bank has introduced a customer reactivation initiative and assigned inactive accounts to Portfolio Managers. Each Portfolio Manager is responsible for contacting customers, understanding their reasons for inactivity, encouraging account reactivation and growing deposit balances.

The bank maintains separate datasets containing customer account information, Portfolio Manager details and customer engagement activities.

As part of this initiative, the bank requires a data-driven approach to monitoring customer reactivation, measuring individual performance and identifying opportunities for portfolio growth. Microsoft Excel will be used to integrate, analyse and transform these datasets into meaningful business insights.

#### Business problem

The bank is experiencing a growing number of inactive customer accounts, resulting in reduced customer engagement, declining deposit balances and missed revenue opportunities.

Although Portfolio Managers have been assigned to reactivate these accounts, customer information, performance targets and engagement records are maintained in separate datasets, making it difficult to:

- Identify inactive and successfully reactivated accounts.
- Track customer engagement and follow-up activities.
- Measure Portfolio Manager performance against assigned targets.
- Determine the percentage of inactive customer accounts successfully reactivated.
- Identify customers and business locations requiring additional attention.

The bank requires an integrated analytical solution that consolidates these datasets, monitors performance and provides actionable insights to support effective decision-making.

#### Project objectives

The objectives of this project are to:

- Clean and prepare customer account, Portfolio Manager and customer engagement datasets for analysis.
- Integrate multiple datasets using Excel lookup functions.
- Identify and classify customers based on their account and reactivation status.
- Track customer engagement and reactivation activities.
- Calculate customer reactivation rates.
- Evaluate Portfolio Manager performance against assigned targets.
- Identify high-performing and underperforming business locations.
- Apply conditional formatting to highlight key performance indicators.
- Generate meaningful business insights and actionable recommendations to improve customer reactivation and portfolio performance.

#### Expected deliverables

At the end of this project, the Data Analyst is expected to produce the following:

- **Cleaned Datasets:** Accurate, consistent and properly structured datasets ready for analysis.
- **Integrated Customer Dataset:** A consolidated dataset combining customer account information, Portfolio Manager details and customer engagement records.
- **Customer Reactivation Report:** A detailed report showing inactive accounts, reactivated accounts, engagement status and reactivation rates.
- **Portfolio Manager Performance Report:** A performance scorecard comparing individual achievements against assigned targets.
- **Business Location Performance Report:** A comparative analysis of customer reactivation across different locations.
- **Business Insights and Recommendations:** Key findings and actionable recommendations to improve customer engagement, account reactivation and portfolio growth.
- **Completed Excel Workbook:** A well-organised workbook containing all datasets, calculations, analytical reports and supporting documentation.

---

### 2.2 Dataset Generation and Understanding

#### Dataset description

This project uses three interconnected synthetic datasets representing a customer account reactivation campaign within a Nigerian commercial bank.

##### 1. Customer Account Records

Contains 2,500 customer account records, including customer identification, account numbers, contact information, account status and assigned Portfolio Managers.

##### 2. Portfolio Manager Information and Targets

Contains Portfolio Manager identification, names, assigned branches, states, regions, contact targets and reactivation targets.

##### 3. Customer Contact and Reactivation Records

Contains customer engagement records, contact dates, contact outcomes, reasons for account inactivity, reactivation status and follow-up dates.

The datasets are designed to simulate a realistic banking environment and support practical learning in data preparation, data integration, customer reactivation tracking, performance monitoring and business analysis.

All customer and account information is synthetic and does not represent actual banking customers.

#### Generating the three datasets using AI (Customer account records, Portfolio Manager information and targets and Customer contact and reactivation records)

Artificial Intelligence (AI) will be used to generate three interconnected synthetic datasets that simulate a real-world banking customer reactivation campaign.

The following prompt can be entered into ChatGPT to generate the datasets:

```text
Generate a synthetic banking dataset in an Excel workbook containing three interconnected worksheets for a customer account reactivation and Portfolio Manager performance analysis project.

1. Customer Account Records

Generate exactly 2,500 customer account records with the following columns:

• Customer ID
• Customer Name
• Account Number
• Phone Number
• Business Address
• Account Status
• Last Transaction Date
• Portfolio Manager ID

2. Portfolio Manager Information and Targets

Generate records for 24 Portfolio Managers operating across different Nigerian states and geographical regions, with the following columns:

• Portfolio Manager ID
• Portfolio Manager Name
• Branch
• State
• Region
• Contact Target
• Reactivation Target

3. Customer Contact and Reactivation Records

Generate one tracking record for each customer account with the following columns:

• Account Number
• Contact Date
• Contact Status
• Reason for Account Inactivity
• Reactivation Status
• Reactivation Date
• Follow-up Date

Dataset Requirements

• Use realistic fictional Nigerian business names, locations and banking scenarios.
• Ensure the three datasets are interconnected using Portfolio Manager ID and Account Number as common identifiers.
• Use consistent and unique identifiers.
• Distribute customers across the 24 Portfolio Managers.
• Include successful contacts, unsuccessful contacts and customers who have not been contacted.
• Include both reactivated and non-reactivated accounts.
• Assign realistic contact and reactivation targets based on each Portfolio Manager's customer allocation.
• Ensure dates, contact outcomes and reactivation statuses are logically consistent.
• Preserve account numbers and phone numbers as text.
• Do not intentionally introduce data quality errors.
• Ensure all records are synthetic and do not contain confidential customer information.

Provide the three datasets in a single downloadable Excel workbook named Customer_Reactivation_Dataset.xlsx.
```

#### Column descriptions and data dictionary

A data dictionary describes the columns within a dataset, their data types and the meaning of the information they contain. It helps analysts understand the structure and relationships between datasets before performing analysis.

##### 1. Customer Account Records

| Column Name | Data Type | Description |
| --- | --- | --- |
| Customer ID | Text | Unique identifier assigned to each customer. |
| Customer Name | Text | Name of the business customer. |
| Account Number | Text | Unique bank account number. |
| Phone Number | Text | Customer's contact telephone number. |
| Business Address | Text | Address of the customer's business. |
| Account Status | Text | Current account status before the reactivation campaign. |
| Last Transaction Date | Date | Date of the customer's most recent transaction before the campaign. |
| Portfolio Manager ID | Text | Identifier of the assigned Portfolio Manager. |

##### 2. Portfolio Manager Information and Targets

| Column Name | Data Type | Description |
| --- | --- | --- |
| Portfolio Manager ID | Text | Unique identifier assigned to each Portfolio Manager. |
| Portfolio Manager Name | Text | Full name of the Portfolio Manager. |
| Branch | Text | Bank branch where the Portfolio Manager operates. |
| State | Text | State where the Portfolio Manager operates. |
| Region | Text | Geographical region of the assigned branch. |
| Contact Target | Whole Number | Number of customers expected to be contacted. |
| Reactivation Target | Whole Number | Number of accounts expected to be reactivated. |

##### 3. Customer Contact and Reactivation Records

| Column Name | Data Type | Description |
| --- | --- | --- |
| Account Number | Text | Unique account number linking the record to the customer dataset. |
| Contact Date | Date | Date of the most recent customer contact attempt. |
| Contact Status | Text | Outcome of the customer contact attempt. |
| Reason for Account Inactivity | Text | Identified reason for the customer's account inactivity, where known. |
| Reactivation Status | Text | Indicates whether the account has been successfully reactivated. |
| Reactivation Date | Date | Date the account was successfully reactivated. |
| Follow-up Date | Date | Scheduled date for subsequent customer engagement, where required. |

#### Relationship Between the Datasets

The three datasets are connected through two common identifiers:

- **Portfolio Manager ID:** Connects Customer Account Records with Portfolio Manager Information and Targets.
- **Account Number:** Connects Customer Account Records with Customer Contact and Reactivation Records.

These relationships enable data integration using Excel lookup functions.

#### Initial data quality assessment

Before proceeding with data integration and analysis, perform an initial assessment of the three datasets to ensure their accuracy, consistency and completeness.

The following checks should be performed:

- Verify that all three datasets contain the required columns and records.
- Check for duplicate records and missing values.
- Verify that each column contains the appropriate data type.
- Ensure that account numbers and telephone numbers are stored as text.
- Check the consistency of customer account and reactivation statuses.
- Verify that Portfolio Manager IDs and Account Numbers are consistent across the related datasets.
- Distinguish genuine missing information from intentional blank cells, such as reactivation dates for accounts that have not been reactivated.

---

### 2.3 Workbook Organisation

#### Creating and naming worksheets

1. Open Microsoft Excel and select Blank Workbook.
2. Double-click the default worksheet tab (Sheet1) to rename it.
3. Name the worksheet Customer Account Records.
4. Click the + button beside the worksheet tab to create two additional worksheets.
5. Rename the additional worksheets as follows:
   - Portfolio Managers and Targets
   - Contact and Reactivation

   <img width="975" height="155" alt="image" src="https://github.com/user-attachments/assets/400985c3-8bfe-4efe-a22c-1abb7c104a46" />


6. Save the workbook as Customer_Reactivation_Analysis.xlsx.

The workbook now contains three appropriately named worksheets, ready for importing the corresponding datasets.

#### Importing the datasets

1. Open Customer_Reactivation_Dataset.xlsx and Customer_Reactivation_Analysis.xlsx.
2. In the source workbook, open the Customer Account Records worksheet.
3. Select the data range A1:H2501.
4. Press Ctrl + C to copy the dataset.

   <img width="975" height="342" alt="image" src="https://github.com/user-attachments/assets/9b24bb4a-2bbf-4b42-8649-6c7b107a3cb6" />


5. Switch to the analysis workbook and open the corresponding worksheet.
6. Select cell A1 and press Ctrl + V to paste the dataset.
7. Repeat the same procedure for the remaining two datasets using the following ranges:
   - Customer Account Records
   - Portfolio Managers and Targets
   - Contact and Reactivation
8. Verify that all column headers and records have been imported correctly.
9. Press Ctrl + S to save the workbook.

The three datasets are now organised within a single working workbook, while the original source workbook remains unchanged.

---

### 2.4 Data Cleaning and Preparation

Since data cleaning was extensively covered in Project 1, this section focuses on ensuring that the three datasets are accurate, consistent and suitable for further analysis. The same data cleaning techniques previously demonstrated should be applied where necessary.

#### Removing duplicates

Duplicate records can result in inaccurate customer allocation, contact statistics and Portfolio Manager performance calculations.

Review the three worksheets using the following unique identifiers:

- **Customer Account Records:** Account Number.
- **Portfolio Managers and Targets:** Portfolio Manager ID.
- **Contact and Reactivation:** Account Number.

1. Select the dataset in the respective worksheet.
2. Navigate to the Data tab.
3. Select Remove Duplicates.
4. Select the appropriate unique identifier.
5. Review and remove any confirmed duplicate records.
6. Repeat the process for the remaining worksheets.

**Note:** Since the datasets were generated without intentional data quality errors, duplicate records may not be present. However, this verification is necessary to ensure data integrity before proceeding with data integration and analysis.

#### Handling missing values and errors

Review the three datasets to identify missing values and errors that may affect data integration and performance analysis.

**Implementation Steps**

1. Apply filters to the column headers in each worksheet.
2. Identify blank cells and invalid entries.
3. Ensure that Account Number, Customer ID and Portfolio Manager ID contain valid values where required.
4. Correct identifiable errors using reliable source information.
5. Retain legitimate blank cells where information is not yet available or applicable.

**Note:** Not all missing values represent data quality issues. For example:

- Contact Date may be blank for customers who have not been contacted.
- Reactivation Date may be blank for accounts that have not been reactivated.
- Reason for Account Inactivity may be blank for customers who have not been successfully reached.
- Follow-up Date may be blank for customers who do not require further follow-up.

These blank cells should be preserved because they reflect the actual status of the customer reactivation process.

#### Cleaning and standardising text

Ensure that text entries across the three worksheets are consistent and properly formatted to prevent data integration and analysis errors.

**Implementation Steps**

1. Review customer names, business addresses, Portfolio Manager names, branches, states and regions.
2. Use the TRIM function to remove unnecessary spaces.
3. Use the PROPER function to standardize capitalization where appropriate.
4. Use Find and Replace to correct inconsistent spellings and text entries.
5. Ensure that account statuses, contact statuses and reactivation statuses follow consistent naming conventions.
6. Verify that Account Numbers and Portfolio Manager IDs are consistent across the related worksheets.

**Note:** Apply these corrections only where inconsistencies are identified. There is no need to modify records that are already correctly formatted.

#### Correcting data types and formats

Ensure that each column contains the appropriate data type and format to support accurate data integration, calculations and performance analysis.

1. Format Account Number and Phone Number as Text to preserve leading zeros.
2. Ensure Customer ID and Portfolio Manager ID are stored consistently as Text.
3. Format the following columns using a consistent date format (DD/MM/YYYY):
   - Last Transaction Date
   - Contact Date
   - Reactivation Date
   - Follow-up Date
4. Ensure that Contact Target and Reactivation Target contain numerical values formatted as numbers with zero decimal places.
5. Verify that all remaining descriptive columns contain appropriate text values.

**Note:** If leading zeros have already been lost, changing the cell format to Text will not restore them. Always verify against the original dataset.

Upon completion, the three datasets are ready for data integration and further analysis.

---

### 2.5 Data Integration

Data integration involves combining information from related datasets using a common identifier to create a more comprehensive dataset for analysis.

#### Matching customers with Portfolio Managers

Each customer account is assigned to a Portfolio Manager through the Portfolio Manager ID, which serves as the common identifier between the two worksheets.

1. Open the Customer Account Records worksheet.
2. Identify the Portfolio Manager ID in Column H.
3. Open the Portfolio Managers and Targets worksheet.
4. Identify the Portfolio Manager ID in Column A.
5. Return to the Customer Account Records worksheet and create the following additional columns:

| Column | Column Header |
| --- | --- |
| I | Portfolio Manager Name |
| J | Branch |
| K | State |
| L | Region |


<img width="975" height="276" alt="image" src="https://github.com/user-attachments/assets/eb5b2883-85fd-4aa5-abe6-3cd15aed4b66" />

These additional columns will be populated by retrieving information from the Portfolio Managers and Targets worksheet using VLOOKUP, XLOOKUP and INDEX with MATCH.

This establishes the relationship between customer accounts and their assigned Portfolio Managers without manually entering the information.

#### Retrieving information using VLOOKUP

The VLOOKUP function will be used to retrieve the Portfolio Manager Name from the Portfolio Managers and Targets worksheet using the Portfolio Manager ID as the lookup value.

1. Open the Customer Account Records worksheet.
2. Select cell I2 under the Portfolio Manager Name column.
3. Enter the following formula: `=VLOOKUP(H2,'Portfolio Managers and Targets'!$A$2:$G$25,2,FALSE)`
4. Press Enter.
5. Extend the formula down to the remaining customer records.

<img width="975" height="190" alt="image" src="https://github.com/user-attachments/assets/4fa23273-3326-43da-b2f4-b96aca300181" />


**Formula Explanation**

- **H2** – The Portfolio Manager ID to search for.
- **'Portfolio Managers and Targets'!$A$2:$G$25** – The source data range containing the 24 Portfolio Managers.
- **2** – The column position containing the Portfolio Manager Name within the selected range.
- **FALSE** – Ensures an exact match.
- **$** – Keeps the source data range fixed when the formula is copied down.

**Expected Result:** Each customer account displays the name of its assigned Portfolio Manager.

#### Retrieving information using XLOOKUP

The XLOOKUP function will be used to retrieve the Branch of each Portfolio Manager from the Portfolio Managers and Targets worksheet.

1. Open the Customer Account Records worksheet.
2. Select cell J2 under the Branch column.
3. Enter the following formula: `=XLOOKUP(H2,'Portfolio Managers and Targets'!$A$2:$A$25,'Portfolio Managers and Targets'!$C$2:$C$25)`
4. Press Enter.
5. Extend the formula down to the remaining customer records.

<img width="975" height="204" alt="image" src="https://github.com/user-attachments/assets/f1f87b9c-4070-4096-900f-511687f01b79" />


**Formula Explanation**

- **H2** – The Portfolio Manager ID to search for.
- **$A$2:$A$25** – The lookup range containing the Portfolio Manager IDs.
- **$C$2:$C$25** – The return range containing the Branch information.

Unlike VLOOKUP, XLOOKUP does not require a column index number and performs an exact match by default.

**Expected Result:** Each customer account displays the branch of its assigned Portfolio Manager.

**Compatibility Note:** XLOOKUP is supported in Excel 2021, Excel 2024, Microsoft 365 and Excel Online. Users of Excel 2016 or 2019 can achieve the same result using VLOOKUP: `=VLOOKUP(H2,'Portfolio Managers and Targets'!$A$2:$G$25,3,FALSE)`

#### Retrieving information using INDEX and MATCH

The INDEX and MATCH functions will be combined to retrieve the State and Region of each Portfolio Manager from the Portfolio Managers and Targets worksheet.

1. Open the Customer Account Records worksheet.
2. Select cell K2 under the State column.
3. Enter the following formula: `=INDEX('Portfolio Managers and Targets'!$D$2:$D$25,MATCH(H2,'Portfolio Managers and Targets'!$A$2:$A$25,0))`

 <img width="975" height="204" alt="image" src="https://github.com/user-attachments/assets/731aa3a8-c4ad-42ae-a09f-c24a3c4c483d" />


4. Press Enter and extend the formula down to the remaining customer records.
5. Select cell L2 under the Region column.
6. Enter the following formula: `=INDEX('Portfolio Managers and Targets'!$E$2:$E$25,MATCH(H2,'Portfolio Managers and Targets'!$A$2:$A$25,0))`
7. Press Enter and extend the formula down to the remaining customer records.

<img width="975" height="180" alt="image" src="https://github.com/user-attachments/assets/63893809-604e-47e4-9e9d-9fd3c53cbc7f" />


**Formula Explanation**

- **H2** – The Portfolio Manager ID to search for.
- **MATCH** – Identifies the relative position of the Portfolio Manager ID within the lookup range.
- **0** – Ensures an exact match.
- **INDEX** – Retrieves the corresponding State or Region from the return range.

**Expected Result:** Each customer account displays the State and Region of its assigned Portfolio Manager.

Unlike XLOOKUP, INDEX and MATCH are also supported in older versions of Excel, including Excel 2016 and 2019.

#### Linking Customer Contact Records to Portfolio Managers

1. Open the Contact and Reactivation worksheet.
2. Create Column H and name it Portfolio Manager ID.
3. Select cell H2 and enter the following formula: `=VLOOKUP(A2,'Customer Account Records'!$C$2:$H$2501,6,FALSE)`
4. Press Enter.
5. Extend the formula down to all 2,500 customer accounts.

<img width="975" height="228" alt="image" src="https://github.com/user-attachments/assets/dad11420-2d16-4556-97e7-123cd1367a7b" />

**Formula Explanation**

- **A2** – Account Number in the Contact and Reactivation worksheet.
- **$C$2:$H$2501** – Source range in the Customer Account Records worksheet.
- **6** – Column position of the Portfolio Manager ID within the selected range.
- **FALSE** – Ensures an exact match.

Once this is completed, we can correctly calculate successful contacts, unsuccessful contacts and reactivated accounts for each Portfolio Manager.

---

### 2.6 Portfolio Performance Analysis

Having successfully integrated the customer accounts with their assigned Portfolio Managers, we can now develop an automated performance report to monitor customer engagement, account reactivation and target achievement.

#### Creating and organising the Portfolio Performance worksheet

1. Create a new worksheet and name it Portfolio Performance Analysis.

   <img width="975" height="136" alt="image" src="https://github.com/user-attachments/assets/e0258d8f-b5cd-4d46-975d-f951456e2cb3" />


2. Copy only the following columns from the Portfolio Managers and Targets worksheet to the new Portfolio Performance Analysis sheet:
   - Portfolio Manager ID
   - Portfolio Manager Name
   - State
   - Contact Target
   - Reactivation Target

<img width="975" height="571" alt="image" src="https://github.com/user-attachments/assets/62ad09f5-935d-44c8-8c49-bd940bf6e81d" />


#### Total assigned accounts

**Total Assigned Accounts (COUNTIF)**

Total assigned accounts represents the number of customer accounts allocated to each Portfolio Manager.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column F) and name it Total Assigned Accounts.
3. Select cell F2 and enter the following formula: `=COUNTIF('Customer Account Records'!$H$2:$H$2501,A2)`
4. Press Enter.
5. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="382" alt="image" src="https://github.com/user-attachments/assets/b99e07d2-c3f3-4267-b131-f1830d0ee3e8" />


**Formula Explanation**

- **COUNTIF** – Counts records that satisfy a specified condition.
- **'Customer Account Records'!$H$2:$H$2501** – The range containing the assigned Portfolio Manager IDs.
- **A2** – The Portfolio Manager ID whose assigned accounts are being counted.

**Expected Result:** Each Portfolio Manager displays the total number of customer accounts assigned to their portfolio.

The combined total across all 24 Portfolio Managers should equal 2,500 accounts.

#### Total contacted accounts

Total contacted accounts represents the number of customer accounts for which a contact attempt has been made, whether successful or unsuccessful.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column G) and name it Total Contacted Accounts.
4. Select cell G2 and enter the following formula: `=COUNTIFS('Contact and Reactivation'!$H$2:$H$2501,A2,'Contact and Reactivation'!$C$2:$C$2501,"Successful")+COUNTIFS('Contact and Reactivation'!$H$2:$H$2501,A2,'Contact and Reactivation'!$C$2:$C$2501,"Unsuccessful")`
5. Press Enter.
6. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="183" alt="image" src="https://github.com/user-attachments/assets/5b74789e-76c1-4feb-ad75-62e657089b50" />


**Formula Explanation**

- **COUNTIFS** – Counts records that satisfy multiple conditions.
- **$H$2:$H$2501** – The range containing Portfolio Manager IDs.
- **A2** – The Portfolio Manager ID being evaluated.
- **$C$2:$C$2501** – The range containing customer contact statuses.
- **"Successful"** – Counts successful contacts.
- **"Unsuccessful"** – Counts unsuccessful contacts.
- **+** – Adds the successful and unsuccessful contact counts.

**Note:** This formula assumes that the Portfolio Manager ID is in Column H of the Contact and Reactivation worksheet and that all contact statuses are populated and valid.

**Expected Result:** The total number of accounts each Portfolio Manager has attempted to contact.

#### Successfully reached accounts

Successfully reached accounts represents the number of customer accounts for which contact attempts were successful, indicating that the Portfolio Manager was able to communicate with the customer.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column H) and name it Successfully Reached Accounts.
3. Select cell H2 and enter the following formula: `=COUNTIFS('Contact and Reactivation'!$H$2:$H$2501,A2,'Contact and Reactivation'!$C$2:$C$2501,"Successful")`
4. Press Enter.
5. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="386" alt="image" src="https://github.com/user-attachments/assets/7c82fd30-67fd-4c2c-a11d-cf37b0b08c06" />

**Formula Explanation**

- **COUNTIFS** – Counts records that satisfy multiple conditions.
- **$H$2:$H$2501** – The range containing Portfolio Manager IDs.
- **A2** – The Portfolio Manager ID being evaluated.
- **$C$2:$C$2501** – The range containing customer contact statuses.
- **"Successful"** – Ensures that only accounts with successful contact attempts are counted.

#### Unsuccessful contacts

Unsuccessful contacts represents the number of customer accounts for which contact attempts were made but the Portfolio Manager was unable to reach the customer.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column I) and name it Unsuccessful Contacts.
3. Select cell I2 and enter the following formula: `=COUNTIFS('Contact and Reactivation'!$H$2:$H$2501,A2,'Contact and Reactivation'!$C$2:$C$2501,"Unsuccessful")`
4. Press Enter.
5. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="367" alt="image" src="https://github.com/user-attachments/assets/8eb78fab-624d-4ec3-a882-0f8cb14ac65e" />

**Formula Explanation**

- **COUNTIFS** – Counts records that satisfy multiple conditions.
- **$H$2:$H$2501** – The range containing Portfolio Manager IDs.
- **A2** – The Portfolio Manager ID being evaluated.
- **$C$2:$C$2501** – The range containing customer contact statuses.
- **"Unsuccessful"** – Ensures that only accounts with unsuccessful contact attempts are counted.

#### Accounts not contacted

Accounts not contacted represents the number of assigned customer accounts for which no contact attempt has been made. This metric helps management identify outstanding workloads and monitor portfolio coverage.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column J) and name it Accounts Not Contacted.
3. Select cell J2 and enter the following formula: `=F2-G2`
4. Press Enter.
5. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="348" alt="image" src="https://github.com/user-attachments/assets/bf51f41c-2c4d-4c82-9f25-d367ce377531" />


**Formula Explanation**

- **F2** – Total assigned accounts.
- **G2** – Total contacted accounts.
- **F2-G2** – Subtracts the total contacted accounts from the total assigned accounts to determine the number of accounts that have not been contacted.

#### Total reactivated accounts

**Total Reactivated Accounts**

Total reactivated accounts represents the number of dormant or inactive customer accounts that have been successfully restored to active status by each Portfolio Manager.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column K) and name it Total Reactivated Accounts.
3. Select cell K2 and enter the following formula: `=COUNTIFS('Contact and Reactivation'!$H$2:$H$2501,A2,'Contact and Reactivation'!$E$2:$E$2501,"Reactivated")`
4. Press Enter.
5. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="266" alt="image" src="https://github.com/user-attachments/assets/b816c031-2127-4eaf-bc37-dd25598db124" />


**Formula Explanation**

- **COUNTIFS** – Counts records that satisfy multiple conditions.
- **$H$2:$H$2501** – The range containing Portfolio Manager IDs.
- **A2** – The Portfolio Manager ID being evaluated.
- **$E$2:$E$2501** – The range containing account reactivation statuses.
- **"Reactivated"** – Ensures that only successfully reactivated accounts are counted.

#### Contact success rate

Contact success rate measures the percentage of contacted accounts that were successfully reached. It helps management evaluate the effectiveness of each Portfolio Manager's contact efforts.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column L) and name it Contact Success Rate.
3. Select cell L2 and enter the following formula: `=IFERROR(H2/G2,0)`
4. Press Enter.
5. Format Column L as Percentage with two decimal places.
6. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="394" alt="image" src="https://github.com/user-attachments/assets/f7ae5dd9-74c3-4a00-8829-cdac434a2f34" />


**Formula Explanation**

- **H2** – Total successfully reached accounts.
- **G2** – Total contacted accounts.
- **H2/G2** – Calculates the proportion of contacted accounts that were successfully reached.
- **IFERROR** – Returns zero if an error occurs, such as division by zero.

#### Account reactivation rate

Account reactivation rate measures the percentage of total assigned accounts that have been successfully reactivated. It helps management evaluate the overall effectiveness of each Portfolio Manager's account reactivation efforts.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column M) and name it Account Reactivation Rate.
3. Select cell M2 and enter the following formula: `=IFERROR(K2/F2,0)`
4. Press Enter.
5. Format Column M as Percentage with two decimal places.
6. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="448" alt="image" src="https://github.com/user-attachments/assets/da4ba31e-c3cc-4bc4-a961-d918c8596ad7" />

**Formula Explanation**

- **K2** – Total reactivated accounts.
- **F2** – Total assigned accounts.
- **K2/F2** – Calculates the proportion of assigned accounts that have been successfully reactivated.
- **IFERROR** – Returns zero if an error occurs, such as division by zero.

**Note:** This metric uses total assigned accounts rather than contacted accounts to measure reactivation performance across the entire assigned portfolio.

#### Contact target achievement

Contact target achievement measures the percentage of the assigned contact target achieved by each Portfolio Manager. It helps management evaluate performance against established customer contact targets.

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column N) and name it Contact Target Achievement.
3. Select cell N2 and enter the following formula: `=IFERROR(G2/D2,0)`
4. Press Enter.
5. Format Column N as Percentage with two decimal places.
6. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="358" alt="image" src="https://github.com/user-attachments/assets/94ed5fdd-2f03-4f4b-996a-4ceb7d80f3f9" />

**Formula Explanation**

- **G2** – Total contacted accounts.
- **D2** – Assigned contact target.
- **G2/D2** – Calculates the proportion of the assigned contact target achieved.
- **IFERROR** – Returns zero if an error occurs, such as division by zero.

#### Reactivation target achievement

Reactivation target achievement measures the percentage of the assigned reactivation target achieved by each Portfolio Manager. It helps management evaluate performance against established account reactivation targets.

**Implementation Steps**

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column O) and name it Reactivation Target Achievement.
3. Select cell O2 and enter the following formula: `=IFERROR(K2/E2,0)`
4. Press Enter.
5. Format Column O as Percentage with two decimal places.
6. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="318" alt="image" src="https://github.com/user-attachments/assets/ec011ade-f93e-4c3e-98fb-d369b3605ea8" />


**Formula Explanation**

- **K2** – Total reactivated accounts.
- **E2** – Assigned reactivation target.
- **K2/E2** – Calculates the proportion of the assigned reactivation target achieved.
- **IFERROR** – Returns zero if an error occurs, such as division by zero.

#### Portfolio Manager performance classification

Portfolio Manager performance classification categorises Portfolio Managers into performance groups based on their contact and reactivation target achievement.

For this project, we would use equal weight to both targets and using the following performance classifications:

| Overall achievement | Classification |
| --- | --- |
| 100% and above | Excellent |
| 80% to below 100% | Good |
| 60% to below 80% | Average |
| Below 60% | Poor |

**Implementation Steps**

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column P) and name it Overall Performance.
3. Select cell P2 and enter: `=AVERAGE(N2:O2)`
4. Format Column P as Percentage with two decimal places.

  <img width="975" height="188" alt="image" src="https://github.com/user-attachments/assets/a19acbad-68d6-4098-a998-7b55a1f24391" />


5. Create another column (Column Q) and name it Performance Classification.
6. Select cell Q2 and enter: `=IF(P2>=100%,"Excellent",IF(P2>=80%,"Good",IF(P2>=60%,"Average","Poor")))`
7. Press Enter.
8. Extend both formulas down to all 24 Portfolio Managers.

<img width="975" height="242" alt="image" src="https://github.com/user-attachments/assets/02243ed4-be60-4365-94fe-0be6e43c0e7a" />


The Overall Performance column will also serve as the basis for our performance ranking.

#### Portfolio Manager performance ranking

Portfolio Manager performance ranking determines the relative position of each Portfolio Manager based on their overall performance. It helps management identify top performers and Portfolio Managers who require performance improvement.

**Implementation Steps**

1. Open the Portfolio Performance Analysis worksheet.
2. Create a new column (Column R) and name it Performance Ranking.
3. Select cell R2 and enter the following formula: `=RANK.EQ(P2,$P$2:$P$25,0)`
4. Press Enter.
5. Extend the formula down to all 24 Portfolio Managers.

<img width="975" height="165" alt="image" src="https://github.com/user-attachments/assets/cc4c78a4-2c4b-4e36-9391-28404bbaaac2" />


**Formula Explanation**

- **RANK.EQ** – Determines the rank of a numerical value within a specified range.
- **P2** – The overall performance of the Portfolio Manager being evaluated.
- **$P$2:$P$25** – The range containing the overall performance of all 24 Portfolio Managers.
- **0** – Ranks performance in descending order, assigning the highest-performing Portfolio Manager a rank of 1.

**Note:** Portfolio Managers with identical overall performance scores will receive the same rank.

#### Conditional formatting of performance results

Conditional formatting visually highlights performance results using different colours based on established performance thresholds. It enables management to quickly identify high-performing and underperforming Portfolio Managers.

<img width="909" height="456" alt="image" src="https://github.com/user-attachments/assets/8cfe2d40-9d94-47fb-ad41-87d3c410170a" />


1. Open the Portfolio Performance Analysis worksheet.
2. Select the range P2:Q25, covering Overall Performance and Performance Classification.
3. Navigate to the Home tab.
4. Select Conditional Formatting → New Rule.

   <img width="975" height="466" alt="image" src="https://github.com/user-attachments/assets/9f92add8-3adf-425c-af6f-b63bfb151097" />


5. Select Use a formula to determine which cells to format.

   <img width="575" height="613" alt="image" src="https://github.com/user-attachments/assets/e62d757f-34c0-4920-b1c6-3ad6d63ce011" />


6. Create the following four rules individually:

   | Classification | Formula | Fill Colour |
   | --- | --- | --- |
   | Excellent | `=$P2>=100%` | Green |
   | Good | `=AND($P2>=80%,$P2<100%)` | Blue |
   | Average | `=AND($P2>=60%,$P2<80%)` | Yellow |
   | Poor | `=$P2<60%` | Red |

7. For each rule, click Format, select the appropriate fill colour and click OK.

   <img width="563" height="636" alt="image" src="https://github.com/user-attachments/assets/dfc1c803-bc7c-464a-ab93-e2e704df9b63" />


   <img width="823" height="745" alt="image" src="https://github.com/user-attachments/assets/2dc68f71-50a4-4128-8d60-b83006b9ee8d" />


8. Confirm that all four rules have been applied to the selected range.

**Expected Result**

The Overall Performance and Performance Classification columns will automatically display corresponding colours based on each Portfolio Manager's performance. These colours will update whenever the underlying performance figures change.

<img width="975" height="356" alt="image" src="https://github.com/user-attachments/assets/74d4d171-d7d7-4151-bf6d-eb9fca739cb7" />


This section will primarily utilize COUNTIF, COUNTIFS, SUMIF, SUMIFS, IF, AND, OR, IFERROR and RANK.EQ to evaluate Portfolio Manager performance, measure target achievement and generate meaningful business insights.

---

### 2.7 Project Summary

#### Project outcomes

The project successfully developed an automated portfolio performance analysis system using Microsoft Excel to monitor and evaluate dormant account reactivation activities.

The following outcomes were achieved:

- Cleaned and integrated three datasets containing 2,500 customer accounts and 24 Portfolio Managers.
- Developed a structured customer contact and reactivation tracking system.
- Calculated key performance indicators for customer engagement and account reactivation.
- Evaluated individual Portfolio Manager performance against assigned targets.
- Classified and ranked Portfolio Managers based on their overall performance.
- Applied conditional formatting to visually identify performance levels.
- Developed a structured performance report to support management decision-making and targeted performance improvement.

#### Skills demonstrated

- Data integration across multiple worksheets.
- Data matching using lookup functions.
- Conditional counting using COUNTIFS.
- Error handling using IFERROR.
- Relative and absolute cell referencing.
- Percentage calculations and KPI development.
- Performance assessment against assigned targets.
- Overall performance calculation using AVERAGE.
- Performance classification using nested IF functions.
- Performance ranking using RANK.EQ.
- Formula-based conditional formatting.
- Business performance monitoring and analysis.

#### Key analytical findings

The analysis of 2,500 customer accounts assigned to 24 Portfolio Managers revealed the following findings:

- **Customer engagement:** A total of 1,906 accounts were contacted, representing 76.24% of the assigned customer portfolio, while 594 accounts remained uncontacted.
- **Contact success:** Of the 1,906 contacted accounts, 1,326 were successfully reached, resulting in a contact success rate of 69.57%.
- **Account reactivation:** A total of 700 accounts were successfully reactivated, representing an overall account reactivation rate of 28%.
- **Target achievement:** The combined contact target achievement was 94.45%, while the reactivation target achievement was 82.64%, indicating a shortfall of 147 account reactivations.
- **Highest-performing Portfolio Manager:** Gloria Egharevba (Edo) ranked first with an overall performance of 136.65% and the highest account reactivation rate of 44%.
- **Lowest-performing Portfolio Manager:** Zainab Abubakar (Bauchi) ranked last with an overall performance of 52.07%.
- **Reactivation performance gap:** Grace Oche (Kogi) recorded the lowest account reactivation rate of 8.55%, successfully reactivating only 10 of her 117 assigned accounts.
- **Performance distribution:** Seven Portfolio Managers were classified as Excellent, eight as Good, six as Average and three as Poor.
- **Business improvement opportunity:** A total of 626 successfully reached customers had not reactivated their accounts, presenting a significant opportunity for targeted follow-up and improved customer engagement.

#### Conclusion

This project demonstrated how Microsoft Excel can be used to transform separate business datasets into a meaningful and automated performance monitoring system.

Through data integration, conditional functions, performance calculations, classification, ranking and conditional formatting, the analysis provided valuable insights into customer engagement, account reactivation and Portfolio Manager performance.

The findings revealed significant opportunities for improving account reactivation, particularly through targeted customer follow-up, performance monitoring and management intervention.

Beyond demonstrating technical Excel skills, this project emphasised the importance of interpreting analytical results, identifying business problems and translating data into actionable insights.

Ultimately, the value of data analytics lies not merely in calculating performance figures, but in understanding their business implications and supporting informed decision-making.

