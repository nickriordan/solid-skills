# Clean Code Practices

> Parts of this guide are based on concepts from the **"Clean Code" course summary** by [Academind GmbH / Maximilian Schwarzmuller](https://academind.com) (c) 2020.

## What is Clean Code?

Code that is:
- **Easy to understand** - reveals intent clearly
- **Easy to change** - modifications are localized
- **Easy to test** - dependencies are injectable
- **Simple** - no unnecessary complexity

## The Human-Centered Approach

Code has THREE consumers:
1. **Users** - get their needs met
2. **Customers** - make or save money
3. **Developers** - must maintain it

Design for all three, but remember: **developers read code 10x more than they write it.**

## Naming Principles

### 1. Consistency & Uniqueness (HIGHEST PRIORITY)
Same concept = same name everywhere. One name per concept.

```kotlin
// BAD: Inconsistent names for same concept
getUserById(id)
fetchCustomerById(id)
retrieveClientById(id)

// GOOD: Consistent
getUser(id)
getOrder(id)
getProduct(id)
```

### 2. Understandability
Use domain language, not technical jargon.

```kotlin
// BAD: Technical
val arr = users.filter { u -> u.isActive }

// GOOD: Domain language
val activeCustomers = users.filter { user -> user.isActive }
```

### 3. Specificity
Avoid vague names: `data`, `info`, `manager`, `handler`, `processor`, `utils`

```kotlin
// BAD: Vague
class DataManager
fun processInfo(data: Any)

// GOOD: Specific
class OrderRepository
fun validatePayment(payment: Payment)
```

### 4. Brevity (but not at cost of clarity)
Short names are good only if meaning is preserved.

```kotlin
// BAD: Too cryptic
val usrLst = getUsrs()

// BAD: Unnecessarily long
val listOfAllActiveUsersInTheSystem = getActiveUsers()

// GOOD: Brief but clear
val activeUsers = getActiveUsers()
```

### 5. Searchability
Names should be unique enough to grep/search.

```kotlin
// BAD: Common word, hard to search
val data = fetch()

// GOOD: Unique, searchable
val orderSummary = fetchOrderSummary()
```

### 6. Pronounceability
You should be able to say it in conversation.

```kotlin
// BAD
val genymdhms = generateYearMonthDayHourMinuteSecond()

// GOOD
val timestamp = generateTimestamp()
```

### 7. Austerity
Avoid unnecessary filler words.

```kotlin
// BAD: Redundant
val userData = fetchUser()   // 'Data' adds nothing
class UserClass              // 'Class' adds nothing

// GOOD
val user = fetchUser()
class User
```

---

## Functions & Methods

Functions are the building blocks of any codebase. Clean functions are **small, focused, and readable**.

### Minimize Parameters

The fewer parameters, the easier to read and call.

```kotlin
// BEST: No parameters - clear intent
createSession()
user.save()

// GOOD: One parameter - straightforward
isValid(email)
file.write(data)

// OKAY: Two parameters - depends on context
login("test@test.com", "testers")
createProduct("Carpet", 12.99)

// BAD: Three+ parameters - hard to read and call
createUser("Max", "Max", "test@test.com", "testers", 31, listOf("Sports", "Cooking"))
```

**Reduce parameters by grouping into objects:**

```kotlin
// BAD: Many positional parameters
createRectangle(10, 9, 30, 12)

// GOOD: Named arguments (Kotlin)
createRectangle(x = 10, y = 9, width = 30, height = 12)

// ALSO GOOD: Parameter object, when the group is a real concept
data class Dimensions(val x: Int, val y: Int, val width: Int, val height: Int)
createRectangle(Dimensions(x = 10, y = 9, width = 30, height = 12))
```

### Keep Functions Small

Small functions are easier to read and force you to extract well-named helper functions.

```kotlin
// BAD: Long function with mixed concerns
fun login(email: String, password: String) {
    if (!email.contains('@') || password.length < 7) {
        throw IllegalArgumentException("Invalid input!")
    }
    val existingUser = database.find("users", "email", "==", email)
    if (existingUser == null) {
        throw IllegalArgumentException("Could not find a user for the provided email.")
    }
    if (existingUser.password == password) {
        // create a session
    } else {
        throw IllegalArgumentException("Invalid credentials!")
    }
}

// GOOD: Small, composed functions
fun login(email: String, password: String) {
    validateUserInput(email, password)
    val existingUser = findUserByEmail(email)
    existingUser.validatePassword(password)
}
```

### Do One Thing (Levels of Abstraction)

Functions should do **one thing** at **one level of abstraction**.

All operations in the function body should be on the **same level** of abstraction, exactly **one level below** the function name.

```kotlin
// BAD: Mixed levels of abstraction
fun printDocument(documentPath: String) {
    val fsConfig = mapOf("mode" to "read", "onError" to "retry")
    val document = fileSystem.readFile(documentPath, fsConfig)
    val printer = Printer("pdf")
    printer.print(document)
}

// GOOD: Consistent abstraction level
fun printDocument(documentPath: String) {
    val document = readFromFile(documentPath)
    val printer = Printer("pdf")
    printer.print(document)
}
```

### Split Functions Reasonably

Don't extract just for the sake of extraction. **Three warning signs** of bad splits:
1. You're just **renaming the operation** (e.g., `buildUser()` that just calls `User()`)
2. You need to **scroll more** to follow a simple function
3. You **can't find a good name** because the original name is already taken

```kotlin
// OVER-SPLIT: Too many trivial extractions
fun createUser(email: String, password: String) {
    validateInput(email, password)
    saveUser(email, password)
}
fun saveUser(email: String, password: String) {
    val user = buildUser(email, password)
    user.save()
}
fun buildUser(email: String, password: String): User {
    return User(email, password)  // just renaming!
}

// BETTER: Meaningful splits only
fun createUser(email: String, password: String) {
    validateInput(email, password)
    val user = User(email, password)
    user.save()
}
```

**Two rules of thumb for when to split:**
1. Extract code that works on the **same functionality** / is closely related
2. Extract code that requires **more interpretation** than the surrounding code

### Avoid Unexpected Side Effects

A side effect is unexpected when the function name doesn't imply it.

```kotlin
// BAD: Unexpected side effect - name says "validate", but creates a session
fun validateUserInput(email: String, password: String) {
    if (!isEmail(email) || passwordIsInvalid(password)) {
        throw IllegalArgumentException("Invalid input!")
    }
    createSession()  // unexpected!
}

// GOOD: Move side effect out, or rename to imply it
fun validateAndInitSession(email: String, password: String) {
    validateUserInput(email, password)
    createSession()
}
```

---

## Control Structures

Control structures (`if`, `when`, `for`, `while`) can lead to suboptimal code. Three areas to focus on:

### Prefer Positive Checks

Use positive wording in conditions when possible.

```kotlin
// GOOD: Positive check - zero thinking required
if (blogContent.isEmpty()) {
    // throw error
}

// LESS CLEAR: Negated positive - extra interpretation
if (!hasContent(blogContent)) {
    // throw error
}
```

Exception: sometimes a negative check is cleaner when there are multiple valid states.

```kotlin
// GOOD: Negative check avoids listing all invalid states
if (!isOpen(transaction)) {
    // throw error
}
```

### Avoid Deep Nesting

Deeply nested code is hard to read and error-prone. Strategies to flatten:

#### 1. Use Guards & Fail Fast

```kotlin
// BAD: Deep nesting
fun messageUser(user: User?, message: String?) {
    if (user != null) {
        if (message != null) {
            if (user.acceptsMessages) {
                val success = user.sendMessage(message)
                if (success) {
                    println("Message sent!")
                }
            }
        }
    }
}

// GOOD: Guard clause, fail fast
fun messageUser(user: User?, message: String?) {
    if (user == null || message == null || !user.acceptsMessages) {
        return
    }
    val success = user.sendMessage(message)
    if (success) {
        println("Message sent!")
    }
}
```

#### 2. Extract Control Structures into Functions

```kotlin
// BAD: Nested control structure
fun connectDatabase(uri: String?): ConnectionDetails {
    if (uri == null) {
        throw IllegalArgumentException("An URI is required!")
    }
    val db = Database(uri)
    val success = db.connect()
    if (!success) {
        if (db.fallbackConnection != null) {
            return db.fallbackConnection
        } else {
            throw IllegalStateException("Could not connect!")
        }
    }
    return db.connectionDetails
}

// GOOD: Extract nested logic
fun connectDatabase(uri: String?): ConnectionDetails {
    validateUri(uri)

    val db = Database(uri)
    val success = db.connect()
    if (success) {
        return db.connectionDetails
    }
    return connectFallbackDatabase(db)
}
```

#### 3. Use Polymorphism & Factory Functions

Replace duplicated conditional logic with polymorphic objects.

```kotlin
// BAD: Repeated type checks
fun processTransaction(transaction: Transaction) {
    if (isPayment(transaction)) {
        if (usesCreditCard(transaction)) {
            processCreditCardPayment(transaction)
        }
        if (usesPayPal(transaction)) {
            processPayPalPayment(transaction)
        }
    } else {
        if (usesCreditCard(transaction)) {
            processCreditCardRefund(transaction)
        }
        if (usesPayPal(transaction)) {
            processPayPalRefund(transaction)
        }
    }
}

// GOOD: Factory function with polymorphic object
data class Processors(
    val processPayment: (Transaction) -> Unit,
    val processRefund: (Transaction) -> Unit,
)

fun getProcessors(transaction: Transaction): Processors = when {
    usesCreditCard(transaction) -> Processors(::processCreditCardPayment, ::processCreditCardRefund)
    usesPayPal(transaction) -> Processors(::processPayPalPayment, ::processPayPalRefund)
    else -> throw IllegalArgumentException("Unsupported payment method")
}

fun processTransaction(transaction: Transaction) {
    val processors = getProcessors(transaction)
    if (isPayment(transaction)) {
        processors.processPayment(transaction)
    } else {
        processors.processRefund(transaction)
    }
}
```

#### 4. Embrace Errors (throw instead of error codes)

```kotlin
// BAD: Synthetic errors with status codes
fun createUser(email: String, password: String) {
    val inputValidity = validateInput(email, password)
    if (inputValidity.code == 1 || inputValidity.code == 2) {
        println(inputValidity.message)
        return
    }
    // ... continue
}

// GOOD: Use real errors with try-catch
fun handleSignupRequest(request: SignupRequest) {
    try {
        createUser(request.email, request.password)
    } catch (e: IllegalArgumentException) {
        println(e.message)
    }
}

fun createUser(email: String, password: String) {
    validateInput(email, password)
    // ... continue
}

fun validateInput(email: String, password: String) {
    if (!email.contains('@') || password.length < 7) {
        throw IllegalArgumentException("Input is invalid!")
    }
    val existingUser = findUserByEmail(email)
    if (existingUser != null) {
        throw IllegalStateException("Email is already taken!")
    }
}
```

---

## Classes & Objects

### Objects vs Data Containers

Distinguish between **objects** (hide data, expose behavior) and **data containers** (expose data, no behavior).

```kotlin
// Data Container: exposes data publicly (data class is Kotlin's built-in data container)
data class UserData(val name: String, val age: Int)

// Object: hides data, exposes behavior
class User(private val name: String, private val age: Int) {
    fun greet() {
        println("Hi! I'm $name and I'm $age years old.")
    }
}
```

Both are valid - use the right kind for the right job. **Don't mix types**: don't access internals of objects, and don't add behavior to data containers.

### Class Cohesion

**Cohesion** = how much methods use class properties. High cohesion means every method uses most properties.

- **High cohesion** → well-designed, focused class
- **Low cohesion** → should probably be a data container or split into smaller classes

When cohesion decreases, **split into smaller, more focused classes**.

---

## Object Calisthenics (9 Rules)

Exercises to improve OO design. Follow strictly during practice, relax slightly in production.

### 1. One Level of Indentation per Method

```kotlin
// BAD: Multiple levels
fun process(orders: List<Order>) {
    for (order in orders) {
        if (order.isValid()) {
            for (item in order.items) {
                if (item.inStock) {
                    // process...
                }
            }
        }
    }
}

// GOOD: Extract methods
fun process(orders: List<Order>) {
    orders.filter { it.isValid() }.forEach(::processOrder)
}

fun processOrder(order: Order) {
    order.items.filter { it.inStock }.forEach(::processItem)
}
```

### 2. Don't Use the ELSE Keyword

Use early returns, guard clauses, or polymorphism.

```kotlin
// BAD: else
fun getDiscount(user: User): Int {
    if (user.isPremium) {
        return 20
    } else {
        return 0
    }
}

// GOOD: Early return
fun getDiscount(user: User): Int {
    if (user.isPremium) return 20
    return 0
}
```

> In Kotlin, `if`/`when` used as **expressions** need an `else` branch (`val x = if (c) a else b`). The rule targets `else` branches in **control flow** that make you scroll - prefer early returns, `?:`, or `when` expressions.

### 3. Wrap All Primitives and Strings

Primitives should be wrapped in domain objects when they have meaning.

```kotlin
// BAD: Primitive obsession
fun createUser(email: String, age: Int) { }

// GOOD: Value objects (@JvmInline value class wraps a single primitive with zero overhead)
@JvmInline
value class Email(val value: String) {
    init {
        require(isValid(value)) { "Invalid email" }
    }

    private fun isValid(email: String): Boolean = email.contains('@')
}

@JvmInline
value class Age(val value: Int) {
    init {
        require(value in 0..150) { "Invalid age" }
    }
}

fun createUser(email: Email, age: Age) { }
```

### 4. First-Class Collections

Any class with a collection should have no other instance variables.

```kotlin
// BAD: Collection mixed with other state
class Order {
    val items = mutableListOf<OrderItem>()
    lateinit var customerId: String
    var total: Double = 0.0
}

// GOOD: Collection is its own class
class OrderItems(private val items: MutableList<OrderItem> = mutableListOf()) {
    fun add(item: OrderItem) {
        items += item
    }

    fun total(): Money = TODO()

    val isEmpty: Boolean
        get() = items.isEmpty()
}

class Order(
    private val items: OrderItems,
    private val customerId: CustomerId,
)
```

### 5. One Dot per Line (Law of Demeter)

Don't chain through object graphs.

```kotlin
// BAD: Train wreck
val city = order.customer.address.city

// GOOD: Tell, don't ask
val city = order.shippingCity
```

### 6. Don't Abbreviate

If a name is too long to type, the class is doing too much.

```kotlin
// BAD
val custRepo = CustRepo()
val ord = Ord()

// GOOD
val customerRepository = CustomerRepository()
val order = Order()
```

### 7. Keep All Entities Small

- Classes: < 50 lines
- Methods: < 10 lines
- Files: < 100 lines

If larger, it's probably doing too much. Split it.

### 8. No Classes with More Than Two Instance Variables

Forces small, focused classes.

```kotlin
// BAD: Too many variables
class Order(
    val id: String,
    val customerId: String,
    val items: List<Item>,
    val total: Double,
    val status: String,
)

// GOOD: Composed of smaller objects
class Order(
    private val id: OrderId,
    private val details: OrderDetails,
)

class OrderDetails(
    private val customer: Customer,
    private val lineItems: LineItems,
)
```

### 9. No Getters/Setters/Properties

Objects should have behavior, not just data. Tell objects what to do.

```kotlin
// BAD: Data bag with getters (a public var is a getter AND setter)
class Account {
    var balance: Double = 0.0
}

// Caller does the work
if (account.balance >= amount) {
    account.balance = account.balance - amount
}

// GOOD: Behavior-rich object
class Account(private var balance: Money) {
    fun withdraw(amount: Money): WithdrawResult {
        if (!canWithdraw(amount)) {
            return WithdrawResult.InsufficientFunds
        }
        balance = balance - amount
        return WithdrawResult.Success
    }

    private fun canWithdraw(amount: Money): Boolean = !balance.isLessThan(amount)
}

sealed interface WithdrawResult {
    data object InsufficientFunds : WithdrawResult
    data object Success : WithdrawResult
}

// Caller tells, object decides
val result = account.withdraw(amount)
```

---

## Comments

### When to Write Comments

**Only write comments to explain WHY, not WHAT or HOW.**

Code explains what and how. Comments explain business reasons, non-obvious decisions, or warnings.

```kotlin
// BAD: Explains what (redundant)
// Add 1 to counter
counter++

// GOOD: Explains why
// Compensate for 0-based indexing in legacy API
counter++
```

### Prefer Self-Documenting Code

Instead of commenting, rename to make intent clear.

```kotlin
// BAD: Comment needed
// Check if user can access premium features
if (user.subscriptionLevel >= 2 && !user.isBanned) { }

// GOOD: Self-documenting
if (user.canAccessPremiumFeatures) { }
```

---

## Formatting

### Vertical Spacing
- Related code together
- Blank lines between concepts
- Most important/public at top

### Horizontal Spacing
- Consistent indentation
- Space around operators
- Max line length ~80-120 characters

### Storytelling
Code should read top-to-bottom like a story. High-level at top, details below.

```kotlin
class OrderProcessor {
    // Public API first
    fun process(order: Order): ProcessResult {
        validate(order)
        calculateTotals(order)
        return save(order)
    }

    // Supporting methods below, in order of appearance
    private fun validate(order: Order) { /* ... */ }
    private fun calculateTotals(order: Order) { /* ... */ }
    private fun save(order: Order): ProcessResult = TODO()
}
```

---

## Clean Code Checklist

### Naming
- [ ] Use **descriptive** and meaningful names
   - Variables & Properties: Nouns or short phrases with adjectives
   - Functions & Methods: Verbs or short phrases with adjectives
   - Classes: Nouns
- [ ] Be as **specific** as necessary and possible
- [ ] Use **yes/no "questions"** for booleans (e.g. `isValid`)
- [ ] Avoid **misleading** names
- [ ] Be **consistent** with names (e.g. stick to `get...` instead of `fetch...`)

### Comments & Formatting
- [ ] **Most comments are bad** - avoid them!
- [ ] Acceptable comments: legal info, warnings, regex explanations, todos
- [ ] Use **vertical formatting**: keep related concepts close, separate unrelated ones
- [ ] Write code **top to bottom**: called functions below calling functions
- [ ] Use **horizontal formatting**: avoid long lines, use indentation for scope

### Functions
- [ ] **Limit parameters** - fewer is better, use objects to group
- [ ] Functions should be **small and do one thing**
   - Abstraction levels in the body should be **one level below** the function name
   - **Don't mix** levels of abstraction
   - But **avoid redundant splitting**!
- [ ] Stay **DRY** (Don't Repeat Yourself)
- [ ] **Avoid unexpected side effects**

### Control Structures & Errors
- [ ] Prefer **positive checks**
- [ ] Avoid **deep nesting**
   - Use **guard** statements and fail fast
   - Use **polymorphism** and factory functions
   - **Extract** control structures into separate functions
- [ ] Use **real errors** (throw/catch) instead of synthetic error codes

### Objects & Classes
- [ ] Build either **"real objects"** or **data containers** - don't mix
- [ ] Build **small classes** focused on a **single responsibility** (not "single method"!)
- [ ] Build classes with **high cohesion**
- [ ] Follow the **Law of Demeter** for real objects (avoid `customer.lastPurchase.date`)
- [ ] Follow the **SOLID principles** (especially SRP and OCP for clean code)
