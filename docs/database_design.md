# Database Design

This document outlines the database design for the Fitness Center Management System.

## Entity-Relationship (ER) Diagram

*As I am a large language model, I am unable to create visual diagrams. Below is a textual description of the entities and their relationships.*

The database consists of four main entities:

*   **Members**: Represents a member of the fitness center.
*   **Instructors**: Represents a fitness instructor.
*   **FitnessClasses**: Represents a fitness class offered by the center.
*   **Registrations**: Represents a member's registration for a fitness class.

The relationships between these entities are as follows:

*   An **Instructor** can teach multiple **FitnessClasses**, but each **FitnessClass** is taught by only one **Instructor**. (One-to-Many relationship)
*   A **Member** can register for multiple **FitnessClasses**, and a **FitnessClass** can have multiple **Members** registered. (Many-to-Many relationship, implemented through the **Registrations** table)

## Relational Schema

### Members
*   `MemberID` (INTEGER, PRIMARY KEY, AUTOINCREMENT)
*   `Name` (TEXT, NOT NULL)
*   `Email` (TEXT, NOT NULL, UNIQUE)
*   `Phone` (TEXT)
*   `DateOfBirth` (TEXT)
*   `MembershipType` (TEXT, CHECK IN ('Basic', 'Premium', 'VIP'))
*   `JoinDate` (TEXT, NOT NULL)
*   `Status` (TEXT, CHECK IN ('Active', 'Inactive'))

### Instructors
*   `InstructorID` (INTEGER, PRIMARY KEY, AUTOINCREMENT)
*   `Name` (TEXT, NOT NULL)
*   `Email` (TEXT, NOT NULL, UNIQUE)
*   `Phone` (TEXT)
*   `Specialization` (TEXT)
*   `HireDate` (TEXT, NOT NULL)

### FitnessClasses
*   `ClassID` (INTEGER, PRIMARY KEY, AUTOINCREMENT)
*   `ClassName` (TEXT, NOT NULL)
*   `Date` (TEXT, NOT NULL)
*   `Time` (TEXT, NOT NULL)
*   `MaxCapacity` (INTEGER, NOT NULL)
*   `InstructorID` (INTEGER, FOREIGN KEY to Instructors.InstructorID)

### Registrations
*   `RegistrationID` (INTEGER, PRIMARY KEY, AUTOINCREMENT)
*   `MemberID` (INTEGER, FOREIGN KEY to Members.MemberID)
*   `ClassID` (INTEGER, FOREIGN KEY to FitnessClasses.ClassID)
*   `RegistrationDate` (TEXT, NOT NULL)
*   `Status` (TEXT, CHECK IN ('Registered', 'Attended', 'Cancelled'))
