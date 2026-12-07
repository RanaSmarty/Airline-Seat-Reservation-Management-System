# 04. Feature Requirements

## 4.1 Introduction

This document describes the functional requirements of the Airline Seat Reservation & Management System. It specifies the features and operations that must be supported by each system module.

## 4.2 Administrator Module

| ID | Requirement |
| --- | --- |
| FR-ADM-01 | The system shall provide administrator authentication. |
| FR-ADM-02 | The administrator shall be able to add airline information. |
| FR-ADM-03 | The administrator shall be able to update airline information. |
| FR-ADM-04 | The administrator shall be able to remove airline records. |
| FR-ADM-05 | The administrator shall be able to add new flights. |
| FR-ADM-06 | The administrator shall be able to update flight information. |
| FR-ADM-07 | The administrator shall be able to remove flight records. |
| FR-ADM-08 | The administrator shall be able to manage flight schedules and fares. |
| FR-ADM-09 | The administrator shall be able to view passenger records. |
| FR-ADM-10 | The administrator shall be able to view and manage reservations. |

## 4.3 Passenger Module

| ID | Requirement |
| --- | --- |
| FR-PAS-01 | Passengers shall be able to search flights by source and destination. |
| FR-PAS-02 | Passengers shall be able to view flight details and schedules. |
| FR-PAS-03 | Passengers shall be able to check seat availability. |
| FR-PAS-04 | Passengers shall be able to reserve available seats. |
| FR-PAS-05 | Passengers shall be able to retrieve booking information. |
| FR-PAS-06 | Passengers shall be able to view ticket information. |
| FR-PAS-07 | Passengers shall be able to cancel existing reservations. |

## 4.4 Flight Management Module

| ID | Requirement |
| --- | --- |
| FR-FLT-01 | The system shall maintain unique flight identifiers. |
| FR-FLT-02 | The system shall store airline, source, destination, and flight details. |
| FR-FLT-03 | The system shall maintain departure and arrival information. |
| FR-FLT-04 | The system shall support flight searching. |
| FR-FLT-05 | The system shall track flight status and availability. |

## 4.5 Seat Management Module

| ID | Requirement |
| --- | --- |
| FR-SEA-01 | The system shall maintain seat information for each flight. |
| FR-SEA-02 | The system shall display available and reserved seats. |
| FR-SEA-03 | The system shall assign seats during successful reservations. |
| FR-SEA-04 | The system shall prevent duplicate seat assignments. |
| FR-SEA-05 | The system shall restore seat availability after cancellation. |

## 4.6 Booking and Ticket Module

| ID | Requirement |
| --- | --- |
| FR-BKG-01 | The system shall generate a unique booking reference. |
| FR-BKG-02 | The system shall associate each booking with a passenger and flight. |
| FR-BKG-03 | The system shall store booking date and reservation details. |
| FR-BKG-04 | The system shall maintain booking status. |
| FR-BKG-05 | The system shall generate ticket information for confirmed bookings. |
| FR-BKG-06 | The system shall preserve cancelled booking records. |

## 4.7 Reporting Module

| ID | Requirement |
| --- | --- |
| FR-REP-01 | The system shall display flight summaries. |
| FR-REP-02 | The system shall generate passenger and booking summaries. |
| FR-REP-03 | The system shall display seat occupancy information. |
| FR-REP-04 | The system shall generate cancellation summaries. |
| FR-REP-05 | The system shall calculate revenue from confirmed bookings. |

## 4.8 Data Management Requirements

| ID | Requirement |
| --- | --- |
| FR-DAT-01 | The system shall store records using file handling. |
| FR-DAT-02 | The system shall retrieve previously stored records. |
| FR-DAT-03 | The system shall update records when information changes. |
| FR-DAT-04 | The system shall preserve records when the application terminates. |
| FR-DAT-05 | The system shall handle file access errors appropriately. |

## 4.9 Requirement Priority

The requirements will be implemented according to the following priorities:

- **High:** Essential operations required for the system to function.
- **Medium:** Important management and reporting features.
- **Low:** Additional features that can be implemented after core functionality.
