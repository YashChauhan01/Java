# Java & OOP Interview Revision Guide

Based on the uploaded Java repository (snapshot 001fb895). Priorities are editorial recommendations for a fresher software engineering interview, not verified company question frequencies. Java 21 is the baseline for examples. Existing repository answers are retained as reference material, not independently validated line by line.

## 1. High-priority rapid revision (P0)

| Question                                 | Interview answer                                                                                                                                                               |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Four pillars of OOP?                     | Encapsulation protects state; abstraction exposes essential behavior; inheritance models a subtype; polymorphism allows interchangeable implementations.                       |
| Abstract class vs interface?             | Abstract classes can hold instance state and constructors; interfaces define contracts and support default/static methods. A class can implement multiple interfaces.          |
| Overloading vs overriding?               | Overloading selects a signature at compile time; overriding dispatches an instance method at runtime. Static methods are hidden, not overridden.                               |
| Is Java pass-by-reference?               | No. Java copies values, including reference values. Mutating the referenced object can affect the caller; reassigning the parameter cannot.                                    |
| String vs StringBuilder vs StringBuffer? | String is immutable; StringBuilder is mutable and normally preferred for local concatenation; StringBuffer synchronizes individual operations.                                 |
| equals vs hashCode?                      | Equal objects must have equal hashes; unequal objects may collide. Override both consistently; avoid mutable map keys.                                                         |
| JDK, JRE, JVM?                           | JDK supplies development tools and runtime; JRE is the runtime concept; JVM executes bytecode. Modern distributions need not ship a separate JRE.                              |
| Stack vs heap?                           | Each thread has its own stack of frames; heap objects can be shared. Reachability, not scope alone, determines GC eligibility.                                                 |
| ArrayList vs LinkedList?                 | ArrayList has O(1) indexed access and amortized O(1) append; LinkedList has O(n) indexed access and O(1) insertion at a known node.                                            |
| HashMap internals?                       | Hash selects a bucket, equals identifies a key; collisions use lists or trees in modern implementations. Average get/put O(1); resize when threshold exceeded.                 |
| HashMap vs ConcurrentHashMap?            | HashMap is not thread-safe and permits a null key; ConcurrentHashMap supports concurrent operations and rejects null keys/values. Use atomic compound methods such as compute. |
| HashSet vs TreeSet?                      | HashSet uses hashing, no guaranteed order; TreeSet uses sorted ordering and O(log n) basic operations.                                                                         |
| Comparable vs Comparator?                | Comparable defines natural ordering via compareTo; Comparator supplies external ordering via compare.                                                                          |
| Checked vs unchecked exceptions?         | Checked exceptions must be caught or declared; RuntimeException subclasses are unchecked. Errors are also unchecked.                                                           |
| synchronized vs volatile?                | synchronized provides mutual exclusion and visibility; volatile provides visibility and ordering but does not make count++ atomic.                                             |
| start vs run?                            | start schedules a new thread; directly calling run is an ordinary method call.                                                                                                 |
| wait vs sleep?                           | wait releases the monitor on which it is invoked and requires ownership; sleep does not release held monitors.                                                                 |
| Runnable vs Callable?                    | Runnable returns no value; Callable returns a value and can throw checked exceptions.                                                                                          |
| Stream map vs flatMap?                   | map transforms each element; flatMap transforms and flattens nested streams. Intermediate operations are lazy; terminal operations consume the stream.                         |
| Generics and PECS?                       | Generics enforce compile-time type safety; producer extends, consumer super. Generic types are invariant.                                                                      |
| JDBC PreparedStatement?                  | Binds parameter values separately from SQL text, reducing SQL injection risk; use try-with-resources and explicit transaction boundaries when needed.                          |

## 2. Applied insurance-domain practice (supplemental)

These are illustrative exercises, not reported ICICI Lombard questions.

- Design a Policy interface and MotorPolicy/HealthPolicy implementations. Explain runtime dispatch and why a premium calculator can be injected instead of inherited.
- Design an immutable Claim identifier and use it as a HashMap key. Explain defensive copying and equality.
- Prevent duplicate claim processing: explain atomic map operations, database unique constraints and why a JVM lock cannot coordinate separate service instances.
- Represent claim status with an enum; explain why persisting ordinal values is fragile.
- Filter approved claims and group by policy type using streams; explain laziness and side effects.
- Explain how a bounded executor handles concurrent requests and what happens when its queue fills.

```java
interface PremiumCalculator {
    BigDecimal calculate(BigDecimal insuredAmount);
}
// import java.math.BigDecimal; use decimal strings for exact monetary inputs.
```

## 3. Detailed OOP interview questions (P0/P1)

The following answers are adapted in scope by retaining the repository's existing OOP interview bank. Its original UBS framing is historical, not evidence about ICICI Lombard.

**Prep target: July 17 technical interview**
Format note: each answer is written the way you should _say_ it out loud — banking-anchored, precise, and short enough to deliver in 60–90 seconds unless a follow-up probes deeper.

---

## Category 1: The 4 Pillars & Core Foundations

### 1. Explain the 4 pillars of OOP using a banking example

- **Encapsulation** — an `Account` class keeps `balance` private and exposes it only through `deposit()`/`withdraw()` methods that enforce business rules (no negative balance).
- **Abstraction** — a `PaymentGateway` interface exposes `processPayment()` without revealing whether it's routed through Visa, SWIFT, or an internal ledger.
- **Inheritance** — `SavingsAccount` and `CurrentAccount` both extend a base `Account` class, reusing common fields like `accountNumber` and `owner`.
- **Polymorphism** — calling `calculateInterest()` on a list of `Account` references executes different logic depending on whether the actual object is a `SavingsAccount` or `FixedDepositAccount`.

### 2. What is Encapsulation, and how do getters/setters enforce data hiding and validation?

Encapsulation bundles data and the methods that operate on it into one unit, and restricts direct access to internal state. In an `Account` class, `balance` is `private`; the only way to change it is through a `setBalance()` (or better, `deposit()`/`withdraw()`) method that validates the input — e.g., rejecting a withdrawal that would push the balance negative. Without encapsulation, any part of the codebase could set `balance = -500` directly, which is unacceptable in a financial system.

### 3. Exact difference between Abstraction and Encapsulation

- **Abstraction** is a _design-level_ concept — it hides **complexity** by exposing only "what" an object does (via interfaces/abstract classes), not "how."
- **Encapsulation** is an _implementation-level_ mechanism — it hides **data** using access modifiers (`private`, `protected`).
  One-liner interviewers like: "Abstraction hides implementation, encapsulation hides data." Abstraction is achieved via interfaces/abstract classes; encapsulation is achieved via access modifiers + getters/setters.

### 4. Compile-time vs runtime polymorphism

- **Compile-time (static) polymorphism** = method **overloading**. The compiler resolves which method to call based on method signature at compile time (e.g., `transfer(Account a)` vs `transfer(Account a, String note)`).
- **Runtime (dynamic) polymorphism** = method **overriding**. The JVM resolves the actual method to invoke at runtime based on the object's real type, via a mechanism called dynamic method dispatch (using the vtable). E.g., `Account acc = new SavingsAccount(); acc.calculateInterest();` calls `SavingsAccount`'s version even though the reference type is `Account`.

### 5. What is Inheritance? Why doesn't Java support multiple inheritance via classes, and how does that avoid the Diamond Problem?

Inheritance lets a class acquire fields/methods of another class (`extends`), enabling code reuse and establishing an IS-A relationship. Java disallows multiple class inheritance because if class `C extends A, B` and both `A` and `B` define a method `foo()`, the compiler can't unambiguously decide which `foo()` `C` inherits — this is the **Diamond Problem**. Java sidesteps it by allowing only single class inheritance, while permitting multiple **interface** implementation (where ambiguity from default methods must be explicitly resolved by the implementing class — see Q12).

### 6. IS-A (Inheritance) vs HAS-A (Composition/Aggregation)

- **IS-A**: `SavingsAccount` IS-A `Account` → modeled with `extends`.
- **HAS-A**: `Account` HAS-A `Customer` → modeled by holding a reference to a `Customer` object as a field.
  IS-A implies substitutability (an `Account` reference can point to a `SavingsAccount`); HAS-A implies ownership/collaboration without that substitutability. Composition (strong ownership, e.g., `Engine` inside `Car`, lifecycle-bound) is distinguished from aggregation (weaker ownership, e.g., `Department` has `Employees` who can exist independently).

### 7. Why "favor composition over inheritance"?

Inheritance creates **tight coupling** — a change in the parent class can silently break subclasses (the "fragile base class" problem), and it locks you into a single fixed hierarchy decided at compile time. Composition lets you assemble behavior from independent, swappable objects at runtime — e.g., instead of `FraudCheckingAccount extends Account`, you inject a `FraudDetector` strategy into `Account`. This is more flexible, more testable (you can mock the injected component), and avoids deep, brittle hierarchies — which is exactly why Spring's Dependency Injection model is built around composition, not inheritance.

### 8. Object cloning — deep copy vs shallow copy

Cloning creates a duplicate object, typically via `Object.clone()` after implementing the `Cloneable` marker interface.

- **Shallow copy**: copies primitive fields directly but copies **references** for object fields — so the clone and original share the same nested objects. Mutating a nested object in the clone affects the original.
- **Deep copy**: recursively clones nested objects too, so the clone is fully independent.
  In a banking context: shallow-cloning a `Transaction` object that holds a `List<LineItem>` means both the original and clone share the same list — a dangerous bug if one is later modified. Deep copy avoids that by cloning the list and its contents too.

### 9. What is a constructor? Rules around default vs parameterized constructors

A constructor initializes an object's state at creation time; it has the same name as the class and no return type. Key rules:

- If you define **no constructor**, Java auto-generates a no-arg default constructor.
- The moment you define **any** parameterized constructor, Java stops auto-generating the default no-arg one — if you still need a no-arg constructor, you must write it explicitly.
- Constructors can be overloaded (multiple constructors, different parameter lists).
- Constructors cannot be `final`, `static`, or `abstract`.

### 10. Can you override private, static, or final methods?

- **`private`**: No — private methods aren't visible to subclasses at all, so there's nothing to override. If you define a same-signature method in the subclass, it's a completely new method, not an override.
- **`static`**: No — static methods belong to the class, not the instance, and are resolved at compile time based on reference type. A same-signature static method in a subclass **hides** the parent's version (method hiding), it doesn't override it.
- **`final`**: No — `final` explicitly forbids overriding; that's its purpose. Attempting to override a final method is a compile-time error.

### 11. Can `main()` be overloaded? How does the JVM execute it?

Yes, `main()` can be overloaded like any other method — you can have `main(String[] args)`, `main(int x)`, `main(String[] args, int y)`, etc., all in the same class. However, the **JVM only ever invokes** the exact signature `public static void main(String[] args)` as the program entry point. Any overloaded versions are just regular methods that must be called explicitly from within the code (typically from the real `main`) — the JVM will never call them automatically.

### 12. How does Java resolve the Diamond Problem for default methods in interfaces?

If a class implements two interfaces that both declare the same `default` method, Java doesn't pick one automatically — it forces the implementing class to **explicitly override** that method and resolve the conflict, optionally calling a specific interface's version using `InterfaceName.super.methodName()`. This keeps the resolution explicit and unambiguous rather than relying on implicit precedence rules, which is exactly what Java avoided with multiple class inheritance.

---

## Category 2: Advanced Language Syntax & Keyword Traps

### 13. Significance of `super`; `super()` vs `super.variable`

`super` refers to the immediate parent class. `super()` (a constructor call) invokes the parent class's constructor and **must be the first statement** in the child constructor — used to ensure the parent's state is initialized before the child adds its own. `super.variable` or `super.method()` accesses a specific field/method from the parent class, typically used when the child has a field/method with the same name and you need to disambiguate (e.g., calling the overridden parent version inside an override).

### 14. `this()` vs `super()` — can both be in the same constructor?

`this()` calls another constructor **in the same class** (constructor chaining); `super()` calls a constructor **in the parent class**. **No, both cannot appear in the same constructor** — Java only allows one explicit constructor-call statement, and it must be the first line. This is because both are trying to occupy the same "first statement" slot responsible for guaranteeing proper initialization order; allowing both would create ambiguity about which chain runs first.

### 15. What happens in memory if an exception is thrown inside a constructor during instantiation?

Memory is allocated on the heap for the object before the constructor body runs (the reference is not yet returned to the caller). If an exception is thrown mid-constructor, object construction is aborted, the reference is never returned to the caller, and the partially-constructed object becomes **eligible for garbage collection** since no live reference exists. The caller's variable is never assigned — it's as if the object never came into existence from the program's point of view, though the memory briefly existed on the heap until GC reclaims it.

### 16. `final` on a variable, method, class, and object reference

- **Variable**: value can be assigned once; cannot be reassigned after initialization.
- **Method**: cannot be overridden by subclasses.
- **Class**: cannot be extended/subclassed (e.g., `String`, `Integer`).
- **Object reference**: the reference itself can't be reassigned to point to a different object, but the object's **internal state can still change** if it's mutable — e.g., `final List<String> list` prevents reassigning `list`, but you can still `list.add(...)`.

### 17. Rules to create a custom immutable class (like `String`)

1. Declare the class as `final` (prevents subclassing that could break immutability).
2. Make all fields `private final`.
3. Provide no setters.
4. Initialize all fields via constructor only.
5. For mutable field types (e.g., `Date`, `List`), never expose the actual reference — return a **defensive copy** in the getter, and accept a defensive copy in the constructor too, so external code can't mutate internal state through a shared reference.

```java
public final class TransactionRecord {
    private final String id;
    private final List<String> tags;

    public TransactionRecord(String id, List<String> tags) {
        this.id = id;
        this.tags = new ArrayList<>(tags); // defensive copy in
    }

    public List<String> getTags() {
        return new ArrayList<>(tags); // defensive copy out
    }
}
```

### 18. Why is `String` immutable, and how does the String Pool save memory?

