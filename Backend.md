### Admin 
The Admin class extends the user class and represents an administrator user with an additional faculty. This class is used since certain users are granted administrative abilities, such as managing system settings, user accounts, or administrative tasks. The Admin class inherits from the user class, which represents a generic user with an ID, account name, and password. This allows the admin class to reuse common functionality from the user class which provides good design aspects. 

[Admin](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Admin.java)

### Course:
This class gets the course information such as course_id, name, credit, and prerequisites.

[Course](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Course.java)

### Courses:
The Courses class is a *singleton* class that contains a list of all available courses. The list includes 8 courses, each represented by a Course object with its own unique course id, name, credit, and prerequisite courses. The class provides a single method to get the list of all courses.

[Courses](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Courses.java)

### Enrollment:
The Enrollment class represents a student's enrollment in each course, with implications including the enrolled courses, the student taking the course, the status of the enrollment, the term in which the course is taken, and the mark received for the course. The class has a constructor to initialize these details, as well as simple getter and setter methods to access and modify the details of the enrollment.

[Enrollment ](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Enrollment.java)

### Enrollments:
Class Enrollments represent a list of enrollment records, and also it includes methods to calculate the overall GPA for a student. It also gets a list of courses that a student has satisfied or not satisfied. The class contains a list of Enrollment objects which includes information such as the course, student, grade, and term of enrollment. The methods in the class iterate through the list of enrollment records and do calculations based on the information available in each student record. 

[Enrollments ](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Backend/Enrollments.java)