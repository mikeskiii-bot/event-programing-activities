# Week 1: Self-Paced Practical Activities for Event-Driven Programming

**Original Author:** Michael Mugambi  
**Estimated Total Time:** 2–3 hours (can be split across multiple sessions)

---

## How to Use This Guide

Work through each activity in order. Each activity builds on the previous one. You should complete all activities without instructor assistance. The activities are designed to be hands-on and practical.

## What You Will Achieve By The End

1. Define the fundamental components of an event-driven system (Event, Source, Listener, Handler).
2. Compare and contrast procedural, functional, and event-driven programming paradigms.
3. Explain the role of the event loop and event queue in an event-driven system.
4. Identify real-world event-driven systems and their key components.

---

## Activity 1: "Spot the Components" — Real-World EDP Scavenger Hunt

- **Duration:** 40 minutes
- **Learning Outcomes Addressed:** #1, #4

### Purpose

Learn to identify event sources, events, listeners, and handlers in everyday systems.

### Instructions

#### Step 1: Watch These Videos (15 minutes)

Watch each video and pay attention to the interactions:

1. **ATM Machine Operation** (Search YouTube: `"ATM machine transaction process"`)
2. **Microwave Oven Use** (Search YouTube: `"how to use microwave oven"`)
3. **Traffic Light System** (Search YouTube: `"traffic light operation animation"`)
4. **Video Game Gameplay** (Search YouTube: `"simple video game gameplay no commentary"`)
5. **Elevator Operation** (Search YouTube: `"how elevator works animation"`)

#### Step 2: Complete This Table (15 minutes)

For each system you watched, fill in the table below. Write your answers in a text file or notebook.

| System | Event Source | Event | Listener | Handler/Action |
| :--- | :--- | :--- | :--- | :--- |
| **ATM Machine Operation** | | | | |
| **Microwave Oven Use** | | | | |
| **Traffic Light System** | | | | |
| **Video Game Gameplay** | | | | |
| **Elevator Operation** | | | | |

**Example completed rows:**

| System | Event Source | Event | Listener | Handler/Action |
| :--- | :--- | :--- | :--- | :--- |
| **ATM Machine Operation** | Keypad button | Button pressed | ATM software | Verify PIN |
| **ATM Machine Operation** | Card slot | Card inserted | Card reader | Read card data |
| **ATM Machine Operation** | Cash dispenser | Cash taken | Sensor | End transaction |

#### Step 3: Find Three More Systems (10 minutes)

Think of three more event-driven systems in your daily life. Add them to your table.

**Ideas:**

- Smartphone touchscreen
- Netflix/YouTube interface
- Online shopping website
- Car dashboard
- Smart TV remote
- Security alarm system
- Self-checkout at supermarket

#### Step 4: Self-Check

Answer these questions in your notes:

1. What is the difference between an event source and an event listener?
2. Can one event source have multiple listeners? Give an example.
3. Can one listener handle events from multiple sources? Give an example.

### Deliverable

A completed table with at least 8 systems analyzed, showing Event Source, Event, Listener, and Handler for each.

---

## Activity 2: "Build the Event Loop" — Physical Simulation

- **Duration:** 30 minutes
- **Learning Outcome Addressed:** #3

### Purpose

Understand how the event loop and event queue work by physically simulating them.

### Instructions

#### Step 1: Gather Materials (5 minutes)

Collect these items:

- 20 small pieces of paper (or sticky notes)
- Pen or pencil
- A flat surface (table or floor)

#### Step 2: Set Up Your Simulation Space (5 minutes)

Arrange your space into three areas from left to right:

```mermaid
flowchart LR
    A["Event Sources Area (Left)"] --> B["Event Queue Area (Center)"] --> C["Event Loop Area (Right)"]
```

#### Step 3: Create Event Cards (5 minutes)

Write these events on your paper pieces (one per paper):

