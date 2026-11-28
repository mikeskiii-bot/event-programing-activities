# Activity 5: Final Self-Assessment & Reflection

## Learning Outcome 1: Design and Implement the Observer Pattern

1. **UML Diagram of the Observer Pattern:**

```
+-----------------------+          +-----------------------+
|      <<interface>>    |          |      <<interface>>    |
|        Subject        |--------->|       Observer        |
+-----------------------+ notifies +-----------------------+
| + registerObserver(o) |          | + update(...)         |
| + removeObserver(o)   |          +-----------------------+
| + notifyObservers()   |                      ^
+-----------------------+                      | implements
            ^                                  |
            | implements           +-----------------------+
            |                      |   ConcreteObserver    |
+-----------------------+          +-----------------------+
|    ConcreteSubject    |          | - subject: Subject    |
+-----------------------+          +-----------------------+
| - observers: List     |          | + update(...)         |
| - state               |          +-----------------------+
+-----------------------+
| + getState()          |
| + setState(...)       |
+-----------------------+
```

2. **Java code for a `Subject` interface:**
   ```java
   public interface Subject {
       void registerObserver(Observer o);
       void removeObserver(Observer o);
       void notifyObservers();
   }
   ```

3. **Why does the Subject need a list of observers?**
   Because multiple independent observers can subscribe to the same subject at runtime. Storing them in a list allows the subject to dynamically add, remove, and iterate through all subscribers whenever its state changes.

---

## Learning Outcome 2: Evaluate Legacy `java.util.Observer`

4. **List three problems with `java.util.Observable`:**
   - It is a concrete class rather than an interface, so subclasses cannot extend any other class (single inheritance limitation).
   - `setChanged()` is `protected` and easy to forget, causing `notifyObservers()` to silently do nothing.
   - Notification order is unspecified and cannot be controlled, and the API relies on an untyped `Object` parameter / pull model.

5. **Why was this API deprecated?**
   It was deprecated in Java 9 because it is inflexible, not thread-safe or extensible, lacks type safety, and is superseded by better mechanisms such as `PropertyChangeSupport`, custom Observer interfaces, and `java.util.concurrent.Flow`.

6. **What is the "pull model" and why is it harder to use?**
   In the pull model, the subject only notifies observers that a change happened (passing a reference to itself) without sending the data. Each observer must cast the subject to its concrete type and call getter methods to pull the data, increasing coupling and boilerplate.

---

## Learning Outcome 3: Create a Custom Event Notification System

7. **What methods must a custom `Subject` interface provide?**
   `registerObserver(Observer o)` (or `addObserver`), `removeObserver(Observer o)`, and `notifyObservers()`.

8. **How does the Subject notify all observers?**
   By iterating over its internal list of registered `Observer` objects and invoking each observer's `update(...)` (or callback) method.

9. **How do you prevent a memory leak when observers are no longer needed?**
   Explicitly call `removeObserver(observer)` so the subject drops its strong reference to the observer, allowing the garbage collector to reclaim it.

---

## Learning Outcome 4: Compare Different Mechanisms

10. **Name four event notification mechanisms in Java:**
    1. Custom Observer Pattern (own interfaces)
    2. `java.util.Observer` / `Observable` (deprecated)
    3. `PropertyChangeListener` / `PropertyChangeSupport` (`java.beans`)
    4. JavaFX Properties / Bindings

11. **Which one is best for JavaFX?**
    JavaFX Properties / Bindings.

12. **Which one is deprecated?**
    `java.util.Observer` / `java.util.Observable` (since Java 9).

**Self-Assessment Score:** 12 / 12

---

## One-Page Summary: The Observer Pattern

The **Observer pattern** is a behavioral design pattern that defines a one-to-many dependency between objects so that when one object (the **Subject** or publisher) changes state, all of its dependents (**Observers** or subscribers) are notified and updated automatically.

In a tightly coupled system, a data model directly instantiates or invokes methods on concrete UI components. Whenever a new display is added or an existing one is renamed, the data model must be modified, making isolated unit testing difficult and violating the Open/Closed Principle. The Observer pattern solves this by introducing two interfaces: `Subject` and `Observer`. The `ConcreteSubject` maintains a `List<Observer>` and exposes `registerObserver()`, `removeObserver()`, and `notifyObservers()`. `ConcreteObserver` classes implement `Observer` and register themselves with the subject. When the subject's state changes, it loops through its list and calls `update()` on each registered observer without knowing their concrete types.

There are two primary data-delivery styles: the **push model**, where the subject passes the updated values directly as arguments to `update()`, and the **pull model**, where the subject passes a reference to itself and observers query getters for the data they need. While Java historically shipped `java.util.Observer` and `java.util.Observable`, they were deprecated in Java 9 due to single-inheritance constraints (`Observable` is a class), the error-prone `protected setChanged()` flag, and lack of type safety. Modern Java applications instead use custom Observer interfaces, `PropertyChangeListener` (with `PropertyChangeSupport`) for JavaBeans/Swing, or JavaFX Properties and Bindings for reactive UI development.

---

## Final Reflection

The Observer pattern is a foundational behavioral pattern that establishes loose coupling between a state-holding subject and any number of dependent observers, allowing components to be added, removed, or tested independently. It is the core architectural mechanism behind event-driven programming: just as a `WeatherData` subject notifies registered displays when measurements change, GUI frameworks and reactive systems fire events to registered listeners whenever user actions or data updates occur. For my own plain Java projects, I would choose a **custom Observer interface** because it gives full compile-time type safety, avoids inheritance restrictions, and keeps dependencies clean; for a JavaFX desktop application, I would use **JavaFX Properties and Bindings** for built-in reactive UI updates.
