## Employee Salary Management System (Python | CRUD Operations)
## Project Overview :
A menu-driven Employee Management System built in Python featuring CRUD operations, salary calculation, employee categorization, sorting, searching, updating, and deletion while demonstrating core Python concepts including functions, loops, conditional statements, lists, tuples, sets, dictionaries, and lambda functions.

## Project Objectives :
Employee Salary Processing System
#Develop a Python application for employee salary analysis.
#Requirements:
#1. Store Employee ID, Employee Name, Department, and Basic Salary.
#2. Calculate HRA = 20%, DA = 10%, Bonus = 5%, and Net Salary.
#3. Use all major Python concepts.
#Tasks:
#1. Create employee records using dictionary.
#2. Store department names in set.
#3. Store salary details in list.
#4. Use tuple for company information.
#5. Use conditions for salary categorization.
#6. Use loop to display all employee details.
#7. Create functions calculate_salary() and display_employee().
#8. Use lambda function to sort employees by salary.

## Programming Language :
Python 3

## Development Environment :
Google Colab

## Python Concepts Used :
1.Variables
2.Data Types
3.Operators
4.Conditional Statements
5.Loops
6.Functions
7.Lists
8.Tuples
9.Sets
10.Dictionaries
11.Lambda Functions
12.String Operations

## Data Structure Design:
* Dictionary → Employee records
* List → Salary storage & employee collection
* Set → Unique departments
* Tuple → Company information (immutable data)
* Lambda → Sorting by net salary

## How the Program Works :
1. The program starts by displaying a menu of available operations.
2. If the user selects Display Employee Details before adding any records, the program displays an appropriate message indicating that no employee records are available.
3. If the user selects Salary Details, Department Details, Company Information, Employee Categorization, Sorted Employees, Search Employee, Update Employee, or Delete Employee before any employee records exist, the program informs the user that no data is available for the selected operation.
4. Users can enter one or more employee records. Each employee is assigned a unique Employee ID automatically, and salary components (HRA, DA, Bonus, and Net Salary) are calculated.
5. The Display Employee Details option shows all employee information, including salary details and employee category.
6. The Salary Details option displays the basic salary of each employee and stores the salary values in a list.
7. The Department Details option displays all employee departments and the list of unique departments.
8. The Company Information option displays the predefined company details.
9. The Employee Categorization option classifies employees based on their calculated salary.
10. The Sorted Employees option displays employees in descending order of their net salary.
11. The Add Employee option allows additional employee records to be inserted without affecting existing records.
12. The Update Employee option searches for an employee using the Employee ID. If the ID exists, the user can modify the employee's details. If the ID is not found, an appropriate message is displayed.
13. The Search Employee option retrieves and displays the details of an employee based on the entered Employee ID. If no matching record exists, the program informs the user.
14. The Delete Employee option removes an employee record using the Employee ID. If the record is successfully deleted, a confirmation message is displayed. If the ID is not found, the program notifies the user.
15. If the user enters an invalid menu option, the program displays an error message and returns to the main menu.
16. The program continues to execute until the user selects the Exit option.

## Features :
1.Add Employee
2.View Employee
3.Update Employee
4.Delete Employee
5.Search Employee
6.Salary Calculation
7.Department Information
8.Employee Categorization
9.Salary Sorting
10.Company Information
11.Error Handling for Invalid Inputs

## Salary Calculation: 
1.HRA = 20% of Basic Salary
2.DA = 10% of Basic Salary
3.Bonus = 5% of Basic Salary
4.Net Salary = Basic Salary + HRA + DA + Bonus

## Testing :
The Employee Management System was thoroughly tested to verify the correctness of all functionalities and ensure proper handling of both valid and invalid user inputs.

## Test Scenarios :
1. Empty Database Validation :
Verified the application's behavior when no employee records are available.
Test Cases
Display Employee Details
Salary Details
Department Details
Company Information
Employee Categorization
Sorted Employees
Search Employee
Update Employee
Delete Employee
Expected Result
The program displays an appropriate message informing the user that no employee records are available.
Status: ✅ Passed

2. Employee Record Creation :
Verified that new employee records can be added successfully.
Validated
Employee Name
Employee ID generation
Department
Basic Salary
Automatic salary calculation
Employee categorization
Status: ✅ Passed

3. Display Employee Details :
Verified that all employee records are displayed correctly after insertion.
Validated
Employee information
Salary details
Employee category
Status: ✅ Passed

4. Salary Calculation :
Verified that salary components are calculated correctly.
Validated calculations include:
House Rent Allowance (HRA)
Dearness Allowance (DA)
Bonus
Net Salary
The calculated values matched the expected results for all test records.
Status: ✅ Passed

