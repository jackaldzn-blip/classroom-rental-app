# Classroom Rental App

Classroom Rental App is a Java SE console application for managing the reservations of a training facility with 20 classrooms. The application manages individual and company customers, classroom facilities, availability searches and bookings, with persistent storage in MySQL.

## Application features

- Customer registration for individuals and companies, with associated booking users.
- Management of classroom names, seating capacity, equipment and accessibility.
- Availability searches by time interval, capacity, required equipment and accessibility.
- Booking creation with optional comments and protection against overlapping reservations.
- Booking reports by classroom, customer and upcoming start time.
- Booking cancellation with confirmation.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Java 25 LTS | Application implementation |
| Maven | Dependency management, compilation and test execution |
| MySQL 8.4 | Relational data storage |
| JDBC / MySQL Connector/J | Database connectivity and SQL execution |
| JUnit 5 | Unit and integration testing |
| Git / GitHub | Version control |
| Mermaid | UML and database diagrams |

## Architecture and project structure

The application follows a layered architecture. The console interface calls services, services apply business rules, and DAO classes perform database operations through JDBC. Domain objects represent customers, classrooms and bookings across these layers.

```mermaid
flowchart TD
    UI[Console interface] --> S[Services]
    S --> D[DAO classes]
    D --> C[DatabaseConnection]
    C --> DB[(MySQL)]
```

| Location | Responsibility |
| --- | --- |
| `src/main/java/classroomrental/Main.java` | Application entry point and dependency initialization |
| `src/main/java/classroomrental/model/` | Domain classes and enums |
| `src/main/java/classroomrental/dao/` | SQL queries, persistence and transactions |
| `src/main/java/classroomrental/service/` | Business rules and availability filtering |
| `src/main/java/classroomrental/ui/` | Console menu and input validation |
| `src/main/java/classroomrental/util/` | Database connection configuration |
| `src/test/java/classroomrental/` | Unit and integration tests |
| `sql/` | Database schema and fictional seed data |
| `docs/` | Requirements and technical design |

## UML class diagram

```mermaid
classDiagram
    class Customer {
        <<abstract>>
        -long id
        -String name
        -String email
        +getType() CustomerType
    }
    class IndividualCustomer {
        +getType() CustomerType
    }
    class CompanyCustomer {
        +getType() CustomerType
    }
    class BookingUser {
        -long id
        -long customerId
        -String name
        -String email
    }
    class Classroom {
        -long id
        -String name
        -int capacity
        -boolean accessible
        -Set~Equipment~ equipment
        +meetsRequirements(minimumCapacity, requiredEquipment, accessibilityRequired) boolean
    }
    class Booking {
        -long id
        -long classroomId
        -long customerId
        -long bookingUserId
        -LocalDateTime startTime
        -LocalDateTime endTime
        -String comments
        +overlaps(start, end) boolean
    }
    class CustomerType {
        <<enumeration>>
        INDIVIDUAL
        COMPANY
    }
    class Equipment {
        <<enumeration>>
        PROJECTOR
        WHITEBOARD
        COMPUTERS
        VIDEO_CONFERENCE
    }
    Customer <|-- IndividualCustomer
    Customer <|-- CompanyCustomer
    Customer "1" -- "0..*" BookingUser
    Customer "1" -- "0..*" Booking
    BookingUser "1" -- "0..*" Booking
    Classroom "1" -- "0..*" Booking
    Classroom --> Equipment
    Customer --> CustomerType
```

The abstract `Customer` class provides shared customer attributes. Its subclasses, `IndividualCustomer` and `CompanyCustomer`, implement customer-specific type identification. Related database records are referenced by ID in the domain objects. Classroom equipment is represented by a set of enum values.

## Booking and availability

Availability is determined by filtering classrooms according to seating capacity, equipment, accessibility and existing reservations. Java streams filter the results and sort suitable rooms by capacity, name and ID.

Two reservations for the same classroom conflict when the existing start is before the requested end and the existing end is after the requested start. Adjacent reservations are permitted.

Booking creation uses a JDBC transaction that locks the classroom, rechecks its suitability and checks for conflicts before inserting a reservation. The booking user must belong to the selected customer. Database foreign keys provide additional protection for that relationship.

## Database

