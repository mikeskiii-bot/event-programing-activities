# Week 6 Self-Paced Guide: Introduction to Modern JavaFX

**Original Author:** Michael Mugambi  
**Complete Student Handbook — No Instructor Required**

---

## How to Use This Handbook

This guide is designed so that you can complete Week 6 **entirely on your own**. Every activity has:

- Clear purpose and real-world connection
- Step-by-step instructions
- Exact code to type
- Expected output (so you know if it worked)
- Self-check questions with answers
- Troubleshooting tips

**Estimated time:** 8–10 hours (spread over multiple sessions)  
**Working directory:** `C:\Users\HomePC\Desktop\event programming\week06-javafx\`  
**GitHub Repository:** `https://github.com/mikeskiii-bot/event-programing-activities.git`

**Tools you will use:**

- **VS Code** — for coding
- **Scene Builder** — for drag-and-drop FXML design
- **GitHub** — for pushing your work

---

## Learning Outcomes for Week 6

By the end of this guide, you will be able to:

1. **Create** a basic JavaFX application with a window and UI components
2. **Design** UI layouts using both programmatic and FXML approaches
3. **Explain** the JavaFX architecture and threading model
4. **Build** a functional JavaFX application with proper structure

**Tick each box as you complete it:**

- [ ] Outcome 1
- [ ] Outcome 2
- [ ] Outcome 3
- [ ] Outcome 4

---

## Why JavaFX? Real-World Applications

Before we start coding, understand where JavaFX is used in the real world:

| Real-World System | How JavaFX Is Used |
| :--- | :--- |
| **Automotive Dashboards** | Modern, hardware-accelerated UI for car infotainment systems |
| **Medical Devices** | Highly visual interfaces for MRI, ultrasound, and patient monitors |
| **Enterprise Trading Desks** | High-performance charts and real-time data visualization |
| **IoT Control Panels** | Rich dashboards for managing smart homes and factories |
| **NASA / Aerospace** | Ground control interfaces requiring smooth animations and media integration |

**Why learn JavaFX?**

1. **It's the future of Java GUIs** — JavaFX is actively developed, while Swing is in maintenance mode.
2. **Hardware Acceleration** — JavaFX uses the GPU (graphics card), making animations and video run smoothly.
3. **CSS Styling** — You can style JavaFX applications using CSS, just like websites!
4. **FXML & Scene Builder** — Allows you to build UIs visually without writing layout code.

---

## Setup: Prepare Your Environment

Because JavaFX was removed from the standard JDK in Java 11, we need to set it up properly. The easiest way in VS Code is to use **Maven**.

### Step 0.1: Install Scene Builder

1. Go to https://gluonhq.com/products/scene-builder/
2. Download the installer for your OS (Windows/macOS/Linux).
3. Run the installer and complete the setup.

### Step 0.2: Create Your Maven Project in VS Code

1. Open VS Code.
2. Press `Ctrl + Shift + P` to open the Command Palette.
3. Type **Java: Create Java Project** and select it.
4. Select **Maven**.
5. Select **javafx** (or if not available, select **No archetype**).
6. Name it `week06-javafx` and choose the location:  
   `C:\Users\HomePC\Desktop\event programming\week06-javafx`

### Step 0.3: Configure `pom.xml`

Open the `pom.xml` file that was generated. Replace its contents with this code to ensure JavaFX works correctly:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>week06-javafx</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-controls</artifactId>
            <version>21</version>
        </dependency>
        <dependency>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-fxml</artifactId>
            <version>21</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.openjfx</groupId>
                <artifactId>javafx-maven-plugin</artifactId>
                <version>0.0.8</version>
                <configuration>
                    <mainClass>com.example.App</mainClass>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Activity 1: Your First JavaFX Window (Programmatic)

**Purpose:** Create a JavaFX application entirely in code to understand the core architecture (Stage, Scene, Node).  
**Learning Outcome addressed:** #1, #3  
**Time:** 45 minutes

> **Real-World Application:** Every JavaFX application, from a simple calculator to a complex trading dashboard, starts with this exact architecture. Understanding Stage, Scene, and Node is like understanding the foundation of a building.