- Card 1: `"Button A Clicked"`
- Card 2: `"Button B Clicked"`
- Card 3: `"Text Field Updated: 'Hello'"`
- Card 4: `"Timer Fired"`
- Card 5: `"Window Resized"`
- Card 6: `"Checkbox Selected"`
- Card 7: `"Menu Item Clicked"`
- Card 8: `"Key Pressed: 'A'"`
- Card 9: `"Mouse Moved"`
- Card 10: `"Button A Clicked"`

#### Step 4: Simulate the Event Loop (15 minutes)

Follow these steps **EXACTLY** in order:

**Round 1: Simple Processing**

1. Place all 10 cards face-down in a stack on the left (Event Sources area).
2. Move the top card to the right (Event Queue area).
3. Read the card aloud.
4. Say what handler would process it, then move it to the right again (Event Loop area).
5. Repeat until all cards are processed.

**Example:**

- Action: Pick up Card 1
- Say: `"Card 1: Button A Clicked"`
- Say: `"Handler: Button A's ActionListener"`
- Say: `"Action: Display message 'Button A clicked'"`
- Move card to Event Loop area
- Repeat for Card 2, 3, 4...

**Round 2: Multiple Events at Once**

1. Place 5 cards face-up in a row (Event Queue).
2. Process them one by one from LEFT to RIGHT.
3. Say aloud: `"Processing first event in queue..."`

**Round 3: Simulating a Blocked Event Loop**

1. Place 5 cards in the queue.
2. Pick up the first card.
3. Say: `"This handler takes 30 seconds to complete"`
4. Slowly count to 10 while holding the card.
5. Notice: The other cards are **WAITING**.
6. After counting, process the card and move to the next.

**Answer these questions:**

1. What happened to the other events while you were "stuck" on the slow handler?
2. What would a user see if this happened in a real application?
3. How could this problem be fixed?

#### Step 5: Write Your Reflection (5 minutes)

Write a paragraph (5–7 sentences) explaining:

- What the event queue does
- What the event loop does
- Why the event loop should never be blocked

### Deliverable

A written reflection paragraph explaining the event loop, event queue, and why blocking is bad.

---

## Activity 3: "Procedural vs. Event-Driven" — Side-by-Side Coding

- **Duration:** 90 minutes
- **Learning Outcome Addressed:** #2

### Purpose

Experience the difference between procedural and event-driven programming by writing both.

### Instructions

#### Step 1: Create Your Project Folder (5 minutes)

Create a folder called `Week1_EDP` on your computer. Inside, create two subfolders:

- `procedural`
- `eventdriven`

#### Step 2: Write the Procedural Calculator (25 minutes)

Create a file called `ProceduralCalculator.java` in the `procedural` folder. Copy and paste this code:

```java
import java.util.Scanner;

public class ProceduralCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.println("=== Procedural Calculator ===");
        System.out.println();

        // Step 1: Get first number
        System.out.print("Enter first number: ");
        double num1 = scanner.nextDouble();

        // Step 2: Get operator
        System.out.print("Enter operator (+, -, *, /): ");
        String operator = scanner.next();

        // Step 3: Get second number
        System.out.print("Enter second number: ");
        double num2 = scanner.nextDouble();

        // Step 4: Calculate
        double result = 0;
        switch (operator) {
            case "+":
                result = num1 + num2;
                break;
            case "-":
                result = num1 - num2;
                break;
            case "*":
                result = num1 * num2;
                break;
            case "/":
                if (num2 != 0) {
                    result = num1 / num2;
                } else {
                    System.out.println("Error: Cannot divide by zero");
                    scanner.close();
                    return;
                }
                break;
            default:
                System.out.println("Invalid operator");
                scanner.close();
                return;
        }

        // Step 5: Display result
        System.out.println();
        System.out.println("Result: " + num1 + " " + operator + " " + num2 + " = " + result);

        scanner.close();
    }
}
```

**Compile and run this program.**

**Answer these questions in your notes:**

1. What is the exact order of steps in this program?
2. What happens if the user enters the wrong input at step 2?
3. Can the user calculate again without restarting the program?
4. Who controls the flow of this program — the user or the program?

#### Step 3: Write the Event-Driven Calculator (40 minutes)

Create a file called `EventDrivenCalculator.java` in the `eventdriven` folder. Copy and paste this code:

```java
import javax.swing.*;
import java.awt.*;

public class EventDrivenCalculator extends JFrame {

    private JTextField display;
    private double firstOperand = 0;
    private String operator = "";
    private boolean startNewNumber = true;

    public EventDrivenCalculator() {
        // Window setup
        setTitle("Event-Driven Calculator");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Display field
        display = new JTextField("0");
        display.setHorizontalAlignment(JTextField.RIGHT);
        display.setEditable(false);
        display.setFont(new Font("Arial", Font.BOLD, 28));
        display.setBackground(Color.WHITE);
        add(display, BorderLayout.NORTH);

        // Button panel
        JPanel buttonPanel = new JPanel(new GridLayout(4, 4, 5, 5));
        buttonPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

        // Row 1: 7, 8, 9, /
        buttonPanel.add(createNumberButton("7"));
        buttonPanel.add(createNumberButton("8"));
        buttonPanel.add(createNumberButton("9"));
        buttonPanel.add(createOperatorButton("/"));

        // Row 2: 4, 5, 6, *
        buttonPanel.add(createNumberButton("4"));
        buttonPanel.add(createNumberButton("5"));
        buttonPanel.add(createNumberButton("6"));
        buttonPanel.add(createOperatorButton("*"));

        // Row 3: 1, 2, 3, -
        buttonPanel.add(createNumberButton("1"));
        buttonPanel.add(createNumberButton("2"));
        buttonPanel.add(createNumberButton("3"));
        buttonPanel.add(createOperatorButton("-"));

        // Row 4: 0, C, =, +
        buttonPanel.add(createNumberButton("0"));
        buttonPanel.add(createClearButton("C"));
        buttonPanel.add(createEqualsButton("="));
        buttonPanel.add(createOperatorButton("+"));

        add(buttonPanel, BorderLayout.CENTER);

        // Window settings
        setSize(350, 450);
        setLocationRelativeTo(null);
    }

    private JButton createNumberButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(new Font("Arial", Font.BOLD, 20));

        // THIS IS THE EVENT HANDLER
        btn.addActionListener(e -> {
            if (startNewNumber) {
                display.setText(text);
                startNewNumber = false;
            } else {
                display.setText(display.getText() + text);
            }
        });

        return btn;
    }

    private JButton createOperatorButton(String op) {
        JButton btn = new JButton(op);
        btn.setFont(new Font("Arial", Font.BOLD, 20));

        // THIS IS THE EVENT HANDLER
        btn.addActionListener(e -> {
            firstOperand = Double.parseDouble(display.getText());
            operator = op;
            startNewNumber = true;
        });

        return btn;
    }

    private JButton createEqualsButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(new Font("Arial", Font.BOLD, 20));
        btn.setBackground(new Color(100, 200, 100));

        // THIS IS THE EVENT HANDLER
        btn.addActionListener(e -> {
            double secondOperand = Double.parseDouble(display.getText());
            double result = 0;

            switch (operator) {
                case "+":
                    result = firstOperand + secondOperand;
                    break;
                case "-":
                    result = firstOperand - secondOperand;
                    break;
                case "*":
                    result = firstOperand * secondOperand;
                    break;
                case "/":
                    if (secondOperand != 0) {
                        result = firstOperand / secondOperand;
                    } else {
                        display.setText("Error");
                        startNewNumber = true;
                        return;
                    }
                    break;
                default:
                    return;
            }

            display.setText(String.valueOf(result));
            startNewNumber = true;
        });

        return btn;
    }

    private JButton createClearButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(new Font("Arial", Font.BOLD, 20));
        btn.setBackground(new Color(255, 150, 150));

        // THIS IS THE EVENT HANDLER
        btn.addActionListener(e -> {
            display.setText("0");
            firstOperand = 0;
            operator = "";
            startNewNumber = true;
        });

        return btn;
    }

    public static void main(String[] args) {
        // ALWAYS start Swing applications on the EDT
        SwingUtilities.invokeLater(() -> {
            new EventDrivenCalculator().setVisible(true);
        });
    }
}
```

