# Design Patterns

## What Are Design Patterns?

Reusable solutions to common design problems. A shared vocabulary for discussing design.

## WARNING: Don't Force Patterns

> "Let patterns emerge from refactoring, don't force them upfront."

Patterns should solve problems you HAVE, not problems you MIGHT have.

## When to Use Patterns

1. **You recognize the problem** - You've seen it before
2. **The pattern fits** - Not forcing it
3. **It simplifies** - Doesn't add unnecessary complexity
4. **Team understands it** - Shared knowledge

---

## Creational Patterns

### Singleton

**Purpose:** Ensure only one instance exists.

**When to use:** Global configuration, connection pools, logging.

**Warning:** Often overused. Consider dependency injection instead.

```kotlin
// `object` is Kotlin's singleton: lazily initialized, thread-safe
object Logger {
    fun log(message: String) { /* ... */ }
}
```

### Factory

**Purpose:** Create objects without specifying exact class.

**When to use:** Object creation logic is complex, or varies by type.

```kotlin
interface Notification {
    fun send(message: String)
}

class EmailNotification : Notification { /* ... */ }
class SMSNotification : Notification { /* ... */ }
class PushNotification : Notification { /* ... */ }

enum class NotificationType { EMAIL, SMS, PUSH }

class NotificationFactory {
    fun create(type: NotificationType): Notification = when (type) {
        NotificationType.EMAIL -> EmailNotification()
        NotificationType.SMS -> SMSNotification()
        NotificationType.PUSH -> PushNotification()
    }
}
```

### Builder

**Purpose:** Construct complex objects step by step.

**When to use:** Objects with many optional parameters, test data creation.

```kotlin
class UserBuilder {
    private var name: String? = null
    private var email: String? = null
    private var age: Int? = null

    fun withName(name: String) = apply { this.name = name }

    fun withEmail(email: String) = apply { this.email = email }

    fun withAge(age: Int) = apply { this.age = age }

    fun build(): User = User(
        name = requireNotNull(name) { "name is required" },
        email = requireNotNull(email) { "email is required" },
        age = age,
    )
}

// Usage
val user = UserBuilder()
    .withName("Alice")
    .withEmail("alice@example.com")
    .build()
```

> In Kotlin, default + named arguments (`User(name = "Alice")`) or an `apply { }` block often remove the need for a builder. Reach for a builder when construction is multi-step, needs validation, or builds test data.

### Prototype

**Purpose:** Create new objects by cloning existing ones.

**When to use:** Object creation is expensive, or you need copies with slight variations.

```kotlin
// Every data class has copy() - Kotlin's built-in (shallow) prototype
data class Document(
    val title: String,
    val content: String,
    val metadata: Metadata,
) {
    // copy() is shallow; copy nested mutable objects yourself for a deep clone
    fun deepCopy(): Document = copy(metadata = metadata.copy())
}

// Usage - a copy with a slight variation
val draft = Document("Spec", "Draft", Metadata(author = "Ada"))
val revised = draft.copy(title = "Spec v2")
```

> Kotlin's `data class.copy()` makes a hand-rolled Prototype unnecessary. Prefer it (and `apply { }` for variations) over `clone()` methods, which also collide with `java.lang.Object.clone()` on the JVM.

---

## Structural Patterns

### Adapter

**Purpose:** Make incompatible interfaces work together.

**When to use:** Integrating third-party libraries, legacy code.

```kotlin
// Third-party library with different interface
class OldPaymentAPI {
    fun makePayment(cents: Long): Boolean { /* ... */ }
}

// Our interface
interface PaymentGateway {
    fun charge(amount: Money): ChargeResult
}

// Adapter
class OldPaymentAdapter(private val oldAPI: OldPaymentAPI) : PaymentGateway {
    override fun charge(amount: Money): ChargeResult {
        val success = oldAPI.makePayment(amount.toCents())
        return if (success) ChargeResult.success() else ChargeResult.failed()
    }
}
```

### Decorator

**Purpose:** Add behavior to objects dynamically.

**When to use:** Adding features without modifying existing code.

```kotlin
interface Notifier {
    fun send(message: String)
}

class EmailNotifier : Notifier {
    override fun send(message: String) {
        println("Email: $message")
    }
}

// Decorators - interface delegation (`by`) forwards everything we don't override
class SMSDecorator(private val wrapped: Notifier) : Notifier by wrapped {
    override fun send(message: String) {
        wrapped.send(message)
        println("SMS: $message")
    }
}

class SlackDecorator(private val wrapped: Notifier) : Notifier by wrapped {
    override fun send(message: String) {
        wrapped.send(message)
        println("Slack: $message")
    }
}

// Usage - compose behaviors
val notifier = SlackDecorator(
    SMSDecorator(
        EmailNotifier()
    )
)
notifier.send("Alert!") // Sends to all three
```

### Proxy

**Purpose:** Control access to an object.

**When to use:** Lazy loading, access control, logging, caching.

```kotlin
interface Image {
    fun display()
}

class RealImage(private val filename: String) : Image {
    init {
        loadFromDisk() // Expensive
    }

    private fun loadFromDisk() { /* ... */ }

    override fun display() { /* ... */ }
}

// Lazy loading proxy - `by lazy` defers creation until first access
class ImageProxy(private val filename: String) : Image {
    private val realImage: RealImage by lazy { RealImage(filename) }

    override fun display() {
        realImage.display()
    }
}
```

