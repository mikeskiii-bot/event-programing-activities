# Final Project: University Management System

**Original Author:** Michael Mugambi  
**(The Event-Driven Architecture Approach)**

---

## How This Project Meets the Week 10 Learning Outcomes

- **LO1 (EDA Principles):** You will separate the UI (Producers of events) from the Database (The ultimate Consumer of data).
- **LO2 (Producer-Consumer):** You will use JavaFX `Task` classes to handle database queries in the background, preventing the UI from freezing.
- **LO3 (Scheduled Tasks):** You will use a `ScheduledExecutorService` to auto-refresh the dashboard every 5 seconds.
- **LO4 (Event Communication):** Components will communicate via UI Events (button clicks) and Data Bindings without being tightly coupled.

```mermaid
flowchart LR
    UI["JavaFX UI (Event Producer)"] -->|UI Events & Data Bindings| Ctrl["StudentController"]
    Ctrl -->|Background Task| Task["LoadStudentsTask / SaveTask"]
    Sched["ScheduledExecutorService (Every 5s)"] -->|Periodic Heartbeat / Refresh| UI
    Task -->|JDBC PreparedStatement| DB[("MySQL university_db (Data Consumer)")]
    DB -->|ResultSet| Task
    Task -->|ObservableList<Student>| UI
```

---

## Phase 1: The Database (LO1 & LO4 — System Architecture)

*Before building the UI, we build the data layer. In an Event-Driven system, the UI should never talk directly to the database. We separate them.*

**Step 1:** Open **MySQL Workbench** and run this script to create your tables.

```sql
CREATE DATABASE university_db;
USE university_db;

-- Table 1: Programs (Degrees offered)
CREATE TABLE programs (
    program_id INT AUTO_INCREMENT PRIMARY KEY, -- Unique ID for the program
    program_name VARCHAR(100) NOT NULL,        -- Name of the degree
    required_units INT NOT NULL                -- How many units to graduate
);

-- Insert some sample programs
INSERT INTO programs (program_name, required_units) VALUES
('Bachelor of Computer Science', 56),
('Diploma in IT', 24);

-- Table 2: Students
CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,      -- Unique ID for the student
    registration_number VARCHAR(20) UNIQUE NOT NULL,-- School ID (e.g., S101)
    first_name VARCHAR(50) NOT NULL,                -- First name
    last_name VARCHAR(50) NOT NULL,                 -- Last name
    email VARCHAR(100) UNIQUE NOT NULL,             -- Email address
    program_id INT,                                 -- Links student to a program
    FOREIGN KEY (program_id) REFERENCES programs(program_id) -- Database relationship
);
```

---

## Phase 2: Project Setup (The Foundation)

**Step 1:** Open **VS Code** or **NetBeans**.  
**Step 2:** Create a new **JavaFX Maven Project** named `UniversitySystem`.  
**Step 3:** Open your `pom.xml` file. We need to add the **MySQL Connector** so Java can talk to the database.

```xml
<!-- Inside your <dependencies> tag in pom.xml -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.3.0</version>
</dependency>
```

**Step 4:** Create a package named `com.university`.

---

## Phase 3: The Database Connection (LO1)

**Step 1:** Create a class named `DatabaseUtil.java`.

*In Event-Driven Architecture, this is our "bridge" between the Java application and the MySQL database.*

```java
package com.university;

import java.sql.Connection;    // Imports the Connection interface
import java.sql.DriverManager; // Imports the DriverManager class to establish connections
import java.sql.SQLException;  // Imports SQLException to handle database errors

// This class handles the connection to the database
public class DatabaseUtil {

    // The URL of the database. "university_db" is the name we created in Phase 1
    private static final String URL = "jdbc:mysql://localhost:3306/university_db";

    // The default username for MySQL
    private static final String USER = "root";

    // CHANGE THIS TO YOUR ACTUAL MYSQL PASSWORD
    private static final String PASSWORD = "your_password";

    // This method returns a Connection object. It throws SQLException if it fails.
    public static Connection getConnection() throws SQLException {
        // DriverManager attempts to connect to the database using the URL, USER, and PASSWORD
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
```

