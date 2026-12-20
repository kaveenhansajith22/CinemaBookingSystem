<div align="center">

# 🎬 Cinema Theater Management System

### A Java-based cinema ticket booking application built using Object-Oriented Programming principles.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/Object_Oriented_Programming-007ACC?style=for-the-badge)
![Application](https://img.shields.io/badge/Application-Console_Based-6C63FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

[Overview](#overview) •
[Features](#features) •
[Architecture](#system-architecture) •
[Getting Started](#getting-started) •
[Demo](#application-demo) •
[Contributors](#contributors)

</div>

---

## Overview

The Cinema Theater Management System is a console-based Java application
designed to manage movie information, ticket bookings, seat availability
and ticket pricing.

The application demonstrates the practical implementation of
Object-Oriented Programming (OOP) principles through a real-world
cinema booking scenario.

It supports multiple ticket categories with different pricing
strategies while maintaining a modular and reusable code structure.

This project was developed as a collaborative academic project for
the Java Object-Oriented Programming module at the National Institute
of Business Management (NIBM).

---

## Problem Statement

Cinema ticket booking systems need to handle several business
requirements, including different ticket prices, limited seating
capacity and customer booking information.

The key challenges addressed by this project include:

- Managing multiple movies and their information.
- Handling different ticket pricing rules.
- Preventing bookings that exceed available seating capacity.
- Validating customer information and booking quantities.
- Calculating ticket prices and total booking costs.
- Maintaining a clean and extensible code structure.

The application addresses these challenges using Java classes,
inheritance, encapsulation and runtime polymorphism.

---

## Features

| Feature | Description |
|---------|-------------|
| Movie Management | Stores and displays movie information |
| Ticket Booking | Allows customers to book multiple tickets |
| Dynamic Pricing | Calculates prices based on ticket categories |
| Student Discounts | Automatically applies a 20% discount |
| Premium Tickets | Adds an additional Rs. 500 per ticket |
| Seat Management | Updates available seats after successful bookings |
| Booking Validation | Rejects invalid seat quantities and unavailable bookings |
| Customer Validation | Prevents empty customer names |
| Booking Confirmation | Displays booking details and total cost |
| Menu Navigation | Provides a menu-driven console interface |

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Java | Core application development |
| Java Collections Framework | Managing movie objects using ArrayList |
| Java Scanner | Handling console-based user input |
| Object-Oriented Programming | Application design and implementation |
| Git | Version control |
| GitHub | Source code hosting and collaboration |

---

## System Architecture

The application follows a class-based object-oriented design.
Each class has a specific responsibility within the booking process.

```mermaid
flowchart TD
    A[Cinema Theater Management System]
    B[Movie]
    C[Ticket]
    D[Standard Ticket]
    E[Student Ticket]
    F[Premium Ticket]

    A -->|Manages| B
    A -->|Creates and uses| C
    C --> D
    C --> E
    C --> F

    D --> G[Base Price]
    E --> H[20% Discount]
    F --> I[Rs. 500 Additional Charge]
```

### Class Responsibilities

| Class | Responsibility |
|-------|----------------|
| `CinemaTheaterManagementSystem` | Controls the application flow, menu and booking process |
| `Movie` | Manages movie information, ticket prices and available seats |
| `Ticket` | Provides common ticket properties and pricing methods |
| `StandardTicket` | Calculates the standard ticket price |
| `StudentTicket` | Calculates the discounted student ticket price |
| `PremiumTicket` | Calculates the premium ticket price |

---

## UML Class Diagram

```mermaid
classDiagram
    class CinemaTheaterManagementSystem {
        ~Scanner input
        ~ArrayList~Movie~ movies
        +main(String[] args) void
    }

    class Movie {
        -int movieId
        -String movieName
        -double duration
        -double ticketPrice
        -int availableSeats

        +Movie(int movID, String movName, double dr, double tickPrice, int avSeats)
        +getMovieId() int
        +getMovieName() String
        +getDuration() double
        +getTicketPrice() double
        +getAvailableSeats() int
        +setTicketPrice(double tickPrice) void
        +reduceSeats(int count) boolean
        +displayMovieDetails() void
    }

    class Ticket {
        -String customerName
        -String movieName
        -double basePrice

        +Ticket(String Tname, String movName, double bPrice)
        +getCustomerName() String
        +getMovieName() String
        +getBasePrice() double
        +calculatePrice() double
        +calculateTotalPrice(int seatCount) double
        +displayTicket(int seatCount) void
    }

    class StandardTicket {
        +calculatePrice() double
    }

    class StudentTicket {
        +calculatePrice() double
    }

    class PremiumTicket {
        +calculatePrice() double
    }

    CinemaTheaterManagementSystem --> Movie : manages
    CinemaTheaterManagementSystem --> Ticket : uses

    Ticket <|-- StandardTicket
    Ticket <|-- StudentTicket
    Ticket <|-- PremiumTicket
```

---

## Object-Oriented Programming Concepts

### 1. Encapsulation

Encapsulation is implemented by declaring instance variables as
private and providing controlled access through public methods.

The `Movie` class protects movie information and seat availability
from direct external modification.

```java
private int movieId;
private String movieName;
private double duration;
private double ticketPrice;
private int availableSeats;

public int getAvailableSeats() {
    return availableSeats;
}
```

The application also validates ticket prices before allowing updates.

```java
public void setTicketPrice(double tickPrice) {
    if (tickPrice >= 0) {
        ticketPrice = tickPrice;
    } else {
        System.out.println("Invalid amount!");
    }
}
```

**Benefits**

- Protects internal object data.
- Provides controlled access to properties.
- Supports validation before modifying data.
- Improves maintainability.

### 2. Inheritance

The `Ticket` class provides common properties and methods shared by
all ticket categories.

The following subclasses inherit from the parent class:

- `StandardTicket`
- `StudentTicket`
- `PremiumTicket`

```java
public class StudentTicket extends Ticket {

    public StudentTicket(String Tname,
                         String movName,
                         double bPrice) {

        super(Tname, movName, bPrice);
    }
}
```

Inheritance allows each ticket category to reuse common ticket
functionality while implementing its own pricing behaviour.

### 3. Polymorphism

Runtime polymorphism is implemented through method overriding.

Each ticket subclass provides its own implementation of the
`calculatePrice()` method.

#### Standard Ticket

```java
@Override
public double calculatePrice() {
    return getBasePrice();
}
```

#### Student Ticket

```java
@Override
public double calculatePrice() {
    return getBasePrice() * 0.80;
}
```

#### Premium Ticket

```java
@Override
public double calculatePrice() {
    return getBasePrice() + 500;
}
```

A parent class reference can represent any of these ticket types.

```java
Ticket selectedTicket;

selectedTicket = new StudentTicket(
    "Kaveen",
    "Inception",
    1000
);

System.out.println(selectedTicket.calculatePrice());
```

**Output**

```text
800.0
```

Java determines which implementation of `calculatePrice()` to
execute at runtime based on the actual object type.

### 4. Abstraction

The application demonstrates abstraction by exposing simple
operations while keeping their implementation details inside
individual classes.

For example, the booking process can request a seat reduction
through a single method call.

```java
boolean seatsAvailable =
    selectedMovie.reduceSeats(seatCount);
```

The calling code does not need to manage the internal seat
validation logic directly.

---

## Ticket Pricing System

The application supports three ticket categories.

| Ticket Type | Pricing Rule | Base Price | Final Price |
|-------------|--------------|-----------:|------------:|
| Standard | Original price | Rs. 1,000 | Rs. 1,000 |
| Student | 20% discount | Rs. 1,000 | Rs. 800 |
| Premium | Additional Rs. 500 | Rs. 1,000 | Rs. 1,500 |

### Total Price Calculation

```java
public double calculateTotalPrice(int seatCount) {
    return calculatePrice() * seatCount;
}
```

### Example Booking Costs

| Ticket Type | Quantity | Price per Ticket | Total Price |
|-------------|---------:|-----------------:|------------:|
| Standard | 3 | Rs. 1,000 | Rs. 3,000 |
| Student | 3 | Rs. 800 | Rs. 2,400 |
| Premium | 3 | Rs. 1,500 | Rs. 4,500 |

All example prices are expressed in Sri Lankan Rupees (LKR).

---

## Seat Availability Management

One of the key features of the application is preventing customers
from booking more seats than are available.

The `reduceSeats()` method validates the requested number of seats
before updating the available seat count.

```java
public boolean reduceSeats(int count) {

    if (count <= 0) {
        return false;
    }

    if (count > availableSeats) {
        return false;
    }

    availableSeats = availableSeats - count;

    return true;
}
```

### Validation Scenarios

The following table illustrates the expected behaviour when each
scenario starts with 10 available seats.

| Available Seats | Requested Seats | Result | Remaining Seats |
|----------------:|----------------:|--------|----------------:|
| 10 | 4 | ✅ Accepted | 6 |
| 10 | 10 | ✅ Accepted | 0 |
| 10 | 15 | ❌ Rejected | 10 |
| 10 | 0 | ❌ Rejected | 10 |
| 10 | -3 | ❌ Rejected | 10 |

Invalid booking requests leave the available seat count unchanged.

---

## Booking Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Display Main Menu]
    B --> C{Select Option}

    C -->|View Movies| D[Display Available Movies]
    D --> B

    C -->|Book Tickets| E[Select Movie]
    E --> F{Valid Movie ID?}

    F -->|No| G[Display Error]
    G --> B

    F -->|Yes| H[Enter Customer Name]
    H --> I{Valid Name?}

    I -->|No| G
    I -->|Yes| J[Select Ticket Type]
    J --> K[Enter Number of Seats]

    K --> L{Valid Ticket Type?}
    L -->|No| G

    L -->|Yes| M{Valid Seat Quantity?}
    M -->|No| G

    M -->|Yes| N[Update Available Seats]
    N --> O[Calculate Ticket Price]
    O --> P[Display Booking Confirmation]
    P --> B

    C -->|Exit| Q([End])
    C -->|Invalid Option| G
```

---

## Project Structure

```text
CinemaBookingSystem/
├── src/
│   ├── CinemaTheaterManagementSystem.java
│   ├── Movie.java
│   ├── Ticket.java
│   ├── StandardTicket.java
│   ├── StudentTicket.java
│   └── PremiumTicket.java
└── README.md
```

---

## Getting Started

### Prerequisites

Ensure the following software is installed on your computer.

- Java Development Kit (JDK 17 recommended)
- Git
- A terminal or Java-supported IDE

Verify your Java installation.

```bash
java -version
```

```bash
javac -version
```

### 1. Clone the Repository

```bash
git clone https://github.com/kaveenhansajith22/CinemaBookingSystem.git
```

### 2. Navigate to the Project Directory

```bash
cd CinemaBookingSystem
```

### 3. Compile the Java Files

```bash
javac -d out src/*.java
```

### 4. Run the Application

```bash
java -cp out CinemaTheaterManagementSystem
```

### Running with an IDE

Alternatively, open the project using one of the following IDEs.

- IntelliJ IDEA
- Apache NetBeans
- Eclipse
- Visual Studio Code with Java extensions

Configure the JDK, open the `src` directory as a source folder and
run `CinemaTheaterManagementSystem.java`.

---

## Application Demo

The following examples illustrate the console interface and
expected booking behaviour.

### Main Menu

```text
========================================
    CINEMA THEATRE MANAGEMENT SYSTEM
========================================

1. View Available Movies
2. Book Tickets
3. Exit

Enter choice:
```

### Viewing Available Movies

```text
==== Available Movies ====

Movie ID: 1
Movie Name: menna awith gorillek
Duration: 120.0 min
Ticket Price: Rs.1000.0
Available Seats: 60

Movie ID: 2
Movie Name: Ranja
Duration: 100.0 min
Ticket Price: Rs.900.0
Available Seats: 89

Movie ID: 3
Movie Name: ispooder man
Duration: 120.0 min
Ticket Price: Rs.130.0
Available Seats: 20
```

### Booking a Student Ticket

```text
Enter Movie ID: 1
Enter customer name: Kaveen

===== TICKET TYPES =====
1. Standard Ticket
2. Premium Ticket (+ Rs.500)
3. Student Ticket (20% discount)

Select Ticket Type: 3
Enter number of seats: 2
```

### Booking Confirmation

```text
========== BOOKING CONFIRMED ==========
Customer: Kaveen
Movie: menna awith gorillek
Price: Rs.800.0
Ticket Type: StudentTicket
Number of Seats: 2
Price per Ticket: Rs.800.0
Total Price: Rs.1600.0
Remaining seats: 58
```

### Invalid Booking Attempt

```text
Enter number of seats: 100

Booking failed, Invalid number of seats!
```

---

## Input Validation

The application implements the following validation rules.

| Validation | Expected Behaviour |
|------------|--------------------|
| Invalid movie ID | Displays a movie not found message |
| Empty customer name | Rejects the booking |
| Whitespace-only customer name | Rejects the booking |
| Invalid ticket category | Displays an invalid ticket type message |
| Negative seat quantity | Rejects the booking |
| Zero seat quantity | Rejects the booking |
| Insufficient available seats | Prevents the booking |
| Invalid numeric menu option | Displays an error message |

---

## Challenges and Solutions

### Managing Different Ticket Prices

**Challenge**

Each ticket category requires a different pricing rule.

**Solution**

Implemented inheritance and method overriding to separate the
pricing logic into individual ticket subclasses.

### Preventing Overbooking

**Challenge**

Customers may request more seats than are currently available.

**Solution**

Implemented a validation method inside the Movie class that checks
the requested quantity before modifying the available seat count.

### Reducing Code Duplication

**Challenge**

Different ticket categories share customer information, movie
details and common ticket operations.

**Solution**

Created a reusable Ticket parent class containing shared properties
and methods.

---

## Learning Outcomes

Through the development of this project, our team gained practical
experience in:

- Designing object-oriented Java applications.
- Applying encapsulation to protect object data.
- Implementing inheritance to promote code reuse.
- Understanding runtime polymorphism and method overriding.
- Using constructors and the `super` keyword.
- Managing collections of objects using ArrayList.
- Implementing input validation and business rules.
- Separating responsibilities between classes.
- Collaborating on a software development project.

---

## Current Limitations

The current version focuses on the fundamentals of object-oriented
application development.

- Movie records are predefined in the source code.
- Booking information is stored in memory during execution.
- Seat availability resets when the application restarts.
- The application does not support individual seat selection.
- Non-numeric input in numeric fields is not fully handled.
- Concurrent bookings are not supported.

---

## Future Improvements

Potential enhancements for future versions include:

- [ ] Integrate MySQL or PostgreSQL for persistent storage.
- [ ] Implement exception handling for invalid input.
- [ ] Add individual seat selection.
- [ ] Introduce booking cancellation and refunds.
- [ ] Support multiple cinema screens and showtimes.
- [ ] Implement customer and administrator accounts.
- [ ] Add booking history and revenue reports.
- [ ] Introduce automated testing using JUnit.
- [ ] Build REST APIs using Spring Boot.
- [ ] Develop a web-based user interface.
- [ ] Implement concurrency-safe seat reservations.

---

## Contributors

This application was developed as a collaborative academic project
by a team of students at NIBM.

### Kaveen Hansajith Karunarathna

**Contribution — Movie Class Development**

- Designed and implemented the `Movie` class.
- Encapsulated movie properties using private attributes.
- Implemented constructors and accessor methods.
- Developed ticket price validation.
- Implemented seat availability management.
- Developed booking quantity validation to prevent overbooking.
- Implemented movie information display functionality.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kaveenhansajith22)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaveenhansajith/)

<!-- Add the remaining team members, their contributions and profile links here. -->

---

## Academic Information

| Category | Details |
|----------|---------|
| Institution | National Institute of Business Management (NIBM) |
| Campus | Kandy |
| Programme | Computer Science with Artificial Intelligence |
| Module | Java Object-Oriented Programming |
| Academic Year | First Year |
| Project Type | Group Coursework |
| Development Language | Java |

---

## Acknowledgements

Special thanks to our lecturers and team members for their
guidance, collaboration and contributions throughout the
development of this project.

---

<div align="center">

### Built with Java and Object-Oriented Programming

If you found this project useful, consider giving it a ⭐

[View Repository](https://github.com/kaveenhansajith22/CinemaBookingSystem) •
[Report an Issue](https://github.com/kaveenhansajith22/CinemaBookingSystem/issues)

</div>
