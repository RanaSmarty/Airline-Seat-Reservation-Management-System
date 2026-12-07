# 05. Business Rules

## 5.1 Introduction

Business rules define the conditions and restrictions that govern the operations of the Airline Seat Reservation & Management System. These rules ensure accurate flight management, valid reservations, and consistent data handling.

## 5.2 Administrator Rules

1. Only authenticated administrators shall access administrative functions.
2. Each administrator account shall have unique login credentials.
3. Administrators shall be able to manage airline and flight information.
4. A flight with existing active reservations shall not be deleted without handling those reservations appropriately.

## 5.3 Flight Rules

1. Every flight shall have a unique flight ID.
2. Every flight must be associated with a valid airline.
3. Source and destination must be different.
4. Departure and arrival information must be valid.
5. Flight fares must be greater than zero.
6. Cancelled flights shall not accept new reservations.
7. Flight schedules must not contain invalid date or time information.

## 5.4 Passenger Rules

1. Every passenger shall have a unique passenger ID.
2. Required passenger information must be provided before booking.
3. Passenger records must be associated with valid booking records.
4. Invalid or incomplete passenger information shall not be accepted.

## 5.5 Seat Reservation Rules

1. Every seat shall have a unique seat number within its flight.
2. A passenger can reserve only an available seat.
3. A reserved seat cannot be assigned to another active booking.
4. Seat availability must be updated immediately after a successful reservation.
5. A cancelled reservation shall release its assigned seat.
6. A reservation cannot be confirmed if the selected flight or seat is unavailable.

## 5.6 Booking Rules

1. Every booking shall have a unique booking reference.
2. Each booking must be associated with a valid passenger and flight.
3. A booking shall be confirmed only after successful seat allocation.
4. Each booking shall maintain a status, such as CONFIRMED or CANCELLED.
5. Cancelled booking records shall remain stored for record-keeping.
6. A cancelled booking shall not be treated as an active reservation.
7. Booking information must remain consistent with passenger, flight, and seat records.

## 5.7 Fare Rules

1. Each flight shall have a predefined base fare.
2. The applicable fare shall be calculated according to the selected flight and any supported fare category.
3. The final booking fare shall be stored with the booking record.
4. Changes to future flight fares shall not modify the fare of existing bookings.

## 5.8 Data Management Rules

1. Every record shall have a unique identifier within its respective record type.
2. Data changes must be saved successfully before the operation is reported as completed.
3. Failed file operations shall produce appropriate error messages.
4. Deleting or updating a record must not create inconsistent references.
5. The application shall preserve valid records when it terminates.

## 5.9 General Validation Rules

1. Empty required fields shall not be accepted.
2. Numeric inputs must contain valid values.
3. Menu selections must fall within the available options.
4. Invalid operations shall be rejected with meaningful messages.
5. The system shall prevent duplicate records where uniqueness is required.

## 5.10 Rule Enforcement

All business rules shall be enforced through appropriate validation and control logic within the relevant system modules.
