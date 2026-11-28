# Week 5 Self-Paced Guide: Advanced Swing Components

**Original Author:** Michael Mugambi  
**Complete Student Handbook — No Instructor Required**

---

## How to Use This Handbook

This guide is designed so that you can complete Week 5 **entirely on your own**. Every activity has:

- Clear purpose and real-world connection
- Step-by-step instructions
- Exact code to type
- Expected output (so you know if it worked)
- Self-check questions with answers
- Troubleshooting tips
- Instructions for both VS Code and NetBeans drag-and-drop

**Estimated time:** 8–10 hours (spread over multiple sessions)  
**Working directory:** `week05-advanced-swing/`

**Tools you will use:**

- **VS Code** — for coding and terminal work
- **NetBeans** — for drag-and-drop design (optional, for the Capstone Activity)
- **GitHub** — for pushing your work

## Learning Outcomes for Week 5

By the end of this guide, you will be able to:

1. **Create and use** advanced Swing components including lists, tables, and trees
2. **Implement** custom renderers for displaying complex data
3. **Create and manage** dialogs, menus, and toolbars
4. **Build** a multi-window/multi-pane application with navigation

**Tick each box as you complete it:**

- [ ] Outcome 1
- [ ] Outcome 2
- [ ] Outcome 3
- [ ] Outcome 4

---

## Why Advanced Components? Real-World Applications

Before we start coding, understand where these components are used in the real world:

| Advanced Component | Real-World Application | Why It Matters |
| :--- | :--- | :--- |
| **JList** | Spotify playlists, email inbox, WhatsApp chat list | Presents a list of selectable items |
| **JTable** | Excel spreadsheets, bank statements, inventory systems | Displays and edits tabular data |
| **JTree** | Windows File Explorer, IDE project sidebar, Mac Finder | Shows hierarchical data (folders inside folders) |
| **JTabbedPane** | Chrome browser tabs, Settings dialogs (General / Advanced) | Groups related content into tabs |
| **JMenuBar / JToolBar** | Notepad, Word, VS Code (File, Edit, View menus) | Standard navigation in desktop apps |
| **JFileChooser** | "Save As" dialog, "Open File" dialog | Lets users pick files from their computer |
| **JOptionPane** | Alerts ("Are you sure?"), error messages | Simple popup dialogs for communication |
| **JPopupMenu** | Right-click context menus in VS Code or Chrome | Action menus that appear on right-click |

**Why learn these?**

1. **Real-world equivalence** — These are the exact components used in every desktop app.
2. **Enterprise ready** — Most Swing jobs involve tables and trees for data-heavy applications.
3. **Foundation for file systems** — Building a file explorer (Activity 5) requires combining every advanced component.

---

## Setup: Create Your Week 5 Folders

### Step 1: Open VS Code

Open your project folder: `event-programing-activities`

### Step 2: Create the Folder Structure

Right-click in the Explorer panel → **New Folder** → create these one at a time:

```text
week05-advanced-swing/
├── activity1-jlist-renderer/
├── activity2-jtable/
├── activity3-jtree-tabs/
├── activity4-menus-dialogs/
└── activity5-capstone-file-manager/
```

### Step 3: Open the Terminal

Press `` Ctrl + ` `` (backtick) to open the terminal.

Type:

```powershell
cd week05-advanced-swing
```

You are ready to begin.

---

## Activity 1: JList and Custom Renderers

- **Purpose:** Learn to display lists of data using `JList` and how to change the appearance of each item using a **custom renderer**.
- **Learning Outcomes addressed:** #1, #2
- **Time:** 60 minutes

### Real-World Application

**Where you've seen `JList`:**

- **WhatsApp Web** — The sidebar showing your chat contacts is essentially a `JList` with custom rendering (avatars, names, timestamps).
- **Spotify** — The playlist view shows songs with titles, artists, and durations. A custom renderer displays all three.
- **Email Apps** — Each row shows the sender, subject, preview, and date.
- **Video Editors** — Lists of clips or audio tracks.

**Custom renderers are essential because default `JList` only shows text.** Real apps need icons, colors, and multiple fields per row.

### Step 1.1: Build a Basic Contact List

Create `activity1-jlist-renderer/ContactListDemo.java`:

```java
import javax.swing.*;
import java.awt.*;

public class ContactListDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Contact List — Custom Renderer");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setSize(400, 400);
            frame.setLocationRelativeTo(null);

            // Data — a simple list of contacts
            String[] contacts = {
                "Alice — Online",
                "Bob — Offline",
                "Charlie — Online",
                "Diana — Away",
                "Edward — Offline"
            };

            // Create JList
            JList<String> contactList = new JList<>(contacts);
            contactList.setFont(new Font("Arial", Font.PLAIN, 14));

            // CUSTOM RENDERER: Customizes how each row appears
            contactList.setCellRenderer(new DefaultListCellRenderer() {
                @Override
                public Component getListCellRendererComponent(
                        JList<?> list, Object value, int index,
                        boolean isSelected, boolean cellHasFocus) {

                    // Let the default renderer handle base styling
                    JLabel label = (JLabel) super.getListCellRendererComponent(
                            list, value, index, isSelected, cellHasFocus);

                    String text = value.toString();

                    // Color-code based on status
                    if (text.contains("Online")) {
                        label.setIcon(new ColorDot(Color.GREEN));
                    } else if (text.contains("Away")) {
                        label.setIcon(new ColorDot(Color.ORANGE));
                    } else {
                        label.setIcon(new ColorDot(Color.GRAY));
                    }

                    label.setBorder(BorderFactory.createEmptyBorder(8, 10, 8, 10));
                    return label;
                }
            });

            // Add a selection listener for feedback
            JTextArea info = new JTextArea(3, 30);
            info.setEditable(false);

            contactList.addListSelectionListener(e -> {
                if (!e.getValueIsAdjusting()) {
                    info.setText("Selected: " + contactList.getSelectedValue());
                }
            });

            frame.add(new JScrollPane(contactList), BorderLayout.CENTER);
            frame.add(new JScrollPane(info), BorderLayout.SOUTH);
            frame.setVisible(true);
        });
    }

    // Simple icon class that draws a colored circle
    static class ColorDot implements Icon {
        private final Color color;

        ColorDot(Color color) {
            this.color = color;
        }

        @Override
        public void paintIcon(Component c, Graphics g, int x, int y) {
            g.setColor(color);
            g.fillOval(x, y, 12, 12);
        }

        @Override public int getIconWidth() { return 14; }
        @Override public int getIconHeight() { return 14; }
    }
}
```

**Run it:**

```powershell
cd activity1-jlist-renderer
javac ContactListDemo.java
java ContactListDemo
```

**Expected Output**

A window showing 5 contacts with colored dots:
- Alice → Green
- Bob → Gray
- Charlie → Green
- Diana → Orange
- Edward → Gray

Clicking any contact shows it in the text area below.

### Step 1.2: How Custom Renderers Work

```mermaid
flowchart LR
    A["JList (Visible Rows)"] -->|"Calls for each visible row"| B["getListCellRendererComponent()"]
    B -->|"Configures JLabel (text, icon, colors)"| C["Returns Component"]
    C -->|"Swing paints row on screen"| A
