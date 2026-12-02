# C# Academic Projects – Second Year

A collection of C# programming projects and practical exercises completed during my second year of Computer Science studies at Emeris.

This repository documents my development and understanding of C# programming, object-oriented programming, ASP.NET development, Windows Forms applications, memory management and fundamental programming concepts.

Each project is maintained in its own Git branch, allowing individual exercises and applications to be explored separately.

## Technologies & Tools

- **Language:** C#
- **Framework:** .NET
- **Web Development:** ASP.NET Core, ASP.NET MVC
- **API Development:** ASP.NET Core Web API
- **Desktop Development:** Windows Forms
- **Database Technology:** Entity Framework Core
- **Development Environment:** Visual Studio
- **Version Control:** Git and GitHub

## Repository Structure

The repository contains projects covering the following areas:

1. ASP.NET Web Development
2. Desktop Application Development
3. Object-Oriented Programming
4. Memory Management and Resource Handling
5. Methods, Arrays and Programming Fundamentals

---

## 1. Web Development – ASP.NET

Projects exploring ASP.NET Core, MVC architecture, REST API development and the separation of application responsibilities.

### ASPExample01
A minimal ASP.NET application demonstrating HTTP routing and dynamic HTML responses.

**Features:**
- Implements a basic application route.
- Displays live process information.
- Retrieves process details such as process name, ID, start time, memory usage and CPU time.

**Concepts:** ASP.NET routing, HTTP responses and process information.

### BookMVC
An introductory ASP.NET MVC project demonstrating the basic structure of an MVC application.

**Features:**
- BookController implementation.
- MVC views and shared layout.
- Basic Index view.

**Concepts:** Model-View-Controller architecture, controllers and views.

### BookSolution
A multi-project solution demonstrating separation of concerns through an API, shared class library and MVC front end.

The solution consists of three components:

**BookAPI**
- REST API implementation.
- GET endpoint for retrieving all books.
- GET endpoint for retrieving an individual book by ID.
- Uses a singleton BookService for book-related operations.

**BookLibrary**
- Shared class library.
- Book model containing Id, Title, Author and Year.
- Entity Framework Core BookContext.
- Seed data containing:
  - Clean Code
  - The Pragmatic Programmer
  - Refactoring

**BookMVC**
- MVC front-end application.
- Index and Details views.
- Provides the presentation layer for the book application.

**Concepts:** ASP.NET Core Web API, RESTful endpoints, MVC architecture, Entity Framework Core, dependency separation and multi-project solutions.

---

## 2. Desktop Application Development

### MarkCaptureSystem

A Windows Forms application designed to capture and calculate student marks.

**Features:**
- Accepts a student's name and two test marks.
- Validates user input.
- Calculates the final mark using the average of the two tests.
- Writes student results to a `marks.txt` file.
- Uses a dedicated Student class to manage student information.

**Concepts:** Windows Forms, event-driven programming, input validation, classes, calculations and file handling.

---

## 3. Object-Oriented Programming (OOP)

Projects exploring object-oriented programming principles, including classes, encapsulation, inheritance, constructors and operator overloading.

### Employee
A console application that captures and manages employee information.

**Features:**
- Uses an Employee class.
- Captures information for an array of employees.
- Implements input validation, including capitalisation requirements for names.

**Concepts:** Classes, objects, encapsulation, arrays and input validation.

### InheriteEmployee
Demonstrates inheritance through a Programmer class extending an Employee class.

**Features:**
- Programmer inherits from Employee.
- Introduces additional properties for hours worked and hourly rate.
- Uses constructor chaining.
- Overrides `ToString()` for object representation.

**Concepts:** Inheritance, constructors, constructor chaining and method overriding.

### LU2_Theme1_Q1
Demonstrates inheritance through a TextBook class extending a Book class.

**Features:**
- Reuses properties and functionality from the Book class.
- Introduces an additional grade-level property.

**Concepts:** Inheritance, class extension and code reuse.

