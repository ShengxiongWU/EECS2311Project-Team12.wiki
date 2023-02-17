### Admin 
The Admin class extends the user class and represents an administrator user with an additional faculty. This class is used since certain users are granted administrative abilities, such as managing system settings, user accounts, or administrative tasks. The Admin class inherits from the user class, which represents a generic user with an ID, account name, and password. This allows the admin class to reuse common functionality from the user class which provides good design aspects. 

[Admin](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Admin.java)

### Course
This class gets the course information such as course_id, name, credit, and prerequisites.

[Course](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Course.java)

### Courses
The Courses class is a *singleton* class that contains a list of all available courses. The list includes 8 courses, each represented by a Course object with its own unique course id, name, credit, and prerequisite courses. The class provides a single method to get the list of all courses.

[Courses](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Courses.java)

### Enrollment
The Enrollment class represents a student's enrollment in each course, with implications including the enrolled courses, the student taking the course, the status of the enrollment, the term in which the course is taken, and the mark received for the course. The class has a constructor to initialize these details, as well as simple getter and setter methods to access and modify the details of the enrollment.

[Enrollment ](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Enrollment.java)

### Enrollments
Class Enrollments represent a list of enrollment records, and also it includes methods to calculate the overall GPA for a student. It also gets a list of courses that a student has satisfied or not satisfied. The class contains a list of Enrollment objects which includes information such as the course, student, grade, and term of enrollment. The methods in the class iterate through the list of enrollment records and do calculations based on the information available in each student record. 

[Enrollments ](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Enrollments.java)

### StubDB
StubDB is the implementation of a Singleton design pattern, which serves as a simulated database for the course and enrollment information. The class has private instance variables for course_list and enroll_list and provides public getters for accessing those objects. The main method retrieves a student's overall GPA and prints it to the console. The Singleton pattern ensures that only one instance of the class is created and global access is given with that instance

[StubDB](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/StubDB.java)

### Student
The Student class is a subclass of the User class, with detailed attributes specific to a student such as a name, degree program, and address. The ID, account, and password attributes are inherited from the User class, enabling authentication and authorization of the student user in the system. Overall, the Student class is designed to represent a student user in a system, with attributes and methods that facilitate the management of their information.

[Student](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Student.java)

### Students
Students class stores an ArrayList of Student objects, showing a collection of students in a system. Again, this class uses the singleton design to ensure only one instance of the class exists. Class provides a getStudents() method to access the list of students. The students class enables the management of student users in a system, providing ways to access and/or modify a list of students.
[Students](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Students.java)

### User
The User class has three private components; ID, Account, and Password. It also has a constructor that initializes these components when a new user object is created. Additionally, the class has simple getter and setter methods. 

[User](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/User.java)

### Users
The Users class manages a list of User objects. It uses the Singleton design. The Users class has a private constructor that initializes the Users ArrayList when a new instance of the class is created. The class also provides a getUsers() method that returns the list of User objects. This class is useful for our application since it requires managing a list of users, as it provides an efficient way to store and get User objects.

[Users](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Users.java)

