# Element Order in Type

According to the answer: [Stack Overflow](https://stackoverflow.com/a/310967)

# Testing Conventions

According to the answer: [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

# Git Conventions

## Branches

- `master`
- `develop`

## Tags

- `feature`
- `revert`
- `docs`
- `refactoring`
- `test`
- `style`
- `fix`

## Examples

- `#123-feature-add_new_location_support`: Add initialize data.
- `#452-fix-wrong_email`: Add validation rule.

Merge into `develop`.

# Type Initialization Conventions

## Record (Properties)

Immutable data initialized manually.

## Record (Primary Constructor)

Initialized by the compiler.

## Class (Properties)

Mutable data initialized manually.

### Class (Primary Constructor)

IOC (ViewModel, Service, Repository), where there is no logic and often many parameters become fields.

### Class (Regular Constructor)

XAML code-behind (App, Shell, Page, View), where mandatory logic is in the constructor.

---

This is an overview of the main components and structure of the AexFilms project. Detailed information about functionality, used technologies, etc., can be found in the source code and project documentation.