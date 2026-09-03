# UIKit — Common Differences & Interview Questions

A collection of commonly asked UIKit comparison questions for iOS interviews.

---

# 1. `frame` vs `bounds`

This is one of the most important UIKit geometry questions.

## `frame`

`frame` describes a view's **position and size in its superview's coordinate system**.

```swift
view.frame
```

Think:

> **Where is this view inside its parent?**

Example:

```swift
let view = UIView(
    frame: CGRect(
        x: 20,
        y: 50,
        width: 100,
        height: 200
    )
)
```

The frame means:

```text
SuperView
┌──────────────────────────────┐
│                              │
│    x = 20                    │
│    y = 50                    │
│    ┌──────────────┐          │
│    │              │          │
│    │    UIView    │          │
│    │              │          │
│    └──────────────┘          │
│       100 × 200              │
│                              │
└──────────────────────────────┘
```

---

## `bounds`

`bounds` describes a view's **position and size in its own coordinate system**.

Think:

> **What is the view's internal coordinate system?**

Usually:

```swift
view.bounds
```

is:

```text
x = 0
y = 0
width = view width
height = view height
```

Example:

```swift
view.bounds = CGRect(
    x: 0,
    y: 0,
    width: 100,
    height: 200
)
```

---

## `frame` vs `bounds`

| | `frame` | `bounds` |
|---|---|---|
| Coordinate system | Superview | Own view |
| Describes | Position + size | Internal coordinate system |
| `x/y` means | Position in parent | Origin inside the view |
| Affected by transform? | Yes / can become unreliable for transformed views | Represents the view's local coordinate space |
| Common use | Position a view | Define drawing/content area |

### Memory Trick

```text
frame
→ Where am I in my parent?

bounds
→ What is my own coordinate system?
```

---

# 2. `center` vs `frame`

`center` represents the **center point of the view in its superview's coordinate system**.

```swift
view.center
```

For:

```text
frame:
x = 20
y = 30
width = 100
height = 200
```

The center is:

```text
x = 20 + 100 / 2 = 70
y = 30 + 200 / 2 = 130
```

So:

```swift
view.center
// CGPoint(x: 70, y: 130)
```

### When to use

`center` is convenient when positioning something around a specific point:

```swift
view.center = parentView.center
```

This centers the view inside its parent.

---

# 3. `frame` vs `bounds` vs `center`

```text
                 Superview
┌─────────────────────────────────┐
│                                 │
│       frame                     │
│     ┌──────────────┐            │
│     │              │            │
│     │      ●       │ ← center   │
│     │              │            │
│     └──────────────┘            │
│       ↑          ↑              │
│       └─ bounds ─┘              │
│                                 │
└─────────────────────────────────┘
```

Remember:

```text
frame  → position + size in parent
bounds → local coordinate system
center → center point in parent
```

---

# 4. `UIView` vs `CALayer`

## `UIView`

`UIView` is a UIKit object responsible for:

- Layout
- Touch handling
- Event handling
- Drawing
- View hierarchy
- Accessibility
- Animations

Example:

```swift
let view = UIView()
```

---

## `CALayer`

`CALayer` belongs to Core Animation.

It is mainly responsible for:

- Rendering
- Background
- Border
- Corner radius
- Shadow
- Animations

Example:

```swift
view.layer.cornerRadius = 10
view.layer.shadowOpacity = 0.2
```

### Difference

```text
UIView
   ↓
User interaction + layout + events

CALayer
   ↓
Rendering + visual appearance + animations
```

A `UIView` has a backing `CALayer`.

---

# 5. `UITableView` vs `UICollectionView`

Both are used to display collections of data efficiently.

## `UITableView`

Best suited for **one-dimensional lists**.

Examples:

```text
Settings
Contacts
Messages
Orders
```

Typical structure:

```text
Row
Row
Row
Row
Row
```

---

## `UICollectionView`

More flexible.

It can display:

```text
Grid
Grid
Grid
```

or:

```text
Horizontal list
Horizontal list
```

or more complex custom layouts.

Examples:

- Photo gallery
- Product grid
- Dashboard
- Horizontal carousel
- Pinterest-style layouts

---

## Comparison

| | `UITableView` | `UICollectionView` |
|---|---|---|
| Primary use | Lists | Lists + grids + custom layouts |
| Layout flexibility | Limited | High |
| Sections | Yes | Yes |
| Headers/footers | Yes | Yes |
| Grid | Possible but not natural | Native/common |
| Custom layouts | Limited | Excellent |
| Horizontal scrolling | Not its primary use | Supported |
| Cell reuse | Yes | Yes |