```

**Key concepts:**

- `setCellRenderer()` — installs your custom renderer
- `getListCellRendererComponent()` — called by Swing for each visible row
- You return a `Component` (usually a `JLabel`) that Swing draws
- **Performance note:** Rows are rendered on-demand, so only visible rows are processed

### Step 1.3: Self-Check Questions

**Q1: What does a custom renderer do?**  
It controls how each item in the `JList` appears. Instead of showing plain text, you can add icons, change colors, use different fonts, or display complex layouts with multiple labels.

**Q2: How often is the renderer called?**  
Swing calls the renderer for every visible row — potentially hundreds of times per second during scrolling. Keep renderer code fast and avoid creating heavy objects.

**Q3: Why does `!e.getValueIsAdjusting()` matter in `ListSelectionListener`?**  
Without this check, the listener fires multiple times during a single click as the selection changes. The check ensures it fires only when the selection is finalized.

### Troubleshooting Activity 1

| Problem | Fix |
| :--- | :--- |
| Renderer doesn't appear | Make sure `setCellRenderer(...)` is called |
| Colors are wrong | Check `Color.GREEN`, `Color.ORANGE` — case matters |
| List is tiny | Set a preferred size or use `setVisibleRowCount(10)` |
| Fonts look cramped | Increase `EmptyBorder` padding |

**Deliverable:**

- A working `ContactListDemo.java` with colored dots

---

## Activity 2: JTable — Tabular Data Display

- **Purpose:** Learn to create, populate, and interact with `JTable` — the component for displaying and editing tabular data.
- **Learning Outcomes addressed:** #1, #2
- **Time:** 75 minutes

### Real-World Application

**Where you've seen `JTable`:**

- **Excel / Google Sheets** — Actually, spreadsheets. But most simple data viewers (bank statements, inventory lists) use `JTable`.
- **Bank statements** — Rows of transactions with columns for date, description, amount, balance.
- **Amazon admin panel** — Product inventory with SKU, price, stock, category.
- **Student information systems** — Rows of students with names, IDs, grades, GPA.
- **POS reports** — Daily sales reports shown in a table.

**`JTable` is the #1 requested Swing component in enterprise jobs** because most business data is naturally tabular.

### Step 2.1: Build a Student Database Viewer

Create `activity2-jtable/StudentTableDemo.java`:

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;

public class StudentTableDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Student Database — JTable");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setSize(700, 500);
            frame.setLocationRelativeTo(null);

            // ---- Column names ----
            String[] columns = {"ID", "Name", "Age", "Grade", "GPA"};

            // ---- Row data ----
            Object[][] data = {
                {101, "Alice Johnson", 20, "A", 3.85},
                {102, "Bob Smith", 22, "B", 3.20},
                {103, "Charlie Brown", 19, "A-", 3.70},
                {104, "Diana Prince", 21, "B+", 3.40},
                {105, "Edward Norton", 23, "C", 2.50},
                {106, "Fiona Green", 20, "A", 3.95}
            };

            // ---- Create the Table Model ----
            DefaultTableModel model = new DefaultTableModel(data, columns) {
                @Override
                public boolean isCellEditable(int row, int column) {
                    // Only allow editing Name and Grade columns
                    return column == 1 || column == 3;
                }
            };

            // ---- Create the JTable ----
            JTable table = new JTable(model);

            // Customize appearance
            table.setRowHeight(25);
            table.setFont(new Font("Arial", Font.PLAIN, 14));
            table.getTableHeader().setFont(new Font("Arial", Font.BOLD, 14));
            table.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);

            // ---- Buttons panel ----
            JPanel buttonPanel = new JPanel(new FlowLayout(FlowLayout.LEFT, 10, 10));
            JButton addButton = new JButton("Add Student");
            JButton deleteButton = new JButton("Delete Selected");
            JButton clearButton = new JButton("Clear All");

            // ---- Event Handlers ----
            // Add Student: opens a dialog to enter data
            addButton.addActionListener(e -> {
                String name = JOptionPane.showInputDialog(frame, "Enter student name:");
                if (name == null || name.trim().isEmpty()) return;

                String ageStr = JOptionPane.showInputDialog(frame, "Enter age:");
                if (ageStr == null) return;

                String grade = JOptionPane.showInputDialog(frame, "Enter grade (e.g., A, B+):");
                if (grade == null) return;

                String gpaStr = JOptionPane.showInputDialog(frame, "Enter GPA:");
                if (gpaStr == null) return;

                try {
                    int newId = model.getRowCount() + 101;
                    int age = Integer.parseInt(ageStr);
                    double gpa = Double.parseDouble(gpaStr);
                    model.addRow(new Object[]{newId, name, age, grade, gpa});
                } catch (NumberFormatException ex) {
                    JOptionPane.showMessageDialog(frame,
                            "Age and GPA must be numbers",
                            "Input Error", JOptionPane.ERROR_MESSAGE);
                }
            });

            // Delete Selected
            deleteButton.addActionListener(e -> {
                int selectedRow = table.getSelectedRow();
                if (selectedRow == -1) {
                    JOptionPane.showMessageDialog(frame,
                            "Please select a row to delete",
                            "No Selection", JOptionPane.WARNING_MESSAGE);
                    return;
                }
                int confirm = JOptionPane.showConfirmDialog(frame,
                        "Delete selected student?", "Confirm",
                        JOptionPane.YES_NO_OPTION);
                if (confirm == JOptionPane.YES_OPTION) {
                    model.removeRow(selectedRow);
                }
            });

            // Clear All
            clearButton.addActionListener(e -> {
                int confirm = JOptionPane.showConfirmDialog(frame,
                        "Clear ALL students?", "Confirm",
                        JOptionPane.YES_NO_OPTION);
                if (confirm == JOptionPane.YES_OPTION) {
                    model.setRowCount(0);
                }
            });

            buttonPanel.add(addButton);
            buttonPanel.add(deleteButton);
            buttonPanel.add(clearButton);

            // ---- Layout ----
            frame.add(new JScrollPane(table), BorderLayout.CENTER);
            frame.add(buttonPanel, BorderLayout.SOUTH);

            frame.setVisible(true);
        });
    }
}
```

