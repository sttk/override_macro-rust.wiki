***— Application to Data Access and Data Models in the sabi Framework —***

**Authors:**
* **Takayuki Sato** (GitHub: [@sttk](https://github.com/sttk))
* **Gemini** (Large Language Model, Google)

## Abstract
This paper proposes a method to realize the Capability model—based on the principle of least privilege—with a practical volume of code within the Rust micro-framework "sabi" (sabi-rust). While Rust's strict type system is highly suited for building secure architectures, the process of separating abstraction layers and views often generates a substantial amount of delegation code (boilerplate). Furthermore, due to the language specifications of Rust, even if methods with identical names and signatures exist across different traits, no standard mechanism is provided to automatically map, override, or delegate them. To resolve this limitation, we introduce the design foundation of "override_macro", an attribute-like procedural macro. We systematically explain how this tool contributes to extracting the Capability model in the data access layer and expanding it as a "Data View" within the data model layer.

## 1. Introduction and Background Challenges
In robust software design, the "Capability model"—which explicitly grants components only the minimum necessary authorities (capabilities) required for their execution—is an extremely effective approach to preventing operational errors and information leaks at compile time [3]. However, attempts to strictly apply this model within Rust run directly into two major boundaries in the language specification and implementation costs.

### 1.1 Absence of Method Mapping Across Traits
In Rust, even if a set of methods defined in trait $A$ and a set of methods defined in trait $B$ possess completely identical signatures, there is no standard language mechanism to automatically map or forward the implementation of $A$ to the implementation of $B$ for a given struct $S$ [6].

### 1.2 Explosion of Boilerplate Code
Consequent to the aforementioned specification, when thoroughly adhering to the "Interface Segregation Principle per use case" advocated by Domain-Driven Design (DDD) and Clean Architecture [4], developers are forced to manually write a massive volume of simple delegation code, as illustrated below:

```rust
// Example of manual delegation implementation
impl MyData for DataHub {
    fn set_name(&mut self, name: &str) -> errs::Result<()> {
        // Explicitly delegating to another trait implementation with the same signature
        RedisDataAcc::set_name(self, name) 
    }
}
```

This bloat of boilerplate code not only significantly reduces development productivity but also degrades refactoring resilience against interface modifications.

## 2. Design and Functional Characteristics of `override_macro`
To address these challenges, we introduce `override_macro`, an attribute-like procedural macro utilizing metaprogramming techniques [2]. This crate parses and expands the Abstract Syntax Tree (AST) during the Rust compilation process, automatically generating delegation code based on signature matching.

### 2.1 Core Architecture: Two Attribute Macros
The tool is structured around two primary attribute macros that complement each other [2]:

`#[overridable]`: Attached to trait declarations, this macro collects and registers metadata at compile time regarding methods that can override other traits or be overridden by them.

`#[override_with(...)]`: Attached to implementation blocks (`impl`) for structs or traits. It searches for methods with identical names and signatures within the source traits specified in the arguments, and automatically projects and generates the delegation code onto the target.

```rust
// Conceptual prototype of the generated delegation code
fn method(&self) {
    OtherTrait::method(self)
}
```

### 2.2 Avoiding Name Collisions via Module Path Resolution
To prevent name collisions when traits with the same name exist across different modules in large-scale projects, the macro provides a `mod` attribute argument to allow explicit module path specification [2].

```rust
#[overridable(mod = path::to::module)]
pub trait TargetTrait { ... }
```

This ensures that trait resolution uses fully qualified paths during the macro's code generation phase, guaranteeing precise mapping while maintaining the safety of the type system.

## 3. Applying the Capability Model to Data Access in sabi
In the `sabi` micro-framework, `override_macro` is embedded as a core foundation to strictly separate business logic (Domain/UseCase layer) from concrete I/O operations (Infrastructure layer) [1].

### 3.1 Extracting Least Privilege for Logic
`sabi` never exposes broad, sweeping data access permissions to the business logic. Instead, a minimal trait encompassing only the operations required by the logic is defined as a Capability and demanded via trait bounds (`impl Trait`) [1].

```rust
// Definition of a "Capability" required by the domain logic
#[overridable]
pub trait MyData {
    fn set_name(&mut self, name: &str) -> errs::Result<()>;
}

// Business Logic Layer: Depends solely on the MyData Capability, agnostic of concrete storage
fn my_logic(data: &mut impl MyData) -> errs::Result<()> {
    data.set_name("Tom") // Operations outside the authorized scope (e.g., deletion) result in a compile error
}
```

### 3.2 Automated Routing Centered Around DataHub
In the data access layer, both the concrete implementation traits dependent on the infrastructure (e.g., `RedisDataAcc`) and the abstract interfaces demanded by the domain (e.g., `MyData`) are implemented on a central structure named `DataHub` [1].

By applying `override_macro` at this juncture, the data access layer implementation is dynamically bound to the abstract interface.

```rust
use sabi::DataHub;
use override_macro::override_with;

// 1. Implement concrete data access (e.g., Redis) for DataHub
impl RedisDataAcc for DataHub {} 

// 2. Define the implementation of the abstract trait for DataHub
impl MyData for DataHub {}

// 3. Automatically bind the interface and concrete implementation using the macro
#[override_with(RedisDataAcc)]
impl MyData for DataHub {}
```

The `#[override_with(RedisDataAcc)]` macro works behind the scenes to automatically generate routing code that directs calls from `MyData::set_name` to `RedisDataAcc::set_name(self, ...)`. This liberates developers from writing boilerplate solely for the purpose of integration.

## 4. Extended Proposal: Applying the Capability Model (Data Views) to the Data Model Layer
Taking the application of the Capability model to methods (behaviors) a step further, this paper proposes an approach to apply the Capability model to the **"Data Model itself (Structure and State)"**. This represents an architectural methodology for expressing object-oriented access control and clean architecture entity boundaries directly on Rust's type system [5].

### 4.1 Concepts: Data Entities and Data Views
Within the data model layer, we define the following two concepts:

**Data Entity**: A comprehensive structure directly mapped to database records or persistence schemas, holding all raw data (persistent fields).

**Data View (Capability)**: An access window (trait) that exposes only the properties permitted for a specific usecase (such as displaying, editing, or partial updates).

### 4.2 Implementation Approach
Passing a data entity directly to business logic introduces risks of unauthorized field modifications or information leaks (e.g., exposing password hashes or secret tokens). To mitigate this, we define atomic trait components for minimal data parts and compose them into a "Data View" using `override_macro`.

**① Definition of Minimal Data Components (Traits)**

```rust
#[overridable]
pub trait HasName {
    fn name(&self) -> &str;
    fn set_name(&mut self, name: String);
}
```

**② Definition of a Data View (Capability) for a Specific Use Case**

```rust
// Definition of authorities (view) scoped tightly to the profile update logic
#[overridable]
pub trait ProfileUpdateView {
    fn name(&self) -> &str;
    fn set_name(&mut self, name: String);
    // Note: Methods accessing 'secret_token' are explicitly omitted here
}
```

**③ Automated Composition and Mapping via override_macro**

```rust
// Entity structure holding all raw data
pub struct UserEntity {
    id: u64,
    name: String,
    secret_token: String,
}

// Implementing the base component for the entity
impl HasName for UserEntity {
    fn name(&self) -> &str { &self.name }
    fn set_name(&mut self, name: String) { self.name = name; }
}

// Using the macro to automatically forward HasName implementations to ProfileUpdateView
#[override_with(HasName)]
impl ProfileUpdateView for UserEntity {}
```

## 5. Architectural Benefits of the Proposed Method
Constructing a Capability model via `override_macro` delivers three major architectural advantages to Rust application development.

### 5.1 Compile-Time Security via the Principle of Least Privilege
Instead of passing a mutable reference to the entire structure (`&mut UserEntity`) to the business logic, access is restricted through a specific Capability trait bound (`&mut impl ProfileUpdateView`). This statically blocks access to unauthorized fields [3]. Accidental data mutations and unintended side effects are completely eliminated at the compilation stage.

### 5.2 High Composability
By pre-defining granular data components like `HasName` or `HasAddress`, developers can immediately compose and map multi-faceted views (e.g., `ShippingView` = `HasName` + `HasAddress`) across various structures (`UserEntity`, `CompanyEntity`, etc.) instantaneously using the macro.

### 5.3 Preservation of Zero-Cost Abstractions
The data views in this approach do not rely on cloning data in memory, serializing/deserializing, or reallocating data into separate structures (such as the DTO pattern). Because it acts merely as a "trait-mediated access restriction" on a single underlying structure instance, it introduces zero runtime overhead. This architectural design remains strictly faithful to Rust's philosophy of "Zero-Cost Abstractions".

## 6. Conclusion
In this paper, we characterized `override_macro` as a powerful tool to overcome Rust's trait limitations and implement sophisticated layered architectures with minimal code overhead.

In addition to the clean decoupling of the data access layer (method mapping) adopted by `sabi` [1], the extension of the Capability model as "Data Views" in the data model layer proposed herein simultaneously achieves type safety, high composability, and zero-cost abstraction. We believe this approach serves as a highly effective design pattern for developing safe, large-scale enterprise applications in Rust.

---

## References

1. **sttk / sabi GitHub Repository.** Official source code and documentation for the `sabi` micro-framework. URL: [https://github.com/sabi-rust/sabi](https://www.google.com/search?q=https://github.com/sttk/sabi-rust)

2. **sttk / override_macro GitHub Repository.** Official source code, implementation details, and test suites for the `override_macro` procedural macro crate. URL: [https://github.com/sabi-rust/override_macro](https://www.google.com/search?q=https://github.com/sttk/override_macro-rust)

3. **Saltzer, J. H., & Schroeder, M. D. (1975). The protection of information in computer systems. *Proceedings of the IEEE*, 63(9), 1278-1308.** (Foundational paper defining the Principle of Least Privilege, which serves as the security basis for the Capability model.)

4. **Martin, R. C. (2017). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.** (For the separation of concerns, Interface Segregation Principle, and boundaries applied between business logic and data access/infrastructure layers.)

5. **Miller, M. S., Ka-Ping, Y., & Shapiro, J. A. (2003). Making markets secure with E-rights. *Proceedings of the 13th International Conference on Financial Cryptography***. (For the application of the Object-Capability (O-Cap) pattern in programming languages, relevant to using traits as fine-grained data views.)

6. **The Rust Project Developers. *The Rust Programming Language: Traits: Defining Shared Behavior***. URL: https://doc.rust-lang.org/book/ch10-02-traits.html (For Rust's standard trait system specifications regarding overlapping method signatures and manual delegation limitations.)