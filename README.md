# Modular Monolith Quiz & Assignment

This project demonstrates the principles of a modular monolith architecture using Spring Modulith. 


## Coding Scenario Refactoring

**Original Problem:**
The `InventoryService` in the `inventory` module was directly injecting and using `OrderValidator` from the `orders.internal` package. Because `internal` is a non-exposed sub-package by default in Spring Modulith, this caused a modularity verification failure (module `inventory` was accessing encapsulated internal code of module `orders`).

**Refactored Solution:**
1. Kept `OrderValidator` in `com.bookstore.orders.internal` and preserved its internal logic.
2. Created a public `OrderService` inside the root of the `orders` module (`com.bookstore.orders`).
3. `OrderService` delegates to `OrderValidator`. In a real-world scenario, the `OrderService` would be the primary boundary interface for the `orders` module.
4. Refactored `InventoryService` in the `inventory` module to inject and use the publicly accessible `OrderService` instead of the internal `OrderValidator`.

This ensures that:
- `orders.internal` remains completely hidden and encapsulated.
- The `modules.verify()` test passes successfully, as inter-module communication is explicitly defined through public module interfaces.

## Running Tests

To verify the modular structure, execute:

```bash
mvn test
```

This runs `ModularityTests.java` and executes Spring Modulith's bytecode analysis to verify that module boundaries are respected.