### Composite

**Purpose:** Treat individual objects and compositions uniformly.

**When to use:** Tree structures, hierarchies (files/folders, UI components).

```kotlin
interface Component {
    val price: Double
}

class Product(override val price: Double) : Component

class Box : Component {
    private val children = mutableListOf<Component>()

    fun add(component: Component) {
        children += component
    }

    override val price: Double
        get() = children.sumOf { it.price }
}

// Usage
val smallBox = Box()
smallBox.add(Product(10.0))
smallBox.add(Product(20.0))

val bigBox = Box()
bigBox.add(smallBox)
bigBox.add(Product(50.0))

println(bigBox.price) // 80.0
```

---

## Behavioral Patterns

### Strategy

**Purpose:** Define a family of algorithms, make them interchangeable.

**When to use:** Multiple ways to do something, switchable at runtime.

```kotlin
interface PricingStrategy {
    fun calculate(basePrice: Double): Double
}

class RegularPricing : PricingStrategy {
    override fun calculate(basePrice: Double): Double = basePrice
}

class PremiumDiscount : PricingStrategy {
    override fun calculate(basePrice: Double): Double = basePrice * 0.8 // 20% off
}

class BlackFriday : PricingStrategy {
    override fun calculate(basePrice: Double): Double = basePrice * 0.5 // 50% off
}

class ShoppingCart(private val pricing: PricingStrategy) {
    fun calculateTotal(items: List<Item>): Double {
        val base = items.sumOf { it.price }
        return pricing.calculate(base)
    }
}
```

### Observer

**Purpose:** Notify multiple objects about state changes.

**When to use:** Event systems, pub/sub, reactive updates.

```kotlin
interface Observer {
    fun update(event: OrderEvent)
}

class EventEmitter {
    private val observers = mutableListOf<Observer>()

    fun subscribe(observer: Observer) {
        observers += observer
    }

    fun unsubscribe(observer: Observer) {
        observers -= observer
    }

    fun emit(event: OrderEvent) {
        observers.forEach { it.update(event) }
    }
}

sealed interface OrderEvent {
    data class OrderPlaced(val order: Order) : OrderEvent
}

// Usage
class OrderService : EventEmitter() {
    fun placeOrder(order: Order) {
        // Process order...
        emit(OrderEvent.OrderPlaced(order))
    }
}

class EmailService : Observer {
    override fun update(event: OrderEvent) {
        when (event) {
            is OrderEvent.OrderPlaced -> sendConfirmation(event.order)
        }
    }

    private fun sendConfirmation(order: Order) { /* ... */ }
}
```

> In production Kotlin, a `MutableSharedFlow` (exposed as `SharedFlow`) is the idiomatic, coroutine-friendly observer.

### Template Method

**Purpose:** Define algorithm skeleton, let subclasses override steps.

**When to use:** Common algorithm with varying steps.

```kotlin
abstract class DataExporter {
    // Template method - defines the algorithm
    fun export(data: List<Data>) {
        validate(data)
        val formatted = format(data)
        write(formatted)
        notifyCompletion()
    }

    // Common steps
    private fun validate(data: List<Data>) { /* ... */ }
    private fun notifyCompletion() { /* ... */ }

    // Steps to override
    protected abstract fun format(data: List<Data>): String
    protected abstract fun write(content: String)
}

class CSVExporter : DataExporter() {
    override fun format(data: List<Data>): String =
        data.joinToString("\n") { it.toCSV() }

    override fun write(content: String) {
        File("export.csv").writeText(content)
    }
}

class JSONExporter : DataExporter() {
    override fun format(data: List<Data>): String = TODO("Use kotlinx.serialization")

    override fun write(content: String) {
        File("export.json").writeText(content)
    }
}
```

### Command

**Purpose:** Encapsulate a request as an object.

**When to use:** Undo/redo, queuing, logging actions.

```kotlin
interface Command {
    fun execute()
    fun undo()
}

class AddItemCommand(
    private val cart: Cart,
    private val item: Item,
) : Command {
    override fun execute() {
        cart.add(item)
    }

    override fun undo() {
        cart.remove(item)
    }
}

class CommandHistory {
    private val history = mutableListOf<Command>()

    fun execute(command: Command) {
        command.execute()
        history += command
    }

    fun undo() {
        history.removeLastOrNull()?.undo()
    }
}
```

---

## Pattern Awareness

### The Four-Dimensional Lens

When analyzing new code/libraries, ask:

1. **What problem does it solve?** (Creational, Structural, Behavioral)
2. **What scope?** (Object-level, Class-level, System-level)
3. **When is it applied?** (Compile-time, Runtime)
4. **How coupled?** (Tight, Loose)

This helps recognize patterns even in unfamiliar code.

---

## Anti-Patterns to Avoid

| Anti-Pattern | Problem | Solution |
|--------------|---------|----------|
| **God Object** | Class does everything | Split by responsibility |
| **Spaghetti Code** | Tangled, no structure | Refactor to layers |
| **Golden Hammer** | Using one pattern for everything | Match pattern to problem |
| **Premature Optimization** | Optimizing before needed | YAGNI, profile first |
| **Copy-Paste Programming** | Duplication | Extract, Rule of Three |
