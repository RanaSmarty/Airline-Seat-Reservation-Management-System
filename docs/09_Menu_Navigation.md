# 09. Menu Navigation

## 9.1 Introduction

The Airline Seat Reservation & Management System uses a menu-driven console interface. Users interact with the application by selecting options from the available menus.

The system provides separate navigation paths for passengers and administrators.

## 9.2 Main Menu

The main menu is the entry point of the application.

```text
========================================
   AIRLINE SEAT RESERVATION SYSTEM
========================================

1. Passenger Portal
2. Administrator Login
3. Exit

========================================
Enter your choice:
```

## 9.3 Passenger Menu

The Passenger Portal provides reservation-related services.

```text
========================================
          PASSENGER PORTAL
========================================

1. Search Flights
2. View All Flights
3. Check Seat Availability
4. Book a Flight
5. View Booking Details
6. Cancel Reservation
7. Back to Main Menu

========================================
Enter your choice:
```

### 9.3.1 Search Flights

- Enter departure location.
- Enter destination.
- Display matching flights.
- Show relevant flight details.

### 9.3.2 View All Flights

- Display available flight records.
- Show airline, route, schedule, and fare information.

### 9.3.3 Check Seat Availability

- Enter a valid flight ID.
- Display available and reserved seats.

### 9.3.4 Book a Flight

- Select a flight.
- Enter passenger information or retrieve an existing passenger record.
- Select an available seat.
- Confirm the reservation.
- Generate a booking reference and ticket information.

### 9.3.5 View Booking Details

- Enter a booking reference.
- Retrieve and display reservation information.

### 9.3.6 Cancel Reservation

- Enter a booking reference.
- Display booking details.
- Confirm the cancellation.
- Update booking status and release the reserved seat.

## 9.4 Administrator Menu

The Administrator Portal provides system management operations.

```text
========================================
        ADMINISTRATOR DASHBOARD
========================================

1. Airline Management
2. Flight Management
3. Passenger Management
4. Booking Management
5. Seat Management
6. Reports
7. Logout

========================================
Enter your choice:
```

## 9.5 Airline Management Menu

```text
========================================
          AIRLINE MANAGEMENT
========================================

1. Add Airline
2. View All Airlines
3. Update Airline
4. Delete Airline
5. Back to Dashboard

========================================
Enter your choice:
```

## 9.6 Flight Management Menu

```text
========================================
           FLIGHT MANAGEMENT
========================================

1. Add Flight
2. View All Flights
3. Search Flight
4. Update Flight
5. Delete Flight
6. Update Flight Status
7. Back to Dashboard

========================================
Enter your choice:
```

## 9.7 Passenger Management Menu

```text
========================================
         PASSENGER MANAGEMENT
========================================

1. View All Passengers
2. Search Passenger
3. Update Passenger
4. Back to Dashboard

========================================
Enter your choice:
```

## 9.8 Booking Management Menu

```text
========================================
          BOOKING MANAGEMENT
========================================

1. View All Bookings
2. Search Booking
3. View Confirmed Bookings
4. View Cancelled Bookings
5. Back to Dashboard

========================================
Enter your choice:
```

## 9.9 Seat Management Menu

```text
========================================
            SEAT MANAGEMENT
========================================

1. View Seat Layout
2. View Available Seats
3. View Reserved Seats
4. Back to Dashboard

========================================
Enter your choice:
```

## 9.10 Reports Menu

```text
========================================
              REPORTS
========================================

1. Flight Summary
2. Passenger Summary
3. Booking Summary
4. Seat Occupancy Report
5. Cancellation Report
6. Revenue Report
7. Back to Dashboard

========================================
Enter your choice:
```

## 9.11 Navigation Rules

1. Users must select valid menu options.
2. Invalid selections shall display an error message.
3. Users shall be able to return to the previous menu where applicable.
4. The administrator dashboard shall only be accessible after successful authentication.
5. Logging out shall return the administrator to the main menu.
6. Selecting Exit from the main menu shall terminate the application safely.

## 9.12 Navigation Summary

The menu-driven interface provides an organized way to access passenger services and administrative operations while maintaining a clear separation between the two user roles.
