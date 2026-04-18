# Hotel Reservation Application (Java)

## Overview

This project is a console-based hotel reservation system developed in Java. It allows users to create accounts, search for available rooms, make reservations, and view booking details. The application is designed using object-oriented principles and follows a layered architecture with clear separation between data models and service logic.

## Features

* Create and manage customer accounts
* Search for available rooms based on date range
* Receive room recommendations when no exact match is found
* Book rooms and view reservations
* Prevent duplicate bookings for the same room and date range

## Project Structure

### Model Layer

* **Customer**: Stores customer details with email validation
* **Room**: Represents a hotel room
* **FreeRoom**: Extends Room to represent complimentary rooms
* **Reservation**: Stores reservation details including dates
* **RoomType**: Enumeration for room categories

### Service Layer

* **CustomerService**: Manages customer data
* **ReservationService**: Handles room availability and bookings

Each service class follows a singleton design pattern using static references.

## Object-Oriented Design

* Interfaces are used to support polymorphism (e.g., IRoom implemented by Room)
* Inheritance is used to extend functionality (FreeRoom extends Room)
* Encapsulation is applied using private variables with getters and setters
* Access modifiers such as public, private, and final are used appropriately
* Model classes override the `toString()` method to provide meaningful output

## Data Management

* Collections are used to store rooms, customers, and reservations
* Logic ensures that a room cannot be booked more than once for the same date range
* Iterative processing (loops) is used to:

  * Find available rooms
  * Recommend alternative rooms when needed

## Core Java Concepts

* Regular expressions are used to validate customer email addresses
* Java data types such as String, Double, and Date are used appropriately
* Date objects are used to manage check-in and check-out information
* Enumeration is used to define room types
* Exception handling is implemented to validate input and prevent crashes
* A switch statement is used to manage user interaction in the UI

## Build and Run

### Compile

```bash
mvn compile
```

### Run

Run the main application class from your IDE or terminal.

## Usage

1. Create a customer account
2. Search for available rooms by entering check-in and check-out dates
3. Book a room or view recommendations
4. View existing reservations

## Conclusion

This application demonstrates the use of core Java concepts, object-oriented design principles, and data handling using collections. It provides a structured and extensible foundation for a reservation system while ensuring correct functionality and input validation.
