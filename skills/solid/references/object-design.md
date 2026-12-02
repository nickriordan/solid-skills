# Object-Oriented Design

## Responsibility-Driven Design (RDD)

The key insight: **Objects are defined by their responsibilities, not their data.**

### Finding Objects

Start with:
1. **Nouns** in requirements → candidate objects
2. **Verbs** → candidate methods/behaviors
3. **Domain concepts** → value objects

### Finding Responsibilities

Each object should answer:
- What does this object **know**?
- What does this object **do**?
- What does this object **decide**?

### Object Stereotypes

Every class fits one (or maybe two) stereotypes:

| Stereotype | Purpose | Example |
|------------|---------|---------|
| **Information Holder** | Knows things, holds data | `User`, `Product`, `Address` |
| **Structurer** | Maintains relationships | `OrderItems`, `UserGroup` |
| **Service Provider** | Performs work | `PaymentProcessor`, `EmailSender` |
| **Coordinator** | Orchestrates workflow | `OrderFulfillmentService` |
| **Controller** | Makes decisions, delegates | `CheckoutController` |
| **Interfacer** | Transforms between systems | `UserAPIAdapter`, `DatabaseMapper` |

### The Two Questions

For every class, ask:
1. **"What pattern is this?"** - Which stereotype? Which design pattern?
2. **"Is it doing too much?"** - Check object calisthenics rules

If you can't answer clearly, the class needs refactoring.

---

## Tell, Don't Ask

**Command objects to do work. Don't interrogate them and do the work yourself.**

```kotlin
// BAD: Asking, then doing
if (account.balance >= amount) {
    account.balance = account.balance - amount
    // more logic here...
}

// GOOD: Telling
val result = account.withdraw(amount)
if (result is WithdrawResult.Success) {
    // ...
}
```

The object that has the data should have the behavior.

---

## Design by Contract (DbC)

Every method has:
- **Preconditions** - What must be true BEFORE calling
- **Postconditions** - What will be true AFTER calling
- **Invariants** - What is ALWAYS true about the object

```kotlin
class BankAccount(private var balance: Money) {
    // INVARIANT: balance is never negative

    // PRECONDITION: amount > 0
    // POSTCONDITION: balance decreased by amount OR error returned
    fun withdraw(amount: Money): WithdrawResult {
        if (amount.isNegativeOrZero()) {
            return WithdrawResult.InvalidAmount
        }

        if (balance.isLessThan(amount)) {
            return WithdrawResult.InsufficientFunds
        }

        balance = balance - amount
        return WithdrawResult.Success(balance)
    }
}

sealed interface WithdrawResult {
    data object InvalidAmount : WithdrawResult
    data object InsufficientFunds : WithdrawResult
    data class Success(val balance: Money) : WithdrawResult
}
```

> Kotlin has built-in contract tools: `require(condition) { ... }` for preconditions (throws `IllegalArgumentException`), `check(condition) { ... }` for invariants/state (throws `IllegalStateException`), and `init { }` blocks for constructor invariants.

---

## Composition Over Inheritance

**Prefer composing objects over extending classes.**

### Why Inheritance is Problematic:
- Tight coupling between parent and child
- Fragile base class problem
- Difficult to change parent without breaking children
- Forces "is-a" relationship that may not fit

### When to Use Inheritance:
- True "is-a" relationship (rare)
- Framework requirements
- Template Method pattern (intentional)

### Prefer Composition:
```kotlin
// BAD: Inheritance
class PremiumUser : User() {
    fun getDiscount(): Int = 20
}

// GOOD: Composition
class User(private val discountPolicy: DiscountPolicy) {
    val discount: Int
        get() = discountPolicy.calculate()
}

// Now discount behavior is pluggable
User(PremiumDiscount())
User(StandardDiscount())
User(NoDiscount())
```

---

## The Law of Demeter (Principle of Least Knowledge)

**Only talk to your immediate friends.**

A method should only call:
1. Methods on `this`
2. Methods on parameters
3. Methods on objects it creates
4. Methods on its direct components

```kotlin
// BAD: Reaching through objects
order.customer.address.city

// GOOD: Ask the immediate friend
order.shippingCity
```

This reduces coupling - changes to `Address` don't ripple through all callers.

> Kotlin properties make chains look deceptively clean (`a.b.c.d` has no `get...()` noise), but the coupling is the same.