### Memory Trick

```text
UITableView
→ Mostly a vertical list

UICollectionView
→ Flexible collection layout
```

---

# 6. `UITableViewCell` vs `UICollectionViewCell`

Both are reusable cells.

### UITableView

```swift
class MyCell: UITableViewCell {
}
```

Register:

```swift
tableView.register(
    MyCell.self,
    forCellReuseIdentifier: "MyCell"
)
```

---

### UICollectionView

```swift
class MyCell: UICollectionViewCell {
}
```

Register:

```swift
collectionView.register(
    MyCell.self,
    forCellWithReuseIdentifier: "MyCell"
)
```

The concept is the same:

```text
Create a limited number of cells
        ↓
Reuse them while scrolling
        ↓
Better memory/performance
```

---

# 7. `UIViewController` vs `UIView`

## `UIView`

Represents the **visual UI element**.

Examples:

```swift
UILabel
UIButton
UIImageView
UIView
```

---

## `UIViewController`

Manages a screen or part of a screen.

Responsibilities include:

- Managing views
- Handling lifecycle
- Navigation
- Responding to events
- Coordinating UI logic

Example:

```swift
class HomeViewController: UIViewController {
}
```

### Memory Trick

```text
UIView
→ What the user sees

UIViewController
→ Manages what the user sees
```

---

# 8. `viewDidLoad` vs `viewWillAppear` vs `viewDidAppear`

## `viewDidLoad`

Called after the view has been loaded into memory.

Usually used for **one-time setup**:

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    setupUI()
    setupBindings()
    setupTableView()
}
```

---

## `viewWillAppear`

Called every time before the view appears.

Good for refreshing data:

```swift
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)

    refreshData()
}
```

---

## `viewDidAppear`

Called after the view has appeared on screen.

Useful when something requires the view to actually be visible:

```swift
override func viewDidAppear(_ animated: Bool) {
    super.viewDidAppear(animated)

    startAnimation()
}
```

### Lifecycle

```text
viewDidLoad
     ↓
viewWillAppear
     ↓
viewWillLayoutSubviews
     ↓
viewDidLayoutSubviews
     ↓
viewDidAppear
```

`viewDidLoad` generally happens once per loaded view, while appearance callbacks can happen many times.

---

# 9. `viewWillLayoutSubviews` vs `viewDidLayoutSubviews`

## `viewWillLayoutSubviews`

Called **before** UIKit lays out the subviews.

```swift
override func viewWillLayoutSubviews() {
    super.viewWillLayoutSubviews()
}
```

Use it when you need to prepare for layout.

---

## `viewDidLayoutSubviews`

Called **after** UIKit has laid out the subviews.

```swift
override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()

    // Frames are now updated
}
```

Useful when you need the final layout/frame values.

### Memory Trick

```text
Will
→ Before layout

Did
→ After layout
```

---

# 10. `addSubview` vs `insertSubview`

## `addSubview`

Adds a view on top of the existing subviews.

```swift
parentView.addSubview(childView)
```

Conceptually:

```text
Parent
├── A
├── B
└── Child ← added to front
```

---

## `insertSubview`

Allows you to specify the position in the hierarchy.

```swift
parentView.insertSubview(
    childView,
    at: 0
)
```

or:

```swift
parentView.insertSubview(
    childView,
    belowSubview: anotherView
)
```

Useful when controlling z-order.

---

# 11. `isHidden` vs `alpha`

## `isHidden`

```swift
view.isHidden = true
```

The view becomes hidden.

It is not rendered and doesn't receive normal interaction.

---

## `alpha`

```swift
view.alpha = 0
```

The view becomes fully transparent.

The view still exists in the hierarchy and participates in layout.

For interaction, don't rely on alpha alone; explicitly disable interaction when needed:

```swift
view.isUserInteractionEnabled = false
```

### Difference

```text
isHidden = true
→ Hidden

alpha = 0
→ Transparent
```

---

# 12. `removeFromSuperview` vs `isHidden`

### `isHidden`

```swift
view.isHidden = true
```

The view remains in the hierarchy.

```text
Parent
 └── View
```

---

### `removeFromSuperview`

```swift
view.removeFromSuperview()
```

The view is removed from its superview.

```text
Parent
 └── View removed
