# 11. File Management

## 11.1 Introduction

The Airline Seat Reservation & Management System uses file handling to store and retrieve application data.

File-based storage ensures that important records remain available even after the application terminates. The system will use binary files (`.dat`) to maintain structured records.

## 11.2 Data Files

The application will maintain the following data files:

| File Name | Stored Information |
| --- | --- |
| `admin.dat` | Administrator credentials |
| `airlines.dat` | Airline records |
| `flights.dat` | Flight information |
| `passengers.dat` | Passenger records |
| `bookings.dat` | Reservation records |
| `seats.dat` | Seat information and availability |

## 11.3 File Operations

The system will perform the following file operations:

### 11.3.1 File Creation

- Create required data files when they do not exist.
- Initialize the files with appropriate records where necessary.
- Avoid overwriting existing records during initialization.

### 11.3.2 Reading Records

- Open files in the appropriate reading mode.
- Retrieve stored records.
- Process records using suitable structures.
- Handle empty files and file access errors.

### 11.3.3 Writing Records

- Open files in the appropriate writing or appending mode.
- Store new records.
- Ensure existing records are preserved when adding new information.

### 11.3.4 Updating Records

- Retrieve the relevant records.
- Locate the record that needs modification.
- Apply the required changes.
- Save the updated information without losing unrelated records.

### 11.3.5 Deleting Records

- Identify the target record.
- Exclude the record according to the deletion rules.
- Preserve all unrelated records.
- Save the resulting data safely.

## 11.4 File Opening Modes

| Mode | Purpose |
| --- | --- |
| `rb` | Read binary data |
| `wb` | Write binary data, replacing existing content |
| `ab` | Append binary data |
| `rb+` | Read and update binary data |
| `wb+` | Read and write binary data, replacing existing content |
| `ab+` | Read and append binary data |

The application shall select file modes carefully to prevent accidental data loss.

## 11.5 C File Handling Functions

The following standard C functions will be used:

| Function | Purpose |
| --- | --- |
| `fopen()` | Open or create a file |
| `fclose()` | Close an opened file |
| `fread()` | Read binary records |
| `fwrite()` | Write binary records |
| `fseek()` | Move the file position indicator |
| `ftell()` | Obtain the current file position |
| `rewind()` | Return to the beginning of a file |
| `remove()` | Delete a file |
| `rename()` | Rename a file |

## 11.6 Data Persistence

The system shall preserve important information between application sessions.

- New records shall be stored in their respective files.
- Updated records shall replace their previous versions.
- Cancelled bookings shall remain stored.
- Seat availability changes shall be saved.
- Existing records shall not be accidentally overwritten.

## 11.7 Data Integrity and Safety

1. Every file operation shall check whether the operation succeeds.
2. Opened files shall be closed after use.
3. The application shall handle missing or inaccessible files.
4. Invalid records shall not be processed as valid information.
5. File updates shall preserve unrelated records.
6. Related records shall remain consistent after successful operations.
7. Critical updates should use temporary files where appropriate to reduce the risk of data loss.

## 11.8 Error Handling

The application shall handle common file-related errors, including:

- File not found.
- File permission errors.
- File opening failures.
- Reading and writing failures.
- Empty data files.
- Incomplete or corrupted records.

Appropriate error messages shall be displayed when file operations fail.

## 11.9 Summary

File management provides the persistent storage foundation of the application. Proper use of C file handling functions will help maintain reliable records and support the major reservation and management operations.
