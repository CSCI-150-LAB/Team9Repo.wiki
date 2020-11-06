### 3.2 Functional Requirements
* ID: FR1  
**Database**  
_Description:_ The database stores all the data used in the application. The application depends on this information because it contains food items and nutritional facts. The database stores user accounts, food tables, recipes, and user logging of food items.  
_Dependencies:_ Microsoft SQL Server  
* ID: FR2  
**User registration**  
_Description:_ The user will be able to create a new profile with a username and password. This information will be saved to the database.  
_Dependency: FR1_  
* ID: FR3  
**User Evaluation Quiz**  
Description: Following registration the user will be prompted to answer a series of questions such as age, height, and weight. This will be used to calculate their BMR and BMI which will be used later in goal setting and graphing.  
_Dependency: FR2_  
* ID: FR4  
**User log-in**  
Description: The user can log in to an already created account using the same login information they chose during registration: username and password.  
_Dependency: FR2_  
* ID: FR5  
**User set goals**  
Description: This allows the user to set custom goals to affect their calculated daily caloric intake. There will be three options for the user to choose from: maintain current weight, lose weight, and gain weight. The option will default to “maintain current weight” which users can change later in their profile page.  
_Dependency: FR3_  
* ID: FR6  
**User entered nutrition info**  
Description: Users can enter their daily food intake to calculate their calories and macros. Users will view and search from the database of foods and select items to add to their daily intake. Users can categorize their food items based on meal: breakfast, lunch, dinner, snacks. This will be saved to the database.  
_Dependency: FR1_  
* ID: FR7  
**User progress graphs**  
Description: Graphs take the data entered by the user and generate a visual representation of that data. Data can be entered for specific dates and be displayed as time vs. calories or macros graphs. The graph can be filtered to display info from the current week and month, and also display the information from all time.  
_Dependency: FR5, FR6_  
* Recipes  
Description: Users will be able to sort from a list of criteria: calorie content, certain macros, dietary restrictions.They can also upload their own recipes using calorie and macro information from the database.  
### 3.3 Non-Functional Requirements
Prioritization

Week Of
Back-End
Front-End
9/14 & 9/21
Setup database class with functions for the front-end
Research GUI for C#
9/28
Find a database host to have a remote connection from the front-end
Connect to remote database inside C#
10/5
Harvest websites for food items and nutritional information
Implement launcher and registration form
10/5
Add DB columns to calc and save BMR
Implement evaluation quiz
10/12
Import and add food columns to DB
Implement food entry form
10/19
Link user table to user_data table via SQL JOINs
Implement user data entry
10/26
Build recipes using lists of item IDs
Implement recipe form
11/2
Write query that plots progress
Implement user graphs
11/9
Admin function to promote recipes
Promote recipe data
11/16
Show fancy graphs based on dates
Present image graphs
11/23
Switch to production database
Perform unit tests

Diagrams

