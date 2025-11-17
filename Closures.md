# 🔹 What Is a Closure?
A closure is a self-contained block of functionality that you can pass around and use in your code.
It is similar to a function, but more lightweight and flexible.

- In Swift:
  - Functions are named closures
  - Closures are anonymous functions
  - Closures are reference types

# 🔹 Closure Syntax
- Full form:
```
{ (parameters) -> ReturnType in
    statements
}
```
Example:
```
let greet = { (name: String) -> String in
    return "Hello \(name)"
}
```
- Shorthand form:
```
let double = { $0 * 2 }
```

# 🔹 Closures Are Reference Types
Closures are stored on the heap, and variables hold references to them.
```
let c1 = { print("Hi") }
let c2 = c1   // both refer to the same closure instance
```
They behave just like classes in terms of copying and identity.

# 🔹 Capturing Values
Closures capture variables from their surrounding scope.

- Capturing value types → captured by copy
```
var x = 10
let closure = { print(x) }  // captures a copy of x
x = 20
closure()   // prints 10
```
- Capturing reference types → captured by reference
```
class Counter { var value = 0 }
let c = Counter()

let closure = { c.value += 1 }
closure()
print(c.value)   // 1
```
# 🔹 Mutating Captured Variables
Structs are captured by value, but closure gets its own copy, not the original.
```
var counter = 0
let closure = { counter += 1 }  // counter copied
closure()
print(counter)  // still 0
```
- To mutate external variables explicitly, Swift requires inout or reference type.

#🔹 Capture Lists
Capture lists control how values are captured.
```
Example: avoid reference cycles
class ViewController {
    var name = "VC"

    func run() {
        someAsyncFunction { [weak self] in
            print(self?.name ?? "nil")
        }
    }
}
```
- Capture types:
  - [weak self] → does not retain self
  - [unowned self] → does not retain, expects self to exist
  - [value] → captures a specific value snapshot

# 🔹 Escaping vs. Non-Escaping Closures
#### Non-Escaping (default)
Cannot outlive the function. Must be executed before the function returns.
``
func perform(_ action: () -> Void) {
    action() // must be used here
}
``
#### Escaping
Closure may run later (async), so must be marked explicitly.
```
func performLater(_ action: @escaping () -> Void) {
    DispatchQueue.main.async {
        action()
    }
}
```
- Key differences:
<img width="753" height="218" alt="Screenshot 2025-11-17 at 12 08 24 PM" src="https://github.com/user-attachments/assets/9483c1b5-433e-41d7-8d0e-10e6b6454af2" />

# Autoclosures
A closure automatically created from an expression.
```
func log(_ message: @autoclosure () -> String) {
    print("Log:", message())
}

log("Something happened") // no braces needed
```

- Best used for:
  - Assertions
  - Lazily evaluated expressions

# 🔹 Trailing Closure Syntax
```
func fetchData(completion: (String) -> Void) { ... }

fetchData { result in
    print(result)
}
```
- More readable when the closure is long.

# 🔹 @Sendable Closures (Concurrency)
A closure marked as @Sendable is safe to pass across concurrency domains.
```
func fetch(@Sendable task: @escaping () -> Void) { }
```
- Rules:
  - No shared mutable state
  - No capturing non-Sendable types

# Memory Management & Retain Cycles
Closures retain variables they capture.
If a closure captures self, and self retains the closure, you get a retain cycle.
- Example problem:
```
self.completion = {
    self.doSomething()
}
```


Use [weak self]:
```
self.completion = { [weak self] in
    self?.doSomething()
}
```

# Common Use Cases
 - Completion handlers
 - Async tasks
 - Functional programming (map, filter, reduce)
 - Callbacks in UI
 - Event listeners
 - Dependency injection

# 🔹 Performance Notes
- Closures allocate on the heap (reference type).
- Capturing large structs increases memory usage.
- Overuse of escaping closures can create memory leaks if not handled properly.

# 🔹 Best Practices Checklist
- Use non-escaping closures when possible
- Use [weak self] in escaping closures
- Keep closure bodies small
- Avoid capturing large value types
- Use capture lists for clarity
- For concurrency, prefer @Sendable