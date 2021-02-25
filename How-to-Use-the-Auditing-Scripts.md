## 1. Download the Auditing Script code from GitHub. 
link- https://github.com/pjayathissa/algorithm-audit
## 2. Open the code
This code can be opened in any python ide or even notepad. Recommended that you open in jupyter notebook or pycharm 
## 3. Click on Calculators and open the calculator you want to use.
The calculator folder of the project contains all the calculators inside it. Inside the calculator folders all the python files for the auditing tool are contained.
## 4. Changes to Fetch_data file of the calculator
Once the fetch_data python file is open you can see the different functions in it. In the create_connection() function make changes to driver, database and server attributes.

Below is the code for which changes need to be made: -  
conn = pyodbc.connect('Driver={SQL Server};'    --- add the driver name here  
                          'Server=db_dw;'       --- add the new server name here  
                          'Database=DATADUMPS;' --- add the database name here  
                          'Trusted_Connection=yes;')

## 5. Run the main python file for the calculator
Open the main python file for the calculator. The main python files are by default written such that it will create a csv file for the auditing script.

The main python file has a function that is made by calculator name. For example for Renal Transplant calculator you can see renal_transplant() function.
These functions return the auditing script for the calculator.

In case you wish to use the auditing report in a different way this function can be called as print or be used in any other way.

