# Worker Contract Management

A simple Java application developed to practice Object-Oriented Programming concepts by managing workers, departments, and hourly contracts.

## Features

* Create a department
* Register a worker
* Assign a professional level (Junior, Mid-Level, Senior)
* Add multiple hourly contracts to a worker
* Calculate a worker's income for a specific month and year

## Concepts Applied

* Object-Oriented Programming (OOP)
* Classes and Objects
* Encapsulation
* Enumerations (Enum)
* Composition
* Associations Between Classes
* Collections (`ArrayList`)
* Date Handling
* Business Logic Implementation

## Project Structure

```
src
├── application
│   └── Program.java
├── entities
│   ├── Department.java
│   ├── HourContract.java
│   └── Worker.java
└── entities.enums
    └── WorkerLevel.java
```

## Technologies

* Java
* IntelliJ IDEA
* Java Collections Framework

## Example Usage

```
Enter department's name: Design

Enter worker data:
Name: Alex
Level: SENIOR
Base salary: 3000.00

How many contracts to this worker? 2

Enter contract #1 data
Date (DD/MM/YYYY): 20/08/2026
Value per hour: 50
Duration (hours): 20

Enter contract #2 data
Date (DD/MM/YYYY): 13/08/2026
Value per hour: 80
Duration (hours): 10

Enter month and year to calculate income (MM/YYYY): 08/2026

Name: Alex
Department: Design
Income for 08/2026: 4800.00
```

## Learning Objectives

This project was created as part of my Java learning journey to practice:

* Object-oriented design
* Entity relationships
* Working with lists and collections
* Date manipulation
* Clean code organization
* Separation of responsibilities between classes