### Step 1.1: Understand the JavaFX Hierarchy

```mermaid
flowchart TD
    Stage["Stage (Top-Level Window)"] --> Scene["Scene (Visual Content)"]
    Scene --> Root["Root Node (Layout Pane, e.g. VBox)"]
    Root --> Node1["Node (e.g. Label)"]
    Root --> Node2["Node (e.g. Button)"]
```

- **Stage:** The top-level window (has the title bar and minimize/maximize buttons).
- **Scene:** Holds all the visual content (the "play" being performed on the stage).
- **Node:** Any individual UI component (button, label, layout).

### Step 1.2: Write the Code

1. In VS Code, look at your folder structure: `src/main/java/com/example`.
2. Open the `App.java` file.
3. Replace the code with the following:

```java
package com.example;

import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public class App extends Application {

    @Override
    public void start(Stage primaryStage) {
        // 1. Create Nodes (Components)
        Label titleLabel = new Label("My First JavaFX App");
        Button clickButton = new Button("Click Me!");

        // Add an action to the button
        clickButton.setOnAction(e -> {
            titleLabel.setText("Button was clicked!");
            System.out.println("Button clicked on: " + Thread.currentThread().getName());
        });

        // 2. Create a Layout Pane and add Nodes to it
        VBox root = new VBox(15); // 15 is the spacing between elements
        root.getChildren().addAll(titleLabel, clickButton);

        // Center the elements
        root.setStyle("-fx-alignment: center; -fx-padding: 20px; -fx-background-color: #f0f0f0;");

        // 3. Create a Scene and attach the root layout
        Scene scene = new Scene(root, 400, 300);

        // 4. Set the Scene on the Stage (Window)
        primaryStage.setTitle("JavaFX Programmatic App");
        primaryStage.setScene(scene);

        // 5. Show the Window
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

### Step 1.3: Compile and Run

In the VS Code terminal, run:

```powershell
mvn clean javafx:run
```

**Expected Output:**

A window will pop up with a label `"My First JavaFX App"` and a `"Click Me!"` button. Click the button. The label text changes, and the terminal prints:

```text
Button clicked on: JavaFX Application Thread
```

*(Notice the thread name! This is the JavaFX equivalent of the Swing EDT. All UI updates must happen on this thread.)*

### Step 1.4: Self-Check Questions

**Q1: What is the difference between a Stage and a Scene?**  
`Stage` is the physical window (with the title bar). `Scene` is the content inside the window. A `Stage` can only show one `Scene` at a time, but you can swap `Scene`s.

**Q2: What is the name of the JavaFX main thread?**  
`JavaFX Application Thread`. Just like the EDT in Swing, all UI updates must be done on this thread.

---

## Activity 2: JavaFX Layouts (Programmatic)

**Purpose:** Learn to arrange UI components using JavaFX layout panes.  
**Learning Outcome addressed:** #1, #2  
**Time:** 45 minutes

> **Real-World Application:** Professional apps need pixel-perfect organization. JavaFX layout panes are more powerful than Swing's layout managers because they support automatic resizing, spacing, and alignment out of the box.

### Step 2.1: Create the Layouts Demo

Create a new file: `src/main/java/com/example/LayoutDemo.java`.

```java
package com.example;

import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.*;
import javafx.stage.Stage;

public class LayoutDemo extends Application {