**Run it:**

```powershell
cd ../activity2-jtable
javac StudentTableDemo.java
java StudentTableDemo
```

**Expected Output**

A window with:
- **Table** with 5 columns (ID, Name, Age, Grade, GPA)
- **6 students** already loaded
- **Editable:** Double-click Name or Grade to edit
- **Buttons:** Add Student (opens dialogs), Delete Selected, Clear All

**Try:**
1. Double-click a name → edit it
2. Click a row → then click Delete Selected → row disappears
3. Click Add Student → fill in the dialogs → new row appears

### Step 2.2: The JTable Architecture

```mermaid
flowchart LR
    M["DefaultTableModel (Data)"] -->|"Notifies on change"| T["JTable (Visual View)"]
    R["TableCellRenderer / TableCellEditor"] -->|"Styles & edits cells"| T
    T -->|"Wrapped inside"| S["JScrollPane (Headers & Scrollbars)"]
```

**Key classes:**

| Class | Purpose |
| :--- | :--- |
| `DefaultTableModel` | Stores rows and columns; provides `addRow()`, `removeRow()`, etc. |
| `JTable` | Visual component displaying the model |
| `JScrollPane` | Provides scrollbars (essential!) |
| `TableCellRenderer` | Customizes cell appearance |
| `TableCellEditor` | Customizes cell editing |

**Critical rule: Always wrap `JTable` in a `JScrollPane`.** Without it, the header won't display and scrolling won't work.

### Step 2.3: Custom Renderer for the Table

Let's color-code the GPA column so values below 3.0 appear in red. Add this **after** the `JTable` is created:

```java
// Custom renderer for the GPA column (index 4)
table.getColumnModel().getColumn(4).setCellRenderer(
        new javax.swing.table.DefaultTableCellRenderer() {
            @Override
            public Component getTableCellRendererComponent(
                    JTable table, Object value, boolean isSelected,
                    boolean hasFocus, int row, int column) {

                Component c = super.getTableCellRendererComponent(
                        table, value, isSelected, hasFocus, row, column);

                if (!isSelected && value instanceof Double) {
                    double gpa = (Double) value;
                    if (gpa < 3.0) {
                        c.setForeground(Color.RED);
                    } else {
                        c.setForeground(Color.BLACK);
                    }
                }

                return c;
            }
        }
);
```

**Run it again.** Now students with GPA below 3.0 appear in red (e.g., Edward Norton with 2.50).

### Step 2.4: Self-Check Questions

**Q1: What is the difference between the `TableModel` and `JTable`?**  
`TableModel` holds the data (rows and columns). `JTable` is the visual component that displays it. Modifying the model updates the view automatically.

**Q2: Why must `JTable` be wrapped in a `JScrollPane`?**  
Without a scroll pane, `JTable` won't display the column headers or scrollbars, and it will be constrained to a single tiny area. The scroll pane provides the proper layout.

**Q3: How do you make a specific column non-editable?**  
Override `isCellEditable(row, column)` in the `TableModel` to return `false` for that column index.

### Troubleshooting Activity 2

| Problem | Fix |
| :--- | :--- |
| No headers appear | Wrap in `JScrollPane` |
| Cells are editable when they shouldn't be | Override `isCellEditable` in the model |
| Table shows but is tiny | Add it to a `JScrollPane` in a `BorderLayout.CENTER` |
| Adding rows doesn't show | Use `DefaultTableModel.addRow(...)` and `fireTableDataChanged()` if needed |

**Deliverable:**

- A working `StudentTableDemo.java` with editable cells and custom-colored GPA

---

## Activity 3: JTree and JTabbedPane

- **Purpose:** Learn hierarchical data visualization (`JTree`) and multi-view navigation (`JTabbedPane`).
- **Learning Outcome addressed:** #1
- **Time:** 60 minutes

### Real-World Application

**Where you've seen `JTree`:**

- **Windows File Explorer** — The left pane showing folder hierarchy
- **macOS Finder** — The sidebar showing Documents, Downloads, Music, etc.
- **VS Code Explorer** — The project file tree
- **IntelliJ Project panel** — Shows source folders, files, dependencies
- **Settings dialogs** — Sub-menus of settings categories
- **Email clients** — Folder structure (Inbox, Sent, Drafts, Trash, subfolders)

**Where you've seen `JTabbedPane`:**

- **Chrome tabs** — Each tab is a view
- **Excel worksheets** — Bottom tabs (Sheet1, Sheet2)
- **Settings dialogs** — Tabs for General, Privacy, Advanced
- **Any IDE** — Tabs for multiple open files

### Step 3.1: Build a File Tree and Tabbed Settings

Create `activity3-jtree-tabs/FileExplorerDemo.java`:

