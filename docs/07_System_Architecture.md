# 07. System Architecture

## 7.1 Introduction

The Airline Seat Reservation & Management System follows a modular architecture in which the application is divided into independent but interconnected modules.

Each module is responsible for a specific set of operations. This approach improves code organization, maintainability, readability, and testing.

## 7.2 Architectural Overview

The application consists of four major layers:

1. **Presentation Layer:** Handles console menus, user interaction, and output display.
2. **Application Layer:** Controls application flow and coordinates operations between modules.
3. **Business Logic Layer:** Implements flight management, passenger management, seat allocation, booking, and reporting operations.
4. **Data Storage Layer:** Handles file operations for storing and retrieving application records.

## 7.3 System Architecture Diagram

```text
             USER
              |
              v
      +----------------+
      |  Main Menu     |
      +----------------+
              |
       +------+------+
       |             |
       v             v
+-------------+ +-------------+
|  Passenger  | |    Admin    |
|   Module    | |   Module    |
+-------------+ +-------------+
       |             |
       +------+------+
              |
              v
     +-------------------+
     |  Business Logic   |
     +-------------------+
              |
   +----------+----------+
   |          |          |
   v          v          v
+--------+ +--------+ +----------+
| Flight | |  Seat  | | Booking  |
| Module | | Module | |  Module  |
+--------+ +--------+ +----------+
   |          |          |
   +----------+----------+
              |
              v
     +-------------------+
     |  Data Management  |
     +-------------------+
              |
              v
     +-------------------+
     |    Data Files     |
     +-------------------+
```

## 7.4 System Modules

### 7.4.1 Main Module

- Initializes the application.
- Displays the main menu.
- Controls navigation between major modules.
- Handles application termination.

### 7.4.2 Admin Module

- Authenticates administrators.
- Provides administrative access.
- Coordinates management operations.

### 7.4.3 Airline Module

- Adds airline information.
- Updates airline records.
- Removes airline records.
- Displays airline details.

### 7.4.4 Flight Module

- Manages flight records.
- Maintains schedules and fares.
- Searches and displays available flights.
- Tracks flight status.

### 7.4.5 Passenger Module

- Registers passenger information.
- Retrieves passenger records.
- Updates passenger details where permitted.

### 7.4.6 Seat Module

- Maintains seat information.
- Checks seat availability.
- Assigns seats to bookings.
- Releases seats after cancellation.

### 7.4.7 Booking Module

- Creates reservations.
- Generates unique booking references.
- Retrieves booking information.
- Processes cancellations.

### 7.4.8 Ticket Module

- Generates ticket information.
- Displays passenger and flight details.
- Displays booking references and reservation status.

### 7.4.9 Reports Module

- Generates booking summaries.
- Calculates seat occupancy.
- Displays cancellation statistics.
- Calculates revenue from confirmed bookings.

### 7.4.10 Utilities Module

- Provides reusable helper functions.
- Handles common input operations.
- Supports validation and formatting.

## 7.5 Module Communication

Modules communicate through function calls and shared data structures defined in header files.

The main module controls application navigation, while individual modules handle their respective operations.

For example, when a passenger reserves a seat:

1. The passenger selects a flight.
2. The flight module verifies the flight information.
3. The seat module checks availability.
4. The booking module creates the reservation.
5. The ticket module generates ticket information.
6. The data management operations save the updated records.

## 7.6 Data Storage Architecture

The application uses local data files to maintain persistent records.

Each major record category will have a corresponding data file:

- `admin.dat`
- `airlines.dat`
- `flights.dat`
- `passengers.dat`
- `bookings.dat`
- `seats.dat`

File operations will be handled through appropriate module functions.

## 7.7 Design Principles

The system follows these design principles:

- **Modularity:** Divide the application into manageable components.
- **Separation of Concerns:** Keep different responsibilities in separate modules.
- **Reusability:** Use common functions wherever appropriate.
- **Maintainability:** Keep the code organized and understandable.
- **Data Integrity:** Maintain consistency between related records.
- **Scalability:** Allow future features to be added without restructuring the entire application.

## 7.8 Architecture Summary

The modular architecture provides a structured foundation for implementing, testing, and maintaining the Airline Seat Reservation & Management System.
