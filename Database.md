**Note: Change the username and password in DB.java to fit the Users information from their computer**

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
This method retrieves all the courses in which a particular student is enrolled. It takes a student ID as input and returns an ArrayList of ArrayLists, where each inner ArrayList represents a course and contains the course ID, name, student ID, status, term taken, and grade. The method executes an SQL query to retrieve the necessary data from the course_enrollment table in the database, creates an ArrayList of ArrayLists to store the records, and populates the list with the retrieved data.

### removeRequiredCourses
By using the specified courseId and degree values as inputs in a SQL DELETE statement, this function attempts to delete a necessary course from the database table course requirements. The method returns true if the statement is successfully executed and exactly one row is changed. Otherwise, the procedure returns false if the statement encounters a SQL error or if the number of impacted rows is not exactly one.

### getCourseName
By executing a SQL SELECT statement with the provided courseId as a parameter, this method attempts to retrieve the name of a course from a database table called courses. If the statement is successfully executed and there is at least one row in the ResultSet object, the method retrieves the value of the "name" column from the first row and assigns it to the variable courseName. Otherwise, if a SQL exception occurs during statement execution or if there are no rows in the ResultSet object, the method returns null. The method then returns the courseName value.

### getCourseInfo
By executing a SQL SELECT statement with the provided course id as a parameter, this method attempts to retrieve information about a course from a database table called "courses." If the statement is successfully executed and there is at least one row in the ResultSet object, the method retrieves the values of the id, name, credit, and prerequisites columns from the first row of the ResultSet object and stores them in a HashMap object called info, with the keys courseId, name, credit, and prerequisites,respectively. Otherwise, the method returns an empty HashMap object if a SQL exception occurs during the execution of the statement or if there are no rows in the ResultSet object.

### getRequiredCoursesForStudent
The method retrieves a list of required courses for a student who hasn't enrolled in them yet. It takes in a student ID and a degree as input parameters and uses two helper methods, getRequiredCourses and getEnrolledCourses, to retrieve the required courses and the courses the student has already enrolled in, respectively. It then iterates through each required course and checks whether the student has already enrolled in it. If not, it adds the course to the result list. The method returns a list of required courses that the student hasn't enrolled in yet, as a list of HashMap objects containing the courseId, name, credit, and prerequisites for each required course.

### getOverAllGPAForStudents
This method takes a student ID as input and returns the student's overall GPA by retrieving their enrolled courses, calculating the credit and grade points for each course, and calculating the weighted average GPA.

### getFailedCoursesForStudent
This method accepts a student ID and returns an ArrayList of HashMaps containing information about the courses that the student failed. It retrieves the student's enrollment information from the database and then queries the database for all courses with an E or F grade. It creates a HashMap containing the course ID and name for each failed course found and adds it to the ArrayList of failed courses. This ArrayList is then returned by the method.


[Database](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/lib/src/main/java/DB/DB.java)

