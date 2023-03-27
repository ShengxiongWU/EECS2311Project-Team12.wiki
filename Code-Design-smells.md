## Dave reporting code/design smells for Admin user story: 

"admin information: Create an admin database for managing the school members’ information including their login information, academic records, and admin's personal information."


Smell 1: Non-descriptive column names
The column names in the create_adminTable variable are not significantly descriptive and don't provide much context about what data they represent. This can make it difficult to understand the code and work with the database.

Smell 2: Mixed data types for columns
The account column is defined as CHAR(10), while the password column is defined as VARCHAR(25). This inconsistency in data types can make it harder to work with the database. 

Smell 3: No constraints
The create_adminTable variable does not define any constraints on the columns, for example NOT NULL or UNIQUE. This can lead to data inconsistencies in the database.

Smell 4: Minimum use of documentation/comments/Javadoc
There is no documentation/comments provided for the create_adminTable variable or the purpose of the code. This can potentially make it harder for other developers to understand the code and its intended functionality.

Smell 5: Inconsistent/Non-descriptive Names
The variable names like Account, ID, and Password are very generalized and don't provide much context about what they represent. Does the ID represent student ID or admin ID? This could make it harder to understand the code and maintain it over time as other developers read it.

