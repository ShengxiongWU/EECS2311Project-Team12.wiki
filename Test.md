### CoursesTest
The CoursesTest class is a JUnit test class designed to test the functionality of the Courses class. The "init" method initializes an instance of the Courses class and gets all courses using the getAll_Courses method. The first test method checks if the retrieved course list is not empty. The second test method creates two new courses, adds them to the course list, and checks if they are retrieved correctly. The third test method gets a specific course from the course list and checks its ID. The fourth test method creates six new courses, adds them to the course list, and checks if the course list size is not empty and if the new courses are added correctly.

[CoursesTest](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/TestCases/CoursesTest.java)

### EnrollmentTest 
The test class contains four test methods that test various methods of the Enrollments class, including getting an overall GPA, getting satisfied and unsatisfied courses, and getting all courses enrolled. The tests use JUnit assertions to compare expected results with actual results. The test data includes arrays of student IDs, course IDs, credits, and course names, as well as expected arrays of satisfied and unsatisfied courses for each student. The code also initializes instances of the Enrollments and Courses classes using Singleton in the @Before method.

[EnrollmentTest](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/TestCases/EnrollmentTest.java)