**Compile and run this program.**

**Answer these questions in your notes:**

1. Can the user click buttons in any order?
2. What happens if the user makes a mistake?
3. Can the user calculate again without restarting?
4. Who controls the flow — the user or the program?
5. How many event handlers are in this program?

#### Step 4: Complete the Comparison Table (15 minutes)

Fill in this table in your notes:

| ASPECT | PROCEDURAL | EVENT-DRIVEN |
| :--- | :--- | :--- |
| Who controls the flow? | | |
| Can user make mistakes and recover easily? | | |
| Can user interact in any order? | | |
| How many possible execution paths? | | |
| Code organization | | |
| User experience | | |

#### Step 5: Write Your Reflection (5 minutes)

Write a paragraph (5–7 sentences) explaining:

- The main differences between the two approaches
- Which approach you prefer for interactive applications
- Why event-driven programming is better for GUIs

### Deliverable

- Two working calculator programs
- Completed comparison table
- Written reflection paragraph

---

## Activity 4: "Debug the Event Handler" — Code Repair Challenge

- **Duration:** 45 minutes
- **Learning Outcomes Addressed:** #1, #3

### Purpose

Learn to identify and fix common event-driven programming mistakes.

### Instructions

#### Step 1: Create Bug Fix Project (5 minutes)

Create a new folder called `BugFixChallenge`. Create four Java files in it.

#### Step 2: Fix Bug 1 — Blocking the EDT (10 minutes)

Create `Bug1_BlockingEDT.java`:

```java
import javax.swing.*;

public class Bug1_BlockingEDT extends JFrame {

    private JLabel statusLabel;
    private JButton processButton;

    public Bug1_BlockingEDT() {
        setTitle("Bug 1 - Blocking EDT");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new java.awt.FlowLayout());

        statusLabel = new JLabel("Ready");
        processButton = new JButton("Process");

        processButton.addActionListener(e -> {
            // BUG: This blocks the EDT!
            try {
                Thread.sleep(5000);
            } catch (InterruptedException ex) {
                ex.printStackTrace();
            }
            statusLabel.setText("Done!");
        });

        add(statusLabel);
        add(processButton);
        setSize(300, 150);
        setLocationRelativeTo(null);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new Bug1_BlockingEDT().setVisible(true);
        });
    }
}
```

- **Run this program and click "Process".**
- **Observe:** Does the window freeze? Can you move it? Can you click anything?
- **Fix:** Modify the code so the long operation runs in a background thread and the GUI updates on the EDT.
- **Hint:** Use `new Thread(() -> {...}).start()` and `SwingUtilities.invokeLater(() -> {...})`.

#### Step 3: Fix Bug 2 — Missing Listener (10 minutes)

Create `Bug2_MissingListener.java`:

```java
import javax.swing.*;
import java.awt.*;

public class Bug2_MissingListener extends JFrame {

    private JLabel countLabel;
    private JButton incrementButton;
    private int count = 0;

    public Bug2_MissingListener() {
        setTitle("Bug 2 - Missing Listener");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new FlowLayout());

        countLabel = new JLabel("Count: 0");
        countLabel.setFont(new Font("Arial", Font.BOLD, 20));

        incrementButton = new JButton("Increment");

        // BUG: No ActionListener added to the button!
        // The button does nothing when clicked.

        add(countLabel);
        add(incrementButton);
        setSize(300, 150);
        setLocationRelativeTo(null);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new Bug2_MissingListener().setVisible(true);
        });
    }
}
```

- **Run this program and click "Increment".**
- **Observe:** Does the count change? Why not?
- **Fix:** Add an `ActionListener` to the increment button so it increments the count and updates the label.

#### Step 4: Fix Bug 3 — Wrong Thread (10 minutes)

Create `Bug3_WrongThread.java`:

