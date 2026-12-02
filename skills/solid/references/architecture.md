# Software Architecture

## The Goal of Architecture

Enable the development team to:
1. **Add** features with minimal friction
2. **Change** existing features safely
3. **Remove** features cleanly
4. **Test** features in isolation
5. **Deploy** independently when possible

## Architectural Principles

### 1. Vertical Boundaries (Features/Slices)

Organize by **feature**, not by technical layer. In a Gradle project the code lives under the standard source sets (`src/main/kotlin`, `src/test/kotlin`), and in Kotlin the package must match the directory path - so the first packages after the root package are the features.

```
BAD: Layer-first
shop/
  build.gradle.kts
  settings.gradle.kts
  src/main/kotlin/com/example/shop/
    controllers/
      UserController.kt
      OrderController.kt
    services/
      UserService.kt
      OrderService.kt
    repositories/
      UserRepository.kt
      OrderRepository.kt

GOOD: Feature-first
shop/
  build.gradle.kts
  settings.gradle.kts
  src/main/kotlin/com/example/shop/
    users/
      UserController.kt
      UserService.kt
      UserRepository.kt
    orders/
      OrderController.kt
      OrderService.kt
      OrderRepository.kt
  src/test/kotlin/com/example/shop/    # tests mirror the feature packages
    users/
      UserServiceTest.kt
    orders/
      OrderServiceTest.kt
```

**Why:** Changes to the "users" feature stay in the `users` package and its test mirror. High cohesion within features.

#### Scaling Up: One Gradle Subproject per Feature

Packages are a convention; a Gradle subproject (module) is a **compiler-enforced** boundary. When features grow, promote each one to its own subproject in a multi-project build:

```
shop/
  settings.gradle.kts                  # include(":shared", ":users", ":orders")
  build.gradle.kts                     # root: plugins and dependencies common to all subprojects
  shared/
    build.gradle.kts
    src/main/kotlin/com/example/shop/shared/
    src/test/kotlin/com/example/shop/shared/
  users/
    build.gradle.kts                   # depends on :shared only - cannot see :orders
    src/main/kotlin/com/example/shop/users/
    src/test/kotlin/com/example/shop/users/
  orders/
    build.gradle.kts                   # depends on :shared only
    src/main/kotlin/com/example/shop/orders/
    src/test/kotlin/com/example/shop/orders/
```

`users` code cannot reference `orders` internals unless `users/build.gradle.kts` declares that dependency - the dependency rule (next section) becomes a build failure instead of a code-review comment.

### 2. Horizontal Boundaries (Layers)

Separate concerns into layers with clear dependencies.

```
┌──────────────────────────────────────┐
│           Presentation               │  UI, Controllers, CLI
├──────────────────────────────────────┤
│           Application                │  Use Cases, Orchestration
├──────────────────────────────────────┤
│             Domain                   │  Business Logic, Entities
├──────────────────────────────────────┤
│          Infrastructure              │  Database, APIs, External
└──────────────────────────────────────┘
```

### 3. The Dependency Rule

**Dependencies point INWARD.**

```
Infrastructure → Application → Domain
      ↓               ↓            ↓
   (outer)        (middle)      (inner)
```

- Inner layers know NOTHING about outer layers
- Domain has zero dependencies on infrastructure
- Use interfaces to invert dependencies

```kotlin
// Domain defines the interface (inner)
interface UserRepository {
    suspend fun save(user: User)
    suspend fun findById(id: UserId): User?
}

// Infrastructure implements it (outer)
class PostgresUserRepository : UserRepository {
    override suspend fun save(user: User) {
        // SQL here
    }

    override suspend fun findById(id: UserId): User? = TODO()
}

// Domain service uses the interface
class UserService(private val repo: UserRepository) // Depends on abstraction
```

### 4. Contracts

Interfaces define boundaries between components.

```kotlin
// The contract
interface PaymentGateway {
    suspend fun charge(amount: Money, card: CardDetails): ChargeResult
    suspend fun refund(chargeId: String): RefundResult
}

// Multiple implementations possible
class StripeGateway : PaymentGateway { /* ... */ }
class PayPalGateway : PaymentGateway { /* ... */ }
class MockGateway : PaymentGateway { /* ... */ }  // For tests
```

### 5. Cross-Cutting Concerns

Concerns that span multiple features: logging, auth, validation, error handling.

**Options:**
- Middleware/interceptors
- Decorators
- Aspect-oriented approaches
- Base classes (use sparingly)

```kotlin
fun interface Handler {
    fun handle(request: Request): Response
}

// Middleware approach - wrap the next handler in the chain
class LoggingMiddleware(private val next: Handler) : Handler {
    override fun handle(request: Request): Response {
        println("Request: ${request.path}")
        val response = next.handle(request)
        println("Response: ${response.status}")
        return response
    }
}
```

### 6. Conway's Law

> "Organizations design systems that mirror their communication structure."

**Implication:** Team structure affects architecture. Align both intentionally.

