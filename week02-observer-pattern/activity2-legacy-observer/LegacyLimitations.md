# Limitations of java.util.Observer and java.util.Observable

## Limitation 1: Single Inheritance
**Explain: Why is it a problem that Observable is a CLASS, not an INTERFACE?**
Java only supports single class inheritance. Because `Observable` is a concrete class rather than an interface, any class that wants to be observable must `extend Observable` and therefore cannot extend any other superclass. This severely restricts class design and reuse.

## Limitation 2: Cannot Change the Notification Order
**Explain: In what order are observers notified? Can you control this?**
Observers are notified in an unspecified order (historically reverse order of registration, though not guaranteed by the API contract). You cannot control or customize the notification order without subclassing or replacing `Observable`.

## Limitation 3: setChanged() is Confusing
**Explain: Why must you call setChanged() before notifyObservers()?**
`Observable` maintains an internal `changed` boolean flag. `notifyObservers()` only notifies registered observers if `hasChanged()` is `true`, and then resets the flag to `false`. If a developer forgets to call `setChanged()`, `notifyObservers()` silently does nothing, which is a common source of bugs. Additionally, `setChanged()` is `protected`, so you cannot compose an `Observable` object and call `setChanged()` from outside a subclass.

## Limitation 4: Pull Model by Default
**Explain: How does the observer get the data? Is this efficient?**
By default (when calling `notifyObservers()` with no arguments), the observer receives only a reference to the `Observable` object and `null` for `arg`, so it must cast the `Observable` to the concrete type and call getter methods (e.g., `getTemperature()`, `getHumidity()`) to pull the data. This requires extra method calls, type casting, and tighter coupling to the concrete `Observable` subclass.

## Limitation 5: Deprecated Since Java 9
**Explain: Why did Java deprecate these classes?**
`java.util.Observer` and `java.util.Observable` were deprecated in Java 9 because they are inflexible (class-based rather than interface-based), not extensible, not type-safe (relying on raw `Object` arguments), and do not provide a rich or thread-safe event model (such as `java.beans.PropertyChangeSupport` or `java.util.concurrent.Flow`).

---

## Self-Check Answers

1. **Why can't you extend another class if you already extend `Observable`?**
   Because Java only allows single inheritance for classes—a class can have at most one direct superclass.

2. **What is the difference between the push model and the pull model?**
   In the **push model**, the subject sends the updated data directly as parameters to `update(...)`. In the **pull model**, the subject only notifies the observer that a change occurred (passing a reference to itself), and the observer calls getter methods on the subject to retrieve the data it needs.

3. **Why did Java deprecate these classes?**
   Because `Observable` is a class (blocking inheritance), `setChanged()` is protected and error-prone, the event model is not type-safe or extensible, and better alternatives exist in modern Java (`PropertyChangeListener`, custom Observer interfaces, `Flow` / reactive APIs).