---

## Phase 4: The Data Model (LO4 — Event Communication)

**Step 1:** Create a class named `Student.java`.

*This class represents a single row in the database. We use JavaFX Properties (Week 8) so the UI can automatically observe changes.*

```java
package com.university;

// We import JavaFX properties to use observable variables
import javafx.beans.property.IntegerProperty;
import javafx.beans.property.SimpleIntegerProperty;
import javafx.beans.property.SimpleStringProperty;
import javafx.beans.property.StringProperty;

public class Student {

    // These are observable properties. If they change, the UI updates automatically
    private final IntegerProperty id = new SimpleIntegerProperty();
    private final StringProperty regNumber = new SimpleStringProperty();
    private final StringProperty firstName = new SimpleStringProperty();
    private final StringProperty lastName = new SimpleStringProperty();

    // Constructor to build a new Student object
    public Student(int id, String regNumber, String firstName, String lastName) {
        // We use .set() to assign the values to the JavaFX properties
        this.id.set(id);
        this.regNumber.set(regNumber);
        this.firstName.set(firstName);
        this.lastName.set(lastName);
    }

    // Property Getters (Required for TableView bindings)
    public IntegerProperty idProperty() { return id; }
    public StringProperty regNumberProperty() { return regNumber; }
    public StringProperty firstNameProperty() { return firstName; }
    public StringProperty lastNameProperty() { return lastName; }

    // Standard Getters (Optional, but good practice)
    public String getRegNumber() { return regNumber.get(); }
}
```

---

## Phase 5: The Background Database Task (LO2 — Producer-Consumer Pattern)

**Step 1:** Create a class named `LoadStudentsTask.java`.

*In EDA, the UI (Producer) should not wait for the database (Consumer). This Task runs in the background so the UI never freezes!*

```java
package com.university;

import javafx.collections.FXCollections;   // Imports utility for creating observable lists
import javafx.collections.ObservableList;  // Imports the ObservableList interface
import javafx.concurrent.Task;             // Imports the Task class for background threads (Week 9/10)

import java.sql.Connection;        // Imports Connection
import java.sql.PreparedStatement; // Imports PreparedStatement (prevents SQL injection)
import java.sql.ResultSet;         // Imports ResultSet to hold the data returned from the database

// A Task that returns an ObservableList of Student objects
public class LoadStudentsTask extends Task<ObservableList<Student>> {

    // This method runs entirely on a BACKGROUND THREAD
    @Override
    protected ObservableList<Student> call() throws Exception {
        // Create an empty list to store the students
        ObservableList<Student> students = FXCollections.observableArrayList();

        // The SQL query to get all students
        String sql = "SELECT * FROM students";

        // Use a try-with-resources block to automatically close the connection
        try (Connection conn = DatabaseUtil.getConnection();      // 1. Connect to DB
             PreparedStatement stmt = conn.prepareStatement(sql); // 2. Prepare the query
             ResultSet rs = stmt.executeQuery()) {                // 3. Execute the query and get results

            // Loop through every row returned by the database
            while (rs.next()) {
                // Create a new Student object using the data from the current row
                Student student = new Student(
                    rs.getInt("student_id"),             // Get the 'student_id' column as an integer
                    rs.getString("registration_number"), // Get the 'registration_number' column as a string
                    rs.getString("first_name"),          // Get the 'first_name' column
                    rs.getString("last_name")            // Get the 'last_name' column
                );

                // Add the new student to our ObservableList
                students.add(student);
            }
        }

        // Return the completed list back to the UI thread
        return students;
    }
}
```

---

## Phase 6: The User Interface (LO1 & LO4)

**Step 1:** Create `StudentView.fxml` inside `src/main/resources/com/university/`.