---

## Encapsulation

**Hide internal details, expose behavior.**

### Levels of Encapsulation:
1. **Data** - private fields, no direct access
2. **Implementation** - how things work internally
3. **Type** - concrete class hidden behind interface
4. **Design** - architectural decisions hidden from clients

```kotlin
// BAD: Exposed internals
class Order {
    val items = mutableListOf<Item>()
    var total: Double = 0.0
}

// Client can corrupt state
order.items += item
order.total = -999.0 // Oops!

// GOOD: Encapsulated
class Order(private val items: OrderItems) {
    var total: Money = items.total()
        private set // Read-only outside the class; Money is immutable, so no copy needed

    fun addItem(item: Item) {
        items.add(item)
        recalculateTotal()
    }

    private fun recalculateTotal() {
        total = items.total()
    }
}
```

---

## Polymorphism

**Replace conditionals with types.**

```kotlin
// BAD: Type checking
fun calculateShipping(method: String, value: Double): Double {
    if (method == "standard") return if (value < 50.0) 5.0 else 0.0
    if (method == "express") return 15.0
    if (method == "overnight") return 25.0
    throw IllegalArgumentException("Unknown method")
}

// GOOD: Polymorphism
interface ShippingMethod {
    fun calculateCost(orderValue: Double): Double
}

class StandardShipping : ShippingMethod {
    override fun calculateCost(orderValue: Double): Double =
        if (orderValue < 50.0) 5.0 else 0.0
}

class ExpressShipping : ShippingMethod {
    override fun calculateCost(orderValue: Double): Double = 15.0
}

// Usage - no conditionals
fun calculateShipping(method: ShippingMethod, value: Double): Double {
    return method.calculateCost(value)
}
```

---

## Value Objects vs Entities

### Value Objects
- Defined by their attributes (no identity)
- Immutable
- Comparable by value
- Examples: `Money`, `Email`, `Address`, `DateRange`

```kotlin
// `data class` with only `val` properties is the idiomatic Kotlin value object:
// equals/hashCode/toString are generated by value
data class Money(val amount: BigDecimal, val currency: Currency) {
    operator fun plus(other: Money): Money {
        if (currency != other.currency) {
            throw CurrencyMismatchException(currency, other.currency)
        }
        return Money(amount + other.amount, currency)
    }

    operator fun minus(other: Money): Money {
        if (currency != other.currency) {
            throw CurrencyMismatchException(currency, other.currency)
        }
        return Money(amount - other.amount, currency)
    }

    companion object {
        fun dollars(amount: Long) = Money(BigDecimal.valueOf(amount), Currency.getInstance("USD"))
        fun euros(amount: Long) = Money(BigDecimal.valueOf(amount), Currency.getInstance("EUR"))
    }
}
// Note: BigDecimal.equals is scale-sensitive ("1.0" != "1") - normalize scale on creation
```

### Entities
- Have identity (survives attribute changes)
- Usually mutable (via methods)
- Comparable by identity
- Examples: `User`, `Order`, `Product`

```kotlin
// NOT a data class - entities compare by identity, not attributes
class User(
    val id: UserId,
    private var email: Email,
    private val name: Name,
) {
    override fun equals(other: Any?): Boolean = other is User && id == other.id

    override fun hashCode(): Int = id.hashCode()

    fun changeEmail(newEmail: Email) {
        email = newEmail // Still same user
    }
}
```

---

## Aggregates

A cluster of objects treated as a single unit for data changes.

- One object is the **aggregate root** (entry point)
- External code only references the root
- Root enforces invariants for the entire cluster

```kotlin
// Order is the aggregate root
class Order {
    private val items = mutableListOf<OrderItem>()

    // All access through the root
    fun addItem(product: Product, quantity: Int) {
        val item = OrderItem(product, quantity)
        items += item
        validateTotal()
    }

    fun removeItem(itemId: ItemId) {
        items.removeAll { it.id == itemId }
    }

    // Root enforces invariants
    private fun validateTotal() {
        if (calculateTotal() > MAX_ORDER_VALUE) {
            throw OrderTotalExceededException()
        }
    }

    private fun calculateTotal(): Double = TODO()
}

// BAD: Accessing items directly
order.items += OrderItem(/* ... */) // Bypasses validation!

// GOOD: Through the root
order.addItem(product, 2) // Validation happens
```