`String` is immutable so it can be safely shared, cached, and used as a key in hash-based collections without risk of its hashcode changing after insertion, and so it's inherently thread-safe. The **String Pool** is a special memory region (part of the heap, in Metaspace-adjacent area since Java 7) where string literals are stored; when you write `String a = "UBS";`, the JVM checks the pool first — if `"UBS"` already exists, `a` just points to the existing object instead of allocating a new one. In a financial app processing millions of repeated string values (currency codes, account types), this dramatically reduces memory overhead. Note: `new String("UBS")` bypasses the pool and forces a new heap allocation.

### 19. Method hiding vs method overriding (static methods)

**Overriding** applies to instance methods and is resolved at runtime via dynamic dispatch based on the actual object type. **Method hiding** applies to `static` methods — if a subclass declares a static method with the same signature as the parent's static method, it doesn't override it; it **hides** it. Which version runs is determined by the **reference type at compile time**, not the object's actual type. E.g., `Account.staticMethod()` vs `SavingsAccount.staticMethod()` called via an `Account`-typed reference will always call `Account`'s version, even if the object is actually a `SavingsAccount`.

### 20. Covariant return types

When overriding a method, Java allows the overriding method in the subclass to return a **subtype** of the return type declared in the parent method, instead of the exact same type. E.g., if `Account.copy()` returns `Account`, `SavingsAccount.copy()` can override it to return `SavingsAccount` directly — callers get a more specific type without needing to cast, while still satisfying the override contract.

### 21. Can an abstract class have a constructor? When is it invoked?

Yes. Even though an abstract class can't be instantiated directly with `new`, its constructor exists to initialize the common state that subclasses rely on. It's invoked implicitly (or explicitly via `super()`) whenever a **concrete subclass is instantiated** — the subclass constructor always calls the abstract parent's constructor first as part of the constructor chaining process, ensuring shared fields (e.g., `accountNumber` in an abstract `Account`) are properly set up.

### 22. Can interfaces declare variables? What modifiers are implicit?

Yes, but any variable declared in an interface is implicitly `public static final` — i.e., a compile-time constant, not instance state. You cannot declare a plain mutable field in an interface. This is why interfaces are used for behavior contracts and shared constants (e.g., `MAX_TRANSFER_LIMIT`), not for holding per-object data.

### 23. Inner class vs static nested class

- **Inner (non-static) class**: tied to an instance of the outer class; holds an implicit reference to that outer instance, so it can access the outer object's instance members directly. Created via `outerInstance.new InnerClass()`.
- **Static nested class**: does not hold a reference to any outer instance; behaves like a top-level class that's just namespaced inside another class for organization. Created via `new Outer.StaticNested()`.
  Memory-wise, every inner class instance carries a hidden reference to its enclosing instance (which can also prevent that outer object from being garbage collected while the inner instance is alive) — static nested classes don't have this overhead.

### 24. Anonymous inner class — what and where used

An anonymous inner class is a class defined and instantiated in a single expression, without a name, typically used to provide a one-off implementation of an interface or abstract class. Common in event handling and concurrency, e.g., implementing `Runnable` inline for a thread task, or providing a custom `Comparator` for sorting a list of transactions by amount without creating a separate named class. Largely superseded by lambdas for functional interfaces since Java 8, but still used when you need to override multiple methods or maintain state.

### 25. Variable shadowing vs variable hiding

- **Shadowing**: a local variable (e.g., a constructor/method parameter) has the same name as an instance field, temporarily "shadowing" it within that scope — resolved using `this.fieldName` to access the field explicitly.
- **Hiding**: a subclass declares a field with the same name as a field in the parent class. Unlike method overriding, field access is resolved at **compile time based on reference type**, not the runtime object — so `Account acc = new SavingsAccount(); acc.rate` accesses `Account`'s `rate` field even if `SavingsAccount` redeclares `rate`, because fields don't participate in dynamic dispatch.

---

## Category 3: Memory Architecture, Concurrency & Enterprise Java

### 26. Abstract class vs Interface (Java 8+) — when to choose which

|                      | Abstract Class            | Interface                             |
| -------------------- | ------------------------- | ------------------------------------- |
| State                | Can hold instance fields  | Only `public static final` constants  |
| Constructors         | Yes                       | No                                    |
| Method bodies        | Yes                       | Yes, via `default`/`static` (Java 8+) |
| Multiple inheritance | No (single class extends) | Yes (implements multiple)             |
| Access modifiers     | Any                       | Implicitly `public`                   |

Choose an **abstract class** when subclasses share common state and implementation (e.g., a base `Account` with a `balance` field and common validation logic). Choose an **interface** when you're defining a **contract/capability** that unrelated classes might implement (e.g., `Auditable`, `Transferable`) — especially when a class needs to satisfy multiple such contracts simultaneously.

### 27. Why were `default` and `static` methods added to interfaces in Java 8?