```java
import javax.swing.*;
import javax.swing.tree.DefaultMutableTreeNode;
import javax.swing.tree.DefaultTreeModel;
import java.awt.*;

public class FileExplorerDemo {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("File Explorer Demo");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setSize(800, 500);
            frame.setLocationRelativeTo(null);

            // ============================================================
            // PART 1: JTree (left sidebar)
            // ============================================================
            DefaultMutableTreeNode root = new DefaultMutableTreeNode("My Computer");

            DefaultMutableTreeNode documents = new DefaultMutableTreeNode("Documents");
            documents.add(new DefaultMutableTreeNode("Resume.docx"));
            documents.add(new DefaultMutableTreeNode("CV.pdf"));
            documents.add(new DefaultMutableTreeNode("Notes.txt"));

            DefaultMutableTreeNode pictures = new DefaultMutableTreeNode("Pictures");
            pictures.add(new DefaultMutableTreeNode("Vacation.jpg"));
            pictures.add(new DefaultMutableTreeNode("Family.jpg"));

            DefaultMutableTreeNode projects = new DefaultMutableTreeNode("Projects");
            DefaultMutableTreeNode javaProject = new DefaultMutableTreeNode("JavaApp");
            javaProject.add(new DefaultMutableTreeNode("Main.java"));
            javaProject.add(new DefaultMutableTreeNode("Utils.java"));
            projects.add(javaProject);

            root.add(documents);
            root.add(pictures);
            root.add(projects);

            JTree tree = new JTree(new DefaultTreeModel(root));
            tree.setFont(new Font("Arial", Font.PLAIN, 14));
            tree.setRowHeight(25);

            // Selection listener
            JTextArea infoArea = new JTextArea(5, 30);
            infoArea.setEditable(false);
            infoArea.setFont(new Font("Arial", Font.PLAIN, 14));

            tree.addTreeSelectionListener(e -> {
                DefaultMutableTreeNode selected =
                        (DefaultMutableTreeNode) tree.getLastSelectedPathComponent();
                if (selected != null) {
                    infoArea.setText("You selected: " + selected.getUserObject()
                            + "\nLevel: " + selected.getLevel());
                }
            });

            // ============================================================
            // PART 2: JTabbedPane (right content)
            // ============================================================
            JTabbedPane tabs = new JTabbedPane();

            // Tab 1: General
            JPanel generalTab = new JPanel();
            generalTab.setLayout(new BoxLayout(generalTab, BoxLayout.Y_AXIS));
            generalTab.setBorder(BorderFactory.createEmptyBorder(20, 20, 20, 20));
            generalTab.add(new JLabel("General Settings"));
            generalTab.add(Box.createVerticalStrut(15));
            generalTab.add(new JCheckBox("Show hidden files"));
            generalTab.add(new JCheckBox("Auto-save every 5 minutes"));
            generalTab.add(new JCheckBox("Enable notifications"));

            // Tab 2: Appearance
            JPanel appearanceTab = new JPanel();
            appearanceTab.setLayout(new BoxLayout(appearanceTab, BoxLayout.Y_AXIS));
            appearanceTab.setBorder(BorderFactory.createEmptyBorder(20, 20, 20, 20));
            appearanceTab.add(new JLabel("Theme:"));
            appearanceTab.add(Box.createVerticalStrut(10));
            appearanceTab.add(new JRadioButton("Light theme", true));
            appearanceTab.add(new JRadioButton("Dark theme"));
            appearanceTab.add(new JRadioButton("System default"));

            // Tab 3: About
            JPanel aboutTab = new JPanel(new BorderLayout());
            aboutTab.setBorder(BorderFactory.createEmptyBorder(20, 20, 20, 20));
            JTextArea aboutText = new JTextArea(
                    "File Explorer Demo v1.0\n\n" +
                    "Built with Java Swing as part of\n" +
                    "Week 5 practical activities.\n\n" +
                    "Components used: JTree, JTabbedPane");
            aboutText.setEditable(false);
            aboutText.setLineWrap(true);
            aboutText.setWrapStyleWord(true);
            aboutTab.add(new JScrollPane(aboutText), BorderLayout.CENTER);

            tabs.addTab("General", generalTab);
            tabs.addTab("Appearance", appearanceTab);
            tabs.addTab("About", aboutTab);

            // ============================================================
            // PART 3: Assemble the layout
            // ============================================================
            JSplitPane splitPane = new JSplitPane(
                    JSplitPane.HORIZONTAL_SPLIT,
                    new JScrollPane(tree),
                    tabs);
            splitPane.setDividerLocation(250);

            frame.add(splitPane, BorderLayout.CENTER);
            frame.add(new JScrollPane(infoArea), BorderLayout.SOUTH);

            frame.setVisible(true);
        });
    }
}
```

**Run it:**

```powershell
cd ../activity3-jtree-tabs
javac FileExplorerDemo.java
java FileExplorerDemo
```

**Expected Output**

A window split into two halves:
- **Left (`JTree`):** "My Computer" with folders (Documents, Pictures, Projects). Expand each to see files.
- **Right (`JTabbedPane`):** Three tabs — General (checkboxes), Appearance (radio buttons), About (text).
- **Bottom:** Info area showing the selected tree node.

**Try:**
1. Click any file in the tree → info shows its name and level
2. Click tabs on the right → content changes
3. Drag the divider between tree and tabs → resize

### Step 3.2: Understanding JTree and JTabbedPane

**JTree concepts:**

| Concept | Description |
| :--- | :--- |
| `DefaultMutableTreeNode` | Represents a single node in the tree |
| `root` | The topmost node ("My Computer") |
| `add(child)` | Adds a child node |
| `DefaultTreeModel` | Manages the tree structure |
| `getLastSelectedPathComponent()` | Returns the currently selected node |
| `TreeSelectionListener` | Fires when selection changes |

**JTabbedPane concepts:**

| Concept | Description |
| :--- | :--- |
| `addTab(title, component)` | Adds a tab with the given component |
| `getSelectedIndex()` | Returns the active tab index |
| `ChangeListener` | Fires when the active tab changes |

### Step 3.3: Self-Check Questions

**Q1: What is the difference between `JTree` and `JList`?**  
`JList` displays a flat list of items. `JTree` displays hierarchical data (items within items within items), like folders inside folders.

**Q2: What does `addTab()` do in `JTabbedPane`?**  
Adds a new tab with the given title and content component. Users click the tab to switch views.

**Q3: What is `DefaultMutableTreeNode`?**  
A tree node that can hold child nodes. "Mutable" means you can add/remove children after creation.

### Troubleshooting Activity 3

