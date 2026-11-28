# Week 4: Final Self-Assessment & Reflection

**Original Author:** Michael Mugambi

---

## Learning Outcome 1: Implement ActionListener using multiple techniques

**Self-Rating:** 5 / 5

**Three ways to implement an `ActionListener`:**
1. **Named Class** — A class implementing `ActionListener` and overriding `actionPerformed(ActionEvent e)` (best when reused across multiple components or when maintaining state).
2. **Anonymous Inner Class** — `new ActionListener() { @Override public void actionPerformed(ActionEvent e) { ... } }` (common in pre-Java 8 legacy code).
3. **Lambda Expression** — `e -> { ... }` (concise, preferred in modern Java 8+ code), plus **Method References** (`ClassName::methodName`) when a handler method already exists.

---

## Learning Outcome 2: Handle state changes in checkboxes, radio buttons, and text fields

**Self-Rating:** 5 / 5

- **Which listener handles checkbox state changes?** `ItemListener` (via `itemStateChanged(ItemEvent e)`).
- **Which listener handles text field changes?** `DocumentListener` attached to `textField.getDocument()` (implementing `insertUpdate`, `removeUpdate`, and `changedUpdate`).

---

## Learning Outcome 3: Differentiate between listener interfaces

**Self-Rating:** 5 / 5

| Component / Interaction | Listener |
| :--- | :--- |
| `JButton` | `ActionListener` |
| `JCheckBox` | `ItemListener` (also fires `ActionListener`) |
| `JTextField` | `DocumentListener` (on its `Document`) / `ActionListener` (on Enter) |
| Mouse hover | `MouseListener` (`mouseEntered` / `mouseExited`) or `MouseAdapter` |
| Key press | `KeyListener` (`keyPressed`) or `KeyAdapter` (or Key Bindings via `InputMap`/`ActionMap`) |

---

## Learning Outcome 4: Build an interactive Swing application

**Self-Rating:** 5 / 5

- **Did your Interactive Registration Form work?**
  - [x] Yes — `RegistrationForm.java` validates Full Name, Email (`@`), and Password (minimum 6 characters), gathers Gender (`ButtonGroup`), Interests (`JCheckBox`), Country (`JComboBox`), and Comments (`JTextArea` inside `JScrollPane`), displays a confirmation dialog, clears all fields, and prompts before exiting.
