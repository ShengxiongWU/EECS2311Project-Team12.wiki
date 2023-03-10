_***** Note: Change the username and password in DB.java to fit the Users information from their computer.*** **_

We connected the database to the MySQL server and created the student table, course table, course enrollment table, and admin table. 
The DB class uses the DriverManager class to connect to a MySQL database by providing the database URL, User, and Password. Then it creates four tables; students, courses, course_enrollment, and admins.
 
 ### Primary Keys
* Student table - account, password
* Course table - ID
* Course enrollment- CourseId and studentId 
* Admin table- account and password

### Attributes

1. url: a string that stores the URL of the database
2. user: a string that stores the username of the database
3. password: a string that stores the password for the database
4. conn: a Connection object that represents the connection to the database

The sampleDB method inserts sample data into the created tables using SQL commands. It uses the Statement class to execute SQL queries against the database connection created in the constructor. The SQL queries used to insert data define the values to be inserted into the tables. 

Now, the enrollment method inserts new students into the student's table. From the method, it accepts the parameters of student id, account, password, address, and degree. It uses a PreparedStatement to execute a SQL query that inserts the values into the table. The method returns a boolean indicating whether the insertion was successful.


In summary, the DB class provides a convenient interface for interacting with MySQL. It encapsulates database connection details and provides methods for executing SQL. This makes it easier to manage the database connection, which can be useful for our case while building an application that requires interaction with a database.

### addCourse
This method adds a new course record to the courses table in the database. The method takes in several parameters, including the id, name, credit, and prerequisites of the course record to be added. The method uses a SQL INSERT statement to add a new record to the courses table in the database.

### addEnrollment
This method adds a new enrollment record to the course_enrollment table in the database. The method takes in several parameters, including the studentId, name, courseId, term, status, and grade of the enrollment record to be added. The method uses a SQL INSERT statement to add a new record to the course_enrollment table in the database.

### dropEnrollment
This method drops a student's enrollment in a course by deleting the corresponding record from the course_enrollment table in the database. The method takes in two parameters, studentId and courseId, which represent the IDs of the student and course to be removed from the enrollment record. The method uses a SQL DELETE statement to remove the matching record from the course_enrollment table in the database. 

### registerStudent
This method inserts a new student record into a database. The method takes in several parameters, including the student's id, name, account, password, address, and degree. The method uses a SQL INSERT statement to add a new record to the students table in the database. The PreparedStatement object is used to safely pass the parameter values into the SQL query. If the insertion is successful, the method returns true. If an exception occurs or the insertion is not successful, the method returns false.

### login
This method takes in a user's account name and password and attempts to authenticate them by checking if their credentials match a record in the database. If a match is found, the method returns true, indicating successful authentication. Otherwise, it returns false. 

### course_prerequisite
This method retrieves the prerequisite information of a specific course from the courses table in the database. The method takes in a parameter course_id which is the ID of the course whose prerequisite information needs to be retrieved. The method uses a SQL SELECT statement to retrieve the prerequisite information of the specified course from the courses table in the database. The method uses a Statement object to execute the SQL query and retrieve the result set. If the SQL query returns a result set, the method extracts the prerequisite information from the result set and returns it as a string. If an exception occurs or the query does not return a result set, the method returns null.

### student_info
This method retrieves information about a student with a given student ID from a database. It takes the student ID as input and returns an ArrayList of Strings containing the student's ID, name, account, password, address, and degree. The method first prepares a SQL statement to select all fields from the "students" table where the ID matches the input parameter. It then sets the parameter value and executes the query using a prepared statement. If the query returns a result, it extracts the fields and adds them to the ArrayList, which is then returned as the output. If the query does not return a result or an SQL exception occurs, the method returns an empty ArrayList.

### getEnrolledCourses
This method retrieves all the courses in which a particular student is enrolled. It takes a student ID as input and returns an ArrayList of ArrayLists, where each inner ArrayList represents a course and contains the course ID, name, student ID, status, term taken, and grade. The method executes an SQL query to retrieve the necessary data from the "course_enrollment" table in the database, creates an ArrayList of ArrayLists to store the records, and populates the list with the retrieved data.

[Database](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/lib/src/main/java/DB/DB.java)

