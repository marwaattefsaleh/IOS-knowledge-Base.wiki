# iOS Design Patterns – Detailed Wiki

Comprehensive guide covering classic design patterns, their intent, flow diagrams, iOS/Swift real examples, and implementation snippets.

---

## 1. **Singleton Pattern**

### **Intent**

Ensure only one instance of a class exists and provide a global access point.

### **UML Flow**

```
+--------------+
|  Singleton   |
+--------------+
| instance     |◄───────── ensure only one instance
+--------------+
| shared()     |
+--------------+
```

### **When to Use**

* Shared resources (e.g., UserDefaults, API clients, Session managers).

### **iOS Example**

```swift
final class NetworkManager {
    static let shared = NetworkManager()
    private init() {}
}
```

---

## 2. **Factory Pattern**

### **Intent**

Create objects without exposing creation logic.

### **UML Flow**

```
Client → Factory → Concrete Product
```

### **When to Use**

* Creating objects with complex initialization.
* Switching behavior based on configuration.

### **iOS Example**

```swift
protocol ScreenFactory {
    func makeMovieDetails() -> UIViewController
}
```

---

## 3. **Builder Pattern**

### **Intent**

Construct objects step by step, especially when initialization is complex.

### **Flow**

```
Director → Builder → Product
```

### **Example**

Used often for URLRequest configuration.

```swift
let builder = URLRequestBuilder()
    .set(method: .get)
    .set(url: "/movies")
    .addHeader(key: "Auth", value: token)
```

---

## 4. **Adapter Pattern**

### **Intent**

Convert one interface into another.

### **Flow**

```
Client → Adapter → Adaptee
```

### **iOS Example**

```swift
class LegacyAPI {
    func fetch() {}
}

protocol DataProvider {
    func loadData()
}

class LegacyAdapter: DataProvider {
    private let legacy = LegacyAPI()
    func loadData() { legacy.fetch() }
}
```

---

## 5. **Observer Pattern**

### **Intent**

Notify multiple observers when state changes.

### **Flow**

```
Subject → Observer1
        → Observer2
```

### **iOS Example**

* NotificationCenter
* Combine publisher → subscribers

```swift
NotificationCenter.default.addObserver(...)
```

---

## 6. **MVVM Pattern**

### **Intent**

Separate UI logic from business logic.

### **Flow**

```
View ↔ ViewModel ↔ Model
```

### **iOS Example (SwiftUI)**

```swift
class MoviesViewModel: ObservableObject {
    @Published var movies = []
}

struct MoviesView: View {
    @StateObject var vm = MoviesViewModel()
    var body: some View { List(vm.movies) { ... } }
}
```

---

## 7. **MVC Pattern**

### **Flow**

```
Controller ↔ View
Controller ↔ Model
```

### **Where Used**

UIKit default architecture.

---

## 8. **Delegation Pattern**

### **Intent**

One-to-one communication between objects.

### **Flow**

```
Delegator → Delegate (protocol)
```

### **Example**

UITableViewDelegate.

```swift
protocol LoginDelegate: AnyObject {
    func didLoginSuccessfully()
}
```

---

## 9. **Strategy Pattern**

### **Intent**

Switch between algorithms at runtime.

### **Flow**

```
Context → Strategy
```

### **Example**

Sorting strategy, payment method selection.

---

## 10. **Coordinator Pattern**

### **Intent**

Handle navigation logic outside UIViewController.

### **Flow**

```
App → Coordinator → Child Coordinators → Screens
```

### **Example**

```swift
protocol Coordinator {
    func start()
}
```

---

## 11. **Repository Pattern**

### **Intent**

Abstract data source (local/cache/remote).

### **Flow**

```
ViewModel → Repository → (Local/Remote/Data sources)
```

### **Example**

Used already in your movie app structure.

---

## 12. **Decorator Pattern**

### **Intent**

Add behavior dynamically.

### **Flow**

```
Component → Decorator → Behavior
```

### **Example**

Middleware around API calls (retry, token refresh, logging).

---

## 13. **Facade Pattern**

### **Intent**

Simplify a complex subsystem with a unified interface.

### **Example**

A class that wraps Core Data stack.

---

## 14. **Dependency Injection Pattern**

### **Intent**

Make components independent and testable.

### **Flow**

```
Object ← Injected Dependencies
```

### **Tools**

* Needle (you use this)
* Swinject
* Resolver

```swift
init(repository: MoviesRepository) {}
```

---

## 15. **State Pattern**

### **Intent**

Object behavior changes based on its state.

### **Example**

Authentication state, onboarding flow.

---

If you want:

* diagrams in color
* real-world example per pattern
* best practices
* common mistakes
* comparison: MVC vs MVVM vs VIPER vs Clean

Just tell me!
