## Element Order in Type

According to the answer: [Stack Overflow](https://stackoverflow.com/a/310967)

## Testing Conventions

According to the answer: [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

## Git Conventions

### Branches

- `master`
- `develop`

### Tags

- `feature`
- `revert`
- `docs`
- `refactoring`
- `test`
- `style`
- `fix`

### Examples

- `#123-feature-add_new_location_support`: Add initialize data.
- `#452-fix-wrong_email`: Add validation rule.

Merge into `develop`.

## Type Initialization Conventions

### Record (immutable data)

- `Properties`: initialized manually.

- `Primary Constructor`: initialized by the compiler.


### Class (mutable data)

- `Properties`: initialized manually.

- `Primary Constructor`: IOC (ViewModel, Service, Repository), where there is no logic and often many parameters become fields.

- `Primary Constructor`: XAML code-behind (App, Shell, Page, View), where mandatory logic is in the constructor

---

This is an overview of the coding styles. Examples of using styles can be found in this [project](https://github.com/Chess0mate1/AexFilms)