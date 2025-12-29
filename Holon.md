# Holon Specification

> **Core Principle:** Indentation defines scope. Operators define relationship.

## 1. Syntax Rules

*   **Structure:** Line-based hierarchy.
*   **Delimiter:** Indentation (Tab or Spaces, consistent per block).
*   **Format:** `[Subject]` followed by indented `[Operator] [Object]`.
*   **Equivalence:** Keywords and Symbols are functionally identical.

## 2. Operators

| Keyword | Symbol | Direction | Semantic Function |
| :--- | :---: | :---: | :--- |
| **CONTAINS** | `+` | 👇 | **Composition.** The Subject is made of these parts. |
| **BELONGS TO** | `^` | 👆 | **Aggregation.** The Subject is part of this group. |
| **NEEDS** | `<-` | 👈 | **Dependency.** Pre-condition required for Subject to exist/act. |
| **TRIGGERS** | `->` | 👉 | **Consequence.** Post-condition caused by Subject. |

## 3. Logic & Scope

*   **Scope:** An operator applies to the immediate parent (the line directly above with one less indentation level).
*   **Chaining:** Objects can become Subjects by adding a new indentation level below them.
*   **Mixing:** All four operators can coexist under a single Subject.

## 4. Reference Implementation

### Verbose Mode
```hln
CAR ENGINE
    CONTAINS
        Pistons
        Spark Plugs
    BELONGS TO
        Powertrain
    NEEDS
        Fuel
        Ignition Signal
    TRIGGERS
        Rotation
        Exhaust Fumes
            TRIGGERS
                Pollution
```

### Symbol Mode
```hln
CAR ENGINE
    + Pistons
    + Spark Plugs
    ^ Powertrain
    <- Fuel
    <- Ignition Signal
    -> Rotation
    -> Exhaust Fumes
        -> Pollution
```