| Problem | Fix |
| :--- | :--- |
| Tree is collapsed | Use `tree.expandRow(0)` or `tree.expandPath(new TreePath(root.getPath()))` |
| Tab content looks empty | Make sure the `JPanel` has components added |
| `JSplitPane` divider is fixed | Ensure `setDividerLocation(...)` is called after sizes are set |
| Tree selection doesn't fire | Use `addTreeSelectionListener`, not `addActionListener` |

**Deliverable:**

- A working `FileExplorerDemo.java` with tree and tabs

---

## Activity 4: Menus, Toolbars, and Dialogs

- **Purpose:** Build a realistic text editor shell with menus, toolbars, file choosers, and message dialogs.
- **Learning Outcome addressed:** #3
- **Time:** 75 minutes

### Real-World Application

**Where you've seen menus, toolbars, and dialogs:**

- **Notepad, Word, VS Code** — Every desktop app has a menu bar
- **Chrome** — Menu (⋮) at the top right, toolbar at the top
- **Any "Save As" dialog** — `JFileChooser` in action
- **Any confirmation popup** — `JOptionPane` in action
- **Right-click in VS Code** — Context menu (`JPopupMenu`)

**These components are what users expect from "professional" apps.** Without them, your app looks like a toy.

### Step 4.1: Build a Mini Text Editor

Create `activity4-menus-dialogs/MiniEditor.java`:

```java
import javax.swing.*;
import javax.swing.filechooser.FileNameExtensionFilter;
import java.awt.*;
import java.io.*;
import java.nio.file.Files;

public class MiniEditor {
    private JFrame frame;
    private JTextArea textArea;
    private File currentFile;

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new MiniEditor().createAndShow());
    }

    private void createAndShow() {
        frame = new JFrame("Mini Editor — Untitled");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(800, 600);
        frame.setLocationRelativeTo(null);

        // ---- Menu Bar ----
        JMenuBar menuBar = new JMenuBar();

        // File menu
        JMenu fileMenu = new JMenu("File");
        JMenuItem newItem = new JMenuItem("New");
        JMenuItem openItem = new JMenuItem("Open...");
        JMenuItem saveItem = new JMenuItem("Save");
        JMenuItem saveAsItem = new JMenuItem("Save As...");
        JMenuItem exitItem = new JMenuItem("Exit");
        fileMenu.add(newItem);
        fileMenu.add(openItem);
        fileMenu.add(saveItem);
        fileMenu.add(saveAsItem);
        fileMenu.addSeparator();
        fileMenu.add(exitItem);

        // Edit menu
        JMenu editMenu = new JMenu("Edit");
        JMenuItem cutItem = new JMenuItem("Cut");
        JMenuItem copyItem = new JMenuItem("Copy");
        JMenuItem pasteItem = new JMenuItem("Paste");
        editMenu.add(cutItem);
        editMenu.add(copyItem);
        editMenu.add(pasteItem);

        // Help menu
        JMenu helpMenu = new JMenu("Help");
        JMenuItem aboutItem = new JMenuItem("About");
        helpMenu.add(aboutItem);

        menuBar.add(fileMenu);
        menuBar.add(editMenu);
        menuBar.add(helpMenu);
        frame.setJMenuBar(menuBar);

        // ---- Toolbar ----
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);

        JButton newBtn = new JButton("New");
        JButton openBtn = new JButton("Open");
        JButton saveBtn = new JButton("Save");
        toolbar.add(newBtn);
        toolbar.add(openBtn);
        toolbar.add(saveBtn);
        toolbar.addSeparator();
        toolbar.add(new JLabel(" Word count: "));
        JLabel wordCountLabel = new JLabel("0");
        toolbar.add(wordCountLabel);

        frame.add(toolbar, BorderLayout.NORTH);

        // ---- Text Area ----
        textArea = new JTextArea();
        textArea.setFont(new Font("Monospaced", Font.PLAIN, 14));
        textArea.setLineWrap(true);
        textArea.setWrapStyleWord(true);
        frame.add(new JScrollPane(textArea), BorderLayout.CENTER);

        // ---- Status Bar ----
        JLabel statusBar = new JLabel("Ready");
        statusBar.setBorder(BorderFactory.createEmptyBorder(5, 10, 5, 10));
        frame.add(statusBar, BorderLayout.SOUTH);

        // ============================================================
        // EVENT HANDLERS
        // ============================================================

        // NEW
        Runnable newAction = () -> {
            textArea.setText("");
            currentFile = null;
            frame.setTitle("Mini Editor — Untitled");
            statusBar.setText("New file created");
        };
        newItem.addActionListener(e -> newAction.run());
        newBtn.addActionListener(e -> newAction.run());

        // OPEN — JFileChooser in action
        Runnable openAction = () -> {
            JFileChooser chooser = new JFileChooser();
            chooser.setFileFilter(new FileNameExtensionFilter("Text Files", "txt"));
            int result = chooser.showOpenDialog(frame);
            if (result == JFileChooser.APPROVE_OPTION) {
                currentFile = chooser.getSelectedFile();
                try {
                    String content = Files.readString(currentFile.toPath());
                    textArea.setText(content);
                    frame.setTitle("Mini Editor — " + currentFile.getName());
                    statusBar.setText("Opened: " + currentFile.getName());
                } catch (IOException ex) {
                    JOptionPane.showMessageDialog(frame,
                            "Error opening file: " + ex.getMessage(),
                            "Error", JOptionPane.ERROR_MESSAGE);
                }
            }
        };
        openItem.addActionListener(e -> openAction.run());
        openBtn.addActionListener(e -> openAction.run());

        // SAVE AS
        Runnable saveAsAction = () -> {
            JFileChooser chooser = new JFileChooser();
            chooser.setFileFilter(new FileNameExtensionFilter("Text Files", "txt"));
            int result = chooser.showSaveDialog(frame);
            if (result == JFileChooser.APPROVE_OPTION) {
                currentFile = chooser.getSelectedFile();
                try {
                    Files.writeString(currentFile.toPath(), textArea.getText());
                    frame.setTitle("Mini Editor — " + currentFile.getName());
                    statusBar.setText("Saved as: " + currentFile.getName());
                } catch (IOException ex) {
                    JOptionPane.showMessageDialog(frame,
                            "Error saving: " + ex.getMessage(),
                            "Error", JOptionPane.ERROR_MESSAGE);
                }
            }
        };
        saveAsItem.addActionListener(e -> saveAsAction.run());

        // SAVE
        Runnable saveAction = () -> {
            if (currentFile == null) {
                saveAsAction.run();
            } else {
                try {
                    Files.writeString(currentFile.toPath(), textArea.getText());
                    statusBar.setText("Saved: " + currentFile.getName());
                } catch (IOException ex) {
                    JOptionPane.showMessageDialog(frame,
                            "Error saving: " + ex.getMessage(),
                            "Error", JOptionPane.ERROR_MESSAGE);
                }
            }
        };
        saveItem.addActionListener(e -> saveAction.run());
        saveBtn.addActionListener(e -> saveAction.run());

        // EXIT
        exitItem.addActionListener(e -> {
            int choice = JOptionPane.showConfirmDialog(frame,
                    "Exit without saving? Unsaved changes will be lost.",
                    "Confirm Exit",
                    JOptionPane.YES_NO_OPTION);
            if (choice == JOptionPane.YES_OPTION) {
                System.exit(0);
            }
        });

        // ABOUT — JOptionPane
        aboutItem.addActionListener(e -> {
            JOptionPane.showMessageDialog(frame,
                    "Mini Editor v1.0\nBuilt with Java Swing\nWeek 5 Activity 4",
                    "About",
                    JOptionPane.INFORMATION_MESSAGE);
        });

        // CUT / COPY / PASTE
        cutItem.addActionListener(e -> textArea.cut());
        copyItem.addActionListener(e -> textArea.copy());
        pasteItem.addActionListener(e -> textArea.paste());

        // Real-time word count
        textArea.getDocument().addDocumentListener(new javax.swing.event.DocumentListener() {
            @Override
            public void insertUpdate(javax.swing.event.DocumentEvent e) { updateWordCount(); }
            @Override
            public void removeUpdate(javax.swing.event.DocumentEvent e) { updateWordCount(); }
            @Override
            public void changedUpdate(javax.swing.event.DocumentEvent e) { }

            private void updateWordCount() {
                String text = textArea.getText().trim();
                int words = text.isEmpty() ? 0 : text.split("\\s+").length;
                wordCountLabel.setText(String.valueOf(words));
            }
        });

        frame.setVisible(true);
    }
}
```