### LU2_Theme1_Q2
An exercise exploring inheritance through a Cube class extending a Square class.

**Status:** Incomplete.

**Concepts:** Inheritance, constructors and geometric calculations.

### PROG6212_IceTask1
A banking-related console application demonstrating operator overloading and extension methods.

**Features:**
- Implements a BankAccount class.
- Overloads the `+`, `>` and `<` operators.
- Implements extension methods for BankAccount arrays:
  - `TotalBalance`
  - `Richest`

**Concepts:** Operator overloading, extension methods, arrays and object-oriented programming.

---

## 4. Memory Management & Resource Handling

Projects exploring memory management, garbage collection, finalizers and deterministic resource disposal in C#.

### Excercise1
Demonstrates the use of a finalizer through a Person class.

**Concepts:** Destructors, finalizers and garbage collection.

### Exercise2
Implements a SimpleRescource class using the IDisposable interface.

**Features:**
- Implements resource disposal.
- Includes protection against using an object after disposal.

**Concepts:** IDisposable, resource management and object lifecycle.

### LU1LO1&2_Q1
Demonstrates finalization through a TempFileTracker class.

**Features:**
- Implements a finalizer.
- Uses `GC.Collect()` to initiate garbage collection.
- Uses `GC.WaitForPendingFinalizers()` to wait for finalization.

**Concepts:** Garbage collection, finalizers and object lifecycle.

### LU1LO1&2_Q2
Implements a TextFileReader class that wraps a StreamReader.

**Features:**
- Implements IDisposable.
- Provides a ReadAll method.
- Provides a ReadLine method.

**Concepts:** File handling, StreamReader, IDisposable and resource management.

### LU1LO1&2_Q3
Introduces a LogWriter class designed to wrap a StreamWriter and implement IDisposable.

**Status:** Incomplete. The constructor and writeLog method are currently stubs.

**Concepts:** StreamWriter, file handling and resource disposal.

---

## 5. Methods, Arrays & Programming Fundamentals

A collection of introductory exercises covering methods, input validation, conditional logic, mathematical calculations and arrays.

| Project | Description |
|---|---|
| FIrstApp | Basic console application demonstrating addition of two numbers. |
| Methods02 | Initial methods project template. |
| LU1_Theme2_Q1 | Number input validation, including a special case for 999. |
| LU1_Theme2_Q3 | Implementation of an addition method accepting two integers. |
| LU1_Theme2_Q4 | Celsius-to-Fahrenheit temperature conversion. |
| LU1_Theme2_Q5 | Even and odd number identification. |
| LU1_Theme2_Q6 | Exercise intended to identify the largest of three numbers. |
| LU1_Theme2_Q8 | Array operations calculating the average, highest and lowest values. |
| LU1_Theme2_Q9 | Calculates the sum, product and average of two numbers using separate methods. |
| LU1_Theme2_Question10 | Initial console application template. |

---

## Learning Objectives

Through these projects, I have had the opportunity to develop and practise the following skills:

- Applying object-oriented programming principles in C#.
- Understanding inheritance, encapsulation and polymorphism-related concepts.
- Developing web applications using ASP.NET Core and MVC.
- Building REST APIs and working with multi-project solutions.
- Working with Entity Framework Core and database-related concepts.
- Developing desktop applications using Windows Forms.
- Handling files and managing application resources.
- Understanding garbage collection, finalizers and IDisposable.
- Implementing methods, arrays, conditional logic and input validation.
- Using Git and GitHub to manage and organise development projects.

## Repository Notes

- Each project is maintained in a separate Git branch.
- Some projects are completed exercises, while others are works in progress.
- Incomplete projects are identified accordingly.
- The repository reflects my academic development and practical learning throughout my second year of Computer Science studies.

## Author

**Jared Watson**

Computer Science Student – Application Development

GitHub: [Watson-Jared](https://github.com/Watson-Jared)

LinkedIn: [Jared Watson](https://www.linkedin.com/in/jared-watson-704426317/)