```java
import javax.swing.*;
import java.awt.*;
import java.util.Date;

public class Bug3_WrongThread extends JFrame {

    private JLabel timeLabel;
    private JButton startButton;
    private boolean running = false;

    public Bug3_WrongThread() {
        setTitle("Bug 3 - Wrong Thread");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new FlowLayout());

        timeLabel = new JLabel("Time: ");
        timeLabel.setFont(new Font("Arial", Font.BOLD, 16));

        startButton = new JButton("Start Clock");

        startButton.addActionListener(e -> {
            running = true;
            new Thread(() -> {
                while (running) {
                    // BUG: Updating GUI from background thread!
                    timeLabel.setText("Time: " + new Date());
                    try {
                        Thread.sleep(1000);
                    } catch (InterruptedException ex) {
                        ex.printStackTrace();
                    }
                }
            }).start();
        });

        add(timeLabel);
        add(startButton);
        setSize(350, 150);
        setLocationRelativeTo(null);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new Bug3_WrongThread().setVisible(true);
        });
    }
}
```

- **Run this program and click "Start Clock".**
- **Observe:** Does the time update? Does the program behave erratically?
- **Fix:** Update the label on the EDT using `SwingUtilities.invokeLater()`.

#### Step 5: Fix Bug 4 — Memory Leak (10 minutes)

Create `Bug4_MemoryLeak.java`:

```java
import javax.swing.*;
import java.awt.*;
import java.util.ArrayList;
import java.util.List;

public class Bug4_MemoryLeak extends JFrame {

    private List<JButton> createdButtons = new ArrayList<>();
    private JPanel buttonPanel;

    public Bug4_MemoryLeak() {
        setTitle("Bug 4 - Memory Leak");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        buttonPanel = new JPanel(new FlowLayout());

        JButton addButton = new JButton("Add Button");
        addButton.addActionListener(e -> {
            JButton newButton = new JButton("Button " + createdButtons.size());
            createdButtons.add(newButton);
            buttonPanel.add(newButton);
            buttonPanel.revalidate();
            buttonPanel.repaint();
        });

        JButton removeButton = new JButton("Remove All");
        removeButton.addActionListener(e -> {
            // BUG: Buttons are removed from UI but not from the list!
            buttonPanel.removeAll();
            buttonPanel.revalidate();
            buttonPanel.repaint();
            // createdButtons list still holds references!
        });

        JPanel controlPanel = new JPanel();
        controlPanel.add(addButton);
        controlPanel.add(removeButton);

        add(buttonPanel, BorderLayout.CENTER);
        add(controlPanel, BorderLayout.SOUTH);
        setSize(500, 300);
        setLocationRelativeTo(null);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new Bug4_MemoryLeak().setVisible(true);
        });
    }
}
```

- **Run this program. Click "Add Button" several times, then "Remove All".**
- **Observe:** The buttons disappear from the UI, but are they really gone?
- **Fix:** Clear the `createdButtons` list when removing all buttons.

#### Step 6: Document Your Fixes (5 minutes)

