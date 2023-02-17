We connected the database to the MySQL server and created the student table, course table, course enrollment table, and admin table. 
The DB class uses the DriverManager class to connect to a MySQL database by providing the database URL, User, and Password. Then it creates four tables; students, courses, course_enrollment, and admins.
 
 ### Primary Keys:
* Student table - account, password
* Course table - ID
* Course enrollment- Courseid and studentid 
* Admin table- account and password

### Attributes:

1. url: a string that stores the URL of the database
2. user: a string that stores the username of the database
3. password: a string that stores the password for the database
4. conn: a Connection object that represents the connection to the database

The sampleDB method inserts sample data into the created tables using SQL commands. It uses the Statement class to execute SQL queries against the database connection created in the constructor. The SQL queries used to insert data define the values to be inserted into the tables. 

Now, the enrollment method inserts new students into the students table. From the method, it accepts the parameters of student id, account, password, address, and degree. It uses a PreparedStatement to execute a SQL query that inserts the values into the table. The method returns a boolean indicating whether the insertion was successful.


In summary, the DB class provides a convenient interface for interacting with MySQL. It encapsulates database connection details and provides methods for executing SQL. This makes it easier to manage the database connection, which can be useful for our case while building an application that requires interaction with a database.

[Database](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/DB/DB.java)