# AexFilms Project Documentation

1. [**Diagram Snapshot**](#diagram-snapshot)
2. [**MVVM Architecture**](#mvvm-architecture)
   - [**AexFilms.View**](#aexfilmsview)
   - [**AexFilms.ViewModel**](#aexfilmsviewmodel)
   - [**AexFilms.Data**](#aexfilmsdata)
   - [**AexFilms.Core**](#aexfilmscore)
   - [**AexFilms.UnitTesting**](#aexfilmsunittesting)

## **Diagram Snapshot**

<img src="https://github.com/Chess0mate1/AexFilms/assets/48524943/390b6142-2863-4bd9-bd72-77da99c03323" 
     alt="aexfilms_v1.0.0-alpha" 
     width="500">

## **MVVM Architecture**

### **AexFilms.View**

- ``MauiProgram``: Contains service setup for view models, handles errors occurring before application load.
- ``App.xaml``: Includes resource dictionaries.
- ``App.xaml.cs``: Intended for licensing, handler initialization, and initial page selection.
- ``AppShell.xaml``: Configures the appearance of the shell for all pages.
- ``AppShell.xaml.cs``: Sets up routes between pages.
- ``Pages``: Markup with elements and bindings, views, and code-behind binding to view models.
- ``Views``: Segregated markup modules corresponding to view models.
- ``Converters``: Facilitate view model operations.
- ``Maui Services``: Internal services for tasks before displaying the user interface.
- ``Platforms``: Contains platform-specific code, including appearance configuration and build optimization.
- ``Resources``: Additional styles besides default resources.

### **AexFilms.ViewModel**

- ``View Models``: Used for validation, message exchange, and making requests to AexFilms.DataAccess.
- ``Messages``: Store transmitted data, exist for updated and deleted filters.
- ``Filters``: Contain data for display, storing values, and resetting them.

### **AexFilms.Data**

- ``Entities (Models)``: Represent data templates for storage.
- ``Factories``: For conveyor creation of new instances (DbContext) and optimization of the same (Entities).
- ``Repositories**: Abstract from a specific type of storage, and separate responsibilities (one query = one repository).
- ``Filters``: For convenient transfer of complex data in a query.
- ``Contexts``: Contains implementations for specific databases.
- ``Resolvers``: Resolve necessary types with configuration consideration, e.g., for the context.
- ``AppSettings Sections``: Represent data from appsettings.json.
- ``Resources``: Contain data needed for runtime loading.

### **AexFilms.Core**

- ``Constants for Error Messages``: For users and loggers.

### **AexFilms.UnitTesting**

- **Tests all projects with stress on full logic.**

---

This is an overview of the main components and structure of the AexFilms project. Detailed information about functionality, used technologies, etc., can be found in the source code and project documentation.