**Run it:**

```powershell
cd ../activity4-menus-dialogs
javac MiniEditor.java
java MiniEditor
```

**Expected Output**

A fully functional mini text editor:
- **Menu Bar:** File (New, Open, Save, Save As, Exit), Edit (Cut, Copy, Paste), Help (About)
- **Toolbar:** New, Open, Save buttons + word count display
- **Text Area:** Multi-line editable with scroll
- **Status Bar:** Shows current action

**Try these flows:**
1. Type text → watch word count update live
2. **File → Save As** → pick a location → saves as `.txt`
3. **File → Open** → pick your saved file → loads it
4. **File → Exit** → confirmation dialog appears
5. **Help → About** → info dialog

### Step 4.2: Understanding Menus and Dialogs

**Menu structure:**

```text
JMenuBar (the whole bar at the top)
├── JMenu ("File")
│   ├── JMenuItem ("New")
│   ├── JMenuItem ("Open")
│   ├── JMenuItem ("Save")
│   ├── separator
│   └── JMenuItem ("Exit")
└── JMenu ("Edit")
    └── ...
```

**Dialog types:**

| Dialog | Purpose | Method |
| :--- | :--- | :--- |
| **`JOptionPane.showMessageDialog`** | Information | "Here's info" |
| **`JOptionPane.showConfirmDialog`** | Yes/No question | "Are you sure?" |
| **`JOptionPane.showInputDialog`** | Ask for input | "What's your name?" |
| **`JFileChooser.showOpenDialog`** | Pick a file to open | "Choose file" |
| **`JFileChooser.showSaveDialog`** | Pick a location to save | "Save as..." |

### Step 4.3: Self-Check Questions

**Q1: What is the difference between a `JMenu` and a `JMenuItem`?**  
`JMenu` is a top-level menu in the menu bar (e.g., "File"). `JMenuItem` is a clickable item inside a menu (e.g., "Save").

**Q2: When should you use `showOpenDialog` vs `showSaveDialog`?**  
Use `showOpenDialog` when the user is selecting an existing file to read. Use `showSaveDialog` when the user is choosing where to save a new file.

**Q3: What does `JOptionPane.showConfirmDialog` return?**  
An `int` constant: `JOptionPane.YES_OPTION`, `NO_OPTION`, `CANCEL_OPTION`, or `CLOSED_OPTION`. Compare with `==` to determine the user's choice.

### Troubleshooting Activity 4

| Problem | Fix |
| :--- | :--- |
| Menu bar doesn't appear | Use `frame.setJMenuBar(menuBar)`, not `frame.add(menuBar)` |
| File dialogs crash | Ensure your application has permission to write to that location |
| Confirm dialog doesn't work | Check the comparison against `JOptionPane.YES_OPTION` |
| Menus overlap content | Menus are added separately, not to the layout |

**Deliverable:**

- A working `MiniEditor.java` that opens, saves, and edits text files

---

## Activity 5: Capstone — Build a File Manager

- **Purpose:** Combine **every advanced component** into a single, realistic application — a mini file manager like Windows Explorer.
- **Learning Outcomes addressed:** #1, #2, #3, #4
- **Time:** 120 minutes

### Real-World Application

**Where you've seen file managers:**

- **Windows File Explorer** — The classic file manager
- **macOS Finder**
- **Linux Nautilus / Dolphin**
- **VS Code's Explorer** — Simplified file manager
- **WinRAR / 7-Zip** — File archives with a tree + content pane

**This capstone** replicates the essential structure of these apps:
- **Tree view** (left) for navigating folders
- **Table view** (right) for showing files in the selected folder
- **Menu bar** for File, View, Help actions
- **Toolbar** with navigation buttons
- **Status bar** for feedback
- **Dialogs** for file operations

