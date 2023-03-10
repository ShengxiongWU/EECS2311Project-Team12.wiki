### Client
The Client class contains a main() method. The main() method calls the getInstance() method of the Initial class. This class performs an initialization operation that is required by the rest of our program. 

[Client](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Frontend/Client.java)

## Initial 
This class creates a login dialog prompting the client to enter the username and password to get access to the database. It has two components which include the student login and also admin so we can separate the information accordingly.

### StudentRegister
This class called StudentRegister which extends JDialog is used to create a dialog box for registering a newly enrolled student. The class contains several instance variables representing different text fields and a Map object that serves as a database for storing student information. 
The constructor of the class sets up the dialog box and creates the necessary components using various layout managers such as GridLayout and GridBagLayout. 
The CreateAndSetComponent method sets up the text fields, labels, and buttons for the dialog box, while the InitialFrame and GridBagConstraintsSetter methods configure the size, location, and layout constraints for the different components. The class also contains an inner class called "Error" that defines a new dialog box for displaying error messages. The code sets the visibility of the dialog box to true. Overall, this code provides a basic GUI for registering new students and storing their information in a database. 

[Initial ](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Frontend/Initial.java)

