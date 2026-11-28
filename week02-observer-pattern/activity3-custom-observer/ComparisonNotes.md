# Activity 3: Coupling Analysis & Comparison Notes

## Step 2: Identifying the Coupling Problem

1. **What happens if we want to add a third display class? Do we have to modify `DataModel`?**
   Yes, in the tightly coupled system we must edit `DataModel.setValue()` directly to instantiate and call the new display class. This violates the Open/Closed Principle.

2. **What happens if `LabelDisplay` is deleted or renamed?**
   `DataModel` will fail to compile because it has a hard, compile-time dependency on `LabelDisplay` and its `showValue(int)` method.

3. **Can we easily test `DataModel` in isolation?**
   No. Because `DataModel` directly instantiates `LabelDisplay` and `BarChartDisplay` inside `setValue()`, we cannot test `DataModel` without those concrete UI classes being present and executed.

---

## Step 4: Comparison — Tightly Coupled vs. Observer Pattern

| Aspect | Tightly Coupled | Observer Pattern |
| :--- | :--- | :--- |
| **Adding a new display** | Modify `DataModel` | Just register a new observer |
| **Testing `DataModel` in isolation** | Hard — it needs display classes | Easy — no display classes required |
| **Removing a display** | Modify `DataModel` | Just don't register it (or call `removeObserver`) |