### Step 5.1: Build the Capstone

Create `activity5-capstone-file-manager/FileManager.java`:

```java
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import javax.swing.tree.DefaultMutableTreeNode;
import javax.swing.tree.DefaultTreeModel;
import java.awt.*;
import java.io.File;
import java.text.SimpleDateFormat;

public class FileManager {
    private JFrame frame;
    private JTree folderTree;
    private JTable fileTable;
    private DefaultTableModel tableModel;
    private JLabel statusBar;
    private File currentFolder;

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new FileManager().createAndShow());
    }

    private void createAndShow() {
        frame = new JFrame("File Manager");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(900, 600);
        frame.setLocationRelativeTo(null);

        // ============================================================
        // 1. MENU BAR
        // ============================================================
        JMenuBar menuBar = new JMenuBar();
        JMenu fileMenu = new JMenu("File");
        JMenuItem refreshItem = new JMenuItem("Refresh");
        JMenuItem exitItem = new JMenuItem("Exit");
        fileMenu.add(refreshItem);
        fileMenu.addSeparator();
        fileMenu.add(exitItem);

        JMenu helpMenu = new JMenu("Help");
        JMenuItem aboutItem = new JMenuItem("About");
        helpMenu.add(aboutItem);

        menuBar.add(fileMenu);
        menuBar.add(helpMenu);
        frame.setJMenuBar(menuBar);

        // ============================================================
        // 2. TOOLBAR
        // ============================================================
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);

        JButton refreshBtn = new JButton("Refresh");
        JButton upBtn = new JButton("Up Folder");
        JButton homeBtn = new JButton("Home");
        toolbar.add(homeBtn);
        toolbar.add(upBtn);
        toolbar.addSeparator();
        toolbar.add(refreshBtn);
        frame.add(toolbar, BorderLayout.NORTH);

        // ============================================================
        // 3. TREE (left)
        // ============================================================
        DefaultMutableTreeNode root = buildFolderTree(
                new File(System.getProperty("user.home")));
        folderTree = new JTree(new DefaultTreeModel(root));
        folderTree.setFont(new Font("Arial", Font.PLAIN, 14));
        folderTree.setRowHeight(22);
        folderTree.expandRow(0);

        folderTree.addTreeSelectionListener(e -> {
            DefaultMutableTreeNode selected =
                    (DefaultMutableTreeNode) folderTree.getLastSelectedPathComponent();
            if (selected != null && selected.getUserObject() instanceof File) {
                File folder = (File) selected.getUserObject();
                if (folder.isDirectory()) {
                    loadFolderContents(folder);
                }
            }
        });

        // ============================================================
        // 4. TABLE (right)
        // ============================================================
        String[] columns = {"Name", "Type", "Size", "Modified"};
        tableModel = new DefaultTableModel(columns, 0) {
            @Override
            public boolean isCellEditable(int row, int column) {
                return false;
            }
        };
        fileTable = new JTable(tableModel);
        fileTable.setRowHeight(22);
        fileTable.setFont(new Font("Arial", Font.PLAIN, 13));
        fileTable.getTableHeader().setFont(new Font("Arial", Font.BOLD, 13));

        // SplitPane between tree and table
        JSplitPane splitPane = new JSplitPane(
                JSplitPane.HORIZONTAL_SPLIT,
                new JScrollPane(folderTree),
                new JScrollPane(fileTable));
        splitPane.setDividerLocation(280);
        frame.add(splitPane, BorderLayout.CENTER);

        // ============================================================
        // 5. STATUS BAR
        // ============================================================
        statusBar = new JLabel("Ready");
        statusBar.setBorder(BorderFactory.createEmptyBorder(5, 10, 5, 10));
        frame.add(statusBar, BorderLayout.SOUTH);

        // ============================================================
        // 6. EVENT HANDLERS
        // ============================================================

        // Load home directory initially
        loadFolderContents(new File(System.getProperty("user.home")));

        homeBtn.addActionListener(e -> {
            File home = new File(System.getProperty("user.home"));
            loadFolderContents(home);
        });

        upBtn.addActionListener(e -> {
            if (currentFolder != null && currentFolder.getParentFile() != null) {
                loadFolderContents(currentFolder.getParentFile());
            }
        });

        refreshBtn.addActionListener(e -> {
            if (currentFolder != null) {
                loadFolderContents(currentFolder);
            }
        });

        refreshItem.addActionListener(e -> refreshBtn.doClick());
        exitItem.addActionListener(e -> System.exit(0));

        aboutItem.addActionListener(e -> {
            JOptionPane.showMessageDialog(frame,
                    "File Manager v1.0\nBuilt with Swing\nWeek 5 Capstone Project",
                    "About", JOptionPane.INFORMATION_MESSAGE);
        });

        // Double-click a file row to open (or select folder)
        fileTable.addMouseListener(new java.awt.event.MouseAdapter() {
            @Override
            public void mouseClicked(java.awt.event.MouseEvent e) {
                if (e.getClickCount() == 2) {
                    int row = fileTable.getSelectedRow();
                    if (row >= 0) {
                        String fileName = (String) tableModel.getValueAt(row, 0);
                        File file = new File(currentFolder, fileName);
                        if (file.isDirectory()) {
                            loadFolderContents(file);
                        } else {
                            JOptionPane.showMessageDialog(frame,
                                    "Would open: " + file.getAbsolutePath(),
                                    "File Selected", JOptionPane.INFORMATION_MESSAGE);
                        }
                    }
                }
            }
        });

        frame.setVisible(true);
    }

    // Build a tree of folders starting from root
    private DefaultMutableTreeNode buildFolderTree(File folder) {
        DefaultMutableTreeNode node = new DefaultMutableTreeNode(folder);
        File[] children = folder.listFiles();
        if (children != null) {
            for (File child : children) {
                if (child.isDirectory() && !child.isHidden()) {
                    node.add(buildFolderTree(child));
                }
            }
        }
        return node;
    }

    // Load the contents of a folder into the table
    private void loadFolderContents(File folder) {
        if (!folder.isDirectory()) return;
        currentFolder = folder;
        tableModel.setRowCount(0); // Clear

        File[] files = folder.listFiles();
        if (files != null) {
            SimpleDateFormat sdf = new SimpleDateFormat("dd MMM yyyy");
            for (File file : files) {
                String type = file.isDirectory() ? "Folder" : getExtension(file.getName());
                String size = file.isDirectory() ? "—" : formatSize(file.length());
                String modified = sdf.format(file.lastModified());
                tableModel.addRow(new Object[]{
                        file.getName(), type, size, modified
                });
            }
        }

        frame.setTitle("File Manager — " + folder.getAbsolutePath());
        statusBar.setText(files != null ? files.length + " items in " + folder.getName()
                : "Could not read folder");
    }

    private String getExtension(String name) {
        int dot = name.lastIndexOf('.');
        return dot >= 0 ? name.substring(dot + 1).toUpperCase() : "File";
    }

    private String formatSize(long bytes) {
        if (bytes < 1024) return bytes + " B";
        if (bytes < 1024 * 1024) return String.format("%.1f KB", bytes / 1024.0);
        return String.format("%.1f MB", bytes / (1024.0 * 1024.0));
    }
}
```

