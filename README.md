# Composables

## 🎯 fun key(key: Any?):

- When a composable enters the composition, all its remember state is initialized.

- A composable can recompose unpredictably, but the remember state will not lose its value — it will reuse the state from the current composition scope.

- As we discussed, a remember will be re-initialized and set to its initial state only when the composable leaves the composition and enters again.

- Manually causing this “remove and re-enter” operation might look unusual or error-prone.

- To perform this operation in an appropriate and controlled way, the key() composition function in Jetpack Compose is used.

🟡 key() in Compose:

```
inline fun <T> key(key: Any?, content: @Composable () -> T): T
```

- key() is a composition identity scoping function in Jetpack Compose.

- It tells the Compose runtime: “Treat everything inside this block as belonging to this identity. If the key changes, discard the old subtree and create it fresh.”

- Required parameter: key
  - Same key → Reuse previous composition’s nodes & state.
  - Different key → Remove the old node, dispose its state, and start fresh.

- During recomposition, if the key is the same, nothing special happens — the block behaves like a normal composable, and remember values are retained.

- But if the key changes, the child composables inside this block are immediately removed from the composition and re-added as if they are entering the composition for the first time.

- As a result, every remember state in all children within this scope will lose its current value, and the remember objects will be re-initialized to their default state.

- Therefore, we should be careful when using key() to avoid unnecessary state loss.

- It is similar to Flutter’s Key parameter:
  - Same key → Reuse the same widget and its state.
  - Different key → Create a new instance of the widget with the fresh state.
 
```
@Composable
fun CounterExample(state: Boolean) {
    key(state) {
        var count by remember { mutableStateOf(0) }
        Column {
            Text("State: $state, Count: $count")
            Button(onClick = { count++ }) {
                Text("Increment")
            }
        }
    }
}
```

- It works as:
  - key(state) wraps the entire counter UI.
  - The identity of this whole block is tied to the value of state (true/false).
  - remember is used to store the count variable inside this key() scope.

01. Initially
     ```
     CounterExample(state = false)
     remember { mutableStateOf(0) }   // initializes count to 0.
    ```
 
02. Click on Increment  → count increases (1, 2, 3).

03. Recomposition with the same key ``` CounterExample(state = false) ```
   Compose reuses the same subtree and remember scope and Count is preserved — stays at 3.

04. Recomposition with the different key ``` CounterExample(state = true) ```
   Compose discards the old subtree (all UI + remember state inside), and a new subtree is created with count initialized to 0. Any previous count value is lost.
