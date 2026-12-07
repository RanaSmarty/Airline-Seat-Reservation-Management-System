# 08. Data Models

## 8.1 Introduction

The Airline Seat Reservation & Management System uses structures to organize and manage related information.

Each structure represents a specific entity within the system. These structures will be defined in separate header files and used by the corresponding modules.

## 8.2 Airline Structure

The `Airline` structure stores information about registered airlines.

| Field | Data Type | Description |
| --- | --- | --- |
| airlineID | char[] | Unique airline identifier |
| airlineName | char[] | Name of the airline |
| country | char[] | Country of registration |
| contactNumber | char[] | Airline contact number |

## 8.3 Flight Structure

The `Flight` structure stores flight details and scheduling information.

| Field | Data Type | Description |
| --- | --- | --- |
| flightID | char[] | Unique flight identifier |
| airlineID | char[] | Associated airline identifier |
| source | char[] | Departure location |
| destination | char[] | Arrival location |
| departureDate | char[] | Scheduled departure date |
| departureTime | char[] | Scheduled departure time |
| arrivalDate | char[] | Scheduled arrival date |
| arrivalTime | char[] | Scheduled arrival time |
| baseFare | double | Base ticket fare |
| totalSeats | int | Total number of seats |
| flightStatus | char[] | Current flight status |

## 8.4 Passenger Structure

The `Passenger` structure stores passenger registration information.

| Field | Data Type | Description |
| --- | --- | --- |
| passengerID | char[] | Unique passenger identifier |
| fullName | char[] | Passenger's full name |
| age | int | Passenger's age |
| gender | char[] | Passenger's gender |
| phoneNumber | char[] | Contact number |
| email | char[] | Email address |

## 8.5 Seat Structure

The `Seat` structure represents an individual seat assigned to a specific flight.

| Field | Data Type | Description |
| --- | --- | --- |
| flightID | char[] | Associated flight identifier |
| seatNumber | char[] | Seat identifier within the flight |
| seatClass | char[] | Seat category |
| seatStatus | char[] | Available or reserved |

A seat is uniquely identified by the combination of its flight ID and seat number.

## 8.6 Booking Structure

The `Booking` structure stores reservation information.

| Field | Data Type | Description |
| --- | --- | --- |
| bookingID | char[] | Unique booking reference |
| passengerID | char[] | Associated passenger identifier |
| flightID | char[] | Associated flight identifier |
| seatNumber | char[] | Reserved seat identifier |
| bookingDate | char[] | Date of reservation |
| fareAmount | double | Final booking fare |
| bookingStatus | char[] | Confirmed or cancelled |

## 8.7 Admin Structure

The `Admin` structure stores administrator authentication information.

| Field | Data Type | Description |
| --- | --- | --- |
| adminID | char[] | Unique administrator identifier |
| username | char[] | Administrator username |
| password | char[] | Stored authentication credential |

## 8.8 Entity Relationships

The system maintains the following relationships:

1. **Airline – Flight:** One airline can operate multiple flights.
2. **Flight – Seat:** One flight contains multiple seats.
3. **Passenger – Booking:** One passenger can have multiple bookings.
4. **Flight – Booking:** One flight can have multiple bookings.
5. **Seat – Booking:** A seat can be associated with different bookings over time, but only one active booking at a time.

## 8.9 Data Integrity Rules

- Every entity must have a unique identifier.
- Each flight must reference an existing airline.
- Each booking must reference an existing passenger and flight.
- Each booking must reference a valid seat belonging to its flight.
- A seat cannot have multiple active reservations for the same flight.
- Cancelled bookings must remain stored for historical records.
- Related records must remain consistent when information is updated or removed.

## 8.10 Data Storage Mapping

| Structure | Data File |
| --- | --- |
| Admin | admin.dat |
| Airline | airlines.dat |
| Flight | flights.dat |
| Passenger | passengers.dat |
| Seat | seats.dat |
| Booking | bookings.dat |

## 8.11 Design Considerations

- Character arrays will be used for identifiers and text-based information.
- Numeric data will use appropriate integer or floating-point types.
- Phone numbers will be stored as strings to preserve formatting and leading zeros.
- Related records will be connected through unique identifiers rather than duplicating complete structures.
- Structure definitions will be maintained in their respective header files.
- File storage will use a consistent structure format to support reliable reading and writing.
  