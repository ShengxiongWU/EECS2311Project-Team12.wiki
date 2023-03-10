### CoursesTest
The CoursesTest class is a JUnit test class designed to test the functionality of the Courses class. The "init" method initializes an instance of the Courses class and gets all courses using the getAll_Courses method. The first test method checks if the retrieved course list is not empty. The second test method creates two new courses, adds them to the course list, and checks if they are retrieved correctly. The third test method gets a specific course from the course list and checks its ID. The fourth test method creates six new courses, adds them to the course list, and checks if the course list size is not empty and if the new courses are added correctly.

[CoursesTest](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/lib/src/test/java/TestCases/CoursesTest.java)

### EnrollmentTest 
The test class contains four test methods that test various methods of the Enrollments class, including getting an overall GPA, getting satisfied and unsatisfied courses, and getting all courses enrolled. The tests use JUnit assertions to compare expected results with actual results. The test data includes arrays of student IDs, course IDs, credits, and course names, as well as expected arrays of satisfied and unsatisfied courses for each student. The code also initializes instances of the Enrollments and Courses classes using Singleton in the @Before method.

[EnrollmentTest](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/lib/src/test/java/TestCases/EnrollmentTest.java)

### StudentsTest
This is a JUnit test for Students class, which is a class for managing a collection of Student objects. The main purpose of this test class is to verify that the getStudents() method of the Students class returns a list of Student objects with the correct values for their respective names, degree, and account details. The GetStudent() method uses assertTrue() assertions to compare the expected values, which are stored in arrays, to the actual values returned by the getName(), getDegree(), and getAccount() methods of the Student class. While this test class provides a basic test for the getStudents() method and the Student class methods getName(), getDegree(), and getAccount().

[StudentsTest](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/lib/src/test/java/TestCases/StudentsTest.java)

### DBtest
DBtest is a test case class, which contains 4 test methods. 

The first method initializes several objects, including Students, Enrollments, Courses, and an instance of a database class called DB.

The second test method tests the registration of five students in the database and checks that the number of students is less than 10. 

The third method tests the addition of a course to a student's enrollment history and checks that the number of enrolled courses for a specific student is not greater than 10. 

The fourth method tests the removal of a course from a student's enrollment history.

These test cases are designed to test different functionalities of the database class, including adding and dropping courses, registering students, and checking enrollment history. It ensures that these functions work as intended and that the data is correctly stored and retrieved from the appropriate database.

[DBtest](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/lib/src/test/java/TestCases/DBtest.java)