Create a file called `BugFixes.md` and document each fix.  
Reference: [Markdown Cheat Sheet](https://www.markdownguide.org/cheat-sheet/)

| Syntax | Meaning |
| :--- | :--- |
| `# Heading` | Creates a large title |
| `**text**` | Makes text bold |
| `- item` | Creates a bullet point |

```markdown
# Bug Fix Documentation

## Bug 1: Blocking the EDT
- **Symptom:** UI freezes when button clicked
- **Cause:** Long operation runs on EDT
- **Fix:** Run operation in background thread, update UI on EDT
- **Code Change:** [Describe what you changed]

## Bug 2: Missing Listener
- **Symptom:** Button click does nothing
- **Cause:** No ActionListener registered
- **Fix:** Added ActionListener to increment button
- **Code Change:** [Describe what you changed]

## Bug 3: Wrong Thread
- **Symptom:** Erratic behavior, potential crashes
- **Cause:** GUI updated from background thread
- **Fix:** Used SwingUtilities.invokeLater() for GUI updates
- **Code Change:** [Describe what you changed]

## Bug 4: Memory Leak
- **Symptom:** Memory usage grows over time
- **Cause:** References kept in list after removal from UI
- **Fix:** Clear the list when removing buttons
- **Code Change:** [Describe what you changed]
```

### Deliverable

- Four fixed Java files
- `BugFixes.md` documentation file

---

## Activity 5: "Design Your Own Event-Driven System"

- **Duration:** 60 minutes
- **Learning Outcomes Addressed:** #1, #2, #3, #4

### Purpose

Apply all Week 1 concepts by designing and prototyping a complete event-driven system.

### Instructions

#### Step 1: Choose Your System (5 minutes)

Select **ONE** of these systems to design:

- [ ] **Smart Home Controller** — Controls lights, thermostat, security
- [ ] **Restaurant Order System** — Manages orders, kitchen, payments
- [ ] **Library Management System** — Handles checkouts, returns, fines
- [ ] **Fitness Tracker** — Monitors steps, heart rate, calories
- [ ] **Parking Garage** — Manages entry, exit, payments, spaces

#### Step 2: Complete the Design Worksheet (20 minutes)

Create a file called `SystemDesign.md` and fill in this template:

```markdown
# Event-Driven System Design

## System Name: [Your Chosen System]

---

## Part 1: Event Sources
List all components that can generate events:
1. [Source 1] - [What events it generates]
2. [Source 2] - [What events it generates]
3. [Source 3] - [What events it generates]
4. [Source 4] - [What events it generates]
5. [Source 5] - [What events it generates]

---

## Part 2: Events
List all possible events in the system:

| Event Name | Source | Description |
| :--- | :--- | :--- |
| [Event 1] | [Source] | [What triggers it] |
| [Event 2] | [Source] | [What triggers it] |
| [Event 3] | [Source] | [What triggers it] |
| [Event 4] | [Source] | [What triggers it] |
| [Event 5] | [Source] | [What triggers it] |

---

## Part 3: Event Handlers
For each event, describe what should happen:

| Event | Handler Action |
| :--- | :--- |
| [Event 1] | [What happens when this event occurs] |
| [Event 2] | [What happens when this event occurs] |
| [Event 3] | [What happens when this event occurs] |
| [Event 4] | [What happens when this event occurs] |
| [Event 5] | [What happens when this event occurs] |

---

## Part 4: Event Flow Diagram
Draw a diagram showing how events flow through the system:
[Draw using ASCII art or describe the flow]

Example:
User Action → Event Source → Event Object → Event Queue → Event Loop → Handler → GUI Update

---

## Part 5: Potential Issues
What could go wrong with this system?
1. [Issue 1] - [How to prevent it]
2. [Issue 2] - [How to prevent it]
3. [Issue 3] - [How to prevent it]
```

#### Step 3: Build a Simple Prototype (30 minutes)

Create a Java Swing application that demonstrates your system.

**Requirements:**

- At least 3 buttons or interactive components
- At least 3 different event handlers
- Clear display of system state
- Proper use of the EDT (use `SwingUtilities.invokeLater()`)

**Example Template (for Smart Home Controller):**

```java
import javax.swing.*;
import java.awt.*;
import java.util.Date;

public class SmartHomePrototype extends JFrame {

    private JLabel statusLabel;
    private JTextArea eventLog;
    private JToggleButton lightsToggle;
    private JToggleButton securityToggle;
    private JButton doorButton;

    public SmartHomePrototype() {
        setTitle("Smart Home Controller");
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(10, 10));

        // Status Panel (NORTH)
        statusLabel = new JLabel("System Ready");
        statusLabel.setFont(new Font("Arial", Font.BOLD, 14));
        statusLabel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
        add(statusLabel, BorderLayout.NORTH);

        // Event Log (CENTER)
        eventLog = new JTextArea(10, 30);
        eventLog.setEditable(false);
        add(new JScrollPane(eventLog), BorderLayout.CENTER);

        // Control Panel (SOUTH)
        JPanel controlPanel = new JPanel(new GridLayout(3, 1, 5, 5));
        controlPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

        // Lights Toggle
        lightsToggle = new JToggleButton("Lights: OFF");
        lightsToggle.addActionListener(e -> {
            if (lightsToggle.isSelected()) {
                lightsToggle.setText("Lights: ON");
                logEvent("Lights turned ON");
                statusLabel.setText("Lights are on");
            } else {
                lightsToggle.setText("Lights: OFF");
                logEvent("Lights turned OFF");
                statusLabel.setText("Lights are off");
            }
        });

        // Security Toggle
        securityToggle = new JToggleButton("Security: OFF");
        securityToggle.addActionListener(e -> {
            if (securityToggle.isSelected()) {
                securityToggle.setText("Security: ARMED");
                logEvent("Security system ARMED");
                statusLabel.setText("Security armed");
            } else {
                securityToggle.setText("Security: OFF");
                logEvent("Security system DISARMED");
                statusLabel.setText("Security disarmed");
            }
        });

        // Door Sensor Button
        doorButton = new JButton("Simulate Door Open");
        doorButton.addActionListener(e -> {
            logEvent("Door sensor triggered");
            if (securityToggle.isSelected()) {
                logEvent("ALARM! Intruder detected!");
                statusLabel.setText("ALARM ACTIVE!");
                // Flash the background
                getContentPane().setBackground(Color.RED);
            } else {
                logEvent("Door opened (no alarm)");
                statusLabel.setText("Door opened");
            }
        });

        controlPanel.add(lightsToggle);
        controlPanel.add(securityToggle);
        controlPanel.add(doorButton);
        add(controlPanel, BorderLayout.SOUTH);

        setSize(450, 400);
        setLocationRelativeTo(null);
    }

    private void logEvent(String event) {
        String timestamp = new Date().toString();
        eventLog.append("[" + timestamp + "] " + event + "\n");
        eventLog.setCaretPosition(eventLog.getDocument().getLength());
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new SmartHomePrototype().setVisible(true);
        });
    }
}
```

**Customize this template for your chosen system.**

### Deliverable

- Completed `SystemDesign.md` file
- Working Java prototype

---

## Activity 6: Final Self-Assessment

- **Duration:** 20 minutes

### Purpose

Verify you have achieved all four learning outcomes.

### Instructions

#### Step 1: Complete This Self-Assessment

Answer each question honestly. If you cannot answer a question, review the relevant activity.

**Learning Outcome 1: Define EDP Components**

1. What is an event? Give two examples.
2. What is an event source? Give two examples.
3. What is an event listener? Give two examples.
4. What is an event handler? Give two examples.
5. Draw a diagram showing how these four components relate to each other.

**Learning Outcome 2: Compare Paradigms**

6. How does procedural programming differ from event-driven programming?
7. What is the main advantage of event-driven programming for GUIs?
8. In which scenario would you choose procedural programming over event-driven?

**Learning Outcome 3: Event Loop and Queue**

9. What is the event loop? What does it do?
10. What is the event queue? How does it work?
11. Why should the event loop never be blocked?
12. What is the EDT in Java Swing?

**Learning Outcome 4: Real-World Examples**

13. List five real-world event-driven systems.
14. For one system, identify all four EDP components.
15. Why are most modern applications event-driven?

#### Step 2: Score Yourself

| Score | Meaning |
| :--- | :--- |
| 13–15 correct | Excellent! You have mastered Week 1 concepts. |
| 10–12 correct | Good! Review the topics you missed. |
| 7–9 correct | Satisfactory. Re-do activities related to missed topics. |
| Below 7 | Need improvement. Review all activities and notes. |

#### Step 3: Create Your Summary

Write a one-page summary of everything you learned in Week 1. Include:

- Key definitions
- Important diagrams
- Code examples you found helpful
- Questions you still have

### Deliverable

- Completed self-assessment
- One-page summary document

---

## Summary of All Deliverables

| Activity | Deliverable | Learning Outcomes |
| :--- | :--- | :--- |
| 1 | Completed EDP Components Table | #1, #4 |
| 2 | Event Loop Reflection Paragraph | #3 |
| 3 | Two Calculator Programs + Comparison Table | #2 |
| 4 | Four Fixed Java Files + `BugFixes.md` | #1, #3 |
| 5 | `SystemDesign.md` + Working Prototype | #1, #2, #3, #4 |
| 6 | Self-Assessment + Summary | All |

---

## Troubleshooting Guide

- **Problem:** JavaFX/Swing not available  
  **Solution:** Ensure you have the JDK installed. Swing comes with the standard JDK.
- **Problem:** Program won't compile  
  **Solution:** Check for typos. Ensure file names match class names exactly.
- **Problem:** GUI freezes  
  **Solution:** Check for long operations on the EDT. Use background threads.
- **Problem:** Button click does nothing  
  **Solution:** Check that you added an `ActionListener` to the button.
- **Problem:** Random crashes  
  **Solution:** Check that all GUI updates happen on the EDT using `SwingUtilities.invokeLater()`.

---

## Resources for Help

1. **Oracle Java Tutorials:** <https://docs.oracle.com/javase/tutorial/uiswing/>
2. **Stack Overflow:** <https://stackoverflow.com/questions/tagged/swing>
3. **YouTube Tutorials:** Search `"Java Swing tutorial for beginners"`
4. **Java Documentation:** <https://docs.oracle.com/en/java/>

---

*End of Week 1 Self-Paced Practical Activities — Original Author: Michael Mugambi*  
**Complete all activities before moving to Week 2: The Observer Pattern. Push your work to GitHub.**

---

## Pushing to GitHub — Complete Instructions

### Why GitHub?

Pushing your work to GitHub is essential because:

| Benefit | Description |
| :--- | :--- |
| **Portfolio** | Shows employers your skills and growth |
| **Backup** | Your work is safe even if your computer fails |
| **Version Control** | Track changes and revert if needed |
| **Collaboration** | Share with classmates and instructors |
| **Documentation** | Your `BugFixes.md` becomes visible proof of learning |
| **Professional Habit** | Developers use Git/GitHub daily |

### What You Need Before Starting

1. **A GitHub Account**
   - Go to <https://github.com>
   - Click **"Sign Up"**
   - Create a free account
   - Verify your email

2. **Git Installed on Your Computer**
   - Download from <https://git-scm.com/downloads>
   - Install with default settings
   - Verify installation by opening terminal/command prompt and typing:

```bash
git --version
```

You should see something like: `git version 2.40.0`

3. **A Code Editor or IDE**
   - VS Code, IntelliJ, Eclipse, or any editor you prefer

### Complete Step-by-Step Instructions

#### Step 1: Create Your GitHub Repository (5 minutes)

**1.1 Log into GitHub**

- Go to <https://github.com>
- Click your profile icon (top right)
- Click **"Your repositories"**
- Click the green **"New"** button

**1.2 Configure Your Repository**

Fill in the form:

| Field | What to Enter |
| :--- | :--- |
| **Repository name** | `event-driven-programming-java` |
| **Description** | `My journey learning Event-Driven Programming in Java - Week 1 Activities` |
| **Visibility** | Select **Public** (so employers can see it) |
| **Initialize this repository** | Check **"Add a README file"** |
| **Add .gitignore** | Select **"Java"** from dropdown |
| **Choose a license** | Select **"MIT License"** (optional) |

Click the green **"Create repository"** button.

**1.3 You Should See Your New Repository**

It will look like this:

```text
https://github.com/YOUR-USERNAME/event-driven-programming-java
```

#### Step 2: Clone the Repository to Your Computer (5 minutes)

**2.1 Open Terminal/Command Prompt**

- **Windows:** Press `Win + R`, type `cmd`, press Enter
- **Mac:** Press `Cmd + Space`, type `terminal`, press Enter
- **Linux:** Press `Ctrl + Alt + T`

**2.2 Navigate to Where You Want the Project**

```bash
cd Documents
```

*(Or wherever you want to store your projects)*

**2.3 Clone the Repository**

```bash
git clone https://github.com/YOUR-USERNAME/event-driven-programming-java.git
```

Replace `YOUR-USERNAME` with your actual GitHub username.

**2.4 Enter the Project Folder**

```bash
cd event-driven-programming-java
```

**2.5 Verify It Worked**

```bash
ls
```

*(On Windows, use `dir`)*

You should see: `README.md`, `.gitignore`, `LICENSE`
