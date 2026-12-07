# 10. Algorithms

## 10.1 Introduction

This document describes the algorithms used to perform the major operations of the Airline Seat Reservation & Management System.

The algorithms define how the system searches records, allocates seats, processes reservations, handles cancellations, and generates reports.

## 10.2 Administrator Authentication

**Purpose:** Verify administrator credentials before granting access.

**Algorithm:**

1. Start the authentication process.
2. Request the administrator username.
3. Request the administrator password.
4. Retrieve the stored administrator credentials.
5. Compare the entered credentials with the stored credentials.
6. If both match, grant access to the administrator dashboard.
7. Otherwise, display an authentication error.
8. End the process.

## 10.3 Flight Searching

**Purpose:** Find flights based on departure and destination locations.

**Algorithm:**

1. Request the departure location.
2. Request the destination location.
3. Load flight records.
4. Compare each flight's source and destination with the entered locations.
5. Check whether the flight is eligible for reservation.
6. Display matching flight information.
7. If no matching flights exist, display an appropriate message.
8. End the process.

## 10.4 Seat Availability Checking

**Purpose:** Identify available and reserved seats for a selected flight.

**Algorithm:**

1. Request a flight ID.
2. Verify that the flight exists.
3. Retrieve the seat records associated with the flight.
4. Examine the status of each seat.
5. Display available and reserved seats.
6. End the process.

## 10.5 Seat Reservation

**Purpose:** Assign an available seat to a passenger.

**Algorithm:**

1. Request the passenger information.
2. Request the selected flight ID.
3. Verify that the flight exists and is available.
4. Display available seats.
5. Request a seat selection.
6. Verify that the selected seat belongs to the flight.
7. Check whether the seat is available.
8. If unavailable, request another seat.
9. Generate a unique booking reference.
10. Calculate the applicable fare.
11. Create the booking record.
12. Update the seat status to RESERVED.
13. Save the passenger, booking, and seat records.
14. Display the booking confirmation and ticket information.
15. End the process.

## 10.6 Booking Retrieval

**Purpose:** Retrieve reservation information using a booking reference.

**Algorithm:**

1. Request the booking reference.
2. Search the booking records.
3. If a matching record is found, retrieve its associated passenger, flight, and seat information.
4. Display the booking details and current status.
5. If no matching record exists, display an appropriate message.
6. End the process.

## 10.7 Reservation Cancellation

**Purpose:** Cancel an existing reservation and release its seat.

**Algorithm:**

1. Request the booking reference.
2. Search for the corresponding booking.
3. Verify that the booking exists.
4. Check whether the booking is already cancelled.
5. Display the reservation information.
6. Request cancellation confirmation.
7. If confirmed, update the booking status to CANCELLED.
8. Change the associated seat status to AVAILABLE.
9. Save the updated records.
10. Display the cancellation result.
11. End the process.

## 10.8 Unique Identifier Generation

**Purpose:** Generate unique identifiers for passengers and bookings.

**Algorithm:**

1. Identify the required record type.
2. Generate a candidate identifier.
3. Search existing records for the candidate identifier.
4. If the identifier already exists, generate another candidate.
5. Repeat until a unique identifier is found.
6. Assign the identifier to the new record.
7. End the process.

## 10.9 Revenue Calculation

**Purpose:** Calculate revenue from confirmed reservations.

**Algorithm:**

1. Initialize the total revenue to zero.
2. Retrieve all booking records.
3. Examine each booking record.
4. If the booking status is CONFIRMED, add its stored fare amount to the total revenue.
5. Ignore cancelled bookings.
6. Display the calculated revenue.
7. End the process.

## 10.10 Seat Occupancy Calculation

**Purpose:** Calculate the occupancy rate of a flight.

**Algorithm:**

1. Retrieve the selected flight information.
2. Obtain the total number of seats.
3. Count the number of currently reserved seats.
4. Calculate the occupancy percentage:

   Occupancy Rate = (Reserved Seats / Total Seats) × 100

5. Display the occupancy information.
6. End the process.

## 10.11 Flight Sorting

**Purpose:** Organize flight records according to a selected criterion.

**Algorithm:**

1. Retrieve the flight records.
2. Select a sorting criterion, such as departure time or fare.
3. Compare the relevant values of flight records.
4. Rearrange the records according to the selected order.
5. Display the sorted flight information.
6. End the process.

## 10.12 Algorithm Design Considerations

- Validate all input before processing.
- Verify record existence before modifying data.
- Prevent duplicate seat reservations.
- Maintain consistency between booking and seat records.
- Save successful changes to persistent storage.
- Handle failed operations without reporting false success.
- Preserve cancelled booking records for historical reference.

## 10.13 Summary

The algorithms provide the logical foundation for implementing the major operations of the Airline Seat Reservation & Management System. They will guide the development of individual modules and help maintain consistent system behavior.
