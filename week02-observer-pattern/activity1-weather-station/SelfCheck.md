# Activity 1: Self-Check Notes

1. **What is the role of the `Subject` interface?**
   The `Subject` interface defines the contract that any publisher must support: registering observers (`registerObserver`), removing observers (`removeObserver`), and notifying all registered observers (`notifyObservers`). This decouples the concrete subject from the concrete observer implementations.

2. **What happens if you call `notifyObservers()` without registering any observers?**
   Nothing happens (no errors are thrown). The `observers` list is empty, so the `for (Observer o : observers)` loop performs zero iterations.

3. **What is the difference between `registerObserver()` and `removeObserver()`?**
   `registerObserver(Observer o)` adds an observer to the `observers` list so it will receive future state-change notifications. `removeObserver(Observer o)` removes the observer from the list so it no longer receives notifications (which also helps prevent memory leaks).

4. **Why is the `observers` list stored as an instance variable?**
   Each `WeatherData` instance needs to maintain its own independent list of subscribed observers across multiple `setMeasurements()` calls throughout the lifetime of that `WeatherData` object.