```

If you need to show it again, you must add it back:

```swift
parentView.addSubview(view)
```

---

# 13. `UIStackView` vs Manual Constraints

## UIStackView

Automatically manages layout of arranged subviews.

```swift
let stackView = UIStackView(
    arrangedSubviews: [
        titleLabel,
        subtitleLabel,
        button
    ]
)

stackView.axis = .vertical
stackView.spacing = 8
```

Good for:

- Vertical layouts
- Horizontal layouts
- Simple forms
- Dynamic content

---

## Manual Auto Layout

You create explicit constraints:

```swift
NSLayoutConstraint.activate([
    titleLabel.topAnchor.constraint(
        equalTo: view.topAnchor,
        constant: 20
    )
])
```

Good for:

- Complex layouts
- Precise relationships
- Custom positioning

### Important

`UIStackView` doesn't eliminate Auto Layout.

It **uses Auto Layout internally** to arrange its arranged subviews.

---

# 14. Auto Layout vs Frame-Based Layout

## Frame-Based Layout

You manually set:

```swift
view.frame = CGRect(...)
```

You are responsible for calculating positions and sizes.

---

## Auto Layout

You define relationships:

```swift
view.leadingAnchor.constraint(
    equalTo: parent.leadingAnchor,
    constant: 20
)
```

UIKit calculates the final frames.

### Difference

```text
Frame-based
→ "Put this view at x=20, y=50"

Auto Layout
→ "Keep this view 20pt from the leading edge"
```

Auto Layout is generally preferred for adaptive layouts across:

- Different screen sizes
- Orientations
- Dynamic Type
- Localization
- Different devices

---

# 15. `intrinsicContentSize` vs `sizeThatFits`

## `intrinsicContentSize`

A view can provide its natural/preferred size.

For example:

```swift
label.intrinsicContentSize
```

A label's intrinsic size depends on its text, font, etc.

---

## `sizeThatFits`

Asks a view:

> "What size would you like if you're given this constraint?"

Example:

```swift
let size = label.sizeThatFits(
    CGSize(width: 200, height: .greatestFiniteMagnitude)
)
```

### Difference

```text
intrinsicContentSize
→ Natural size

sizeThatFits
→ Size that fits within proposed constraints
```

---

# 16. `weak` vs `strong` Delegate

UIKit delegates are commonly declared `weak`:

```swift
weak var delegate: MyDelegate?
```

Why?

To avoid a **retain cycle**.

Typical relationship:

```text
ViewController
    │
    │ owns
    ↓
TableView
    │
    │ delegate
    ↓
ViewController
```

If the delegate were strong:

```text
ViewController
   ↓ strong
TableView
   ↓ strong
ViewController
```

This creates a retain cycle.

Using `weak`:

```text
ViewController
   ↓ strong
TableView
   ↓ weak
ViewController
```

allows the view controller to be deallocated.

---

# 17. `present` vs `pushViewController`

## `present`

Displays a view controller modally.

```swift
present(
    detailsViewController,
    animated: true
)
```

Conceptually:

```text
Screen A
   ↓
present
   ↓
Screen B
```

---

## `pushViewController`

Adds a view controller to a navigation stack.

```swift
navigationController?.pushViewController(
    detailsViewController,
    animated: true
)
```

Conceptually:

```text
Navigation Stack

[Home]
   ↓ push
[Home, Details]
```

The user can normally go back by popping the details controller.

### Memory Trick

```text
present
→ Modal

push
→ Navigation stack
```

---

# 18. `popViewController` vs `dismiss`

## `popViewController`

Removes the top view controller from a navigation stack.

```swift
navigationController?.popViewController(
    animated: true
)
```

---

## `dismiss`

Dismisses a presented view controller.

```swift
dismiss(animated: true)
```

### Memory Trick

```text
push  → pop

present → dismiss
```

---

# 19. `UIScrollView` vs `UITableView`

`UITableView` is actually built on top of `UIScrollView`.

Conceptually:

```text
UIScrollView
    ↓
UITableView
    ↓
UICollectionView
```

`UIScrollView` gives you scrolling behavior.

`UITableView` adds:

- Cells
- Sections
- Row reuse
- List-specific behavior

Use `UIScrollView` when you have arbitrary content rather than a reusable list.

---

# 20. `UIControl` vs `UIView`

`UIView` is the base class for visual elements.

`UIControl` is a specialized `UIView` designed to communicate user interactions.

Examples:

```text
UIView
 ├── UILabel
 ├── UIImageView
 └── UIControl
       ├── UIButton
       ├── UISwitch
       └── UISlider