---

## Common Architectural Styles

### Layered Architecture

Traditional layers: Presentation → Business → Persistence

**Pros:** Simple, well-understood
**Cons:** Can become a "big ball of mud" without discipline

### Hexagonal Architecture (Ports & Adapters)

Domain at center, adapters around the edges.

```
        ┌─────────────────────┐
        │     HTTP Adapter    │
        └─────────┬───────────┘
                  │
┌─────────────────▼─────────────────┐
│              DOMAIN                │
│   ┌─────────────────────────┐     │
│   │      Business Logic      │     │
│   │      Use Cases           │     │
│   └─────────────────────────┘     │
└─────────────────┬─────────────────┘
                  │
        ┌─────────▼───────────┐
        │   Database Adapter   │
        └─────────────────────┘
```

**Ports:** Interfaces defined by the domain
**Adapters:** Implementations that connect to the outside world

### Clean Architecture

Similar to Hexagonal, with explicit layers:

1. **Entities** - Enterprise business rules
2. **Use Cases** - Application business rules
3. **Interface Adapters** - Controllers, Presenters, Gateways
4. **Frameworks & Drivers** - Web, DB, External interfaces

---

## Feature-Driven Structure (UI - Compose Multiplatform)

```
shop-ui/                                    # Compose Multiplatform Gradle project
  build.gradle.kts                          # kotlin("multiplatform") + org.jetbrains.compose plugins
  settings.gradle.kts
  src/
    commonMain/kotlin/com/example/shop/
      auth/
        ui/
          LoginForm.kt
          SignupForm.kt
        viewmodel/
          AuthViewModel.kt
        data/
          AuthService.kt
        model/
          AuthModels.kt
        AuthFeature.kt                      # Public API
      checkout/
        ui/
        viewmodel/
        data/
        model/
      shared/
        ui/                                 # Truly shared composables
        viewmodel/                          # Truly shared view models
        util/                               # Truly shared utilities
    commonTest/kotlin/com/example/shop/     # tests mirror the feature packages
      auth/
        AuthViewModelTest.kt
    androidMain/kotlin/com/example/shop/    # platform-specific code, same feature packages
    iosMain/kotlin/com/example/shop/
    desktopMain/kotlin/com/example/shop/
```

---

## Feature-Driven Structure (Backend)

```
shop/                                       # single Gradle project
  build.gradle.kts
  settings.gradle.kts
  src/main/kotlin/com/example/shop/
    users/
      domain/
        User.kt
        UserRepository.kt                   # Interface
      application/
        CreateUser.kt                       # Use case
        GetUser.kt                          # Use case
      infrastructure/
        PostgresUserRepo.kt
      presentation/
        UserController.kt
        UserDTO.kt
    orders/
      domain/
      application/
      infrastructure/
      presentation/
    shared/
      domain/                               # Shared value objects
      infrastructure/                        # Shared infra utilities
  src/test/kotlin/com/example/shop/         # tests mirror the structure
    users/
      domain/
        UserTest.kt
      application/
        CreateUserTest.kt
```

> Each feature's layers (`domain`, `application`, `infrastructure`, `presentation`) are packages here. Note that the package path `com.example.shop.users` is identical whether `users` is a package in this single project or its own Gradle subproject (see *Scaling Up* above) - promoting a feature to a module changes no imports.

---

## The Walking Skeleton

Start with a minimal end-to-end slice:

1. **Thinnest possible feature** that touches all layers
2. **Deployable** from day one
3. **Proves the architecture** works

Example walking skeleton for e-commerce:
- User can view ONE product (hardcoded)
- User can add it to cart
- User can "checkout" (just logs)

From there, flesh out each feature fully.

---

## Testing Architecture

```
┌────────────────────────────────────────────┐
│            E2E / Acceptance Tests          │  Few, slow, high confidence
├────────────────────────────────────────────┤
│            Integration Tests               │  Some, medium speed
├────────────────────────────────────────────┤
│              Unit Tests                    │  Many, fast, isolated
└────────────────────────────────────────────┘
```

**Test by layer:**
- **Domain:** Unit tests (most tests here)
- **Application:** Integration tests with mocked infra
- **Infrastructure:** Integration tests with real dependencies
- **E2E:** Critical paths only

---

## Architecture Decision Records (ADRs)

Document significant decisions:

```markdown
# ADR 001: Use PostgreSQL for persistence

## Status
Accepted

## Context
We need a database. Options: PostgreSQL, MongoDB, MySQL

## Decision
PostgreSQL for:
- ACID compliance
- Team familiarity
- JSON support for flexibility

## Consequences
- Need PostgreSQL expertise
- Schema migrations required
- Excellent query capabilities
```

---

## Red Flags in Architecture

- **Circular dependencies** between modules
- **Domain depending on infrastructure**
- **Framework code in business logic**
- **No clear boundaries** between features
- **Shared mutable state** across modules
- **"Util" or "Common" packages** that grow forever
- **Database schema driving domain model**