**Run it:**

```powershell
cd ../activity5-capstone-file-manager
javac FileManager.java
java FileManager
```

**Expected Output**

A professional file manager with:
- **Menu bar** at the top (File, Help)
- **Toolbar** with Home, Up Folder, Refresh buttons
- **Left pane:** Tree of folders starting from your home directory
- **Right pane:** Table showing files/folders in the selected folder
- **Status bar:** Shows item count
- **Double-click a folder** in the table → navigate into it
- **Home button** → jump to home directory
- **Up Folder** → go to parent folder

**This app looks and behaves like a simplified Windows Explorer.**

### Step 5.2: Self-Check Questions

**Q1: How does the tree (left) and table (right) communicate?**  
Through a `TreeSelectionListener` on the tree. When a folder is selected in the tree, the listener calls `loadFolderContents(folder)`, which updates the table model.

**Q2: Why do we call `tableModel.setRowCount(0)` before loading new files?**  
To clear the table before adding new rows. Otherwise, files from the previous folder would remain visible.

**Q3: What does `JSplitPane` do?**  
It divides the window into two resizable sections. Users can drag the divider to change the size of each pane.

### Troubleshooting Activity 5

| Problem | Fix |
| :--- | :--- |
| Tree doesn't load | Check that `user.home` system property returns a valid path |
| Files don't appear | Ensure `folder.listFiles()` returns non-null (permissions) |
| Table doesn't update | Verify `loadFolderContents` calls `tableModel.setRowCount(0)` first |
| Tree is deeply nested | Use `tree.expandRow(0)` to expand only the root |
| Table shows nothing but status bar says N items | Check you added rows to `tableModel`, not to the `JTable` itself |

**Deliverable:**

- A working `FileManager.java` that browses your actual filesystem

---

## Final Self-Assessment

### Rate Yourself on Each Outcome

**Learning Outcome 1: Create and use advanced Swing components**  
Rate yourself 1–5: `___`

Match the component to its purpose:

| Component | Purpose |
| :--- | :--- |
| `JList` | |
| `JTable` | |
| `JTree` | |
| `JTabbedPane` | |

**Learning Outcome 2: Implement custom renderers**  
Rate yourself 1–5: `___`

How do you customize the appearance of a `JList` row?  
Use `setCellRenderer()` with a `DefaultListCellRenderer` subclass that overrides `getListCellRendererComponent()`. For `JTable`, use `setCellRenderer()` on a specific `ColumnModel` column with a `DefaultTableCellRenderer` subclass.

**Learning Outcome 3: Create dialogs, menus, and toolbars**  
Rate yourself 1–5: `___`

List the four most common `JOptionPane` methods:
1. 
2. 
3. 
4. 

**Learning Outcome 4: Build a multi-pane application**  
Rate yourself 1–5: `___`

Did your Capstone `FileManager` run successfully?

- [ ] Yes
- [ ] No (what error? `____`)

**If all four ratings are 4 or 5 — you have achieved all Week 5 outcomes.**

---

## Push Your Work to GitHub

### Step 1: Open the Terminal

```powershell
cd "C:\Users\HomePC\Desktop\event programming"
```

### Step 2: Check What Changed

```powershell
git status
```

### Step 3: Stage All Changes

```powershell
git add .
```

### Step 4: Commit

```powershell
git commit -m "Complete Week 5: Advanced Swing Components
- Activity 1: JList with custom renderer (colored contact status)
- Activity 2: JTable (editable student database with custom GPA colors)
- Activity 3: JTree + JTabbedPane (file explorer demo)
- Activity 4: Menus, toolbar, file chooser (Mini Text Editor)
- Activity 5: Capstone — File Manager (tree + table + menu + toolbar)"
```

### Step 5: Push

```powershell
git push origin main
```

### Step 6: Verify on GitHub

Go to <https://github.com/mikeskiii-bot/event-programing-activities> and confirm the `week05-advanced-swing/` folder is there.

---

## Summary of Activities

| Activity | Time | Outcomes | Real-World Connection |
| :--- | :--- | :--- | :--- |
| 1. JList + Renderer | 60 min | LO1, LO2 | WhatsApp contacts, Spotify playlists |
| 2. JTable | 75 min | LO1, LO2 | Bank statements, inventory systems |
| 3. JTree + Tabs | 60 min | LO1 | File Explorer, VS Code panels |
| 4. Menus + Dialogs | 75 min | LO3 | Notepad, any desktop app |
| 5. Capstone | 120 min | LO1–4 | Windows File Explorer |

## What's Next?

In **Week 6**, you'll transition from **Swing** to **JavaFX** — the modern Java GUI toolkit. You'll learn:
- Why JavaFX is the future
- How to install it
- How Scene Builder provides drag-and-drop for JavaFX
- How to build FXML-based UIs

**Before moving on:**

- [ ] All five activities complete
- [ ] Capstone file manager works and browses real folders
- [ ] All work pushed to GitHub
- [ ] You can identify which component to use for which data type

---

*End of Week 5 Self-Paced Guide — Original Author: Michael Mugambi*  
**You now have the skills to build enterprise-level Swing applications. Go build something impressive.**