```

`UIControl` provides target-action mechanisms such as:

```swift
button.addTarget(
    self,
    action: #selector(buttonTapped),
    for: .touchUpInside
)
```

---

# 21. Target-Action vs Delegate

## Target-Action

Usually used for **events from controls**.

```swift
button.addTarget(
    self,
    action: #selector(didTapButton),
    for: .touchUpInside
)
```

Think:

```text
Button
   ↓
"Something happened"
   ↓
Target + Action
```

---

## Delegate

Used for **communication and responsibility sharing** between objects.

Example:

```swift
tableView.delegate = self
```

The delegate can receive many callbacks:

```swift
func tableView(
    _ tableView: UITableView,
    didSelectRowAt indexPath: IndexPath
)
```

### Memory Trick

```text
Target-Action
→ Control event

Delegate
→ Object communication / behavior
```

---

# 22. Delegate vs DataSource

This is a very common UIKit interview question.

## Delegate

Controls **behavior/interactions**.

Example:

```swift
func tableView(
    _ tableView: UITableView,
    didSelectRowAt indexPath: IndexPath
)
```

---

## DataSource

Provides **data/content**.

Example:

```swift
func tableView(
    _ tableView: UITableView,
    numberOfRowsInSection section: Int
) -> Int
```

and:

```swift
func tableView(
    _ tableView: UITableView,
    cellForRowAt indexPath: IndexPath
) -> UITableViewCell
```

### Memory Trick

```text
DataSource
→ "What data should I show?"

Delegate
→ "What should I do when something happens?"
```

---

# 23. `UITableViewDataSourcePrefetching`

`UITableViewDataSourcePrefetching` allows you to prepare data **before the user actually needs it**.

Example:

```swift
func tableView(
    _ tableView: UITableView,
    prefetchRowsAt indexPaths: [IndexPath]
) {
    // Start loading upcoming data
}
```

Useful for:

- Image loading
- Pagination
- Network requests
- Preparing expensive resources

---

# 24. Reuse Identifiers

Table and collection views reuse cells to reduce memory usage.

Instead of creating a new cell for every item:

```text
1000 items
↓
Don't create 1000 cells
↓
Create only visible cells
↓
Reuse them while scrolling
```

Example:

```swift
let cell = tableView.dequeueReusableCell(
    withIdentifier: "Cell",
    for: indexPath
)
```

### Why reuse?

Without reuse:

```text
1000 items
→ potentially 1000 views
→ higher memory usage
```

With reuse:

```text
1000 items
→ ~visible cells + small buffer
→ much lower memory usage
```

---

# 25. `layoutIfNeeded` vs `setNeedsLayout`

## `setNeedsLayout`

Tells UIKit:

> "This view needs layout. Do it during the next layout pass."

```swift
view.setNeedsLayout()
```

It doesn't immediately perform layout.

---

## `layoutIfNeeded`

Tells UIKit:

> "If layout is needed, perform it now."

```swift
view.layoutIfNeeded()
```

Commonly used inside animations:

```swift
UIView.animate(withDuration: 0.3) {
    self.view.layoutIfNeeded()
}
```

### Memory Trick

```text
setNeedsLayout
→ Schedule layout

layoutIfNeeded
→ Perform layout now if needed
```

---

# 26. `setNeedsDisplay` vs `setNeedsLayout`

## `setNeedsLayout`

Used when the **layout/geometry** changed.

```swift
view.setNeedsLayout()
```

---

## `setNeedsDisplay`

Used when the **visual content needs redrawing**.

```swift
view.setNeedsDisplay()
```

For a custom view:

```swift
override func draw(_ rect: CGRect) {
    // Custom drawing
}
```

### Difference

```text
setNeedsLayout
→ "My position/size changed."

setNeedsDisplay
→ "My pixels need to be redrawn."
```

---

# 27. `contentMode` vs Auto Layout

`contentMode` controls **how the view's content is positioned/scaled inside its bounds**.

For example:

```swift
imageView.contentMode = .scaleAspectFit
```

This is different from Auto Layout.

```text
Auto Layout
→ Determines view's frame

contentMode
→ Determines how content fits inside that frame
```

Example:

```text
Auto Layout
       ↓
UIImageView = 200 × 200

contentMode
       ↓
