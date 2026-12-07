---
name: writing-object-oriented-code
description: Instructions for object-oriented design principles including composition, inheritance, and SOLID boundaries; use when designing or refactoring classes, interfaces, and object hierarchies. Do not use for module or package layout (use architecting-software instead) or statement-level formatting and naming (use writing-code instead).
---

# Writing Object-Oriented Code

Instructions for designing and structuring object-oriented code. Use this skill when designing, implementing, or refactoring classes, interfaces, and object hierarchies.

- **Prefer composition over redeclaration:** Build complex components by composing simple, focused, and reusable parts rather than redeclaring behavior.
- **Apply inheritance for shared behavior:** Inherit from a shared parent class when state or behavior is widely shared across entities instead of redeclaring the same fields.
  - Examples:
    ```py
    # Anti-pattern: adding a position field to all entity classes with an interface
    # instead of having them inherit a shared parent class
    class Positionable(Protocol):
        position: Position

    class Player:
        def __init__(self, position: Position) -> None:
            self.position = position

    class Enemy:
        def __init__(self, position: Position) -> None:
            self.position = position
    ```
    ```py
    # Correct: share widely used state through Entity parent
    class Entity:
        def __init__(self, position: Position) -> None:
            self.position = position

    class Player(Entity):
        pass

    class Enemy(Entity):
        pass
    ```
- **Adhere to Law of Demeter (LOD):** Restrict component interactions strictly to immediate dependencies rather than chaining calls across collaborators.
  - Example:
    ```py
    # Violation
    city = order.get_customer().get_address().get_city()
    ```
- **Follow Single Responsibility Principle (SRP):** Restrict reasons for a class or interface to change to a single actor, role, or stakeholder group.
- **Adhere to Interface Segregation Principle (ISP):** Split broad interfaces into focused ones so clients never depend on methods they do not use.
- **Adhere to Dependency Inversion Principle (DIP):** Depend on abstractions rather than concrete low-level modules across all architecture tiers.
