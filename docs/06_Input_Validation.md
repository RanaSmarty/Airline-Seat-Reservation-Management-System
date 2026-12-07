# 06. Input Validation

## 6.1 Introduction

Input validation ensures that all information entered into the Airline Seat Reservation & Management System is accurate, complete, and appropriate for the requested operation.

The system shall validate user inputs before processing or storing data to prevent errors, invalid records, and unexpected program behavior.

## 6.2 General Input Validation

1. Required fields must not be empty.
2. Leading and trailing whitespace should be handled appropriately.
3. Numeric fields must contain valid numeric values.
4. Menu selections must match the available options.
5. Invalid inputs shall display meaningful error messages.
6. The system shall allow users to re-enter incorrect information.

## 6.3 Passenger Information Validation

| Field | Validation Rule |
| --- | --- |
| Passenger ID | Must be unique and system-generated. |
| Full Name | Must not be empty. |
| Age | Must be a valid positive integer within the supported range. |
| Gender | Must match the supported options. |
| Phone Number | Must follow the accepted phone number format. |
| Email Address | Must follow a basic valid email format. |

## 6.4 Flight Information Validation

| Field | Validation Rule |
| --- | --- |
| Flight ID | Must be unique. |
| Airline ID | Must reference an existing airline. |
| Source | Must not be empty. |
| Destination | Must not be empty or identical to the source. |
| Departure Time | Must follow a valid time format. |
| Arrival Time | Must follow a valid time format. |
| Base Fare | Must be a positive numeric value. |
| Seat Capacity | Must be a positive integer. |

## 6.5 Reservation Validation

1. The selected flight must exist.
2. The flight must be available for reservation.
3. The selected seat must exist within the flight.
4. The selected seat must not already be reserved.
5. The passenger must provide all required information.
6. The booking must receive a unique reference.
7. A cancelled booking cannot be treated as an active reservation.

## 6.6 Administrator Authentication Validation

1. Username must not be empty.
2. Password must not be empty.
3. Login credentials must match the stored administrator credentials.
4. Unauthorized access shall be rejected.
5. Failed authentication attempts shall display an appropriate message.

## 6.7 File Handling Validation

1. The system shall check whether required data files can be opened.
2. Failed file operations shall be handled safely.
3. The system shall validate records read from files before processing them.
4. Incomplete or corrupted records shall not be processed as valid data.
5. Data updates shall be handled carefully to avoid accidental record loss.

## 6.8 Error Handling

The system shall handle common errors, including:

- Invalid menu selections.
- Incorrect numeric input.
- Empty required fields.
- Duplicate identifiers.
- Unavailable seats.
- Non-existent flight or booking IDs.
- Invalid date and time values.
- File opening, reading, or writing failures.

## 6.9 Validation Strategy

Input validation shall be implemented through reusable utility functions wherever appropriate. Each module shall validate its own operation-specific requirements before modifying records or performing transactions.

## 6.10 Expected Outcome

A consistent validation strategy will help maintain data integrity, reduce user errors, and improve the reliability of the application.