5. Department Details :
Verified that:
All employee departments are displayed.
Unique departments are stored and displayed correctly.
Status: ✅ Passed

6. Employee Categorization :
Verified that employees are categorized correctly based on their salary.
Employee categories were assigned according to the defined salary ranges.
Status: ✅ Passed

7. Employee Sorting :
Verified that employee records are sorted correctly based on net salary in descending order.
Status: ✅ Passed

8. Add New Employee :
Verified that:
Additional employee records are appended successfully.
Existing employee records remain unchanged.
Status: ✅ Passed

9. Update Employee :
Verified both scenarios:
Existing Employee
Employee details updated successfully.
Salary values recalculated correctly.
Non-existing Employee
Appropriate error message displayed.
Status: ✅ Passed

10. Search Employee :
Verified both scenarios:
Existing Employee
Correct employee record displayed.
Non-existing Employee
Appropriate message displayed.
Status: ✅ Passed

11. Delete Employee :
Verified both scenarios:
Existing Employee
Employee record deleted successfully.
Non-existing Employee
Appropriate message displayed.
Verified that deleted records no longer appear in the employee list.
Status: ✅ Passed

12. Invalid Menu Selection :
Verified that entering an invalid menu option does not terminate the application.
The program displays an error message and returns to the main menu.
Status: ✅ Passed
Overall Test Result
All implemented functionalities were tested successfully. The application correctly handled normal operations, invalid inputs, and edge cases while maintaining data consistency throughout execution.
Overall Status: ✅ All Test Cases Passed

## Program :
[CRUD_Employee_Management_System_in_Python.ipynb](https://github.com/user-attachments/files/29488869/CRUD_Employee_Management_System_in_Python.ipynb)

## Sample Output :
-------------------------------------------
-----------Employee details screen---------
-------------------------------------------
                                           
Details of all employees : 
--------------------------
{'employee_name': 'Divu', 'employee_ID': 709040, 'employee_department': 'syco', 'employee_basic_salary': 15999, 'house_rent_allowance': 3199.8, 'dearness allowance': 1599.9, 'bonus': 799.95, 'net_salary': 21598.65, 'employee_status': 'junior employee'}
{'employee_name': 'pathu', 'employee_ID': 709041, 'employee_department': 'soco', 'employee_basic_salary': 25999, 'house_rent_allowance': 5199.8, 'dearness allowance': 2599.9, 'bonus': 1299.95, 'net_salary': 35098.65, 'employee_status': 'mid-level employee'}
{'employee_name': 'balu', 'employee_ID': 709042, 'employee_department': 'syco', 'employee_basic_salary': 15999, 'house_rent_allowance': 3199.8, 'dearness allowance': 1599.9, 'bonus': 799.95, 'net_salary': 21598.65, 'employee_status': 'junior employee'}

-------------------------------------------
--------List of salary details screen------
-------------------------------------------
                                         
                                           
Divu  earns  15999
pathu  earns  25999
balu  earns  15999
The salary details in list------- :  [15999, 25999, 15999]

-------------------------------------------
-----------Department details screen ------
-------------------------------------------
                                           
Total depertments present-------- : {'syco', 'soco'}
departments of all the employees -------- :  ['syco', 'soco', 'syco']

-------------------------------------------
-----------Company information screen------
-------------------------------------------
                                           
company name :  Google
company phone number :  044-26506194
company address :  chennai

----------------------------------------------------------------
-----------Employee categorization screen based on salary-------
----------------------------------------------------------------
                                                                
Employee categorization based on salary
----------------------------------------
employee_ID :  709040 =========||========= employee_name :  Divu ===========||========== salary :  21598.65 ==========||=========== employee_status :  junior employee
employee_ID :  709041 =========||========= employee_name :  pathu ===========||========== salary :  35098.65 ==========||=========== employee_status :  mid-level employee
employee_ID :  709042 =========||========= employee_name :  balu ===========||========== salary :  21598.65 ==========||=========== employee_status :  junior employee

------------------------------------------------------------
-----------Sorted employees screen based on salary----------
------------------------------------------------------------
                                                            
pathu salary : 35098.65
Divu salary : 21598.65
balu salary : 21598.65

## Test Results :
[empsytem test.txt](https://github.com/user-attachments/files/29488030/empsytem.test.txt)

## Future Improvements :
1.Integrate with SQL database for persistent storage
2.Add authentication system for admin login
3.Create dashboard using Power BI / Streamlit
4.Export reports in Excel/PDF format
5.Add role-based access (Admin/HR/Employee)
