# 12. Testing Strategy

## 12.1 Introduction

Testing is an essential part of the development process. The Airline Seat Reservation & Management System will be tested to ensure that its modules operate correctly, input validation works properly, and stored records remain consistent.

## 12.2 Testing Objectives

- Verify the correctness of individual modules.
- Identify and fix programming errors.
- Validate user inputs.
- Prevent duplicate reservations.
- Ensure accurate seat allocation.
- Verify file storage and retrieval.
- Maintain consistency between related records.
- Confirm that the application handles unexpected situations safely.

## 12.3 Testing Levels

### 12.3.1 Unit Testing

Individual functions and modules will be tested independently.

Examples:

- Flight searching functions.
- Passenger registration functions.
- Seat availability checking.
- Booking reference generation.
- Input validation functions.

### 12.3.2 Integration Testing

Related modules will be tested together to verify proper communication.

Examples:

- Passenger and booking integration.
- Flight and seat integration.
- Booking and ticket integration.
- Booking cancellation and seat availability integration.
- Reports and file management integration.

### 12.3.3 System Testing

The complete application will be tested to verify that all major functionalities work together correctly.

### 12.3.4 Validation Testing

The system will be tested using valid, invalid, incomplete, and unexpected inputs to verify its error-handling behavior.

## 12.4 Functional Test Cases

| Test ID | Test Scenario | Expected Result |
| --- | --- | --- |
| TC-01 | Administrator enters valid credentials | Access granted |
| TC-02 | Administrator enters invalid credentials | Access denied |
| TC-03 | Search using an existing route | Matching flights displayed |
| TC-04 | Search using a non-existing route | No matching flights message |
| TC-05 | Reserve an available seat | Booking created successfully |
| TC-06 | Reserve an already reserved seat | Reservation rejected |
| TC-07 | Enter an invalid flight ID | Appropriate error displayed |
| TC-08 | Retrieve an existing booking | Booking details displayed |
| TC-09 | Retrieve a non-existing booking | Booking not found message |
| TC-10 | Cancel a confirmed booking | Booking cancelled and seat released |
| TC-11 | Cancel an already cancelled booking | Cancellation rejected |
| TC-12 | Enter an invalid menu option | Error message displayed |
| TC-13 | Restart the application | Previously saved records retrieved |
| TC-14 | Generate a revenue report | Revenue calculated from confirmed bookings |
| TC-15 | Attempt to create a duplicate identifier | Duplicate record rejected |

## 12.5 File Handling Tests

The following situations will be tested:

- Creating data files when they do not exist.
- Reading records from existing files.
- Appending new records.
- Updating existing records.
- Removing records safely.
- Handling empty files.
- Handling file access failures.
- Preserving records after application termination.

## 12.6 Boundary and Error Testing

The system will be tested with:

- Empty input fields.
- Negative numeric values.
- Zero values where positive values are required.
- Extremely large numeric values.
- Invalid date and time formats.
- Duplicate identifiers.
- Invalid seat numbers.
- Non-existent passenger, flight, and booking IDs.

## 12.7 Test Environment

| Category | Specification |
| --- | --- |
| Programming Language | C |
| Compiler | GCC |
| Development Environment | Visual Studio Code |
| Operating System | Windows |
| Testing Approach | Manual and Unit Testing |
| Data Storage | Binary Files |

## 12.8 Testing Tools and Techniques

- GCC compiler for compilation checks.
- Manual execution for functional testing.
- Separate test programs for individual modules.
- Test datasets for valid and invalid scenarios.
- Debugging techniques to identify logical and runtime errors.

## 12.9 Expected Outcome

Testing should confirm that the application performs its intended operations correctly, maintains consistent records, handles invalid inputs, and preserves data reliably.

## 12.10 Summary

A structured testing strategy will help improve the reliability, correctness, and maintainability of the Airline Seat Reservation & Management System.