How the image appears inside 200 × 200
```

---

# 28. `clipsToBounds` vs `masksToBounds`

These are related but belong to different APIs.

### UIView

```swift
view.clipsToBounds = true
```

Controls whether subviews can draw outside the view's bounds.

### CALayer

```swift
view.layer.masksToBounds = true
```

Controls whether the layer's content is clipped to its bounds.

Common example:

```swift
imageView.layer.cornerRadius = 20
imageView.clipsToBounds = true
```

or:

```swift
imageView.layer.cornerRadius = 20
imageView.layer.masksToBounds = true
```

---

# 29. `UserDefaults` vs Keychain

Both can persist data, but they serve different purposes.

## UserDefaults

For small, non-sensitive preferences:

```swift
UserDefaults.standard.set(
    true,
    forKey: "darkMode"
)
```

Examples:

```text
Theme
First launch
Selected language
Simple preferences
```

---

## Keychain

For sensitive credentials:

```text
Access tokens
Passwords
Authentication credentials
```

### Memory Trick

```text
UserDefaults
→ Preferences

Keychain
→ Secrets
```

---

# 30. `NotificationCenter` vs Delegate

## Delegate

Usually **one-to-one** communication.

```text
Object A
   ↓
Delegate
   ↓
Object B
```

---

## NotificationCenter

Useful for **one-to-many** communication.

```text
             ┌── Observer A
             │
Notification ├── Observer B
             │
             └── Observer C
```

Example:

```swift
NotificationCenter.default.post(
    name: .userDidLogout,
    object: nil
)
```

Observers can listen:

```swift
NotificationCenter.default.addObserver(
    self,
    selector: #selector(handleLogout),
    name: .userDidLogout,
    object: nil
)
```

### Memory Trick

```text
Delegate
→ One-to-one

NotificationCenter
→ One-to-many
```

---

# Quick Interview Cheat Sheet

| Question | Short Answer |
|---|---|
| `frame` vs `bounds` | Frame = parent coordinates, bounds = local coordinates |
| `center` vs `frame` | Center = center point, frame = position + size |
| `UIView` vs `CALayer` | View = interaction/layout, layer = rendering |
| `UITableView` vs `UICollectionView` | Table = list, collection = flexible layouts |
| `viewDidLoad` vs `viewWillAppear` | Initial setup vs every appearance |
| `viewWillLayoutSubviews` vs `viewDidLayoutSubviews` | Before vs after layout |
| `isHidden` vs `alpha` | Hidden vs transparent |
| `addSubview` vs `insertSubview` | Add vs control hierarchy position |
| Auto Layout vs frame | Relationships vs manually calculated positions |
| `intrinsicContentSize` vs `sizeThatFits` | Natural size vs size fitting proposal |
| `present` vs `push` | Modal vs navigation stack |
| `pop` vs `dismiss` | Remove from navigation stack vs dismiss modal |
| Delegate vs DataSource | Behavior vs data |
| Target-Action vs Delegate | Control event vs object communication |
| `setNeedsLayout` vs `layoutIfNeeded` | Schedule vs perform layout |
| `setNeedsDisplay` vs `setNeedsLayout` | Redraw vs relayout |
| `UserDefaults` vs Keychain | Preferences vs sensitive data |
| Delegate vs NotificationCenter | One-to-one vs one-to-many |

---

# Most Important Ones to Memorize

For a Senior iOS interview, prioritize these:

```text
1.  frame vs bounds
2.  UITableView vs UICollectionView
3.  UIView vs CALayer
4.  viewDidLoad vs viewWillAppear vs viewDidAppear
5.  Delegate vs DataSource
6.  Delegate vs NotificationCenter
7.  Target-Action vs Delegate
8.  Auto Layout vs Frame
9.  setNeedsLayout vs layoutIfNeeded
10. setNeedsDisplay vs setNeedsLayout
11. present vs push
12. pop vs dismiss
13. isHidden vs alpha
14. UIStackView vs Auto Layout
15. intrinsicContentSize vs sizeThatFits
16. clipsToBounds vs masksToBounds
17. UITableView cell reuse
18. UIScrollView vs UITableView
19. UIView vs UIControl
20. UserDefaults vs Keychain
```

# Final Memory Map

```text
                 UIKit
                   │
       ┌───────────┼───────────┐
       │           │           │
     Layout      Views       Events
       │           │           │
 frame/bounds   UIView       Delegate
 center         CALayer      DataSource
 Auto Layout    UIControl    Target-Action
 StackView      TableView    NotificationCenter
                Collection
```

The key for UIKit interviews is not just memorizing definitions. For every comparison, be able to answer:

```text
What is it?
     ↓
What's the difference?
     ↓
When would I use each one?
     ↓
Give a real-world example.
```