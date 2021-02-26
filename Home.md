# Welcome to the algorithm-audit wiki!

## A. Introduction
Clinical calculators are used by DHB and hospitals to make critical decisions related to people's health. This tool has been designed to be used as an auditing tool for clinical calculators and can also act as a calculator in its own capacity.

## B. How to Use
Refer to how to use page on GitHub wiki.

## C. File Structure

### 1. Main 
The main function to control the process. It calls the fetch data file to get the data and passes it on to the validation file. It also receives the audit report back from the validation file and passes it on to the main controller for the auditing tool.

### 2.	 Fetch Data
Fetch data file is used to fetch the data from the data warehouse. It uses SQL scripts to pull the data. 
a.	Fetch data- The main function of this file to access all the functions
b.	Query data- The function runs the SQL scripts and pull the data
c.	Create connection- The function to create a connection with the data warehouse
d.	Clean data – The function to clean the data so that it can be used for performing the calculation

### 3. SQL scripts
The SQL scripts are the ‘.SQL’ files that contain the SQL queries and conditions to pull the data from the data warehouse.

### 4. Calculator
The calculator contains the logic that would be used for performing the calculation. It contains all the different calculation functions.
### 5. Validation
This file contains the validation function and the audit report generation function.
 
a. Validation – This is the main function of this file

b. Calculate – These functions are used to call the calculator functions and perform calculations

c. Validate functions – These functions are used for validation of the data by comparing the results of the audit tool and live calculator. 

d. Add comments – This function is used to add a comment to the audit report (will change it to add data to report or edit report once the template is finalized)

### 6. Test
This contains all the testing functions for testing the audit tool. It will draw data from the Test Data File(.csv). The advantage of this is that it would make the audit tool easier to be used by clinicians and developers alike as they can just add the data and check their results. 
### 7. Info/Markdown file
General markdown file for the calculator.
### 8. Test Data file (.csv)
Test data file which can be used to test the audit tool or to perform calculations using audit tool.

## D. Report Structure
1. Calculator name
2. Date of Calculation
3. Date of Audit
4. Calculation number/Unique id 
5. Actual Calculation Result
6. Audit Calculation Result
7. Comments