*This is the visual layout. We use FXML so the UI is decoupled from the Java logic.*

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- Import JavaFX layouts and controls -->
<?import javafx.scene.layout.VBox?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.control.*?>
<?import javafx.geometry.Insets?>

<!-- The root container. fx:controller links this UI to our Java class -->
<VBox spacing="15" xmlns="http://javafx.com/javafx/17"
      xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="com.university.StudentController">

    <!-- Padding around the whole layout -->
    <padding><Insets top="20" right="20" bottom="20" left="20"/></padding>

    <!-- A title label -->
    <Label text="Student Management" style="-fx-font-size: 20px; -fx-font-weight: bold;"/>

    <!-- A horizontal box for our input fields and button -->
    <HBox spacing="10">
        <!-- TextFields for user input. fx:id links them to Java variables -->
        <TextField fx:id="regField" promptText="Reg Number" prefWidth="120"/>
        <TextField fx:id="firstNameField" promptText="First Name" prefWidth="120"/>
        <TextField fx:id="lastNameField" promptText="Last Name" prefWidth="120"/>
        <!-- The button that fires the event. onAction links to a method in Java -->
        <Button fx:id="saveButton" text="Save Student" onAction="#handleSaveStudent"/>
    </HBox>

    <!-- A TableView to display the data. VBox.vgrow makes it expand -->
    <TableView fx:id="studentTable" VBox.vgrow="ALWAYS">
        <!-- Define the columns -->
        <columns>
            <TableColumn fx:id="colReg" text="Reg Number" prefWidth="120"/>
            <TableColumn fx:id="colFirst" text="First Name" prefWidth="120"/>
            <TableColumn fx:id="colLast" text="Last Name" prefWidth="120"/>
        </columns>
    </TableView>

    <!-- A status label to show feedback to the user -->
    <Label fx:id="statusLabel" text="Ready" textFill="blue"/>
</VBox>
```

---

## Phase 7: The Controller (LO2 & LO4 — Event Handling)

**Step 1:** Create `StudentController.java`.

*This is where the events are handled. Notice how we use Tasks to keep the UI responsive.*

```java
package com.university;

import javafx.collections.FXCollections;  // Utility for lists
import javafx.collections.ObservableList; // Observable list interface
import javafx.concurrent.Task;            // The Task class for background threads
import javafx.fxml.FXML;                  // The FXML annotation
import javafx.scene.control.*;            // Imports all UI controls (Button, Label, TextField, TableView)

import java.sql.Connection;               // Connection interface
import java.sql.PreparedStatement;        // PreparedStatement for SQL

public class StudentController {

    // The @FXML annotation connects these variables to the fx:id in the FXML file
    @FXML private TextField regField;                  // The reg number input field
    @FXML private TextField firstNameField;            // The first name input field
    @FXML private TextField lastNameField;             // The last name input field
    @FXML private TableView<Student> studentTable;     // The table displaying students
    @FXML private TableColumn<Student, String> colReg;   // Table column for Reg Number
    @FXML private TableColumn<Student, String> colFirst; // Table column for First Name
    @FXML private TableColumn<Student, String> colLast;  // Table column for Last Name
    @FXML private Label statusLabel;                   // The status message label
    @FXML private Button saveButton;                   // The save button

    // This list holds the data that the TableView displays
    private ObservableList<Student> studentList = FXCollections.observableArrayList();

    // The initialize() method is automatically called when the FXML loads
    @FXML
    public void initialize() {
        // 1. Connect the TableColumns to the Student properties (Week 8 skill)
        colReg.setCellValueFactory(cellData -> cellData.getValue().regNumberProperty());
        colFirst.setCellValueFactory(cellData -> cellData.getValue().firstNameProperty());
        colLast.setCellValueFactory(cellData -> cellData.getValue().lastNameProperty());

        // 2. Tell the TableView to use our studentList
        studentTable.setItems(studentList);

        // 3. Disable the Save button if the text fields are empty (Week 8 Binding)
        saveButton.disableProperty().bind(
            regField.textProperty().isEmpty()               // If reg field is empty
                .or(firstNameField.textProperty().isEmpty()) // OR first name is empty
                .or(lastNameField.textProperty().isEmpty())  // OR last name is empty
        );

        // 4. Load the initial data from the database
        loadStudents();
    }

