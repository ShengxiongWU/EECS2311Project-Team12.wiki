### Client
The Client class contains a main() method. The main() method calls the getInstance() method of the Initial class. This class performs an initialization operation that is required by the rest of our program. 

[Client](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Frontend/Client.java)

## Initial 
This class creates a login dialog prompting the client to enter the username and password to get access to the database. It has two components which include the student login and also admin so we can separate the information accordingly.

### StudentRegister
This class called StudentRegister which extends JDialog is used to create a dialog box for registering a newly enrolled student. The class contains several instance variables representing different text fields and a Map object that serves as a database for storing student information. 

The constructor of the class sets up the dialog box and creates the necessary components using various layout managers such as GridLayout and GridBagLayout. 

The CreateAndSetComponent method sets up the text fields, labels, and buttons for the dialog box, while the InitialFrame and GridBagConstraintsSetter methods configure the size, location, and layout constraints for the different components. The class also contains an inner class called Error that defines a new dialog box for displaying error messages. The code sets the visibility of the dialog box to true. Overall, this code provides a basic GUI for registering new students and storing their information in a database. 

### AdminRegister
This class called AdminRegister extends JDialog, which is a popup window in Java Swing. The purpose of this class is to create a form that allows an admin user to register new users in a database. Class contains several private fields, including text fields for inputting the username, password, ID, name, address, and faculty of the new user. There is also a DataBase field that is a Map object that stores the user data, an AdminRegister object that refers to itself, a container object that holds the components of the popup window, and an Error class that defines a custom error dialog.

The constructor of the class creates the pop-up window and sets up the layout of its components using GridBagLayout and GridLayout.
 The method "InitialFrame" sets the size and location of the pop-up window, while "CreateAndSetComponent" creates and adds the components to the window. 
The "GridBagConstraintsSetter" method sets the constraints of each component in the GridBagLayout.

The submit button adds a new admin user to the database using the StubDB class. This code provides a basic framework for a user registration form in Java Swing.

[Initial ](https://github.com/ShengxiongWU/EECS2311Project-Team12/blob/main/Iteration1Project/Student%20management%20system/src/Frontend/Initial.java)

