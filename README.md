# Fitness Center Management System

A comprehensive, console-based application designed to manage a fitness center's daily operations. Built with Python and SQLite, this system handles member administration, class scheduling, registrations, and advanced reporting, all from a user-friendly command-line interface.

## Key Features

The system is structured into several key modules, providing a robust set of functionalities as required by the project guidelines.

### Core Functionalities
- **Member Management:** Add, update, and deactivate members. Search for members by various criteria (ID, name, email, etc.).
- **Class & Instructor Management:** Schedule new fitness classes, assign instructors, and manage the class catalog.
- **Registration Management:** Register members for classes, cancel registrations, and mark attendance. The system enforces business rules such as checking for active memberships, preventing duplicate registrations, and respecting class capacity limits.

### Advanced Features
- **Advanced Reporting:** The system can generate a variety of insightful reports:
    - **Popular Classes Report:** Ranks classes by the number of registered members.
    - **Instructor Workload Report:** Shows the number of classes assigned to each instructor.
    - **Member Attendance Report:** Provides attendance status for all members in a specific class.
- **Waitlist System:** If a member tries to register for a class that is already at maximum capacity, they are given the option to join a waitlist. If a spot opens up, the first person on the waitlist is automatically registered for the class.

## Database Schema

The backend is powered by a SQLite database with a relational schema designed to be efficient and maintain data integrity.

```sql
-- Members Table
CREATE TABLE Members (
    MemberID INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT NOT NULL,
    Email TEXT NOT NULL UNIQUE,
    Phone TEXT,
    DateOfBirth TEXT,
    MembershipType TEXT CHECK(MembershipType IN ('Basic', 'Premium', 'VIP')),
    JoinDate TEXT NOT NULL,
    Status TEXT CHECK(Status IN ('Active', 'Inactive'))
);

-- Instructors Table
CREATE TABLE Instructors (
    InstructorID INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT NOT NULL,
    Email TEXT NOT NULL UNIQUE,
    Phone TEXT,
    Specialization TEXT,
    HireDate TEXT NOT NULL
);

-- FitnessClasses Table
CREATE TABLE FitnessClasses (
    ClassID INTEGER PRIMARY KEY AUTOINCREMENT,
    ClassName TEXT NOT NULL,
    Date TEXT NOT NULL,
    Time TEXT NOT NULL,
    MaxCapacity INTEGER NOT NULL,
    InstructorID INTEGER,
    FOREIGN KEY (InstructorID) REFERENCES Instructors(InstructorID)
);

-- Registrations Table
CREATE TABLE Registrations (
    RegistrationID INTEGER PRIMARY KEY AUTOINCREMENT,
    MemberID INTEGER,
    ClassID INTEGER,
    RegistrationDate TEXT NOT NULL,
    Status TEXT CHECK(Status IN ('Registered', 'Attended', 'Cancelled')),
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID),
    FOREIGN KEY (ClassID) REFERENCES FitnessClasses(ClassID)
);

-- Waitlist Table
CREATE TABLE Waitlist (
    WaitlistID INTEGER PRIMARY KEY AUTOINCREMENT,
    MemberID INTEGER,
    ClassID INTEGER,
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID),
    FOREIGN KEY (ClassID) REFERENCES FitnessClasses(ClassID),
    UNIQUE(MemberID, ClassID)
);
```

## Getting Started

To get the application running locally, follow these steps.

### Prerequisites
- Python 3.x

### Installation & Execution
1.  Clone the private repository (this would be the instruction for someone you grant access to).
2.  Navigate to the project's root directory.
3.  Run the main application:
    ```bash
    python3 -m src.main
    ```
    The application will automatically create and populate the `fitness_center.db` database file on its first run.

### Running Tests
The project includes a suite of unit tests to ensure functionality and reliability. To run the tests:
```bash
# Run all tests
python3 -m unittest discover tests

# Run a specific test file
python3 -m unittest tests/test_member_management.py
```

*(Note to user: You can add screenshots or GIFs of the application in action here to make the README more engaging.)*
