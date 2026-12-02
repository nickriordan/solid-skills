# Testing Strategy

## The Testing Pyramid

```
        /\
       /  \        E2E Tests (Few)
      /----\       - Full system
     /      \      - Slow, brittle
    /--------\
   /          \    Integration Tests (Some)
  /------------\   - Multiple components
 /              \  - Medium speed
 ----------------
       Unit Tests (Many)
       - Single unit
       - Fast, isolated
```

Examples use [Kotest](https://kotest.io) (`DescribeSpec`) and [MockK](https://mockk.io) for mocks.

## Test Types

### Unit Tests

Test ONE class or function in isolation.

**Characteristics:**
- Fast (milliseconds)
- No external dependencies (mocked)
- Most of your tests should be unit tests

```kotlin
class OrderTest : DescribeSpec({
    describe("Order") {
        it("calculates total correctly") {
            val order = Order()
            order.addItem(OrderItem(price = 100.0))
            order.addItem(OrderItem(price = 50.0))

            order.calculateTotal() shouldBe 150.0
        }
    }
})
```

### Integration Tests

Test multiple components together.

**Characteristics:**
- Slower (may use real DB)
- Test boundaries between components
- Fewer than unit tests

```kotlin
class OrderServiceIntegrationTest : DescribeSpec() {
    lateinit var db: Database
    lateinit var service: OrderService

    init {
        beforeSpec {
            db = Database.connect()
            service = OrderService(PostgresOrderRepo(db))
        }

        describe("OrderService Integration") {
            it("saves and retrieves an order") {
                val order = Order.create(customerId = "123")
                service.save(order)

                val retrieved = service.findById(order.id)
                retrieved shouldBe order
            }
        }
    }
}
```

> Shared fixture state must live on the spec class - Kotlin does not allow `lateinit` locals inside the builder lambda, so use the `init` block form when a test needs `beforeSpec`/`afterSpec` setup.

### E2E / Acceptance Tests

Test the entire system from user perspective.

**Characteristics:**
- Slowest
- Most brittle (many moving parts)
- Test critical paths only

```kotlin
describe("Checkout Flow") {
    it("user can complete purchase") {
        page.navigate("/products")                       // Playwright for Java
        page.getByTestId("add-to-cart").click()
        page.getByTestId("checkout").click()
        page.locator("[name=\"card\"]").fill("4242424242424242")
        page.getByTestId("pay").click()

        page.locator("h1").textContent() shouldBe "Order Confirmed"
    }
}
```

---

## Arrange-Act-Assert (AAA)

Structure EVERY test this way:

```kotlin
it("applies discount to premium users") {
    // ARRANGE - Set up the test world
    val user = User(isPremium = true)
    val cart = Cart(user)
    cart.addItem(Item(price = 100.0))

    // ACT - Execute the behavior under test
    val total = cart.calculateTotal()

    // ASSERT - Verify the expected outcome
    total shouldBe 80.0 // 20% discount
}
```

### Writing AAA Backwards

Sometimes easier to write in reverse:

1. **Assert first** - What do you want to verify?
2. **Act** - What action produces that result?
3. **Arrange** - What setup is needed?

---

## Test Naming

### Bad: Abstract, Technical

```kotlin
it("should work correctly")
it("handles the edge case")
it("sets the data property")
```

### Good: Concrete Examples, Domain Language

```kotlin
it("calculates 20% discount for premium users")
it("returns error when cart is empty")
it("recognizes \"racecar\" as a palindrome")
```

### Format

```kotlin
// Option 1: should + behavior
it("should apply tax based on shipping state")

// Option 2: when + then
it("when adding 2 + 3, then returns 5")

// Option 3: Given-When-Then (for complex scenarios)
describe("given a premium user") {
    describe("when they checkout") {
        it("then they receive 20% discount") { /* ... */ }
    }
}

// Kotest's BehaviorSpec gives you given/when/then keywords directly
```

---

## Test Doubles

### Dummy

Object passed but never used.

```kotlin
// fun interface Logger { fun log(message: String) }
val dummyLogger = Logger { }
UserService(realRepo, dummyLogger)
```

### Stub

Returns predefined values.

```kotlin
val stubRepo = object : UserRepo {
    override suspend fun findById(id: String): User? = User(name = "Test")
    override suspend fun save(user: User) { /* no-op */ }
}
```

### Spy

Records how it was called.

```kotlin
val emailSpy = object : EmailService {
    val sentEmails = mutableListOf<String>()

    override fun send(to: String, message: String) {
        sentEmails += to
    }
}

// Later
emailSpy.sentEmails shouldContain "user@example.com"
```

### Mock

Verifies expected interactions.

```kotlin
val mockRepo: UserRepo = mockk()
coEvery { mockRepo.save(any()) } just Runs

// After test
coVerify { mockRepo.save(expectedUser) }
```

### Fake

Working implementation (simplified).

```kotlin
class InMemoryUserRepo : UserRepo {
    private val users = mutableMapOf<String, User>()

    override suspend fun save(user: User) {
        users[user.id] = user
    }

    override suspend fun findById(id: String): User? = users[id]
}
```

---

## Testing Strategies by Layer

### Domain Layer (Most Tests)

- Unit tests with no mocks
- Test business rules, value objects, entities
- Fast, comprehensive

```kotlin
describe("Money") {
    it("adds amounts with same currency") {
        val a = Money.dollars(10)
        val b = Money.dollars(20)
        (a + b) shouldBe Money.dollars(30)
    }

    it("throws when adding different currencies") {
        val usd = Money.dollars(10)
        val eur = Money.euros(10)
        shouldThrow<CurrencyMismatchException> { usd + eur }
    }
}
```

### Application Layer

- Integration tests with mocked infrastructure
- Test use case orchestration

```kotlin
describe("CreateOrderUseCase") {
    it("creates order and sends confirmation") {
        val orderRepo = InMemoryOrderRepo()
        val emailService = mockk<EmailService>(relaxed = true)
        val useCase = CreateOrderUseCase(orderRepo, emailService)

        useCase.execute(customerId = "123", items = listOf(/* ... */))

        orderRepo.count() shouldBe 1
        verify { emailService.send(any(), any()) }
    }
}
```

### Infrastructure Layer

- Integration tests with real dependencies
- Test database, API integrations

```kotlin
class PostgresOrderRepoTest : DescribeSpec() {
    lateinit var repo: PostgresOrderRepo

    init {
        beforeSpec {
            repo = PostgresOrderRepo(testDb)
        }

        describe("PostgresOrderRepo") {
            it("persists and retrieves order") {
                val order = Order.create(/* ... */)
                repo.save(order)

                val found = repo.findById(order.id)
                found shouldBe order
            }
        }
    }
}
```

---

## High-Value Integration Tests

Focus integration tests on:

1. **Boundaries** - Where systems meet
2. **Critical paths** - Money, security, core features
3. **Complex queries** - Database operations

### Contract Tests

Verify implementations match interfaces.

```kotlin
// Shared contract test
abstract class UserRepoContractTest(
    private val createRepo: () -> UserRepo,
) : DescribeSpec() {
    lateinit var repo: UserRepo

    init {
        beforeTest {
            repo = createRepo()
        }

        describe("UserRepo Contract") {
            it("saves and retrieves user") {
                val user = User.create(name = "Test")
                repo.save(user)
                val found = repo.findById(user.id)
                found shouldBe user
            }

            it("returns null for missing user") {
                repo.findById("nonexistent").shouldBeNull()
            }
        }
    }
}

// Apply to all implementations
class InMemoryUserRepoTest : UserRepoContractTest({ InMemoryUserRepo() })
class PostgresUserRepoTest : UserRepoContractTest({ PostgresUserRepo(testDb) })
```

---

## Test Builders

Create test objects easily.

```kotlin
class OrderBuilder {
    private var id: String = "order-1"
    private var customerId: String = "cust-1"
    private var items: List<Item> = emptyList()
    private var status: OrderStatus = OrderStatus.PENDING

    fun withId(id: String) = apply { this.id = id }

    fun withItems(items: List<Item>) = apply { this.items = items }

    fun paid() = apply { status = OrderStatus.PAID }

    fun build(): Order =
        Order.create(id = id, customerId = customerId, items = items, status = status)
}

// Usage
val order = OrderBuilder()
    .withItems(listOf(Item(sku = "ABC", price = 100.0)))
    .paid()
    .build()
```

---

## Common Testing Mistakes

| Mistake | Problem | Solution |
|---------|---------|----------|
| Testing implementation | Brittle tests | Test behavior only |
| Too many mocks | Tests prove nothing | Use real objects when possible |
| Shared state | Flaky tests | Isolate each test |
| No assertions | False confidence | Always assert something meaningful |
| Testing trivial code | Wasted effort | Focus on logic and edge cases |
| Slow tests | Reduced feedback | Optimize, use unit tests |
