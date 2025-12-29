# Change Log

All notable changes to the "holon-lang" extension will be documented in this file.

## [0.1.0] - 2025-12-29

### Added
- **Initial Release**: Launched the Holon Language Support extension.
- **Syntax Highlighting**:
    - Support for **Symbol Mode** operators (`+`, `^`, `<-`, `->`).
    - Support for **Verbose Mode** keywords (`CONTAINS`, `BELONGS TO`, `NEEDS`, `TRIGGERS`).
    - Highlighting for Values: Strings (single/double), Numbers, Units (e.g., `50ms`, `10%`), Booleans, and Properties (`Key: Value`).
    - Support for unquoted path strings (e.g., `/api/v1/charge`).
- **Snippets**:
    - `sub`: Creates a new Subject block with all relationship types.
    - `+`, `^`, `<`, `>`: Quick insertion of specific operators.
    - `:`: Quick insertion of Key-Value properties.
- **Language Configuration**:
    - Indentation-based code folding.
    - Auto-closing pairs for brackets `[]`, parentheses `()`, and quotes `""`, `''`.
    - Comment toggling support using `#`.
    - Smart indentation rules on Enter.