# Code Smells & Anti-Patterns

## What Are Code Smells?

Indicators that something MAY be wrong. Not bugs, but design problems that make code hard to understand, change, or test.

## The Five Categories

### 1. Bloaters
Code that has grown too large.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Long Method** | > 10 lines | Extract Method |
| **Large Class** | > 50 lines, multiple responsibilities | Extract Class |
| **Long Parameter List** | > 3 parameters | Introduce Parameter Object |
| **Data Clumps** | Same group of variables appear together | Extract Class |
| **Primitive Obsession** | Primitives instead of small objects | Wrap in Value Object |

### 2. Object-Orientation Abusers
Misuse of OO principles.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Switch Statements** | Type checking, large `when`/if-else | Replace with Polymorphism |
| **Parallel Inheritance** | Adding subclass requires adding another | Merge Hierarchies |
| **Refused Bequest** | Subclass doesn't use parent methods | Replace Inheritance with Delegation |
| **Alternative Classes** | Different interfaces, same concept | Rename, Extract Superclass |

### 3. Change Preventers
Code that makes changes difficult.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Divergent Change** | One class changed for many reasons | Extract Class (SRP) |
| **Shotgun Surgery** | One change touches many classes | Move Method/Field together |
| **Parallel Inheritance** | (see above) | Merge Hierarchies |

### 4. Dispensables
Code that can be removed.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Comments** | Explaining bad code | Rename, Extract Method |
| **Duplicate Code** | Copy-paste | Extract Method, Pull Up Method |
| **Dead Code** | Unreachable code | Delete |
| **Speculative Generality** | "Just in case" code | Delete (YAGNI) |
| **Lazy Class** | Class that does almost nothing | Inline Class |

### 5. Couplers
Excessive coupling between classes.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Feature Envy** | Method uses another class's data extensively | Move Method |
| **Inappropriate Intimacy** | Classes know too much about each other | Move Method, Extract Class |
| **Message Chains** | `a.b.c.d` | Hide Delegate |
| **Middle Man** | Class only delegates | Inline Class |

---

## The Seven Most Common Code Smells

### 1. Long Method

**Symptom:** Method > 10 lines, doing multiple things.

```kotlin
// SMELL
fun processOrder(order: Order) {
    // Validate
    if (order.items.isEmpty()) throw IllegalArgumentException("Empty")
    val customer = order.customer ?: throw IllegalArgumentException("No customer")

    // Calculate
    var total = 0.0
    for (item in order.items) {
        total += item.price * item.quantity
        if (item.discount != null) {
            total -= item.discount
        }
    }

    // Apply tax
    val taxRate = getTaxRate(customer.state)
    total = total * (1 + taxRate)

    // Save
    db.orders.insert(order.copy(total = total))

    // Notify
    emailService.send(customer.email, "Order confirmed")
}

// REFACTORED
fun processOrder(order: Order) {
    validateOrder(order)
    val total = calculateTotal(order)
    saveOrder(order, total)
    notifyCustomer(order)
}
```

### 2. Large Class

**Symptom:** Class with many responsibilities, > 50 lines.

```kotlin
// SMELL: God class
class User {
    // User data
    lateinit var name: String
    lateinit var email: String

    // Authentication
    fun login() { }
    fun logout() { }
    fun resetPassword() { }

    // Preferences
    fun setTheme() { }
    fun setLanguage() { }

    // Notifications
    fun sendEmail() { }
    fun sendSMS() { }

    // Billing
    fun charge() { }
    fun refund() { }
}

// REFACTORED: Separate classes
class User(val name: String, val email: String)
class AuthService { fun login() { } fun logout() { } fun resetPassword() { } }
class UserPreferences { fun setTheme() { } fun setLanguage() { } }
class NotificationService { fun sendEmail() { } fun sendSMS() { } }
class BillingService { fun charge() { } fun refund() { } }
```

### 3. Feature Envy

**Symptom:** Method uses another class's data more than its own.

```kotlin
// SMELL: Order envies Customer
class Order(private val customer: Customer) {
    fun calculateShipping(): Double {
        if (customer.country == "US") {
            if (customer.state == "CA") return 10.0
            return 15.0
        }
        return 25.0
    }
}

// REFACTORED: Move to Customer
class Customer(val country: String, val state: String) {
    fun getShippingCost(): Double {
        if (country == "US") {
            if (state == "CA") return 10.0
            return 15.0
        }
        return 25.0
    }
}

class Order(private val customer: Customer) {
    fun calculateShipping(): Double {
        return customer.getShippingCost()
    }
}
```

### 4. Primitive Obsession

**Symptom:** Using primitives for domain concepts.