To allow interfaces to **evolve without breaking existing implementations**. Before Java 8, adding a new method to an interface would break every class that implemented it (compile error, since they wouldn't have implemented the new method). `default` methods let you add new behavior to an interface with a built-in implementation, so existing implementing classes keep compiling and working unchanged. This was largely driven by the need to add methods like `forEach()` to the `Collection` interface for the new Streams API without breaking the entire Java ecosystem.

### 28. What is a Functional Interface? Three examples

An interface with **exactly one abstract method** (it can have any number of `default`/`static` methods), enabling it to be implemented via a lambda expression. Often annotated with `@FunctionalInterface` for compile-time safety. Standard examples:

- `Runnable` — `void run()`, no args, no return.
- `Callable<V>` — `V call()`, can return a value and throw checked exceptions.
- `Comparator<T>` — `int compare(T o1, T o2)`, used for custom sorting logic.

### 29. How does the JVM handle object creation in memory?

When you call `new Account()`: the JVM allocates memory on the **heap** for the object's instance variables, initializes them to default values, then runs the constructor to set actual values. The **reference** to that heap object (e.g., variable `acc`) is stored on the **stack** if it's a local variable, pointing to the heap location. **Local (primitive) variables** live entirely on the stack within their method's stack frame. **Instance variables** always live on the heap, as part of the object. Class metadata (method bytecode, static variables) lives in **Metaspace**.

### 30. Heap (shared) vs Stack (thread-private) — impact on thread safety

Every thread gets its own **stack**, so local variables and method call frames are inherently thread-safe — no thread can see another thread's stack. The **heap** is shared across all threads in the JVM, so any object referenced by multiple threads (like a shared `Account` instance) is a potential race-condition site if multiple threads read/write its state concurrently without synchronization. This is exactly why a shared `BankAccount.balance` field needs synchronization (locks, `synchronized`, `AtomicLong`, etc.) while a purely local calculation inside one thread's method never does.

### 31. Why did Java replace PermGen with Metaspace?

PermGen (Permanent Generation) had a **fixed maximum size** set at JVM startup, and it lived within the main heap — this frequently caused `OutOfMemoryError: PermGen space` in applications that dynamically loaded many classes (e.g., app servers redeploying WARs repeatedly), since old class metadata couldn't always be garbage collected promptly and the space couldn't grow. **Metaspace** (introduced in Java 8) moved class metadata to **native (off-heap) memory**, which by default grows dynamically up to the limits of available system memory, largely eliminating that class of OOM errors. Class metadata and compiled bytecode for loaded classes are stored in Metaspace; actual objects still live on the heap.

### 32. Garbage Collection and object eligibility

The GC's job is to reclaim heap memory occupied by objects that are no longer reachable from any live thread's roots (stack variables, static references, active thread objects). An object becomes **eligible for GC** when there are zero reachable references to it — e.g., a local `Transaction` object goes out of scope after its method returns, or you explicitly set `account = null`. The JVM (typically using a generational collector) doesn't guarantee _when_ collection happens — only that unreachable objects are eventually reclaimed. Circular references between two otherwise-unreachable objects are still collected, since Java's GC works on reachability from GC roots, not simple reference counting.

### 33. Contract between `equals()` and `hashCode()` — why override together

The contract: **if two objects are equal according to `equals()`, they must return the same `hashCode()`.** (The reverse isn't required — unequal objects _can_ share a hash code, called a collision.) If you override `equals()` without overriding `hashCode()`, you break this contract — two "equal" `Account` objects could land in different hash buckets in a `HashMap`/`HashSet`, causing lookups to silently fail (you insert an object, then can't find it via an equal key). This is a classic, subtle bug in production systems using accounts or transactions as map keys or in sets for deduplication.

### 34. `==` vs `.equals()`

- `==` compares **reference identity** for objects — whether two variables point to the exact same memory location (for primitives, it compares actual values).
- `.equals()` compares **logical/value equality**, as defined by the class's own implementation. By default (from `Object`), `.equals()` behaves like `==` unless overridden.
  Example: two separate `new Account("123")` objects with the same account number will be `false` under `==` (different objects in memory) but should be `true` under a properly overridden `.equals()` that compares `accountNumber`.

### 35. `instanceof` and pattern matching

`instanceof` checks whether an object is an instance of a given type at runtime, returning a boolean — commonly used before an explicit downcast to avoid a `ClassCastException`. Since Java 16, **pattern matching for `instanceof`** lets you combine the check and the cast in one step: instead of `if (acc instanceof SavingsAccount) { SavingsAccount sa = (SavingsAccount) acc; ... }`, you write `if (acc instanceof SavingsAccount sa) { ... }` and `sa` is automatically available and correctly typed inside that block — removing boilerplate and a common source of casting bugs.

### 36. How does Spring Boot use OOP for Dependency Injection?

Spring relies heavily on **polymorphism and interfaces**: you typically depend on an interface type (e.g., `PaymentService`) rather than a concrete class, and Spring's IoC container decides at runtime which concrete implementation (`StripePaymentService`, `RazorpayPaymentService`) to **inject** into that reference — this is polymorphism in action, resolved via configuration/annotations instead of `new`. This is also **composition over inheritance**: instead of subclassing to change behavior, you swap out injected collaborator objects. `@Autowired` fields/constructors are populated by Spring reflecting on interface types and matching them to registered bean implementations.

### 37. Inversion of Control (IoC)

Traditionally, an object is responsible for creating and managing its own dependencies (`this.paymentService = new StripePaymentService();`) — the object controls its own object graph. **IoC flips this**: the framework (Spring's container) takes over creating and wiring dependencies, and _injects_ them into your class from the outside, typically via constructor or field injection. Your class simply declares what it needs (via an interface type), and control over "which implementation, when, and how it's constructed" is inverted — moved out of your class and into the container. This decouples classes from concrete instantiation logic, making them easier to test (you can inject mocks) and reconfigure without code changes.

### 38. Can two JVM instances share/modify a public static variable?

No. A `static` variable belongs to a class **within a single JVM instance's memory space** — it is not shared across separate JVM processes, even if they're running the exact same application code on the same physical server. Each JVM has its own isolated heap and Metaspace. If two JVM instances (e.g., two instances of a microservice) both have a `static int requestCount`, incrementing it in one process has zero effect on the other's value — they are entirely independent copies. This is exactly why distributed systems can't rely on in-memory static state for shared counters/locks across service instances — you need external shared state (Redis, a database, or a distributed lock) instead.

---

## Category 4: Design Patterns, SOLID Principles & Applied LLD

### 39. Checked vs Unchecked exceptions — when to design a custom one

- **Checked exceptions** (extend `Exception`, not `RuntimeException`) must be either caught or declared in the method signature (`throws`) — the compiler enforces handling. Used for **recoverable** conditions the caller should anticipate, e.g., `InsufficientFundsException` during a withdrawal.
- **Unchecked exceptions** (extend `RuntimeException`) don't require explicit handling — used for **programming errors** or conditions that generally shouldn't be recovered from at the call site, e.g., `NullPointerException`, `IllegalArgumentException`.
  Design a **custom checked exception** when the caller has a meaningful, expected recovery path (e.g., catch `InsufficientFundsException` and prompt a retry); design a **custom unchecked exception** for invariant violations that indicate a bug (e.g., `InvalidAccountStateException` on corrupted internal state).

### 40. Exception propagation across the call stack

When an exception is thrown and not caught in the current method, the JVM **unwinds the stack** — it pops the current method's stack frame and re-raises the exception in the caller's frame, checking if _that_ method catches it, and so on up the call chain until either a matching `catch` block is found or the exception reaches the top (crashing the thread, or in `main()`, terminating the program). All **local variables in each unwound frame are discarded** (they go out of scope as their frame is popped), and any `finally` blocks along the way are guaranteed to execute during this unwinding before the frame is removed.

### 41. Overriding rules for checked/unchecked exceptions from a superclass method

An overriding method **cannot throw new or broader checked exceptions** than the parent method declares — it can only throw the same checked exceptions, a subset of them, or narrower (subclass) versions. This preserves the **Liskov Substitution Principle**: code calling the parent method (and handling its declared exceptions) must still work safely if a subclass instance is substituted in. There's **no such restriction on unchecked exceptions** — an override can throw any unchecked exception freely, since callers aren't compiler-forced to handle those anyway.

### 42. Singleton pattern — thread-safe double-checked locking implementation

Singleton ensures a class has exactly one instance and provides a global access point to it (e.g., a single `ConnectionPoolManager` or `ConfigurationLoader` in a banking app). Double-checked locking avoids the performance cost of synchronizing on _every_ call to `getInstance()` by only synchronizing the first time the instance is created:

```java
public class ConfigurationLoader {
    private static volatile ConfigurationLoader instance;

    private ConfigurationLoader() { }

    public static ConfigurationLoader getInstance() {
        if (instance == null) {                      // 1st check (no lock, fast path)
            synchronized (ConfigurationLoader.class) {
                if (instance == null) {               // 2nd check (inside lock)
                    instance = new ConfigurationLoader();
                }
            }
        }
        return instance;
    }
}
```

`volatile` is essential here: without it, due to instruction reordering, another thread could see a **partially constructed** object (the reference gets assigned before the constructor fully finishes), because object construction isn't atomic from the JVM's perspective. `volatile` establishes a happens-before relationship that prevents this reordering.

### 43. Factory design pattern

The Factory pattern centralizes object creation logic behind a method, so client code depends on an abstraction (interface/return type) rather than concrete constructors. E.g., a `PaymentGatewayFactory.getGateway("UPI")` returns the correct concrete `PaymentGateway` implementation (`UpiGateway`, `CardGateway`, `NetBankingGateway`) based on input, without the calling code ever writing `new UpiGateway()` directly. This decouples client code from knowing which concrete class to instantiate, makes adding new payment types a change localized to the factory, and supports the Open/Closed Principle.

### 44. Observer pattern — real-time stock price notification example

Observer defines a one-to-many dependency: when a **Subject** (the observable) changes state, all registered **Observers** are automatically notified. For a stock price system: a `Stock` class (Subject) maintains a list of `PriceObserver` implementations (e.g., `MobileAppNotifier`, `TradingDeskAlert`, `PriceChartUpdater`). When the stock's price changes via `setPrice()`, the `Stock` object loops through its registered observers and calls `update(newPrice)` on each — so the mobile app, trading desk, and chart all react independently without the `Stock` class needing to know anything about their specific behavior. This is the foundation of pub-sub systems and is close in spirit to Java's built-in listener patterns and reactive streams.

### 45. Thread-safe BankAccount design — preventing race conditions and deadlocks

To prevent **race conditions** on `balance`, synchronize the critical sections that read-then-modify state:

```java
public class BankAccount {
    private final Object lock = new Object();
    private double balance;

    public void deposit(double amount) {
        synchronized (lock) {
            balance += amount;
        }
    }

    public void withdraw(double amount) {
        synchronized (lock) {
            if (balance < amount) throw new InsufficientFundsException();
            balance -= amount;
        }
    }
}
```

For **transfers between two accounts** (locking two objects), naive locking causes **deadlocks** if Thread A locks Account1 then waits for Account2, while Thread B locks Account2 then waits for Account1. The standard fix is **lock ordering** — always acquire locks in a consistent global order (e.g., by account ID), regardless of transfer direction:

```java
public void transfer(BankAccount from, BankAccount to, double amount) {
    BankAccount first = from.id < to.id ? from : to;
    BankAccount second = from.id < to.id ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```

### 46. SRP and OCP with concrete examples

- **Single Responsibility Principle**: a class should have only **one reason to change**. A bloated `Account` class that handles balance logic, PDF statement generation, _and_ email notifications violates SRP — a change in email formatting shouldn't risk breaking balance calculations. Split into `Account`, `StatementGenerator`, and `NotificationService`.
- **Open/Closed Principle**: classes should be **open for extension, closed for modification**. Instead of a `calculateInterest()` method with a giant `if/else` on account type (which you must edit every time a new account type is added), define an `InterestStrategy` interface and add new account-type behavior by creating a **new class**, without touching existing, tested code.

### 47. Liskov Substitution Principle — Square/Rectangle violation

LSP states that objects of a subclass must be **substitutable** for objects of the superclass without altering the correctness of the program. The classic violation: if `Square extends Rectangle` and overrides `setWidth()`/`setHeight()` to keep both sides equal (since a square must have equal sides), then code that does `rect.setWidth(5); rect.setHeight(10); assert rect.area() == 50;` **breaks** when `rect` is actually a `Square` — setting height also silently changes width, giving `area() == 100`. The subtype changes the _behavioral contract_ of the parent, so it can't be safely substituted — even though mathematically a square "is a" rectangle, it violates LSP in an OOP model where width and height are independently mutable.

### 48. Dependency Inversion Principle

DIP states: high-level modules should not depend on low-level modules — **both should depend on abstractions**. In banking backend terms: your `TransactionService` (high-level business logic) should depend on a `TransactionRepository` **interface**, not directly on a `PostgresTransactionRepository` **implementation**. If business logic directly imports and instantiates the concrete database class, swapping databases, unit testing with a mock, or supporting multiple storage backends all become painful, invasive changes. By depending on an abstraction (with the concrete implementation injected via Spring/DI), the business logic stays stable regardless of what's underneath — the database becomes a swappable detail, not a structural dependency.

### 49. Structuring core OOP classes for an ATM or Parking Lot system

General LLD approach interviewers expect (using ATM as example):

- **Entities**: `Card`, `Account`, `Transaction`, `CashDispenser`.
- **Interfaces/Strategy**: `ATMState` (interface) with concrete states `IdleState`, `CardInsertedState`, `PinValidatedState`, `TransactionState`, `DispenseCashState` — implementing the **State design pattern** so the ATM's behavior changes based on its current state without giant conditional logic.
- **Core controller**: an `ATMMachine` class that holds the current `ATMState` and delegates operations (`insertCard()`, `enterPin()`, `withdraw()`) to that state object.
- **SOLID application**: `CashDispenser` is an interface so different physical dispenser hardware can be swapped in (DIP); each state class has one responsibility (SRP); adding a new transaction type extends the state machine without modifying existing states (OCP).
  For a Parking Lot: `ParkingSpot` (abstract, subclassed by `CompactSpot`/`LargeSpot`/`HandicapSpot`), a `ParkingSpotAllocationStrategy` interface for pluggable allocation logic (nearest spot, by vehicle size), `Ticket`, `Vehicle` hierarchy, and a `ParkingLot` façade coordinating entry/exit. The key signal interviewers look for is: **interfaces for anything that varies, composition for relationships, and a clear single entry point coordinating the pieces.**

### 50. Why coding to an interface makes unit testing/mocking easier

When a class depends on a concrete implementation (e.g., `PostgresTransactionRepository` directly), a unit test for the business logic is forced to spin up a real database connection just to test unrelated logic — slow, fragile, and not a true _unit_ test. When the class instead depends on an interface (`TransactionRepository`), tests can inject a lightweight **mock or stub** implementation (via Mockito, for example) that returns controlled, predictable data instantly, with zero infrastructure. This isolates the test to just the logic under examination, makes tests fast and deterministic, and is precisely why DIP and interface-based design are treated as prerequisites for testable code in high-load financial engines where test suites must run quickly and reliably on every build.

---

## 4. Detailed concurrency interview questions (P1; first 12 especially important)

**Prep target: July 17 technical interview**
Same delivery format as the OOP set — talk-track length answers, banking-anchored, with code where you'll likely be asked to whiteboard it.

---

## Category 1: Thread Lifecycle & Core Synchronization

### 1. Process vs Thread — OS memory allocation and context-switching overhead

A **Process** is an independent execution unit with its **own isolated memory space** (its own heap, code, data segments) — the OS allocates it a completely separate address space. A **Thread** is a lightweight unit of execution _within_ a process; all threads in a process **share the same heap and code segment**, but each thread gets its own **stack**, program counter, and register set.

- **Context-switching**: switching between processes is expensive — the OS must swap the entire memory address space (flush/reload the MMU's page tables, CPU cache invalidation). Switching between threads of the _same_ process is much cheaper since the address space stays the same; only the stack pointer, registers, and program counter change.
- This is exactly why a multi-threaded trading engine (many threads, one process, shared heap) is far more efficient than spawning a new process per request.

### 2. Java Thread Lifecycle states

- **`NEW`**: thread object created (`new Thread(...)`) but `start()` not yet called.
- **`RUNNABLE`**: after `start()` — the thread is either actually running on a CPU core or ready and waiting for the OS scheduler to give it CPU time (Java doesn't distinguish these two as separate states).
- **`BLOCKED`**: the thread is waiting to acquire an **intrinsic lock** (entering a `synchronized` block/method) that another thread currently holds.
- **`WAITING`**: the thread is waiting **indefinitely** for another thread's action — e.g., called `Object.wait()` with no timeout, `Thread.join()`, or `LockSupport.park()`.
- **`TIMED_WAITING`**: same as `WAITING` but bounded by a timeout — e.g., `Thread.sleep(1000)`, `wait(timeout)`, `join(timeout)`.
- **`TERMINATED`**: the thread has completed execution (normally or via an uncaught exception) and cannot be restarted.

### 3. `thread.start()` vs `thread.run()`

`start()` asks the **JVM/OS to allocate a new call stack and actually spawn a new thread of execution**, which then invokes `run()` on that new thread. Calling `run()` directly is just a **normal method call** on the current thread — no new thread is created, so the code executes sequentially on whatever thread called it, with zero concurrency. This is a classic trap: `myThread.run()` compiles fine and "works" in the sense that the logic executes, but it silently defeats the entire purpose of using threads — everything runs on the caller's thread, one line at a time.

### 4. Intrinsic lock (monitor lock) and `synchronized`

Every Java object has an associated **intrinsic lock** (also called a monitor), even though most objects never use it. When a thread enters a `synchronized(obj) { ... }` block, it must first **acquire `obj`'s monitor lock** — if another thread already holds it, the requesting thread blocks until the lock is released. Only one thread can hold a given object's monitor at a time, which enforces **mutual exclusion**: two threads can never execute `synchronized` blocks guarded by the same lock object concurrently. The lock is automatically released when the thread exits the block — normally or via an exception — so there's no risk of a permanently held lock due to a forgotten "unlock" call (unlike manual locks).

### 5. Instance `synchronized` vs static `synchronized` — can both run simultaneously?

- A `synchronized` **instance method** locks on `this` — the specific object instance.
- A `synchronized` **static method** locks on the **Class object** (`ClassName.class`) — shared across _all_ instances of that class.
  These are **two different locks**. So yes — **a thread executing a static synchronized method and a thread executing an instance synchronized method on the same object can run simultaneously**, because they're not competing for the same monitor. This is a common interview trap: people assume "synchronized" always means mutual exclusion across the board, but it's always scoped to a specific lock object.

### 6. Why `wait()`/`notify()`/`notifyAll()` must be called inside a `synchronized` block

These methods operate on an object's **monitor** — to call them, the calling thread must already **own that object's intrinsic lock**, because `wait()` needs to atomically release the lock and suspend the thread (avoiding a race where another thread could sneak in a change between a "check" and going to sleep), and `notify()`/`notifyAll()` need to safely wake a waiting thread without corrupting the lock's internal waiting-thread queue. If called outside a `synchronized` block on that object, the JVM throws `IllegalMonitorStateException` at runtime.

### 7. `Thread.sleep()` vs `Object.wait()` — lock release and CPU usage

- **`Thread.sleep(ms)`**: pauses the _current thread_ for a fixed duration **without releasing any locks it holds**. The thread still occupies its monitor locks the entire time — dangerous if called inside a `synchronized` block, since it blocks other threads needlessly.
- **`Object.wait()`**: must be called on an object whose monitor the thread holds, and it **releases that lock** while waiting, allowing other threads to acquire it and make progress (and eventually call `notify()`/`notifyAll()` to wake the waiting thread). `wait()` doesn't consume CPU while parked — the thread is genuinely suspended, not spinning.
  Rule of thumb: `sleep()` is for "pause execution for X time, I don't care what else happens"; `wait()` is for "release the lock and pause until someone signals a state change."

### 8. Producer-Consumer problem — clean `wait()`/`notifyAll()` solution

Producers add items to a shared bounded buffer; consumers remove them. The challenge: producers must block when the buffer is full, consumers must block when it's empty, and neither should corrupt shared state or starve.

```java
class BoundedBuffer<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;

    BoundedBuffer(int capacity) { this.capacity = capacity; }

    public synchronized void produce(T item) throws InterruptedException {
        while (queue.size() == capacity) {   // 'while', not 'if' — guards against spurious wakeups
            wait();
        }
        queue.add(item);
        notifyAll();                          // wake any waiting consumers (and producers)
    }

    public synchronized T consume() throws InterruptedException {
        while (queue.isEmpty()) {
            wait();
        }
        T item = queue.poll();
        notifyAll();
        return item;
    }
}
```

Two details interviewers probe:

1. **Always use `while`, never `if`**, to re-check the condition after waking — spurious wakeups are allowed by the JVM spec, and multiple waiting threads racing to consume the same signal can otherwise cause corruption.
2. **Use `notifyAll()` over `notify()`** in general-purpose solutions — `notify()` wakes an arbitrary single thread, which if it happens to be the wrong "type" (e.g., wakes another producer instead of a consumer when the buffer just got space) can lead to missed signals and starvation. `notifyAll()` avoids that at the cost of some extra wakeup/re-check overhead.

---

## Category 2: Memory Consistency, `volatile`, & Atomic Classes

### 9. Java Memory Model — CPU caches, registers, main memory, and stale reads

Modern CPUs have multiple cores, each with its **own L1/L2 cache** and registers, sitting in front of shared **main memory (RAM)**. For performance, a thread running on one core may read/write a variable's value **in its local CPU cache** rather than going all the way to main memory on every access — and the compiler/CPU may also **reorder instructions** for optimization as long as single-threaded correctness is preserved. This means **Thread A's write to a shared variable may sit in Core 1's cache and not yet be flushed to main memory (or visible to Core 2's cache)** — so Thread B, reading the "same" variable, can see a **stale value** indefinitely, or in the worst case, never see the update at all. The JMM defines the rules (happens-before relationships) for when writes by one thread are _guaranteed_ to become visible to another thread — `synchronized`, `volatile`, and JUC utilities all establish these guarantees explicitly; without them, visibility is not guaranteed.

### 10. What problem does `volatile` solve? Visibility and reordering

`volatile` guarantees two things for a variable:

1. **Visibility**: every write to a `volatile` variable is flushed immediately to main memory, and every read fetches directly from main memory (not a stale cached copy) — so a write by one thread is always visible to the next read by any other thread.
2. **Ordering (happens-before)**: the JMM establishes that all writes that happened **before** a `volatile` write (in program order, on the writing thread) become visible to any thread that subsequently **reads** that same `volatile` variable — and the compiler/CPU cannot reorder instructions across that `volatile` read/write boundary. This is exactly why `volatile` is required on the `instance` field in double-checked-locking Singleton (Q42 from your OOP set) — without it, another thread could observe a half-constructed object due to reordering.

### 11. Why `volatile` is insufficient for compound operations like `count++`

`volatile` only guarantees **visibility**, not **atomicity**. `count++` is actually three separate operations: **read** `count`, **increment** the value, **write** it back. Even with `volatile`, two threads can both read the same value (say, 5) before either writes back, both compute 6, and both write 6 — one increment is silently lost, even though every individual read/write was perfectly visible. **Atomicity** means an operation completes as a single, indivisible unit with no possibility of another thread observing or interleaving with an intermediate state; **visibility** just means once a value _is_ written, others can see it correctly. `volatile` solves the second problem, not the first — for compound operations you need `synchronized`, a `Lock`, or an atomic class like `AtomicInteger`.

### 12. Compare-And-Swap (CAS) — how `AtomicInteger`/`AtomicLong` achieve thread safety without blocking locks

CAS is a hardware-level atomic instruction (supported directly by the CPU) taking three operands: a memory location, an **expected** value, and a **new** value. It atomically checks: "is the value currently at this location equal to what I expect? If yes, swap it to the new value. If no, do nothing." — and this entire check-and-swap happens as one indivisible hardware operation, with no lock needed. `AtomicInteger.incrementAndGet()` internally loops: read the current value, compute `current + 1`, attempt a CAS — if another thread modified the value in between (CAS fails because the "expected" no longer matches), it **retries** the read-compute-CAS cycle until it succeeds. This is called a **lock-free / optimistic** approach: instead of blocking other threads out with a lock, threads just retry on conflict — which tends to be significantly faster than locking under low-to-moderate contention, since there's no thread suspension/context-switch overhead.

### 13. The ABA problem, and how `AtomicStampedReference` resolves it

In CAS, a thread checks "is the value still A?" before swapping — but if another thread changed the value from **A → B → back to A** in between, the CAS check sees "A" and proceeds, wrongly assuming nothing changed, even though the value went through an intermediate state that could have invalidated the operation (e.g., in a lock-free stack, the underlying nodes could have been popped and different nodes re-pushed, so structurally things did change even though the reference value matches). This is the **ABA problem**. `AtomicStampedReference<T>` fixes it by pairing the reference with an integer **stamp/version number** that's incremented on every update — CAS now checks _both_ the reference **and** the stamp, so even if the value cycles back to A, the stamp will have moved from, say, 1 → 3, and the CAS will correctly fail because the expected stamp (1) no longer matches.

### 14. `ThreadLocal` — what it is, and its use in Spring Boot for transaction/session context

`ThreadLocal<T>` gives **each thread its own independent, isolated copy** of a variable — reads/writes by one thread never affect the copy seen by another thread, even though they're all referencing the "same" `ThreadLocal` object. Internally, each `Thread` object holds its own small map (`ThreadLocalMap`) keyed by the `ThreadLocal` instance. Spring Boot uses this heavily for **per-request context** in web applications: e.g., `TransactionSynchronizationManager` uses `ThreadLocal` to bind the current DB `Connection`/transaction to the thread handling that specific HTTP request, so nested service calls within the same request can access "the current transaction" without passing it explicitly through every method signature — while a concurrent request on a different thread gets a completely separate transaction context. Same pattern is used for `SecurityContextHolder` to carry the logged-in user's identity per-request.

### 15. `ThreadLocal` memory leaks in a Thread Pool, and why you must call `remove()`

Thread pools **reuse** threads across many tasks/requests rather than creating a new thread each time. If a task sets a `ThreadLocal` value (e.g., current user ID) but never clears it, the value **stays attached to that pooled thread's `ThreadLocalMap` even after the task finishes** — because the thread itself doesn't die, it just goes back into the pool. The next, unrelated task that happens to run on that same pooled thread can then **accidentally see stale data left over from a previous, different request** (a serious bug and potential security/data-leak issue — e.g., seeing another user's session context). Over time, if many distinct `ThreadLocal` values accumulate and are never cleaned up, this also causes a genuine **memory leak**, since the pooled threads live for the lifetime of the application and their `ThreadLocalMap` entries are never garbage collected. The fix: always call **`threadLocal.remove()`** in a `finally` block after the task completes, explicitly clearing the value before the thread returns to the pool.

---

## Category 3: The `java.util.concurrent` (JUC) Locks & Utilities

### 16. `ReentrantLock` vs `synchronized` — why choose it in a high-performance financial engine

`ReentrantLock` (from `java.util.concurrent.locks`) offers capabilities `synchronized` simply doesn't have:

- **`tryLock()`**: attempt to acquire the lock without blocking indefinitely — optionally with a timeout — letting a thread back off and do something else (e.g., retry, log, fail fast) instead of waiting forever, which matters a lot for latency-sensitive trading/settlement paths.
- **Interruptibility (`lockInterruptibly()`)**: a thread blocked waiting for the lock can be **interrupted** and respond (e.g., abort on shutdown), whereas a thread blocked on `synchronized` cannot be interrupted out of that wait.
- **Fairness**: `new ReentrantLock(true)` enforces a **FIFO ordering** for waiting threads acquiring the lock, preventing thread starvation under high contention — `synchronized` gives no such fairness guarantee, and a thread could theoretically be starved indefinitely.
- **Explicit `lock()`/`unlock()`** (must be paired in a `try/finally`) also allows more flexible lock-acquisition patterns (e.g., acquiring one lock, doing work, releasing, acquiring a different lock) that `synchronized`'s block-scoped nature doesn't support cleanly.
  The trade-off: `ReentrantLock` requires disciplined manual `unlock()` in a `finally` block — forgetting it causes a permanent deadlock, unlike `synchronized`'s automatic release.

### 17. `ReadWriteLock` — optimizing for read-heavy workloads (100:1 reads to writes)

`ReadWriteLock` splits locking into two separate locks: a **read lock**, which can be held by **multiple threads simultaneously** as long as no thread holds the write lock, and a **write lock**, which is fully exclusive (blocks all readers and other writers). In a system where reads vastly outnumber writes (e.g., reading account balances/reference data far more often than updating them), a plain `synchronized`/`ReentrantLock` would force _every_ reader to wait for _every other_ reader — even though concurrent reads are perfectly safe since nobody's mutating anything. `ReadWriteLock` (via `ReentrantReadWriteLock`) allows all those reads to proceed **in parallel**, only serializing access when an actual write occurs — dramatically improving throughput for read-dominated access patterns, since contention is now only between reads-vs-writes and writes-vs-writes, not reads-vs-reads.

### 18. What is deadlock, and the four Coffman conditions

Deadlock is a state where two or more threads are each waiting on a resource held by another thread in the group, and none can proceed — a permanent standstill. It requires **all four** Coffman conditions simultaneously:

1. **Mutual Exclusion**: at least one resource is held in a non-shareable mode (only one thread can hold it at a time).
2. **Hold and Wait**: a thread holds at least one resource while simultaneously waiting to acquire additional resources held by others.
3. **No Preemption**: a resource can only be released voluntarily by the thread holding it — it can't be forcibly taken away.
4. **Circular Wait**: a closed chain of threads exists, where each thread waits for a resource held by the next thread in the chain (Thread A waits on B, B waits on C, ..., which waits on A).
   Breaking **any one** of these four conditions prevents deadlock — in practice, breaking **circular wait** (via consistent lock ordering) is the most common and practical fix, since the other three are often intrinsic to how locks work.

### 19. Detecting deadlock in a running JVM, and prevention strategies for concurrent account transfers

**Detection**: use `jstack <pid>` (or `jcmd <pid> Thread.print`) to take a thread dump — the JVM explicitly detects cycles in lock-ownership and prints a section like `"Found one Java-level deadlock"` naming the exact threads and locks involved. `ThreadMXBean.findDeadlockedThreads()` can do this programmatically at runtime for monitoring/alerting. VisualVM and JConsole also visualize this graphically.
**Prevention strategies**, most relevant to concurrent account transfers (ties directly to Q45 from the OOP set):

- **Lock ordering**: always acquire multiple locks in a single, globally consistent order (e.g., by account ID) regardless of transfer direction — this breaks the circular-wait condition entirely.
- **Timed locks (`tryLock(timeout)`)**: instead of blocking forever, a thread gives up after a timeout, backs off, and retries — avoiding a permanent deadlock even if ordering discipline is imperfect somewhere in the codebase.
- **Avoiding nested locks** where possible, or minimizing the scope/duration a lock is held, to reduce the window in which a deadlock can form.

### 20. `CountDownLatch` — ensuring microservices are initialized before opening an API endpoint

`CountDownLatch` is a one-time synchronization gate initialized with a fixed count; threads call `await()` to block until the count reaches zero, and other threads call `countDown()` to decrement it. It **cannot be reset** once it hits zero.

```java
CountDownLatch initLatch = new CountDownLatch(3); // e.g., DB pool, Kafka consumer, cache warm-up

// each initialization task, possibly on its own thread:
initializeDatabasePool();
initLatch.countDown();

initializeKafkaConsumer();
initLatch.countDown();

warmUpCache();
initLatch.countDown();

// the thread that opens the API endpoint:
initLatch.await();          // blocks until all 3 have completed
server.start();             // only now, expose the endpoint
```

This guarantees the service never accepts traffic until every dependency it needs has finished starting up — avoiding a class of "started but not actually ready" production bugs (e.g., accepting a request before the DB pool is initialized and throwing errors on the first few real requests).

### 21. `CountDownLatch` vs `CyclicBarrier` — which can be reused?

- **`CountDownLatch`**: a **one-shot** gate. Once the count reaches zero, it's done — cannot be reset or reused. Threads calling `countDown()` don't block; only threads calling `await()` block.
- **`CyclicBarrier`**: makes a fixed group of threads all **wait for each other** to reach a common point before any of them proceed — and unlike the latch, **it automatically resets** once the barrier is tripped, so it can be reused for another "round" (hence "cyclic"). It also supports an optional `Runnable` action that runs once, automatically, when the last thread arrives at the barrier.
  **`CyclicBarrier` is the one that can be reset and reused across multiple thread batches** — e.g., running the same group of worker threads through repeated phases of a batch job, synchronizing them at the end of each phase before starting the next.

### 22. `Semaphore` — limiting concurrent DB connections / rate-limiting a third-party API

A `Semaphore` maintains a set number of **permits**; a thread calls `acquire()` to take a permit (blocking if none are available) and `release()` to return it. Unlike a lock (binary — one owner), a semaphore allows **up to N threads** to hold a permit concurrently.

```java
Semaphore dbConnectionLimiter = new Semaphore(10); // max 10 concurrent DB calls

public Result queryDatabase() throws InterruptedException {
    dbConnectionLimiter.acquire();
    try {
        return jdbcTemplate.query(...);
    } finally {
        dbConnectionLimiter.release();
    }
}
```

For a **connection pool**, this caps how many threads can simultaneously use a scarce resource (e.g., 10 physical DB connections), forcing the 11th concurrent caller to wait rather than overwhelming the database. For **rate-limiting a third-party API call** (e.g., a payment gateway with a "max 5 concurrent requests" SLA), the same pattern throttles outbound concurrency to stay within the provider's limits — often combined with a scheduled task that periodically replenishes permits for time-window-based (rather than purely concurrency-based) rate limiting.

---

## 5. Additional repository topics — source-by-source revision checklist

P0 = essential; P1 = useful follow-up; P2 = advanced or role-dependent. The checklist below extracts substantive section headings from each Java note; use it to identify topics not already covered in the question banks.

### P2 — `AdvJava/ffm1.md`

- [ ] Core Concepts

- [ ] The Problem with JNI (Java Native Interface)

- [ ] The Problem with Direct ByteBuffers

- [ ] Memory Segments

- [ ] Arenas and Deterministic Memory Management

- [ ] Memory Layouts and VarHandles

- [ ] The Native Linker and Calling C Functions

- [ ] Restricted Methods and Safety

- [ ] The `jextract` Tool

### P1 — `Annotation1.md`

- [ ] What are Annotations?

- [ ] Key Characteristics

- [ ] Basic Syntax

- [ ] Why Use Annotations?

- [ ] Purpose

- [ ] Prerequisite: Reflection

- [ ] Where Can Annotations Be Applied?

- [ ] Simple Example

- [ ] The @Override Annotation

- [ ] Types of Annotations

- [ ] Part 1: Predefined Annotations (Used on Java Code)

- [ ] 1. @Deprecated

- [ ] 2. @Override

- [ ] 3. @SuppressWarnings

- [ ] 4. @FunctionalInterface

- [ ] 5. @SafeVarargs

- [ ] Summary: Predefined Annotations on Java Code

- [ ] Part 2: Meta-Annotations

- [ ] What are Meta-Annotations?

- [ ] Common Meta-Annotations

- [ ] Quick Comparison

- [ ] Annotations vs Regular Code

- [ ] Best Practices

- [ ] ✅ DO:

- [ ] ❌ DON'T:

- [ ] Common Interview Questions

- [ ] Q1: What is an annotation?

- [ ] Q2: Difference between @Override and normal method?

- [ ] Q3: Why use @Deprecated instead of just removing the code?

- [ ] Q4: What is heap pollution?

- [ ] Q5: Can annotations affect program behavior?

- [ ] Essential Points

- [ ] Five Main Predefined Annotations

- [ ] Remember

- [ ] What's Next?

- [ ] Practice Exercises

- [ ] Exercise 1: Basic Annotations

- [ ] Exercise 2: @SuppressWarnings

- [ ] Exercise 3: Varargs

### P1 — `Annotation2.md`

- [ ] Recap from Part 1

- [ ] Meta-Annotations

- [ ] What are Meta-Annotations?

- [ ] Five Main Meta-Annotations

- [ ] 1. @Target

- [ ] Purpose

- [ ] How It Works

- [ ] ElementType Values

- [ ] Example: @SafeVarargs Definition

- [ ] Multiple Targets

- [ ] ANNOTATION_TYPE Example

- [ ] TYPE_USE (Java 8+)

- [ ] 2. @Retention

- [ ] Three Retention Policies

- [ ] RetentionPolicy.SOURCE

- [ ] RetentionPolicy.CLASS (Default)

- [ ] RetentionPolicy.RUNTIME

- [ ] Practical Example: Accessing Annotations

- [ ] Retention Summary

- [ ] 3. @Documented

- [ ] Without @Documented

- [ ] With @Documented

- [ ] How to Generate JavaDoc

- [ ] When to Use @Documented

- [ ] 4. @Inherited

- [ ] Without @Inherited

- [ ] With @Inherited

- [ ] Important Notes

- [ ] 5. @Repeatable (Java 8+)

- [ ] Without @Repeatable

- [ ] With @Repeatable - Two Steps

- [ ] Complete Working Example

- [ ] @Repeatable Requirements

- [ ] Creating Custom Annotations

- [ ] Basic Syntax

- [ ] 1. Empty Annotation

- [ ] 2. Annotation with Members

- [ ] Member Rules

- [ ] Allowed Return Types

- [ ] NOT Allowed Return Types

- [ ] 3. Annotation with Default Values

- [ ] Single-Value Annotations

- [ ] Complete Custom Annotation Example

- [ ] Step 1: Define Annotation

- [ ] Step 2: Use Annotation

- [ ] Step 3: Access at Runtime

- [ ] Real-World Custom Annotation Example

- [ ] Test Framework Annotation

- [ ] Meta-Annotations Summary Table

- [ ] Common Annotation Patterns

- [ ] Pattern 1: Marker Annotation

- [ ] Pattern 2: Single-Value Annotation

- [ ] Pattern 3: Multi-Value Annotation

- [ ] Best Practices

- [ ] ✅ DO:

- [ ] ❌ DON'T:

- [ ] Creating Custom Annotation Checklist

- [ ] Template for Custom Annotation

- [ ] Interview Questions

- [ ] Q1: What's the difference between @Target and @Retention?

- [ ] Q2: Can you use an annotation multiple times?

- [ ] Q3: How to access custom annotations at runtime?

- [ ] Q4: What are allowed return types for annotation members?

- [ ] Q5: What's the purpose of @Inherited?

- [ ] Essential Points

- [ ] Must Remember

- [ ] What's Next?

### P0 — `Basics/Class1.md`

- [ ] 1. Concrete Class 🧱

- [ ] Key Characteristics

- [ ] Example

- [ ] 2. Abstract Class 🎨

- [ ] Purpose and Features

- [ ] Abstract vs Concrete Methods

- [ ] When to Use Abstract Classes

- [ ] 3. Superclass and Subclass (Inheritance) 👪

- [ ] Basic Concepts

- [ ] The Object Class: The Grandparent of All Classes

- [ ] Common Object Class Methods

- [ ] 4. Nested Class 🪆

- [ ] Why Use Nested Classes?

- [ ] A. Static Nested Class

- [ ] B. Non-Static Nested Class (Inner Class)

- [ ] Nested Classes Comparison Table

- [ ] Best Practices

- [ ] Common Interview Questions

### P0 — `Basics/Class2.md`

- [ ] The Problem: Why Do We Need Generics?

- [ ] The Old Way Without Generics

- [ ] Major Drawbacks

- [ ] The Solution: Generic Classes 🚀

- [ ] Benefits of Generics

- [ ] Basic Usage Example

- [ ] Advanced Concepts

- [ ] Generic Methods

- [ ] Multiple Type Parameters

- [ ] Bounded Generics

- [ ] Wildcards for Flexibility

- [ ] Type Erasure: How It Works

- [ ] Best Practices

- [ ] Common Pitfalls

### P0 — `Basics/MemoryManagement.md`

- [ ] 1. The Two Main Memory Areas: Stack & Heap 🧠

- [ ] Stack Memory

- [ ] Heap Memory

- [ ] Stack vs Heap: Quick Comparison

- [ ] 2. How Stack and Heap Work Together: An Example

- [ ] Step-by-Step Execution

- [ ] Memory Diagram

- [ ] 3. Garbage Collection (GC) 🗑️

- [ ] What is Garbage Collection?

- [ ] Types of References

- [ ] 4. A Deeper Look into the Heap: Generations

- [ ] A. Young Generation

- [ ] B. Old (or Tenured) Generation

- [ ] C. Meta Space (Non-Heap)

- [ ] Generational GC Workflow

- [ ] 5. Garbage Collector Types & Algorithms

- [ ] Mark and Sweep with Compaction

- [ ] Serial GC

- [ ] Parallel GC

- [ ] Concurrent Mark Sweep (CMS) GC

- [ ] G1 (Garbage-First) GC

### P0 — `Basics/constructor.md`

- [ ] What is a Constructor? 🤔

- [ ] Key Characteristics of a Constructor

- [ ] Types of Constructors 🛠️

- [ ] 1. Default Constructor

- [ ] 2. No-Argument Constructor

- [ ] 3. Parameterized Constructor

- [ ] 4. Constructor Overloading

- [ ] 5. Private Constructor

- [ ] Constructor Chaining ⛓️

- [ ] 1. Chaining with `this()`

- [ ] 2. Chaining with `super()`

- [ ] Frequently Asked Questions 💡

### P0 — `Basics/generics.md`

- [ ] Complete Guide

- [ ] 1. Why Generics? The Problem with Object Class

- [ ] Without Generics (Object-based approach)

- [ ] 2. Generic Class — The Solution

- [ ] Syntax: Diamond `<T>` notation

- [ ] Usage — no typecasting needed!

- [ ] 3. Inheritance with Generic Classes

- [ ] Case 1: Non-Generic Subclass

- [ ] Case 2: Generic Subclass

- [ ] 4. Multiple Type Parameters

- [ ] 5. Generic Methods

- [ ] Syntax

- [ ] Generic Method vs Generic Class Scope

- [ ] 6. Raw Type

- [ ] 7. Bounded Generics

- [ ] 7.1 Upper Bound — `extends`

- [ ] 7.2 Multi-Bound — `extends ClassA & InterfaceB & InterfaceC`

- [ ] 8. Wildcards (`?`)

- [ ] 8.1 Upper Bound Wildcard — `? extends ClassName`

- [ ] 8.2 Lower Bound Wildcard — `? super ClassName`

- [ ] 8.3 Unbounded Wildcard — `?`

- [ ] 9. Wildcard vs Generic Type Method — When to Use Which?

- [ ] 10. Type Erasure

- [ ] 11. Complete Summary

- [ ] Quick Interview Reference

### P0 — `Basics/jvm.md`

- [ ] 🤔 What is Java?

- [ ] Platform Independent

- [ ] OOP Language

- [ ] 🧩 The 3 Main Components: JDK, JRE, JVM

- [ ] 1. JVM (Java Virtual Machine)

- [ ] 2. JRE (Java Runtime Environment)

- [ ] 3. JDK (Java Development Kit)

- [ ] 💻 First Java Program Example

- [ ] 1. Create a Java Source File

- [ ] 2. Compile the Java Program

- [ ] 3. Run the Java Program

- [ ] Output

- [ ] ⬇️ How to Download JDK

- [ ] 🌐 Java Editions: JSE, JEE, JME

- [ ] JSE (Java Standard Edition)

- [ ] JEE (Java Enterprise Edition) / Jakarta EE

- [ ] JME (Java Micro Edition)

- [ ] 📚 Summary

### P0 — `Basics/jvmArch.md`

- [ ] Core Concepts

- [ ] 1. From Source Code to Execution: The Big Picture

- [ ] 2. The Three Pillars of JVM Architecture

- [ ] 3. ClassLoader Subsystem

- [ ] 4. Linking (Verification → Preparation → Resolution)

- [ ] 5. Initialization

- [ ] 6. Memory Area: Method Area (Metaspace)

- [ ] 7. Memory Area: Heap

- [ ] 8. Memory Area: Java Stack (per-Thread)

- [ ] 9. Memory Area: PC (Program Counter) Register

- [ ] 10. Memory Area: Native Method Stack

- [ ] 11. Execution Engine: Interpreter vs. JIT Compiler

- [ ] 12. Execution Engine: Garbage Collector (GC)

- [ ] 13. Execution Engine: JNI (Java Native Interface) & Native Method Libraries

- [ ] 14. Other Execution Engine Components

### P0 — `Basics/method.md`

- [ ] Anatomy of a Method 🧐

- [ ] Complete Method Example:

- [ ] Method Components Breakdown:

- [ ] 🔑 Access Specifiers: Who Gets the Key?

- [ ] Visibility Scope Table:

- [ ] Visual Representation:

- [ ] Example Usage:

- [ ] Understanding Packages

- [ ] 🎭 Types of Methods

- [ ] System-defined vs User-defined

- [ ] Overloading vs Overriding (Polymorphism)

- [ ] `static` Methods 🏢

- [ ] `final` Methods 🔒

- [ ] `abstract` Methods 📝

- [ ] ✨ Variable Arguments (VarArgs)

- [ ] VarArgs Syntax:

- [ ] Complete Example:

- [ ] Key Rules for VarArgs:

- [ ] Method Declaration Syntax:

- [ ] Method Types Summary:

- [ ] Best Practices

- [ ] 1. Naming Conventions

- [ ] 2. Keep Methods Focused

- [ ] 3. Use Appropriate Access Modifiers

- [ ] 4. Document Complex Methods

- [ ] Common Interview Questions

- [ ] 1. What is the difference between method overloading and overriding?

- [ ] 2. Can we override static methods?

- [ ] 3. Can we overload the main method?

- [ ] 4. What are the rules for VarArgs?

- [ ] 5. Can a final method be overloaded?

- [ ] 6. Can abstract methods be static?

- [ ] 7. What is the difference between parameters and arguments?

### P0 — `Basics/pojo_enum.md`

- [ ] 1. POJO (Plain Old Java Object)

- [ ] Definition

- [ ] Properties of POJO Classes

- [ ] Example

- [ ] Common Use Cases

- [ ] 2. Enum Classes

- [ ] Key Properties

- [ ] Default Ordinal Values

- [ ] 2.1 Simple Enum Class

- [ ] 2.2 Common Enum Methods

- [ ] 2.3 Enum with Custom Values

- [ ] 2.4 Method Override by Constants

- [ ] 2.5 Enum with Abstract Method

- [ ] 2.6 Enum Implementing Interface

- [ ] 2.7 Advantages of Enum over Static Final Constants

- [ ] Advantages Summary:

- [ ] 3. Final Keyword with Classes

- [ ] Final Class

- [ ] Purpose

- [ ] Use Cases

- [ ] Summary Table

### P0 — `Basics/storing_decimal.md`

- [ ] The IEEE 754 Standard: A Universal Language for Floats

- [ ] Float Structure (32-bit)

- [ ] Example 1: Storing `4.125f` (The Easy Case) 🔢

- [ ] Step 1: Convert to Binary

- [ ] Step 2: Normalize the Binary Number

- [ ] Step 3: Calculate the Biased Exponent

- [ ] Step 4: Assemble the 32-bit Number!

- [ ] Example 2: Storing `0.7f` (The Tricky Case) 🤔

- [ ] Step 2: Normalize

- [ ] Step 3: Calculate Biased Exponent

- [ ] What About `double`?

- [ ] Key Differences:

- [ ] The Golden Rule: Use `BigDecimal` for Precision 💰

- [ ] ❌ Bad Practice:

- [ ] ✅ Good Practice:

- [ ] When to Use What:

- [ ] 1. **Binary Representation Challenge**

- [ ] 2. **IEEE 754 Format**

- [ ] 3. **Precision Hierarchy**

- [ ] 4. **Best Practices**

- [ ] 5. **Understanding is Power**

- [ ] Float (32-bit):

- [ ] Double (64-bit):

- [ ] 📊 Conversion Formula

### P0 — `Basics/variables1.md`

- [ ] 1. What is a Variable?

- [ ] Declaration Syntax

- [ ] Key Characteristics

- [ ] 2. Variable Naming Conventions

- [ ] Rules and Best Practices

- [ ] 3. Types of Variables (Primitive Types)

- [ ] 1. `char` (Character)

- [ ] 2. `byte`

- [ ] 3. `short`

- [ ] 4. `int` (Integer)

- [ ] 5. `long`

- [ ] 6. `float`

- [ ] 7. `double`

- [ ] 8. `boolean`

- [ ] 4. Types of Conversion

- [ ] 1. Widening/Automatic Conversion

- [ ] 2. Narrowing/Explicit Casting (Downcasting)

- [ ] 3. Promotion during Expression

- [ ] 5. Kinds of Variables

- [ ] 1. Instance/Member Variables

- [ ] 2. Static/Class Variables

- [ ] 3. Local Variables

- [ ] 4. Method Parameters

- [ ] 5. Constructor Parameters

- [ ] Primitive Data Types

- [ ] Variable Kinds Comparison

- [ ] Type Conversion Summary

- [ ] Naming Convention Quick Guide

### P0 — `Basics/variables2.md`

- [ ] 🔗 Java Reference (Non-Primitive) Data Types

- [ ] What are Reference Types?

- [ ] Classes

- [ ] Understanding Pass-by-Value with References

- [ ] Example: Passing a Reference

- [ ] Visual Representation:

- [ ] Strings

- [ ] String Literals vs. `new` Keyword

- [ ] Immutability of Strings

- [ ] `==` vs. `.equals()`

- [ ] Complete Example:

- [ ] Interfaces & Arrays

- [ ] Interfaces

- [ ] Arrays

- [ ] 📦 Wrapper Classes, Autoboxing & Unboxing

- [ ] What are Wrapper Classes?

- [ ] Primitive to Wrapper Class Mapping:

- [ ] Why Do We Need Wrapper Classes?

- [ ] Autoboxing

- [ ] Unboxing

- [ ] Complete Autoboxing/Unboxing Example:

- [ ] 🔐 Constant Variables

- [ ] Understanding the Keywords:

- [ ] Using `static` and `final`

- [ ] Best Practices

- [ ] Memory Storage Comparison:

- [ ] Primitive vs Wrapper:

- [ ] String Comparison Cheat Sheet:

- [ ] Reference Types:

- [ ] Wrapper Classes:

- [ ] Constants:

- [ ] 🎯 Common Interview Questions

- [ ] 1. What's the difference between `==` and `.equals()` for Strings?

- [ ] 2. Why are wrapper classes needed?

- [ ] 3. What is autoboxing?

- [ ] 4. Are strings mutable or immutable?

- [ ] 5. What happens when you pass an object to a method?

### P0 — `Collections/collection1.md`

- [ ] What is Java Collection Framework?

- [ ] Collection

- [ ] Framework

- [ ] Why We Need Collection Framework

- [ ] Problem Before Java 1.2

- [ ] Solution: Collection Framework

- [ ] Collection Framework Hierarchy

- [ ] Key Points:

- [ ] Iterable Interface

- [ ] Methods:

- [ ] Three Ways to Iterate Collections:

- [ ] Collection Interface

- [ ] Common Methods:

- [ ] Complete Example:

- [ ] Collection vs Collections

- [ ] Collections (Utility Class)

- [ ] Common Collections Methods:

### P0 — `Collections/collection2.md`

- [ ] Queue Interface

- [ ] What is Queue?

- [ ] Queue Structure

- [ ] Queue Methods

- [ ] Method Comparison Table

- [ ] Detailed Method Descriptions

- [ ] PriorityQueue

- [ ] What is PriorityQueue?

- [ ] Natural Ordering (Default Behavior)

- [ ] Min PriorityQueue Example

- [ ] Max PriorityQueue Example

- [ ] PriorityQueue Time Complexity

- [ ] Comparator vs Comparable

- [ ] Why Do We Need Them?

- [ ] Comparator Deep Dive

- [ ] What is Comparator?

- [ ] Comparator Interface

- [ ] Compare Method Contract

- [ ] How Sorting Algorithms Use Comparator

- [ ] Comparator Examples

- [ ] Example 1: Sorting Integer Array in Descending Order

- [ ] Example 2: Sorting Custom Objects

- [ ] Three Ways to Use Comparator

- [ ] 1. Lambda Expression (Modern Way) ⭐

- [ ] 2. Separate Comparator Class

- [ ] 3. Anonymous Inner Class

- [ ] Comparable Deep Dive

- [ ] What is Comparable?

- [ ] Comparable Interface

- [ ] CompareTo Method Contract

- [ ] Comparable Example

- [ ] Integer Class (Built-in)

- [ ] Custom Class with Comparable

- [ ] Key Differences: Comparator vs Comparable

- [ ] When to Use What?

- [ ] Use Comparable When:

- [ ] Use Comparator When:

- [ ] Practical Scenarios

- [ ] Scenario 1: Sorting with Comparable Only

- [ ] Scenario 2: Sorting with Comparator (Flexible)

- [ ] Queue

- [ ] Comparator

- [ ] Comparable

- [ ] Ascending vs Descending Order

- [ ] PriorityQueue Quick Setup

### P0 — `Collections/collection3.md`

- [ ] Deque Interface

- [ ] What is Deque?

- [ ] Queue vs Deque

- [ ] Visual Representation

- [ ] Deque Methods

- [ ] 1. Insertion Operations (4 methods)

- [ ] 2. Removal Operations (4 methods)

- [ ] 3. Examination Operations (4 methods)

- [ ] How Old Queue Methods Work in Deque

- [ ] Using Deque as Stack

- [ ] Stack Visualization

- [ ] ArrayDeque

- [ ] What is ArrayDeque?

- [ ] ArrayDeque as Queue Example

- [ ] ArrayDeque as Stack Example

- [ ] ArrayDeque Time Complexity

- [ ] Why "Amortized" O(1)?

- [ ] ArrayDeque - Thread Safety

- [ ] ArrayDeque (Not Thread-Safe)

- [ ] ConcurrentLinkedDeque (Thread-Safe)

- [ ] List Interface

- [ ] What is List?

- [ ] List vs Queue

- [ ] Visual Comparison

- [ ] List Methods

- [ ] Index-Based Methods

- [ ] Add vs Set - Key Difference

- [ ] ListIterator

- [ ] What is ListIterator?

- [ ] Iterator vs ListIterator

- [ ] ListIterator Methods

- [ ] ListIterator Examples

- [ ] Forward Traversal

- [ ] Backward Traversal

- [ ] Modifying During Iteration

- [ ] Understanding Cursor Position

- [ ] ArrayList

- [ ] What is ArrayList?

- [ ] ArrayList Complete Example

- [ ] ArrayList Time Complexity

- [ ] Why O(n) for Insertion/Deletion?

- [ ] ArrayList - Thread Safety

- [ ] ArrayList (Not Thread-Safe)

- [ ] CopyOnWriteArrayList (Thread-Safe)

- [ ] LinkedList

- [ ] What is LinkedList?

- [ ] LinkedList Structure

- [ ] LinkedList Dual Functionality

- [ ] LinkedList Time Complexity

- [ ] Why LinkedList is Faster for Insertions?

- [ ] Vector

- [ ] What is Vector?

- [ ] Vector vs ArrayList

- [ ] Vector Example

- [ ] Vector Synchronization

- [ ] Stack

- [ ] What is Stack?

- [ ] Stack vs Deque

- [ ] Stack Example

- [ ] Stack Time Complexity

- [ ] Comparison Tables

- [ ] ArrayList vs LinkedList vs Vector

- [ ] Queue Implementations Comparison

- [ ] Stack Implementations Comparison

- [ ] When to Use What?

- [ ] Choose ArrayList When:

- [ ] Choose LinkedList When:

- [ ] Choose Vector When:

- [ ] Choose ArrayDeque When:

- [ ] Choose Stack When:

- [ ] Deque

- [ ] List

- [ ] Thread-Safe Alternatives Summary

### P0 — `Collections/collection4.md`

- [ ] 1. Why `Map` Is Not Part of the `Collection` Hierarchy

- [ ] 2. `Map` Interface — Core Properties

- [ ] Common Methods

- [ ] 3. Core Components (Internal Design)

- [ ] 4. Internal Storage Structure

- [ ] 5. `put(key, value)` — Step-by-Step Execution Flow

- [ ] 6. `get(key)` — Step-by-Step Execution Flow

- [ ] 7. The `hashCode()` / `equals()` Contract

- [ ] 8. Collision Handling Summary

- [ ] 9. Load Factor & Rehashing (Deep Dive)

- [ ] 10. Treeification (Bound on Worst-Case Complexity)

- [ ] 11. Time Complexity

- [ ] 12. Null Keys and Values

- [ ] 13. Iterating a `HashMap`

- [ ] 14. `HashMap` vs `Hashtable` vs `ConcurrentHashMap`

- [ ] 15. Pitfalls & Best Practices

### P0 — `Collections/collection5.md`

- [ ] LinkedHashMap Overview

- [ ] What is LinkedHashMap?

- [ ] HashMap vs LinkedHashMap

- [ ] LinkedHashMap Internal Structure

- [ ] Node Structure Comparison

- [ ] How LinkedHashMap Works

- [ ] Visual Example

- [ ] Detailed Node Structure

- [ ] Insertion Order vs Access Order

- [ ] 1. Insertion Order (Default)

- [ ] 2. Access Order (LRU Cache)

- [ ] How Access Order Works Internally

- [ ] LinkedHashMap Use Case: LRU Cache

- [ ] LinkedHashMap Thread Safety

- [ ] Not Thread-Safe by Default

- [ ] Making it Thread-Safe

- [ ] How synchronizedMap Works

- [ ] LinkedHashMap Time Complexity

- [ ] TreeMap Overview

- [ ] What is TreeMap?

- [ ] Map Hierarchy

- [ ] TreeMap Internal Structure

- [ ] Node Structure

- [ ] Visual Structure

- [ ] TreeMap Sorting

- [ ] 1. Natural Ordering (Default)

- [ ] 2. Custom Comparator (Descending)

- [ ] TreeMap Insertion Example

- [ ] Building a Red-Black Tree

- [ ] SortedMap & NavigableMap Methods

- [ ] SortedMap Methods (4 methods)

- [ ] NavigableMap Methods (17 methods)

- [ ] TreeMap Time Complexity

- [ ] Comparison Tables

- [ ] HashMap vs LinkedHashMap vs TreeMap

- [ ] Method Comparison

- [ ] When to Use What?

- [ ] Use HashMap When:

- [ ] Use LinkedHashMap When:

- [ ] Use TreeMap When:

- [ ] Complete Examples

- [ ] LinkedHashMap: Insertion Order

- [ ] LinkedHashMap: Access Order (LRU)

- [ ] TreeMap: Natural Ordering

- [ ] TreeMap: Custom Comparator

- [ ] LinkedHashMap

- [ ] TreeMap

### P0 — `Collections/collection6.md`

- [ ] Set Interface Overview

- [ ] What is Set?

- [ ] Set Hierarchy

- [ ] Key Characteristics

- [ ] How Set Works Internally

- [ ] The Secret: Set Uses Map! 🤫

- [ ] Visual Representation

- [ ] Code Proof: HashSet Implementation

- [ ] Why Set Doesn't Allow Duplicates

- [ ] Set Methods

- [ ] Basic Methods (Inherited from Collection)

- [ ] Set-Specific Mathematical Operations

- [ ] HashSet

- [ ] What is HashSet?

- [ ] Internal Structure

- [ ] Complete Example

- [ ] HashSet - Thread Safety

- [ ] Not Thread-Safe by Default

- [ ] Making it Thread-Safe

- [ ] HashSet Time Complexity

- [ ] LinkedHashSet

- [ ] What is LinkedHashSet?

- [ ] Why Insertion Order?

- [ ] LinkedHashSet - Access Order?

- [ ] Question: Can LinkedHashSet maintain access order (like LRU cache)?

- [ ] Why?

- [ ] LinkedHashSet Thread Safety

- [ ] Not Thread-Safe

- [ ] LinkedHashSet Time Complexity

- [ ] TreeSet

- [ ] What is TreeSet?

- [ ] TreeSet Sorting

- [ ] 1. Natural Ordering (Default)

- [ ] 2. Custom Comparator (Descending)

- [ ] TreeSet Time Complexity

- [ ] Concurrent Modification Exception

- [ ] What is it?

- [ ] Example: Problem

- [ ] Solution 1: Use Thread-Safe Collection

- [ ] Solution 2: Use Iterator.remove()

- [ ] Comparison Tables

- [ ] HashSet vs LinkedHashSet vs TreeSet

- [ ] Time Complexity Summary

- [ ] Thread-Safe Alternatives

- [ ] When to Use What?

- [ ] Use HashSet When:

- [ ] Use LinkedHashSet When:

- [ ] Use TreeSet When:

- [ ] Complete Examples

- [ ] HashSet Example

- [ ] LinkedHashSet Example

- [ ] TreeSet Example

- [ ] Set Mathematical Operations

- [ ] Union, Intersection, Difference

- [ ] Three Implementations

- [ ] Key Differences

- [ ] Thread Safety

### P1 — `FileHandling.md`

- [ ] Introduction to Streams

- [ ] What is a Stream?

- [ ] Purpose of Streams

- [ ] Implementation

- [ ] Types of Streams

- [ ] 1. Byte Stream

- [ ] 2. Character Stream

- [ ] Stream Classes Hierarchy

- [ ] Abstract Classes

- [ ] Key Methods

- [ ] Predefined Streams

- [ ] 1. System.in

- [ ] 2. System.out

- [ ] 3. System.err

- [ ] Input Operations

- [ ] 1. InputStreamReader

- [ ] 2. FileReader

- [ ] 3. BufferedReader

- [ ] 4. Scanner Class

- [ ] Output Operations

- [ ] 1. OutputStreamWriter

- [ ] 2. FileWriter

- [ ] 3. BufferedWriter

- [ ] File Class

- [ ] Creating a File

- [ ] Writing to a File

- [ ] Reading from a File

- [ ] Deleting a File

- [ ] Useful File Methods

- [ ] IOException

- [ ] Auto-Closable Interface

- [ ] What is Auto-Closable?

- [ ] Try-with-Resources

- [ ] Best Practices

- [ ] 1. Always Close Streams

- [ ] 2. Choose Appropriate Stream Type

- [ ] 3. Use Buffered Streams for Efficiency

- [ ] 4. Handle Exceptions Properly

- [ ] 5. Use Append Mode Carefully

- [ ] Complete Examples

- [ ] Example 1: Copy File Content

- [ ] Example 2: Count Lines in File

- [ ] Example 3: Read User Input and Write to File

- [ ] Stream Hierarchy Summary

- [ ] Common Operations

- [ ] Key Concepts

- [ ] Four Main Abstract Classes

- [ ] Common Exceptions

- [ ] Practice Projects

### P2 — `Multithreading/ForkJoinPool.md`

- [ ] Core Concepts

- [ ] Executors Utility Class

- [ ] Fixed Thread Pool Executor

- [ ] Cached Thread Pool Executor

- [ ] Single Thread Executor

- [ ] Comparison of Executors Factory Methods

- [ ] Fork/Join Pool

- [ ] Work-Stealing Pool Executor

- [ ] Implementing Splittable Tasks: RecursiveTask vs. RecursiveAction

### P1 — `Multithreading/FutureCallable.md`

- [ ] Core Concepts

- [ ] Future

- [ ] Runnable vs. Callable (The Three Flavors of `submit()`)

- [ ] CompletableFuture

- [ ] CompletableFuture Method Summary

### P2 — `Multithreading/LockFreeConcurrency.md`

- [ ] Java Multithreading

- [ ] 1. Ways to Achieve Concurrency

- [ ] 2. Compare and Swap (CAS)

- [ ] What is CAS?

- [ ] CAS Parameters

- [ ] CAS Operation Steps

- [ ] CAS vs Optimistic Concurrency Control

- [ ] CAS Example

- [ ] 3. ABA Problem

- [ ] What is it?

- [ ] Solution: Add a Version/Timestamp

- [ ] 4. Why `counter++` is NOT Atomic

- [ ] The Problem

- [ ] Race Condition Scenario

- [ ] Real Output Example

- [ ] 5. Solutions for Thread-Safe Counter

- [ ] Solution 1: Lock-Based (synchronized)

- [ ] Solution 2: Lock-Free (AtomicInteger) ← Preferred for simple counters

- [ ] 6. How AtomicInteger Works Internally

- [ ] Two Threads Scenario with AtomicInteger

- [ ] 7. Atomic Classes in Java

- [ ] Common Methods

- [ ] 8. Volatile

- [ ] The CPU Cache Problem

- [ ] What `volatile` Does

- [ ] volatile vs atomic — KEY DIFFERENCE

- [ ] 9. Concurrent Collections

- [ ] Why Needed?

- [ ] Concurrent Alternatives

- [ ] Internal Mechanism Examples

- [ ] 10. Complete Mental Model

- [ ] 11. Quick Interview Summary

### P2 — `Multithreading/LockNCondition.md`

- [ ] Introduction to Custom Locks

- [ ] The Problem with synchronized Keyword

- [ ] Example: synchronized Limitation

- [ ] The Solution: Custom Locks

- [ ] ReentrantLock

- [ ] What is ReentrantLock?

- [ ] Basic Usage

- [ ] Complete Example: Different Objects, Same Lock

- [ ] Why "Reentrant"?

- [ ] ReentrantLock Methods

- [ ] Advanced Usage

- [ ] Shared vs Exclusive Locks

- [ ] Understanding Lock Types

- [ ] Lock Compatibility Matrix

- [ ] Visual Representation

- [ ] Rules Summary

- [ ] ReadWriteLock

- [ ] What is ReadWriteLock?

- [ ] When to Use ReadWriteLock?

- [ ] Creating ReadWriteLock

- [ ] Complete Example

- [ ] Execution Timeline

- [ ] Important Notes

- [ ] Optimistic vs Pessimistic Locking

- [ ] Pessimistic Locking

- [ ] Optimistic Locking

- [ ] Database Example of Optimistic Locking

- [ ] Visual Flow

- [ ] Comparison

- [ ] StampedLock

- [ ] What is StampedLock?

- [ ] Key Concept: Stamp

- [ ] Three Locking Modes

- [ ] Example 1: ReadWrite Functionality

- [ ] Example 2: Optimistic Read

- [ ] How Optimistic Locking Works in StampedLock

- [ ] When to Use StampedLock

- [ ] Semaphore

- [ ] What is Semaphore?

- [ ] Creating Semaphore

- [ ] How It Works

- [ ] Timeline Visualization

- [ ] Real-World Use Cases

- [ ] Semaphore Methods

- [ ] Example with tryAcquire()

- [ ] Condition Interface (Inter-thread Communication)

- [ ] The Problem: wait/notify Don't Work with Custom Locks

- [ ] The Solution: Condition Interface

- [ ] Creating Condition

- [ ] Comparison Table

- [ ] Complete Producer-Consumer Example

- [ ] Execution Flow

- [ ] Multiple Conditions

- [ ] Important Rules

- [ ] Complete Working Examples

- [ ] Example 1: Bank Account with ReentrantLock

- [ ] Example 2: Cache with ReadWriteLock

- [ ] Example 3: Resource Pool with Semaphore

- [ ] Example 4: Bounded Buffer with Condition

- [ ] Summary and Best Practices

- [ ] Decision Tree: Which Lock to Use?

- [ ] Best Practices

- [ ] Performance Comparison

- [ ] Common Interview Questions

- [ ] Real-World Applications

- [ ] Lock Acquisition

- [ ] Common Patterns

- [ ] Conclusion

### P1 — `Multithreading/ProcessNThread.md`

- [ ] Process vs Thread

- [ ] High-Level Overview

- [ ] Quick Comparison

- [ ] What is a Process?

- [ ] Definition

- [ ] How Process is Created

- [ ] Process Creation Flow

- [ ] Process Characteristics

- [ ] 1. Own Resources

- [ ] 2. JVM Instance Per Process

- [ ] 3. Configuring Heap Size

- [ ] What is a Thread?

- [ ] Thread Creation

- [ ] Visual Example

- [ ] Thread Characteristics

- [ ] 1. Multiple Threads in One Process

- [ ] 2. Share Process Resources

- [ ] JVM Memory Structure

- [ ] Complete Memory Layout

- [ ] Visual Representation

- [ ] Memory Segments Deep Dive

- [ ] 1. Code Segment

- [ ] 2. Data Segment

- [ ] 3. Heap

- [ ] 4. Stack (Thread-Local)

- [ ] 5. Register (Thread-Local)

- [ ] 6. Program Counter (PC) (Thread-Local)

- [ ] Complete Execution Flow

- [ ] Step-by-Step Process

- [ ] Context Switching

- [ ] What is Context Switching?

- [ ] Scenario: 1 CPU, 3 Threads

- [ ] Context Switch Process

- [ ] Why Register is Important

- [ ] Parallelism vs Concurrency

- [ ] 1 CPU Core (Concurrency)

- [ ] 4 CPU Cores (True Parallelism)

- [ ] Multithreading Benefits & Challenges

- [ ] Benefits ✅

- [ ] Challenges ⚠️

- [ ] Multitasking vs Multithreading

- [ ] Visual Comparison

- [ ] Comparison Table

- [ ] Process

- [ ] Thread

- [ ] Memory Segments

- [ ] Parallelism

- [ ] Interview Questions

- [ ] Q1: Difference between Process and Thread?

- [ ] Q2: What happens when you run `java Main`?

- [ ] Q3: Why do threads share heap but not stack?

- [ ] Q4: What is context switching?

- [ ] Q5: Multitasking vs Multithreading?

### P2 — `Multithreading/ScheduledThreadPoolExecutor.md`

- [ ] Core Concepts

- [ ] shutdown()

- [ ] awaitTermination()

- [ ] shutdownNow()

- [ ] shutdown() vs. awaitTermination() vs. shutdownNow() — Comparison

- [ ] ScheduledThreadPoolExecutor

### P2 — `Multithreading/SequencedCollection.md`

- [ ] Core Concepts

- [ ] The Pre-Java 21 Problem (Why These Interfaces Were Needed)

- [ ] The Three Qualifying Conditions ("What Makes a Collection Sequenced")

- [ ] Evaluating Each Collection Type Against the Three Conditions

- [ ] Why SequencedSet Exists Separately from SequencedCollection

- [ ] The New Hierarchy in Practice (Java 21+)

### P1 — `Multithreading/ThreadJoining.md`

- [ ] Producer-Consumer Problem Solution

- [ ] Problem Statement

- [ ] Complete Solution

- [ ] How It Works - Step by Step

- [ ] Key Points to Remember

- [ ] Why stop(), suspend(), resume() are Deprecated

- [ ] The Problem with These Methods

- [ ] 1. stop() Method - Why Deprecated?

- [ ] 2. suspend() Method - Why Deprecated?

- [ ] 3. resume() Method - Why Deprecated?

- [ ] Complete Example Demonstrating the Problem

- [ ] Safe Alternatives

- [ ] Thread Joining (join() method)

- [ ] What is join()?

- [ ] Why Use join()?

- [ ] Basic Example

- [ ] Using join() to Wait

- [ ] Visual Representation

- [ ] Multiple Threads with join()

- [ ] join() with Timeout

- [ ] Real-World Example: Data Processing Pipeline

- [ ] Thread Priority

- [ ] What is Thread Priority?

- [ ] Setting Thread Priority

- [ ] Important: Priority is NOT Guaranteed!

- [ ] Why Priority is Unreliable

- [ ] Example Demonstrating Unreliability

- [ ] Priority Inheritance

- [ ] Best Practice

- [ ] Daemon Threads

- [ ] What is a Daemon Thread?

- [ ] Types of Threads

- [ ] Creating Daemon Threads

- [ ] User Thread vs Daemon Thread Behavior

- [ ] Complete Comparison Example

- [ ] Real-World Use Cases for Daemon Threads

- [ ] Important Rules for Daemon Threads

- [ ] When to Use Daemon Threads

- [ ] Visual Summary

- [ ] Complete Working Examples

- [ ] Example 1: Full Producer-Consumer Implementation

- [ ] Example 2: Thread Coordination with join()

- [ ] Example 3: Daemon Thread for Background Service

- [ ] Example 4: Real-World Banking System

- [ ] Summary and Best Practices

- [ ] Key Concepts Summary

- [ ] Best Practices

- [ ] Common Interview Questions

- [ ] Real-World Applications

- [ ] Testing Your Knowledge

- [ ] Thread States Diagram

- [ ] Method Cheat Sheet

- [ ] Conclusion

### P1 — `Multithreading/ThreadLifecycle.md`

- [ ] Introduction to Thread Creation

- [ ] Why Two Different Ways to Create Threads?

- [ ] The Two Methods Are:

- [ ] Method 1: Creating Threads Using Runnable Interface

- [ ] Understanding the Architecture

- [ ] Step-by-Step Implementation

- [ ] Complete Example

- [ ] The Magic: How start() Calls Your run() Method

- [ ] Using Lambda Expression (Modern Java)

- [ ] Why This Method is Preferred in Industry

- [ ] Method 2: Creating Threads by Extending Thread Class

- [ ] How start() Calls Your run() Method Here

- [ ] Why Override run()?

- [ ] Why This Method is Less Preferred

- [ ] Deep Dive: Thread Lifecycle

- [ ] Visual Representation of Thread States

- [ ] State 1: NEW

- [ ] State 2: RUNNABLE

- [ ] State 3: BLOCKED

- [ ] State 4: WAITING

- [ ] State 5: TIMED_WAITING

- [ ] State 6: TERMINATED

- [ ] Complete Lifecycle Example

- [ ] Monitor Lock Release Summary

- [ ] Understanding Monitor Locks

- [ ] What is a Monitor Lock?

- [ ] The Fundamental Concept

- [ ] How Monitor Locks Work

- [ ] Synchronized Method vs Synchronized Block

- [ ] Complete Monitor Lock Example

- [ ] Advanced Monitor Lock Concepts

- [ ] Monitor Lock Best Practices

- [ ] Thread Synchronization in Detail

- [ ] Why Synchronization is Needed

- [ ] The synchronized Keyword

- [ ] Fixed Bank Account Example

- [ ] Choosing Between Method and Block Synchronization

- [ ] Inter-thread Communication

- [ ] The Problem: Coordination Between Threads

- [ ] The wait() and notify() Methods

- [ ] Why Use while Loop Instead of if?

- [ ] Complete Producer-Consumer Example

- [ ] wait() vs sleep() - Critical Differences

- [ ] Real-World Example: Print Server

- [ ] Complete Working Examples

- [ ] Example 1: Thread Creation Comparison

- [ ] Example 2: Thread Lifecycle Demonstration

- [ ] Example 3: Synchronized Counter

- [ ] Example 4: Producer-Consumer with Queue

- [ ] Practice Assignment

- [ ] Producer-Consumer Problem

- [ ] Common Pitfalls and Best Practices

- [ ] Pitfall 1: Calling run() Instead of start()

- [ ] Pitfall 2: Using if Instead of while with wait()

- [ ] Pitfall 3: Not Handling InterruptedException

- [ ] Pitfall 4: Calling wait() Outside Synchronized Block

- [ ] Pitfall 5: Starting Same Thread Twice

- [ ] Best Practice 1: Use Meaningful Thread Names

- [ ] Best Practice 2: Prefer Runnable Over Thread Extension

- [ ] Best Practice 3: Minimize Synchronized Scope

- [ ] Best Practice 4: Use try-finally for Resource Cleanup

- [ ] Best Practice 5: Document Thread Safety

- [ ] Thread States Summary

- [ ] Thread Methods Comparison

- [ ] Common Exceptions

- [ ] Deprecated Methods and Alternatives

- [ ] stop() Method (Deprecated)

- [ ] suspend() and resume() Methods (Deprecated)

- [ ] Next Steps

- [ ] Useful Thread Methods

- [ ] Debugging Tips

### P2 — `Multithreading/ThreadLocalVirtualThread.md`

- [ ] Java Multithreading

- [ ] 1. ThreadLocal

- [ ] What is ThreadLocal?

- [ ] How ThreadLocal Works Internally

- [ ] Basic Example

- [ ] ⚠️ Critical: ThreadLocal with Thread Pools

- [ ] ThreadLocal Summary

- [ ] 2. Virtual Threads vs Platform (Normal) Threads

- [ ] Platform Thread (Normal Thread — what we used till now)

- [ ] Disadvantages of Platform Threads

- [ ] Virtual Threads (JDK 19+)

- [ ] How Virtual Threads Work

- [ ] Platform Thread vs Virtual Thread — Full Comparison

- [ ] Creating Virtual Threads

- [ ] When to Use What?

- [ ] Why Virtual Threads Don't Improve Latency

- [ ] Visual Summary

- [ ] Quick Interview Answers

### P1 — `Multithreading/ThreadPools.md`

- [ ] Core Concepts

- [ ] Thread Pool

- [ ] Why Use a Thread Pool (Advantages)

- [ ] The Executor Framework Hierarchy

- [ ] ThreadPoolExecutor Constructor Parameters

- [ ] Task Execution Flow (The Decision Sequence)

- [ ] Rejection Policies

- [ ] ThreadPoolExecutor Lifecycle

- [ ] Worked Code Example

- [ ] Interview Question: How Do You Choose `corePoolSize` and `maximumPoolSize`?

### P2 — `Multithreading/lombok.md`

- [ ] Core Concepts

- [ ] Lombok (Overview & Setup)

- [ ] `val` and `var`

- [ ] `@NonNull`

- [ ] `@Getter` and `@Setter`

- [ ] `@ToString`

- [ ] `@NoArgsConstructor`, `@AllArgsConstructor`, `@RequiredArgsConstructor`

- [ ] `@EqualsAndHashCode`

- [ ] `@Data`

- [ ] `@Value`

- [ ] `@Builder`

- [ ] `@Cleanup`

### P0 — `OOP/intro.md`

- [ ] 🧐 OOPS Overview

- [ ] Procedural vs. Object-Oriented Programming

- [ ] 🧱 Objects and Classes

- [ ] Objects

- [ ] Classes

- [ ] Example: Creating a `Student` Class and Objects

- [ ] 🏛️ The Four Pillars of OOPS

- [ ] 1. Data Abstraction

- [ ] Code Example: Abstraction

- [ ] 2. Encapsulation

- [ ] Code Example: Encapsulation

- [ ] 3. Inheritance

- [ ] Types of Inheritance

- [ ] Code Example: Single Inheritance

- [ ] 4. Polymorphism

- [ ] Code Example: Method Overloading

- [ ] Code Example: Method Overriding

- [ ] 🤝 Object Relationships

- [ ] 1. Is-a Relationship (Inheritance)

- [ ] 2. Has-a Relationship

- [ ] The Four Pillars

- [ ] Polymorphism Types

- [ ] 💡 Best Practices

- [ ] 🚀 Master Java OOPS!

### P0 — `OOP/polymorphic_ref.md`

- [ ] What is a Polymorphic Reference?

- [ ] Key Rules

- [ ] 1. Access Restriction

- [ ] 2. Method Overriding Behavior

- [ ] Complete Example

- [ ] Summary Table

- [ ] Visual Representation

- [ ] Why Use Polymorphic References?

### P1 — `Reflection.md`

- [ ] What is Reflection?

- [ ] Core Capabilities

- [ ] What You Can Do with Reflection

- [ ] The `Class` Class

- [ ] Understanding the Class Class

- [ ] What is the Class Object?

- [ ] When is Class Object Created?

- [ ] Three Ways to Get Class Object

- [ ] Method 1: Using `Class.forName()`

- [ ] Method 2: Using `.class` Literal

- [ ] Method 3: Using `getClass()` Method

- [ ] Comparison of Three Methods

- [ ] Reflection of Classes

- [ ] Example Class

- [ ] Getting Class Metadata

- [ ] Available Class Methods

- [ ] Reflection of Methods

- [ ] Example: Get Public Methods Only

- [ ] Example: Get ALL Methods (Public + Private)

- [ ] Method Metadata

- [ ] Invoking Methods Using Reflection

- [ ] Example: Method with Parameters

- [ ] Invoking the Method

- [ ] Method Invocation Breakdown

- [ ] Reflection of Fields

- [ ] Get Public Fields Only

- [ ] Get ALL Fields (Public + Private)

- [ ] Field Metadata Methods

- [ ] Changing Field Values

- [ ] Setting Public Field Value

- [ ] Setting Private Field Value

- [ ] Reflection of Constructors

- [ ] Example: Private Constructor

- [ ] Accessing Private Constructor

- [ ] How Reflection Breaks Singleton

- [ ] Singleton Pattern (Normal)

- [ ] Breaking Singleton with Reflection

- [ ] Protecting Singleton from Reflection

- [ ] Package Information

- [ ] Where Reflection Classes Are Located

- [ ] Disadvantages of Reflection

- [ ] 1. Breaks Encapsulation

- [ ] 2. Performance Issues - Slower Execution

- [ ] 3. Increased Code Complexity

- [ ] 4. Type Safety Lost at Compile Time

- [ ] When to Use Reflection

- [ ] ✅ Use Reflection When:

- [ ] ❌ Avoid Reflection When:

- [ ] Complete Example - All Concepts

- [ ] Sample Class

- [ ] Complete Reflection Demo

- [ ] Summary Table

- [ ] Reflection Operations

- [ ] ✅ Reflection Capabilities

- [ ] ❌ Why Avoid Reflection

- [ ] ⚠️ When to Use

- [ ] 🎯 Best Practice

- [ ] Practice Exercises

- [ ] Exercise 1: Basic Reflection

- [ ] Exercise 2: Method Invocation

- [ ] Exercise 3: Singleton Breaking

### P2 — `Servlets/SessionManagement.md`

- [ ] Quick Summary

- [ ] 1. The Need for Sessions 🤔

- [ ] The Problem

- [ ] The Solution

- [ ] 2. How HttpSession Works ✨

- [ ] 3. Creating and Managing Sessions 🛠️

- [ ] Creating a Session Object

- [ ] Setting Values in a Session

- [ ] Getting Values from a Session

- [ ] Removing Values and Invalidating a Session

- [ ] Other Ways to Delete a Session

- [ ] 4. Internal Working of HttpSession with Multiple Clients 🔄

- [ ] Session ID Workflow

- [ ] Purpose

- [ ] Reference

### P0 — `java8/streams/functional_interface.md`

- [ ] 🤔 What are Functional Interfaces?

- [ ] Key Points

- [ ] Traditional Implementation (Before Java 8)

- [ ] ⚡ Lambda Expressions

- [ ] Syntax Breakdown

- [ ] Modern Implementation (With Lambda Expressions)

- [ ] Lambda Expression Variations

- [ ] 🛠️ Common Built-in Functional Interfaces

- [ ] Examples of Built-in Functional Interfaces

- [ ] ✨ Method References: The Ultimate Shortcut

- [ ] Method Reference Examples

- [ ] 🚀 Putting It All Together: Practical Examples

- [ ] Example 1: Name Processing

- [ ] Example 2: Employee Management System

- [ ] 📊 Java Streams API Complete Guide 🚀

- [ ] 🔄 Stream Pipeline

- [ ] 🏗️ Creating Streams

- [ ] ⚡ Intermediate Operations

- [ ] 🎯 Terminal Operations

- [ ] 📊 Collectors

- [ ] 🎯 Real-World Applications

- [ ] E-commerce Analytics Example

- [ ] File Processing Pipeline

- [ ] 📝 Cheat Sheet

- [ ] Stream Operations Reference

- [ ] Method Reference Types

- [ ] Best Practices 🚀

- [ ] 🎉 Conclusion

- [ ] Next Steps

- [ ] 🚀 Happy Functional Programming!

### P0 — `java8/streams/streams.md`

- [ ] 🤔 What is a Stream?

- [ ] Key Concepts

- [ ] 🧩 The Stream Pipeline: Three Key Steps

- [ ] 🌀 Step 1: Create Stream (Source)

- [ ] ⚙️ Step 2: Intermediate Operations

- [ ] 🎯 Step 3: Terminal Operations

- [ ] 💡 Example: Traditional vs. Stream API for Filtering

- [ ] Traditional Approach

- [ ] Using Stream API ✨

- [ ] 📝 Different Ways to Create a Stream

- [ ] 1. From a Collection

- [ ] 2. From an Array

- [ ] 3. From a Static Method (`Stream.of()`)

- [ ] 4. From Stream.Builder

- [ ] 5. From Stream.iterate() (For generating infinite sequences)

- [ ] 🛠️ Different Intermediate Operations

- [ ] 🏁 Different Terminal Operations

- [ ] 🧐 Why Intermediate Operations are "Lazy"

- [ ] Code Example

- [ ] ➡️ Sequence of Stream Operations

- [ ] Key Insight

- [ ] ⚡ Parallel Stream

- [ ] How it Works Internally

- [ ] Example: Sequential vs. Parallel Processing Time

- [ ] Fork-Join Pool Technique (Conceptual)

- [ ] ⚠️ Important: Stream is Consumed Once!

- [ ] Stream Pipeline Structure

- [ ] Key Points to Remember

- [ ] 🎉 Conclusion

- [ ] Best Practices

- [ ] 🚀 Master Java 8 Streams!

### P1 — `jdbc/jdbc.md`

- [ ] 1. Why JDBC? The Problem of Data Persistence 💾

- [ ] The Volatility Problem

- [ ] The Need for Persistence

- [ ] 2. Databases: The Solution for Permanent Data Storage 🗄️

- [ ] Database Types

- [ ] 3. Bridging Java and Databases: The Role of JDBC 🔗

- [ ] The Communication Challenge

- [ ] Java's Approach - The JDBC API

- [ ] Database Vendors' Role - JDBC Drivers

- [ ] Loading the JDBC Driver

- [ ] 4. JDBC Steps for Database Interaction 🚶‍♂️

- [ ] Step-by-Step Process

- [ ] 5. Types of SQL Queries 🔠

- [ ] DML (Data Manipulation Language)

- [ ] DQL (Data Query Language)

- [ ] DDL (Data Definition Language)

- [ ] DCL (Data Control Language)

- [ ] TCL (Transaction Control Language)

- [ ] 6. Advanced JDBC Features and Concepts 🚀

- [ ] A. Database Setup (MySQL Example) 🏗️

- [ ] B. ResultSet Control (Scrollable and Updatable) ⬆️⬇️

- [ ] C. PreparedStatement (Dynamic Queries) 💡

- [ ] 7. JDBC Capabilities for DML Operations 📝

- [ ] INSERT Operation

- [ ] UPDATE Operation

- [ ] DELETE Operation

- [ ] SELECT Operation

- [ ] Batch Operations

- [ ] 8. Best Practices and Common Pitfalls ✅

- [ ] Best Practices

- [ ] Common Pitfalls

- [ ] 9. Connection Pooling 🏊

- [ ] Why Connection Pooling?

- [ ] Popular Libraries

- [ ] HikariCP Example

- [ ] Connection String Formats

- [ ] Common SQL Operations

- [ ] ResultSet Data Retrieval

- [ ] Exception Hierarchy

### P2 — `xml.md`

- [ ] Introduction to XML

- [ ] What is XML?

- [ ] Purpose of XML

- [ ] Basic XML Example

- [ ] Why Use XML?

- [ ] XML vs HTML

- [ ] Key Differences

- [ ] XML Example

- [ ] HTML Example

- [ ] XML Tree Structure

- [ ] Hierarchical Structure

- [ ] Tree Components

- [ ] Parent-Child Relationships

- [ ] XML Syntax Rules

- [ ] 1. XML Prologue (Optional but Recommended)

- [ ] 2. Root Element (Required)

- [ ] 3. Closing Tags (Required)

- [ ] 4. Case Sensitivity

- [ ] 5. Proper Nesting

- [ ] 6. Attribute Values Must Be Quoted

- [ ] 7. Entity References for Special Characters

- [ ] 8. Comments

- [ ] 9. White Space Preservation

- [ ] XML Elements

- [ ] Definition

- [ ] Element Structure

- [ ] Types of Element Content

- [ ] Naming Rules

- [ ] Best Naming Practices

- [ ] Extensibility

- [ ] XML Attributes

- [ ] Syntax

- [ ] Examples

- [ ] Attribute vs Element

- [ ] When to Use Attributes vs Elements

- [ ] Attribute Rules

- [ ] Best Practice: Use Attributes for Metadata

- [ ] XML Namespaces

- [ ] Purpose

- [ ] Name Conflict Example

- [ ] Solution: Using Prefixes

- [ ] Declaring Namespaces

- [ ] Default Namespace

- [ ] Namespace URI

- [ ] Displaying XML

- [ ] Browser Display

- [ ] Example Browser Output

- [ ] Important Notes

- [ ] Invalid XML Display

- [ ] XML HTTP Request

- [ ] What is XMLHttpRequest?

- [ ] Why It's Important

- [ ] Basic Example

- [ ] Complete Example

- [ ] ReadyState Values

- [ ] Status Codes

- [ ] XML Parser

- [ ] What is an XML Parser?

- [ ] DOMParser

- [ ] Basic Usage

- [ ] XMLHttpRequest with Built-in Parser

- [ ] XML DOM

- [ ] What is XML DOM?

- [ ] DOM Structure

- [ ] HTML DOM vs XML DOM

- [ ] Accessing Elements

- [ ] Complete DOM Example

- [ ] DOM Navigation Methods

- [ ] Index Notation

- [ ] XPath

- [ ] What is XPath?

- [ ] Why XPath?

- [ ] Basic Path Expressions

- [ ] Example XML

- [ ] XPath Expressions

- [ ] XPath Functions

- [ ] XSLT

- [ ] What is XSLT?

- [ ] Basic XSLT Structure

- [ ] Example: Transform XML to HTML

- [ ] XSLT Elements

- [ ] XQuery

- [ ] What is XQuery?

- [ ] Basic XQuery Syntax

- [ ] Components

- [ ] Example: Query CD Catalog

- [ ] XQuery with XPath

- [ ] Functions

- [ ] XLink and XPointer

- [ ] XLink - Creating Hyperlinks in XML

- [ ] What is XLink?

- [ ] Basic XLink Syntax

- [ ] XLink Attributes

- [ ] Complete XLink Example

- [ ] XPointer - Pointing to Specific Parts

- [ ] What is XPointer?

- [ ] XPointer with IDs

- [ ] Key Points

- [ ] Same Document XPointer

## 6. Scope and source audit

All Markdown files were opened and their headings inventoried. The detailed answer banks are retained from the source; the rapid revision table and insurance exercises are editorial additions. The checklist is a topic extraction, not a full rewrite of every note. Non-Java interview notes, C++ STL, README and IDE metadata were excluded from the study material.

- `AdvJava/ffm1.md` — topic checklist

- `Annotation1.md` — topic checklist

- `Annotation2.md` — topic checklist

- `Basics/Class1.md` — topic checklist

- `Basics/Class2.md` — topic checklist

- `Basics/MemoryManagement.md` — topic checklist

- `Basics/constructor.md` — topic checklist

- `Basics/generics.md` — topic checklist

- `Basics/jvm.md` — topic checklist

- `Basics/jvmArch.md` — topic checklist

- `Basics/method.md` — topic checklist

- `Basics/pojo_enum.md` — topic checklist

- `Basics/storing_decimal.md` — topic checklist

- `Basics/variables1.md` — topic checklist

- `Basics/variables2.md` — topic checklist

- `CN/cn.md` — excluded (outside scope or README)

- `CNInterview.md` — excluded (outside scope or README)

- `Collections/collection1.md` — topic checklist

- `Collections/collection2.md` — topic checklist

- `Collections/collection3.md` — topic checklist

- `Collections/collection4.md` — topic checklist

- `Collections/collection5.md` — topic checklist

- `Collections/collection6.md` — topic checklist

- `ConcurrencyInterview.md` — detailed answer bank

- `DBMSInterview.md` — excluded (outside scope or README)

- `FileHandling.md` — topic checklist

- `Multithreading/ForkJoinPool.md` — topic checklist

- `Multithreading/FutureCallable.md` — topic checklist

- `Multithreading/LockFreeConcurrency.md` — topic checklist

- `Multithreading/LockNCondition.md` — topic checklist

- `Multithreading/ProcessNThread.md` — topic checklist

- `Multithreading/ScheduledThreadPoolExecutor.md` — topic checklist

- `Multithreading/SequencedCollection.md` — topic checklist

- `Multithreading/ThreadJoining.md` — topic checklist

- `Multithreading/ThreadLifecycle.md` — topic checklist

- `Multithreading/ThreadLocalVirtualThread.md` — topic checklist

- `Multithreading/ThreadPools.md` — topic checklist

- `Multithreading/lombok.md` — topic checklist

- `OOP/intro.md` — topic checklist

- `OOP/polymorphic_ref.md` — topic checklist

- `OSInterview.md` — excluded (outside scope or README)

- `README.md` — excluded (outside scope or README)

- `Reflection.md` — topic checklist

- `Servlets/SessionManagement.md` — topic checklist

- `cpp/stl.md` — excluded (outside scope or README)

- `java8/streams/functional_interface.md` — topic checklist

- `java8/streams/streams.md` — topic checklist

- `jdbc/jdbc.md` — topic checklist

- `oopInterview.md` — detailed answer bank

- `xml.md` — topic checklist