    // This method is triggered when the user clicks "Save Student"
    @FXML
    private void handleSaveStudent() {
        // Get the text the user typed into the fields
        String reg = regField.getText();
        String fName = firstNameField.getText();
        String lName = lastNameField.getText();

        // Create a Background Task to save the data (Producer-Consumer Pattern)
        Task<Void> saveTask = new Task<>() {
            @Override
            protected Void call() throws Exception {
                // The SQL query to insert a new student
                String sql = "INSERT INTO students (registration_number, first_name, last_name, email) VALUES (?, ?, ?, ?)";

                // Connect and execute
                try (Connection conn = DatabaseUtil.getConnection();
                     PreparedStatement stmt = conn.prepareStatement(sql)) {
                    stmt.setString(1, reg);                  // Replace 1st ? with reg
                    stmt.setString(2, fName);                // Replace 2nd ? with first name
                    stmt.setString(3, lName);                // Replace 3rd ? with last name
                    stmt.setString(4, reg + "@university.edu"); // Generate a fake email
                    stmt.executeUpdate();                    // Execute the insert
                }
                return null;
            }
        };

        // When the background task succeeds, update the UI
        saveTask.setOnSucceeded(e -> {
            statusLabel.setText("Student saved successfully!"); // Update label
            regField.clear();
            firstNameField.clear();
            lastNameField.clear(); // Clear fields
            loadStudents();        // Refresh the table to show the new student
        });

        // Start the task on a background thread
        new Thread(saveTask).start();
    }

    // Method to load students from the database
    private void loadStudents() {
        // Create our custom background task
        LoadStudentsTask task = new LoadStudentsTask();

        // When the task finishes, update the UI
        task.setOnSucceeded(e -> {
            // Get the list returned by the task and put it in our TableView
            studentList.setAll(task.getValue());
            statusLabel.setText("Loaded " + studentList.size() + " students from database.");
        });

        // Start the task on a new background thread
        new Thread(task).start();
    }
}
```

---

## Phase 8: The Main Application (LO3 — Scheduled Tasks)

**Step 1:** Create `App.java`.

*Let's add the Scheduler (LO3) so the app automatically updates its status every 5 seconds.*

```java
package com.university;

import javafx.application.Application; // The core JavaFX Application class
import javafx.application.Platform;    // Platform class for UI thread updates
import javafx.fxml.FXMLLoader;         // For loading the FXML
import javafx.scene.Parent;            // The root node of the scene
import javafx.scene.Scene;             // The scene container
import javafx.stage.Stage;             // The window

import java.util.concurrent.Executors;                // For creating the scheduler
import java.util.concurrent.ScheduledExecutorService; // The scheduler interface
import java.util.concurrent.TimeUnit;                 // Time units for scheduling

public class App extends Application {

    @Override
    public void start(Stage primaryStage) throws Exception {
        // 1. Load the FXML file
        Parent root = FXMLLoader.load(getClass().getResource("MainView.fxml")); // We will create this next

        // 2. Set up the Scene and Stage
        primaryStage.setTitle("University Management System");
        primaryStage.setScene(new Scene(root, 800, 600));
        primaryStage.show();

        // 3. LO3: Schedule a background task to run every 5 seconds
        // Create a scheduler with a pool of 1 thread
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);

        // Define a task that runs automatically
        Runnable heartbeat = () -> {
            // Print to the console every 5 seconds (simulating a background check)
            System.out.println("System Heartbeat: Checking for updates at " + new java.util.Date());

            // If you wanted to update the UI, you would use Platform.runLater()
            // Platform.runLater(() -> statusLabel.setText("Heartbeat check..."));
        };