    @Override
    public void start(Stage primaryStage) {
        // ---- 1. TOP: HBox (Horizontal Layout) ----
        HBox topBar = new HBox(10); // 10px spacing
        topBar.setPadding(new Insets(10));
        topBar.setStyle("-fx-background-color: #333;");
        topBar.setAlignment(Pos.CENTER);

        Label title = new Label("App Header");
        title.setStyle("-fx-text-fill: white; -fx-font-size: 16px; -fx-font-weight: bold;");
        topBar.getChildren().add(title);

        // ---- 2. LEFT: VBox (Vertical Layout) ----
        VBox sidebar = new VBox(10);
        sidebar.setPadding(new Insets(10));
        sidebar.setStyle("-fx-background-color: #ddd;");
        sidebar.setPrefWidth(150);

        sidebar.getChildren().addAll(
            new Button("Home"),
            new Button("Profile"),
            new Button("Settings")
        );

        // ---- 3. CENTER: GridPane (Grid Layout) ----
        GridPane grid = new GridPane();
        grid.setPadding(new Insets(20));
        grid.setHgap(10);
        grid.setVgap(10);
        grid.setStyle("-fx-alignment: center;");

        for (int row = 0; row < 3; row++) {
            for (int col = 0; col < 3; col++) {
                Button btn = new Button("Btn " + (row * 3 + col + 1));
                btn.setPrefSize(80, 40);
                grid.add(btn, col, row);
            }
        }

        // ---- 4. ASSEMBLE WITH BORDERPANE ----
        BorderPane root = new BorderPane();
        root.setTop(topBar);
        root.setLeft(sidebar);
        root.setCenter(grid);

        Scene scene = new Scene(root, 700, 500);
        primaryStage.setTitle("JavaFX Layouts Demo");
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

**Run it:**

```powershell
mvn clean javafx:run -Djavafx.mainClass=com.example.LayoutDemo
```

*(Note: If the above command doesn't work, temporarily change your `pom.xml` `<mainClass>` to `com.example.LayoutDemo` and run `mvn clean javafx:run`.)*

---

## Activity 3: Scene Builder and FXML

**Purpose:** Learn to design JavaFX UIs visually using Scene Builder, separating the UI design from the Java logic.  
**Learning Outcome addressed:** #2, #4  
**Time:** 60 minutes

> **Real-World Application:** In enterprise teams, UI designers use Scene Builder to create the layout, while Java developers write the logic. FXML is the bridge that connects them. This workflow is used by companies like Gluon, Oracle, and thousands of others.

### Step 3.1: Create the FXML File

1. In VS Code, go to `src/main/resources`.
2. Create a new folder named `com/example` (if it doesn't exist).
3. Inside that folder, create a new file called `login.fxml`.

### Step 3.2: Design in Scene Builder

1. Open **Scene Builder**.
2. Click **File → Open** and select your `login.fxml` file.
3. You will see a blank canvas.
4. Drag a **VBox** from the Library panel (left) onto the canvas. (This is your root container).
5. In the **Properties** panel (right), set:
   - **Spacing:** `15`
   - **Alignment:** `CENTER`
   - **Padding:** `20` (top, right, bottom, left)
6. Drag a **Label** into the VBox. Set **Text:** `Login`.
7. Drag a **TextField** into the VBox. Set **Prompt Text:** `Username` and **fx:id:** `usernameField`.
8. Drag a **PasswordField** into the VBox. Set **Prompt Text:** `Password` and **fx:id:** `passwordField`.
9. Drag a **Button** into the VBox. Set **Text:** `Login` and **fx:id:** `loginButton`.
10. Save (`Ctrl + S`).

### Step 3.3: View the Generated FXML

Go back to VS Code and open `login.fxml`. You will see the XML code that Scene Builder generated:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.geometry.Insets?>
<?import javafx.scene.control.*?>
<?import javafx.scene.layout.*?>

<VBox alignment="CENTER" spacing="15.0"
      xmlns="http://javafx.com/javafx/17"
      xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="com.example.LoginController">
    <padding>
        <Insets bottom="20.0" left="20.0" right="20.0" top="20.0" />
    </padding>
    <children>
        <Label text="Login" style="-fx-font-size: 20px; -fx-font-weight: bold;"/>
        <TextField fx:id="usernameField" promptText="Username" />
        <PasswordField fx:id="passwordField" promptText="Password" />
        <Button fx:id="loginButton" text="Login" />
    </children>
</VBox>
```

**Notice the `fx:controller="com.example.LoginController"` line!** Scene Builder added this when you set the Controller in the Document panel. We'll create that file next.

---

## Activity 4: Wiring FXML with a Controller

**Purpose:** Connect the visual FXML file to Java code to make the UI interactive.  
**Learning Outcome addressed:** #4  
**Time:** 45 minutes

> **Real-World Application:** MVC (Model-View-Controller) is the standard architecture for enterprise applications. The FXML is the View, and the Controller is where all the button clicks and data validation happen.

### Step 4.1: Create the Controller Class

Create `src/main/java/com/example/LoginController.java`:

```java
package com.example;

import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.control.PasswordField;
import javafx.scene.control.TextField;

public class LoginController {

    // The @FXML annotation injects the UI component from the FXML file
    @FXML private TextField usernameField;
    @FXML private PasswordField passwordField;
    @FXML private Button loginButton;

    @FXML
    private void handleLoginButtonAction() {
        String username = usernameField.getText();
        String password = passwordField.getText();

        if (username.isEmpty() || password.isEmpty()) {
            System.out.println("Error: Fields cannot be empty.");
            return;
        }

        System.out.println("Attempting login for: " + username);

        // In a real app, you would check the database here
        if (username.equals("admin") && password.equals("password123")) {
            System.out.println("Login Successful!");
            usernameField.setText("");
            passwordField.setText("");
        } else {
            System.out.println("Login Failed!");
        }
    }
}
```

*(Wait, we need to link the button to the method! We'll do that in Step 4.2.)*

### Step 4.2: Link the Button in Scene Builder

1. Open `login.fxml` in Scene Builder.
2. Select the **Login Button**.
3. In the Code panel (right side), look for **On Action**.
4. Type: `handleLoginButtonAction` and press `Enter`.
5. Save the file.

*(If you look at the FXML code in VS Code, you will see `onAction="#handleLoginButtonAction"` added to the Button.)*

### Step 4.3: Create the Main App Class

Create `src/main/java/com/example/FXMLApp.java`:

```java
package com.example;

import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;

public class FXMLApp extends Application {

    @Override
    public void start(Stage primaryStage) throws Exception {
        // Load the FXML file
        FXMLLoader loader = new FXMLLoader(getClass().getResource("/com/example/login.fxml"));
        Parent root = loader.load();

        // Create the scene
        Scene scene = new Scene(root, 400, 350);
        primaryStage.setTitle("JavaFX Login");
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

### Step 4.4: Run the App

```powershell
mvn clean javafx:run -Djavafx.mainClass=com.example.FXMLApp
```

**Expected Output:**

A polished login window will appear.
1. Try clicking Login with empty fields → prints error to console.
2. Type `"admin"` / `"password123"` → prints `"Login Successful!"` and clears the fields.
3. Type `"user"` / `"pass"` → prints `"Login Failed!"`.

### Step 4.5: Self-Check Questions

**Q1: What does `@FXML` do?**  
It tells JavaFX to inject the component from the FXML file into the Java variable. For example, `@FXML private Button loginButton;` grabs the button with `fx:id="loginButton"`.

**Q2: Why do we use FXML instead of writing everything in Java?**  
Separation of concerns. Designers can edit FXML visually in Scene Builder without touching Java code, and developers can focus on logic. It makes code much cleaner and easier to maintain.

---

## Activity 5: Capstone — A JavaFX Dashboard

**Purpose:** Combine everything you've learned to build a complete, styled JavaFX dashboard.  
**Learning Outcome addressed:** #1, #2, #3, #4  
**Time:** 90 minutes

> **Real-World Application:** This activity simulates building a SaaS (Software as a Service) dashboard. This exact layout (Top Bar, Sidebar, Center content) is used by tools like AWS, Azure, Stripe, and Shopify.

### Step 5.1: Create the App File

Create `src/main/java/com/example/DashboardApp.java`:

```java
package com.example;

import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.*;
import javafx.scene.paint.Color;
import javafx.scene.text.Font;
import javafx.stage.Stage;

public class DashboardApp extends Application {

    @Override
    public void start(Stage primaryStage) {
        // 1. TOP BAR
        HBox topBar = new HBox();
        topBar.setPadding(new Insets(15));
        topBar.setStyle("-fx-background-color: #2c3e50;");
        Label title = new Label("My SaaS Dashboard");
        title.setTextFill(Color.WHITE);
        title.setFont(Font.font("Arial", 20));
        topBar.getChildren().add(title);

        // 2. SIDEBAR
        VBox sidebar = new VBox(10);
        sidebar.setPadding(new Insets(15));
        sidebar.setPrefWidth(200);
        sidebar.setStyle("-fx-background-color: #ecf0f1;");
        sidebar.getChildren().addAll(
            new Button("Overview"),
            new Button("Settings"),
            new Button("Logout")
        );

        // 3. CENTER CONTENT
        VBox centerContent = new VBox(20);
        centerContent.setPadding(new Insets(30));

        Label welcome = new Label("Welcome back, User!");
        welcome.setFont(Font.font("Arial", 24));

        HBox cards = new HBox(20);
        cards.getChildren().addAll(
            createCard("Revenue", "$12,450", "#e74c3c"),
            createCard("Users", "1,204", "#3498db"),
            createCard("Orders", "342", "#2ecc71")
        );

        centerContent.getChildren().addAll(welcome, cards);

        // 4. ASSEMBLE
        BorderPane root = new BorderPane();
        root.setTop(topBar);
        root.setLeft(sidebar);
        root.setCenter(centerContent);

        Scene scene = new Scene(root, 800, 600);
        primaryStage.setTitle("Dashboard");
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    private VBox createCard(String title, String value, String color) {
        VBox card = new VBox(10);
        card.setPadding(new Insets(20));
        card.setPrefWidth(180);
        card.setStyle("-fx-background-color: " + color + "; -fx-background-radius: 10;");

        Label titleLbl = new Label(title);
        titleLbl.setTextFill(Color.WHITE);

        Label valueLbl = new Label(value);
        valueLbl.setTextFill(Color.WHITE);
        valueLbl.setFont(Font.font("Arial", 28));

        card.getChildren().addAll(titleLbl, valueLbl);
        return card;
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

### Step 5.2: Run and Style

Run the app:

```powershell
mvn clean javafx:run -Djavafx.mainClass=com.example.DashboardApp
```

**Expected Output:**  
A professional-looking dashboard with a dark top bar, a light sidebar, and three colored statistical cards in the center.

---

## Push Your Work to GitHub

### Step 1: Open the Terminal in VS Code

Make sure you are in the project root:

```powershell
cd "C:\Users\HomePC\Desktop\event programming"
```

### Step 2: Check What Changed

```powershell
git status
```

*(You should see your new `week06-javafx` folder with your Maven project inside.)*

### Step 3: Add a `.gitignore` Entry for Maven

Open your `.gitignore` file and add:

```gitignore
# Maven output
week06-javafx/target/
```

### Step 4: Stage, Commit, and Push

```powershell
git add .
git commit -m "Complete Week 6: Introduction to Modern JavaFX
- Activity 1: Programmatic JavaFX Hello World
- Activity 2: JavaFX Layouts (VBox, HBox, GridPane, BorderPane)
- Activity 3: Visual UI design with Scene Builder and FXML
- Activity 4: FXML Controller with @FXML injection and event handling
- Activity 5: Capstone SaaS Dashboard"
git push origin main
```

---

## Final Self-Assessment

**Learning Outcome 1: Create a basic JavaFX application**
- [ ] I can create a `Stage`, `Scene`, and Root `Node` from memory.
- [ ] I can run the app using `mvn javafx:run`.

**Learning Outcome 2: Design UI layouts (Programmatic & FXML)**
- [ ] I understand the difference between `VBox`, `HBox`, and `BorderPane`.
- [ ] I can open Scene Builder, drag components, and save an FXML file.

**Learning Outcome 3: JavaFX Architecture & Threading**
- [ ] I know the JavaFX UI thread is called the `"JavaFX Application Thread"`.
- [ ] I understand why long operations must not block this thread.

**Learning Outcome 4: Build a functional application**
- [ ] I successfully wired a button in FXML to a method in a Controller using `onAction`.
- [ ] I successfully completed the Capstone Dashboard.

**If you can check all of these — you have fully achieved the Week 6 learning outcomes!**

---

**Original Author:** Michael Mugambi  
**Repository:** [event-programing-activities](https://github.com/mikeskiii-bot/event-programing-activities.git)
