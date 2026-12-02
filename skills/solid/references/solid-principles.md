# SOLID Principles

## Overview

SOLID helps structure software to be flexible, maintainable, and testable. These principles reduce coupling and increase cohesion.

## S - Single Responsibility Principle (SRP)

> "A class should have one, and only one, reason to change."

### Problem It Solves
God objects that do everything - hard to test, hard to change, hard to understand.

### How to Apply
Each class handles ONE responsibility. If you find yourself saying "and" when describing what a class does, split it.

```kotlin
// BAD: Multiple responsibilities
class Order {
    fun calculateTotal(): Double = TODO()
    fun saveToDatabase() = TODO()            // Persistence
    fun generateInvoice(): String = TODO()   // Presentation
}

// GOOD: Single responsibility each
class Order {
    private val items = mutableListOf<OrderItem>()

    fun addItem(item: OrderItem) {
        items += item
    }

    fun calculateTotal(): Double = TODO()
}

class OrderRepository {
    suspend fun save(order: Order) = TODO()
}

class InvoiceGenerator {
    fun generate(order: Order): Invoice = TODO()
}
```

### Detection Questions
- Does this class have multiple reasons to change?
- Can I describe it without using "and"?
- Would different stakeholders request changes to different parts?

---

## O - Open/Closed Principle (OCP)

> "Software entities should be open for extension but closed for modification."

### Problem It Solves
Having to modify existing, tested code every time requirements change. Risk of breaking working features.

### How to Apply
Design abstractions that allow new behavior through new classes, not edits to existing ones.

```kotlin
// BAD: Must modify to add new shipping
class ShippingCalculator {
    fun calculate(type: String, value: Double): Double = when (type) {
        "standard" -> if (value < 50.0) 5.0 else 0.0
        "express" -> 15.0
        // Must add more branches for new types!
        else -> throw IllegalArgumentException("Unknown type: $type")
    }
}

// GOOD: Open for extension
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

// Add new shipping by creating new class, not modifying existing
class SameDayShipping : ShippingMethod {
    override fun calculateCost(orderValue: Double): Double = 25.0
}
```

### Architectural Insight
OCP at architecture level means: **design your codebase so new features are added by adding code, not changing existing code.**

---

## L - Liskov Substitution Principle (LSP)

> "Subtypes must be substitutable for their base types without altering program correctness."

### Problem It Solves
Subclasses that break expectations, requiring type-checking and special cases.

### How to Apply
Subclasses must honor the contract of the parent. If the parent returns positive numbers, subclasses cannot return negatives.

```kotlin
// BAD: Violates parent's contract
open class DiscountPolicy {
    open fun getDiscount(value: Double): Double {
        return 0.0 // Non-negative expected
    }
}

class WeirdDiscount : DiscountPolicy() {
    override fun getDiscount(value: Double): Double {
        return -5.0 // Increases cost! Breaks expectations
    }
}

// GOOD: Enforces contract
class DiscountPolicy(private val discount: Double) {
    init {
        require(discount >= 0) { "Discount must be non-negative" }
    }

    fun getDiscount(): Double = discount
}
```

### Key Insight
This is why you can swap `InMemoryUserRepo` for `PostgresUserRepo` - they both honor the `UserRepo` interface contract.

---

## I - Interface Segregation Principle (ISP)

> "Clients should not be forced to depend on methods they do not use."

### Problem It Solves
Fat interfaces that force partial implementations, empty methods, or throws.

### How to Apply
Split large interfaces into smaller, cohesive ones. Clients depend only on what they need.

```kotlin
// BAD: Fat interface
interface WarehouseDevice {
    fun printLabel(orderId: String)
    fun scanBarcode(): String
    fun packageItem(orderId: String)
}

class BasicPrinter : WarehouseDevice {
    override fun printLabel(orderId: String) { /* works */ }
    override fun scanBarcode(): String = TODO("Not supported") // Forced!
    override fun packageItem(orderId: String) = TODO("Not supported") // Forced!
}

// GOOD: Segregated interfaces
interface LabelPrinter {
    fun printLabel(orderId: String)
}

interface BarcodeScanner {
    fun scanBarcode(): String
}

interface ItemPackager {
    fun packageItem(orderId: String)
}

class BasicPrinter : LabelPrinter {
    override fun printLabel(orderId: String) { /* only what it does */ }
}
```

### Detection
If you see `TODO()` or empty method bodies, the interface is too fat.

---

## D - Dependency Inversion Principle (DIP)

> "High-level modules should not depend on low-level modules. Both should depend on abstractions."

### Problem It Solves
Tight coupling to specific implementations (databases, APIs, frameworks). Hard to test, hard to swap.

### How to Apply
Depend on interfaces, inject implementations.

```kotlin
// BAD: Direct dependency on concrete class
class OrderService {
    private val emailService = SendGridEmailService() // Locked in!

    fun confirmOrder(email: String) {
        emailService.send(email, "Order confirmed")
    }
}

// GOOD: Depend on abstraction
interface EmailService {
    fun send(to: String, message: String)
}

class OrderService(private val emailService: EmailService) {
    fun confirmOrder(email: String) {
        emailService.send(email, "Order confirmed")
    }
}

// Now can inject any implementation
OrderService(SendGridEmailService())
OrderService(SESEmailService())
OrderService(MockEmailService()) // For tests!
```

### The Dependency Rule
Source code dependencies should point **inward** toward high-level policies (domain logic), never toward low-level details (infrastructure).

```
Infrastructure → Application → Domain
      ↑              ↑            ↑
    (outer)       (middle)     (inner)

Dependencies flow: outer → inner
Never: inner → outer
```

---

## Applying SOLID at Architecture Level

These principles scale beyond classes:

| Principle | Architecture Application |
|-----------|--------------------------|
| SRP | Each bounded context has one responsibility |
| OCP | New features = new modules, not edits to existing |
| LSP | Microservices with same contract are substitutable |
| ISP | Thin interfaces between services |
| DIP | High-level business logic doesn't know about databases/frameworks |

---

## Quick Reference

| Principle | One-Liner | Red Flag |
|-----------|-----------|----------|
| SRP | One reason to change | "This class handles X and Y and Z" |
| OCP | Add, don't modify | `if/else` chains for types |
| LSP | Subtypes are substitutable | Type-checking in calling code |
| ISP | Small, focused interfaces | Empty method implementations |
| DIP | Depend on abstractions | `ConcreteClass()` constructed inside business logic |
