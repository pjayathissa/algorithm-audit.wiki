Tip -  Use the Renal transplant calculator as an example


## 1. Download the auditing script tool from GitHub and open it up in a suitable python environment.

## 2. In the calculator folder of the project copy the template_demo_calculator
In the calculator folder there is a folder named as template_demo_calculator. This folder contains a template for the auditing scripts. Refactor names of all the python files inside the calculator as file_name_calculator_name.

For example: - 
If you are building the Renal Transplant calculator rename calculator_demo.py to calculator_renal_transplant.py

For more information refer to home page that contains the File Structure of the tool.

## 3. First extract the data using fetch data python file and sql scripts
a. In the create_connection() function make changes to the driver, server and database values.  
b. Write the SQL script to extract data in the SQL file of the calculator folder.  
c. Inside the clean data function make sure to convert datatypes to appropriate ones like float and integer where needed.  
d. Inside the fetch_data function make sure to update the sql script name for this piece of code:-  
result_df = query_data('sql_scripts_demo.sql', conn)

## 4. Develop the calculator logic
Inside the calculator python file write the calculator logic. Make sure your calculate function is the main function and it should return the calculated results. These results are then tested in the validation part of the tool.

## 5. Write the validation scripts
a. Call the calculate function that you built in the calculator python file. This function needs to be called inside validation() function.
b. The validation python file has two more functions check_column() and validate(). The check column function is called to create the dataframe for the audit report. Pass all the columns from your dataset to it. The check_

## Things to Remember
Follow pep8, use security,safety and flake8 as they are built actions in GitHub for this tool.

