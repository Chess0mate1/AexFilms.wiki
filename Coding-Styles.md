## Table of contents

## **Order of Elements in a Type**

In class, struct, or interface:

1. `Const`
2. `Field`
3. `Constructor`
4. `*Finalize(~destructor)` - Unmanaged code
5. `Delegate`
6. `Event`
7. `Enum`
8. `Properties`
9. `Indexers`
10. `Methods`
11. `Types`

2. **Accessibility Modifiers**
   - `Public` - Full access
   - `Internal` - Within the assembly
   - `Protected Internal` - Within the assembly and derived from any assembly
   - `Protected` - Derived from any assembly
   - `Private Protected` - Derived classes only in the same assembly
   - `Private` - Only within the class

3. `Static`
4. `Non-static`

5. `Readonly`
6. `Non-readonly`

## **Logic**
Minimize the usage of conditional statements (`if`, `while`, `for`, and `switch`) by moving them into input data or helper methods.

## **Initialization**
Prefer xUnit's constructor (`Setup` for NUnit) over helper methods.

## **Private Methods**
Test private methods through public methods.

## **Git Conventions**
### **Branches**
- `master`
- `develop`

### **Tags**
- `Feature`
- `Revert`
- `Docs`
- `Refactoring`
- `Test`
- `Style`
- `Fix`

### **Examples**
- `#123-feature-add_new_location_support/#123 add initialize data`
- `#452-fix-wrong_email/#452 add validation rule`

### **Merging**
Perform merging into the `develop` branch.

## **Initialization Conventions in Types**
### **Record (Properties)**
- Manually initialize immutable data.
### **Record (Primary Constructor)**
- Compiler initializes data.
### **Class (Properties)**
- Manually initialize mutable data.
### **Class (Primary Constructor)**
- IoC (ViewModel, Service, Repository) where there is no logic and many parameters become fields.
- XAML code-behind (App, Shell, Page, View) where mandatory logic is in the constructor.
