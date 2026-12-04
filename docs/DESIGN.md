# Application and Database Design

## 1. Architecture

The application uses Java 25, Maven, MySQL and native JDBC. Its layered architecture separates the console interface, business logic and persistence without a web framework, ORM, separate controller or authentication system.

```mermaid
flowchart TD
    UI[ConsoleMenu] --> S[Services]
    S --> D[DAO classes]
    D --> C[DatabaseConnection]
    C --> DB[(MySQL)]
```

| Package | Responsibility |
| --- | --- |
| model | Customer, classroom, booking and related types |
| dao | SQL, prepared statements and JDBC mapping |
| service | Validation, filtering and business rules |
| ui | Console menus and user input |
| util | Database connection configuration |

`Main` initializes the database connection configuration and constructs the DAOs, services and console interface. `ConsoleMenu` calls services, services call DAO classes, and DAOs execute SQL through JDBC. Domain models are shared across layers.

## 2. UML class diagram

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
    class Equipment {
        <<enumeration>>
        PROJECTOR
        WHITEBOARD
        COMPUTERS
        VIDEO_CONFERENCE
    }
    class CustomerType {
        <<enumeration>>
        INDIVIDUAL
        COMPANY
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

`Customer` defines shared fields and an abstract `getType()` method, implemented by each subclass. Both customer types share the `customers` table; the DAO maps the stored customer type to the corresponding Java subclass. Domain objects use private final fields, constructor validation and getters for encapsulation. `Booking` references related records by ID. Classroom equipment is represented by a set of `Equipment` enum values to prevent duplicates.

## 3. Database design

Database: classroom_rental.

```mermaid
erDiagram
    CUSTOMERS ||--o{ BOOKING_USERS : has
    CUSTOMERS ||--o{ BOOKINGS : reserves
    BOOKING_USERS ||--o{ BOOKINGS : creates
    CLASSROOMS ||--o{ BOOKINGS : receives
    CLASSROOMS ||--o{ CLASSROOM_EQUIPMENT : contains
    CUSTOMERS {
        bigint id PK
        varchar name
        varchar email
        varchar customer_type
    }
    BOOKING_USERS {
        bigint id PK
        bigint customer_id FK
        varchar name
        varchar email
    }
    CLASSROOMS {
        bigint id PK
        varchar name
        int capacity
        boolean is_accessible
    }
    CLASSROOM_EQUIPMENT {
        bigint classroom_id PK,FK
        varchar equipment PK
    }
    BOOKINGS {
        bigint id PK
        bigint customer_id FK
        bigint classroom_id FK
        bigint booking_user_id FK
        datetime start_time
        datetime end_time
        varchar comments
    }
```

- Primary keys are generated for customers, booking users, classrooms and bookings.
- The SQL column is named `is_accessible` because `ACCESSIBLE` is a reserved MySQL keyword; the Java field remains `accessible`.
- Classroom names are unique. Capacity must be positive. Equipment has a composite primary key (classroom_id, equipment).
- Foreign keys protect relationships between records. Booking user ownership is validated by the service and a composite foreign key referencing the unique `(customer_id, id)` pair in `booking_users`.
- Booking end times must be later than start times. Comments may be null. Reservation times use local date/time at minute precision.
- The seed script initializes 20 fictional classrooms, two customers and two booking users.
- Database connection settings are supplied through the `DB_URL`, `DB_USER` and `DB_PASSWORD` environment variables rather than embedded credentials.
- Booking indexes cover classroom/time, customer/start time and start time to support availability queries and reports.

## 4. Supporting classes

| Class | Purpose |
| --- | --- |
| Main | Start the application and construct dependencies |
| ConsoleMenu | Display menus and read validated input |
| CustomerService | Register customers and their booking users |
| ClassroomService | Maintain classroom details and search for matching available rooms |
| BookingService | Validate and create bookings, cancel bookings and list reservations |
| CustomerDao | Persist customers and map their types |
| BookingUserDao | Persist booking users and look up users by customer |
| ClassroomDao | Read and update rooms and equipment |
| BookingDao | Query, insert and delete bookings |
| DatabaseConnection | Open JDBC connections using environment variables |

The persistence layer consists of concrete DAO classes with operations specific to each domain entity. JDBC prepared statements bind values, and try-with-resources closes connections, statements and result sets.

## 5. Availability and booking rules

Availability searches and booking creation follow this workflow:

1. The service validates the requested start/end times and minimum capacity.
2. The DAOs retrieve classrooms and conflicting classroom IDs from MySQL.
3. Java streams filter rooms by capacity, required equipment, accessibility and existing conflicts.
4. Suitable rooms are sorted by capacity, name and ID.
5. The console records the selected classroom, customer, booking user and optional comments.
6. The booking service validates the customer and booking-user relationship.
7. The booking DAO rechecks classroom suitability and availability within a transaction before inserting the reservation.

Two time ranges overlap if both conditions are true:

```java
existingStart.isBefore(requestedEnd)
    && existingEnd.isAfter(requestedStart)
```

Equivalent SQL condition (parameter order: classroom ID, requested end, requested start):

```sql
WHERE classroom_id = ?
  AND start_time < ?
  AND end_time > ?
```

A booking ending at 12:00 does not overlap one starting at 12:00. The same time range can be booked in a different classroom.

Availability results do not reserve rooms. `BookingDao.create()` uses a transaction on a single connection with auto-commit disabled. It locks the classroom row using `SELECT ... FOR UPDATE`, revalidates the room requirements and executes a locking conflict query. When the request is valid, the booking is inserted and the transaction commits; SQL or runtime exceptions trigger rollback. All application booking inserts follow this path. This design serializes booking attempts for the same classroom when callers use the application's transaction protocol; direct SQL inserts outside this protocol are not protected by an overlap constraint.

## 6. Console menu

1. Register customer
2. Register booking user
3. List classrooms
4. Update classroom
5. Search available classrooms
6. Create booking (search and select a suitable room)
7. View bookings by classroom
8. View bookings by customer
9. View upcoming bookings
10. Cancel booking
0. Exit

Registration and booking creation use SQL `INSERT`, classroom maintenance uses `UPDATE`, availability and reports use `SELECT`, and cancellation uses `DELETE`. Classroom updates replace the equipment set within a transaction. The application maintains a fixed 20-room inventory. Cancellation permanently removes the selected booking after confirmation. Booking user selection records attribution rather than authenticated identity.

## 7. Testing

JUnit tests cover connection configuration, domain validation, overlap rules, classroom requirements, availability filtering and console input. The opt-in MySQL integration tests exercise the persistence and service layers and an end-to-end console booking workflow. The full local test suite passed all 41 tests. Transactional locking is part of the implementation; a dedicated concurrent stress test is not included in the recorded suite.

See [application requirements and verification](REQUIREMENTS.md) and [installation and usage](../README.md).