The `classroom_rental` database contains five tables: `customers`, `booking_users`, `classrooms`, `classroom_equipment` and `bookings`. The seed data provides 20 classrooms, two fictional customers and two booking users. SQL operations use prepared statements.

## Installation and configuration

### Prerequisites

- JDK 25
- Maven
- MySQL 8.4
- Git (for cloning the repository)

### Repository and database setup

```powershell
git clone https://github.com/jackaldzn-blip/classroom-rental-app.git
cd classroom-rental-app
mysql -u root -p
```

The following SQL client commands initialize a fresh database. File paths are relative to the repository root.

```sql
SOURCE sql/schema.sql;
USE classroom_rental;
SHOW TABLES;
SOURCE sql/seed.sql;
SELECT COUNT(*) AS classroom_count FROM classrooms;
```

The schema must be created successfully before seed data is imported. The seed script is intended for a fresh database and is not designed for repeated execution. The initial classroom count is 20.

A dedicated application account requires only SELECT, INSERT, UPDATE and DELETE privileges:

```sql
CREATE USER 'classroom_app'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
GRANT SELECT, INSERT, UPDATE, DELETE ON classroom_rental.* TO 'classroom_app'@'localhost';
EXIT;
```

### Connection settings

| Environment variable | Purpose |
| --- | --- |
| DB_URL | JDBC URL for the MySQL database |
| DB_USER | Application database username |
| DB_PASSWORD | Application database password |

Example configuration in Windows PowerShell:

```powershell
$env:DB_URL = 'jdbc:mysql://127.0.0.1:3306/classroom_rental'
$env:DB_USER = 'classroom_app'
$securePassword = Read-Host 'MySQL application password' -AsSecureString
$env:DB_PASSWORD = [System.Net.NetworkCredential]::new('', $securePassword).Password
Remove-Variable securePassword
```

Credentials are supplied through the process environment rather than stored in source code. The settings apply to the current terminal session and its child processes. The password can be cleared with `Remove-Item Env:DB_PASSWORD`.

## Running the application

```powershell
mvn -q compile exec:java
```

The application checks the database connection at startup and displays the following menu:

```text
CLASSROOM RENTAL APPLICATION
 1. Register customer
 2. Register booking user
 3. List classrooms
 4. Update classroom
 5. Search available classrooms
 6. Create booking
 7. View bookings by classroom
 8. View bookings by customer
 9. View upcoming bookings
10. Cancel booking
 0. Exit
```

### Operating behaviour

- Customer and booking user registration precede reservation creation.
- Classroom updates replace the room's name, capacity, accessibility and equipment selections.
- Booking times use the format `yyyy-MM-dd HH:mm`. Equipment is selected using comma-separated numbers; an empty selection represents no equipment requirement.
- Booking reports display reservation identifiers, related record identifiers, times and optional comments.
- Cancellation permanently removes the selected booking after confirmation.
- Invalid input and database operation failures during menu interactions produce error messages and return control to the menu.

## Testing

The test suite includes 39 unit tests and two MySQL integration tests.

```powershell
mvn clean test
```

Database integration tests are opt-in and require a configured local development database:

```powershell
$env:RUN_DB_TESTS = 'true'
mvn clean test
Remove-Item Env:RUN_DB_TESTS
```

| Verified full-suite result | Count |
| --- | ---: |
| Tests | 41 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |

Unit tests cover model validation, booking overlap rules, classroom filtering, connection configuration and console input. Integration tests exercise DAO and service operations and the end-to-end console booking workflow against MySQL. The integration tests create temporary fictional records and remove them after execution; interrupted execution or failed cleanup can leave temporary records or gaps in generated IDs.

## Scope and limitations

The application serves a single facility with a fixed classroom inventory. Booking user identifiers provide attribution rather than authentication. Times are stored as local date/time values at minute precision. Cancellation does not retain historical records. The application does not include payments, a web interface or external integrations.

## Development and documentation

Development was organized into six stages, with incremental commits and feature branches merged into `main`. The implementation is complete and the full test suite has passed locally.

- [Functional requirements and verification](docs/REQUIREMENTS.md)
- [Application architecture and database design](docs/DESIGN.md)
- [Project assignment](https://github.com/Elnaz-Azizi/project-test-1/blob/main/ProjectTest_ClassRoomRentalApp.md)