```kotlin
// SMELL
fun createUser(email: String, age: Int, zipCode: String) {
    // No validation, easy to pass wrong values
    if (!email.contains('@')) throw IllegalArgumentException()
    if (age < 0) throw IllegalArgumentException()
}

// REFACTORED: Value objects
@JvmInline
value class Email(val value: String) {
    init {
        require('@' in value) { "Invalid email" }
    }
}

@JvmInline
value class Age(val value: Int) {
    init {
        require(value in 0..150) { "Invalid age" }
    }
}

fun createUser(email: Email, age: Age, address: Address) {
    // Type system prevents invalid data
}
```

### 5. Switch Statements

**Symptom:** Switching on type, repeated across codebase.

```kotlin
// SMELL: same `when` repeated for every operation
sealed interface Shape
data class Circle(val radius: Double) : Shape
data class Rectangle(val width: Double, val height: Double) : Shape
data class Triangle(val base: Double, val height: Double) : Shape

fun getArea(shape: Shape): Double = when (shape) {
    is Circle -> PI * shape.radius * shape.radius
    is Rectangle -> shape.width * shape.height
    is Triangle -> 0.5 * shape.base * shape.height
}

fun getPerimeter(shape: Shape): Double = when (shape) { // Same `when` again!
    is Circle -> 2 * PI * shape.radius
    // ...
}

// REFACTORED: Polymorphism
interface Shape {
    fun getArea(): Double
    fun getPerimeter(): Double
}

class Circle(private val radius: Double) : Shape {
    override fun getArea(): Double = PI * radius * radius
    override fun getPerimeter(): Double = 2 * PI * radius
}
```

> An exhaustive `when` over a `sealed` hierarchy is acceptable when it appears **once** (e.g. serialization). The smell is repeating the same type dispatch across many functions - adding a type then means editing every one of them.

### 6. Inappropriate Intimacy

**Symptom:** Classes know too much about each other's internals.

```kotlin
// SMELL
class Order(private val items: List<OrderItem>) {
    fun process() {
        val inventory = Inventory()
        // Reaching into inventory's internals
        for (item in items) {
            val stock = inventory.stockLevels.getValue(item.sku)
            if (stock.quantity < item.quantity) {
                throw IllegalStateException("Out of stock")
            }
            inventory.stockLevels.getValue(item.sku).quantity -= item.quantity
        }
    }
}

// REFACTORED: Tell, don't ask
class Inventory {
    private val stockLevels = mutableMapOf<String, Stock>()

    fun reserve(items: List<OrderItem>): ReserveResult {
        // Inventory manages its own state
        for (item in items) {
            if (!canReserve(item)) {
                return ReserveResult.OutOfStock(item)
            }
        }
        deductStock(items)
        return ReserveResult.Success
    }

    private fun canReserve(item: OrderItem): Boolean = TODO()
    private fun deductStock(items: List<OrderItem>) = TODO()
}

sealed interface ReserveResult {
    data object Success : ReserveResult
    data class OutOfStock(val failedItem: OrderItem) : ReserveResult
}

class Order(private val items: List<OrderItem>) {
    fun process(inventory: Inventory) {
        val result = inventory.reserve(items)
        if (result is ReserveResult.OutOfStock) {
            throw OutOfStockException(result.failedItem)
        }
    }
}
```

### 7. Speculative Generality

**Symptom:** "Just in case" abstractions that aren't used.

```kotlin
// SMELL: Over-engineered for hypothetical needs
interface PaymentProcessor {
    fun process()
    fun rollback()
    fun audit()
    fun generateReport()
    fun scheduleRecurring()
}

class StripeProcessor : PaymentProcessor {
    override fun process() { /* actual code */ }
    override fun rollback() = TODO("Not implemented")
    override fun audit() = TODO("Not implemented")
    override fun generateReport() = TODO("Not implemented")
    override fun scheduleRecurring() = TODO("Not implemented")
}

// REFACTORED: YAGNI
interface PaymentProcessor {
    fun process()
}

class StripeProcessor : PaymentProcessor {
    override fun process() { /* actual code */ }
}
// Add other methods when actually needed
```

---

## Prevention Strategies

1. **Follow Object Calisthenics** - Rules prevent most smells
2. **Practice TDD** - Tests reveal design problems early
3. **Review in pairs** - Fresh eyes catch smells
4. **Refactor continuously** - Don't let smells accumulate
5. **Apply SOLID** - Prevents structural smells
6. **Use static analysis** - Tools catch common issues (Detekt, klint)

---

## When You Find a Smell

1. **Confirm it's a problem** - Not all smells need fixing
2. **Ensure test coverage** - Before refactoring
3. **Refactor in small steps** - Keep tests passing
4. **Commit frequently** - Easy to revert if needed