        // Schedule the task: run after 0 seconds, then every 5 seconds
        scheduler.scheduleAtFixedRate(heartbeat, 0, 5, TimeUnit.SECONDS);
    }

    public static void main(String[] args) {
        launch(args); // Launch the application
    }
}
```

---

## Phase 9: The Main Navigation View (Tying it together)

**Step 1:** Create `MainView.fxml` inside `src/main/resources/com/university/`.

*This is the shell that holds the navigation sidebar and the main content area.*

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.scene.layout.*?>
<?import javafx.scene.control.*?>

<!-- BorderPane divides the window into Top, Left, Right, Center, Bottom -->
<BorderPane xmlns="http://javafx.com/javafx/17"
            xmlns:fx="http://javafx.com/fxml/1"
            fx:controller="com.university.MainController">

    <!-- LEFT: The Navigation Sidebar -->
    <left>
        <VBox spacing="10" style="-fx-padding: 20; -fx-background-color: #2c3e50; -fx-pref-width: 150px;">
            <!-- Buttons that trigger view changes. onAction links to MainController -->
            <Button text="Dashboard" onAction="#showDashboard" maxWidth="Infinity"
                    style="-fx-background-color: #34495e; -fx-text-fill: white;"/>
            <Button text="Students" onAction="#showStudents" maxWidth="Infinity"
                    style="-fx-background-color: #34495e; -fx-text-fill: white;"/>
        </VBox>
    </left>

    <!-- CENTER: The Content Area where views are loaded -->
    <center>
        <!-- StackPane holds the currently active view. fx:id links it to MainController -->
        <StackPane fx:id="centerPane" style="-fx-padding: 20;"/>
    </center>
</BorderPane>
```

**Step 2:** Create `MainController.java`.

```java
package com.university;

import javafx.fxml.FXML;               // FXML annotation
import javafx.fxml.FXMLLoader;         // Loads FXML files
import javafx.scene.Parent;            // Root node
import javafx.scene.control.Label;     // Label control
import javafx.scene.layout.StackPane;  // StackPane layout

import java.io.IOException;            // For IO errors

public class MainController {

    // This connects to the StackPane in MainView.fxml
    @FXML private StackPane centerPane;

    // Triggered when the Dashboard button is clicked
    @FXML
    private void showDashboard() {
        // Create a simple label and set it as the center content
        centerPane.getChildren().setAll(new Label("Welcome to the University Dashboard!"));
    }

    // Triggered when the Students button is clicked
    @FXML
    private void showStudents() {
        try {
            // Load the StudentView.fxml file
            Parent studentView = FXMLLoader.load(getClass().getResource("StudentView.fxml"));
            // Replace the center content with the StudentView
            centerPane.getChildren().setAll(studentView);
        } catch (IOException e) {
            // Print an error if the file isn't found
            e.printStackTrace();
        }
    }
}
```

---

## Phase 10: Run and Test!

1. Run `App.java`.
2. You will see a dark sidebar on the left.
3. Click **"Students"**.
4. The `StudentView` will load in the center. The table will be empty.
5. Type a registration number, first name, and last name.
6. Notice the **"Save Student"** button is disabled until all fields are filled! (Week 8 Binding).
7. Click **"Save Student"**.
8. The background task inserts the data into MySQL, updates the status label, clears the fields, and refreshes the table automatically. **The UI never freezes!** (Week 9/10 Producer-Consumer).
9. Look at your console. Every 5 seconds, you will see **"System Heartbeat..."** (Week 10 Scheduled Tasks).

**Congratulations! You have built a fully functional, database-driven, event-driven JavaFX application!**

---

**Original Author:** Michael Mugambi  
**Repository:** [event-programing-activities](https://github.com/mikeskiii-bot/event-programing-activities.git)
