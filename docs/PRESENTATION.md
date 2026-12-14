# Classroom Rental App

**Java SE Project Test**  
**Anas Mokayad**

[Application repository](https://github.com/jackaldzn-blip/classroom-rental-app) · [Project specification](https://github.com/Elnaz-Azizi/project-test-1/blob/main/ProjectTest_ClassRoomRentalApp.md) · [Technical design](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/docs/DESIGN.md)

## 1. Project overview

The Classroom Rental App manages reservations for a training facility with 20 classrooms. Companies and individuals can reserve rooms according to their capacity, equipment, accessibility and availability requirements.

The solution is a Java SE console application with persistent MySQL storage through JDBC. The main challenge is ensuring that a classroom meets the customer's requirements and cannot be reserved twice for overlapping time intervals.

| Functional area | Implementation |
|---|---|
| Customers | Individual and company registration; associated booking users |
| Classrooms | Fixed inventory of 20 rooms; editable name, capacity, equipment and accessibility |
| Availability | Filtering by date, time and room facilities |
| Reservations | Creation, optional comments, overlap protection and cancellation |
| Reports | Bookings by classroom, customer and upcoming start time |
| Persistence | MySQL, JDBC, prepared statements and transactions |

**Technology:** Java 25 · Maven · MySQL 8.4 · JDBC / Connector/J · JUnit 5 · Git

### Application architecture

The application separates user interaction, business rules and database access so that each component has a clearly defined responsibility. The following diagram illustrates the direction of dependencies from the entry point to MySQL and how domain objects are shared across the layers.

```mermaid
flowchart TD
    M[Main] --> UI[ConsoleMenu]
    UI --> S[Service layer]
    S --> D[DAO layer]
    D --> C[DatabaseConnection / JDBC]
    C --> DB[(MySQL)]
    UI -. uses .-> DM[Domain models]
    S -. uses .-> DM
    D -. maps .-> DM
```

| Package | Responsibility |
|---|---|
| `model` | Domain entities, validation and enums |
| `service` | Business logic and coordination |
| `dao` | SQL, data mapping and transactions |
| `ui` | Console interaction and input handling |
| `util` | Database connectivity |
| `Main.java` | Application entry point and dependency initialization |

The layered architecture separates presentation, business logic and data access. This keeps SQL out of the console interface and makes core business logic reusable and easier to test. Native JDBC is used rather than an ORM because the project is designed to demonstrate Java SE and SQL fundamentals.

### Dependency initialization

[`Main.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/Main.java) connects the layers using constructor dependency injection. Rather than allowing services to construct their own database dependencies, the entry point creates the DAOs and supplies them to the services. This keeps object construction separate from business logic without introducing a framework.

```java
CustomerDao customerDao = new CustomerDao(database);
BookingUserDao bookingUserDao = new BookingUserDao(database);
ClassroomDao classroomDao = new ClassroomDao(database);
BookingDao bookingDao = new BookingDao(database);

CustomerService customers = new CustomerService(customerDao, bookingUserDao);
ClassroomService classrooms = new ClassroomService(classroomDao, bookingDao);
BookingService bookings = new BookingService(bookingDao, bookingUserDao,
        customers, classrooms);
```

### UML class diagram

The domain model distinguishes the customer who rents a classroom from the booking user who acts on the customer’s behalf. A booking connects these two entities to a classroom and a time interval. The diagram also illustrates customer inheritance and one-to-many relationships.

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
        +meetsRequirements(int, Set, boolean) boolean
    }
    class Booking {
        -long id
        -long classroomId
        -long customerId
        -long bookingUserId
        -LocalDateTime startTime
        -LocalDateTime endTime
        -String comments
        +overlaps(LocalDateTime, LocalDateTime) boolean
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

### Object-oriented implementation

The assignment requires encapsulation, abstraction, inheritance and polymorphism. The customer hierarchy demonstrates these principles in a single business operation: registering either an individual or a company through a shared service and persistence method.

[`Customer.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/model/Customer.java) — The abstract parent class centralises common customer attributes. Private, final fields prevent uncontrolled modification, while the abstract class prevents creation of an unspecified customer type.

```java
public abstract class Customer {
    private final long id;
    private final String name;
    private final String email;
```

The parent also defines an abstract method so that every concrete customer type must identify its category without duplicating the common attributes.

```java
public abstract CustomerType getType();
```

[`CompanyCustomer.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/model/CompanyCustomer.java) — The company subclass implements that contract and delegates shared initialization and validation to the parent constructor using `super`. The individual subclass follows the same pattern with a different customer type.

```java
public class CompanyCustomer extends Customer {
    public CompanyCustomer(long id, String name, String email) {
        super(id, name, email);
    }

    @Override
    public CustomerType getType() {
        return CustomerType.COMPANY;
    }
}
```

[`CustomerService.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/service/CustomerService.java) — The registration service selects the appropriate concrete class based on the requested customer type. Both objects can be assigned to a `Customer` reference and passed to the same DAO method, demonstrating polymorphism in an actual application workflow.

```java
Customer customer = switch (type) {
    case INDIVIDUAL -> new IndividualCustomer(0, name, email);
    case COMPANY -> new CompanyCustomer(0, name, email);
};
return customers.create(customer);
```

| OOP principle | Application |
|---|---|
| Encapsulation | Private final fields, validated constructors and getters protect domain state. |
| Abstraction | `Customer` defines shared attributes and an abstract `getType()` contract. |
| Inheritance | Both customer subclasses reuse the parent constructor and attributes. |
| Polymorphism | One `Customer` reference and DAO method support both concrete customer types. |

The ID `0` identifies a new, unsaved object; MySQL generates its persistent identifier.

## 2. Live demonstration

### Application startup

The application is launched through Maven. At startup, `Main` verifies connectivity to MySQL, constructs the DAOs and services, and initializes the console interface.

```powershell
mvn -q compile exec:java
```

The console menu exposes the implemented customer, classroom and booking operations without requiring a graphical interface.

```text
CLASSROOM RENTAL APPLICATION

CUSTOMERS
 1. Register customer
 2. Register booking user

CLASSROOMS
 3. List classrooms
 4. Update classroom
 5. Search available classrooms

BOOKINGS
 6. Create booking
 7. View bookings by classroom
 8. View bookings by customer
 9. View upcoming bookings
10. Cancel booking

 0. Exit
```

### Reservation scenario

This demonstration represents a company organising a training session for 25 participants. It covers registration, classroom suitability, reservation creation and retrieval of stored data. All sample customer details are fictional.

| Field | Example value |
|---|---|
| Customer type | Company (`2`) |
| Customer | Interview Training AB |
| Email | interview@example.org |
| Booking user | Demo User — demo@example.org |
| Start | `2030-01-15 10:00` |
| End | `2030-01-15 12:00` |
| Minimum capacity | 25 |
| Equipment | `1,2` — projector and whiteboard |
| Accessibility required | `y` |
| Comments | Bring laptops |

| Operation | Application behaviour |
|---|---|
| Register customer (`1`) | Creates a company and returns its generated ID. |
| Register booking user (`2`) | Associates a booking user with the customer. |
| List classrooms (`3`) | Displays classroom facilities. |
| Create booking (`6`) | Lists suitable available rooms; selected room, customer and booking-user IDs are associated with the reservation. |
| Customer bookings (`8`) | Displays the new reservation and its comments. |
| Upcoming bookings (`9`) | Displays future reservations in chronological order. |

With the original seed data and no conflicting reservations, Classroom 11 (25 seats, projector, whiteboard, accessible) is one suitable room. Actual IDs and results depend on the current database contents.

### Error handling and booking conflicts

A successful reservation alone does not establish that the business rules are enforced. The following scenarios verify how the application responds to invalid input, unsuitable selections and conflicting requests.

| Scenario | Expected application behaviour |
|---|---|
| Availability search for `2030-01-15 10:30`–`11:30` with the same requirements | The reserved classroom is excluded from the available results. |
| Capacity `0` during search | `Error: Enter a positive whole-number capacity.` |
| End time before start time | `Error: Booking start must be before its end.` |
| Selecting a room outside the available results | `Error: Select a classroom from the available results.` |
| Concurrent conflicting booking at the persistence layer | `Classroom is already booked for this time.` |

The console returns to the menu after validation errors. The availability search and transactional conflict check provide separate safeguards.

### Database persistence

The reservation must remain available after the Java application closes. The relational model stores customers, booking users, classroom facilities and bookings independently while preserving their relationships through keys.

```mermaid
erDiagram
    CUSTOMERS ||--o{ BOOKING_USERS : has
    CUSTOMERS ||--o{ BOOKINGS : reserves
    BOOKING_USERS ||--o{ BOOKINGS : creates
    CLASSROOMS ||--o{ BOOKINGS : receives
    CLASSROOMS ||--o{ CLASSROOM_EQUIPMENT : contains
```

The relational database contains five tables. Primary keys identify records, foreign keys preserve relationships, and a composite key prevents duplicate classroom equipment.

The first database inspection confirms that the schema exists and the initial inventory contains 20 classrooms. These are inspection queries for the demonstration, rather than excerpts from the Java application.

```sql
USE classroom_rental;
SHOW TABLES;
SELECT COUNT(*) AS classroom_count FROM classrooms;
```

The following join retrieves the reservation together with its related customer, booking user and classroom. It demonstrates that the console operation created persistent, correctly associated records rather than merely displaying an in-memory object.

```sql
SELECT b.id AS booking_id,
       c.name AS customer,
       u.name AS booking_user,
       r.name AS classroom,
       b.start_time, b.end_time, b.comments
FROM bookings b
JOIN customers c ON c.id = b.customer_id
JOIN booking_users u
    ON u.id = b.booking_user_id AND u.customer_id = b.customer_id
JOIN classrooms r ON r.id = b.classroom_id
WHERE c.email = 'interview@example.org'
ORDER BY b.id DESC;
```

These inspection queries demonstrate the persisted reservation and its relationships. Cancellation through option `10` deletes the selected booking after confirmation.

## 3. Code walkthrough

### 3.1. Collections, streams and lambda expressions

A room can be available during the requested interval but still be unsuitable because of its capacity, equipment or accessibility. The availability service combines existing booking conflicts with classroom requirements to return only suitable rooms. This also demonstrates the assignment’s collections and functional programming requirements.

[`ClassroomService.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/service/ClassroomService.java) — `filterAvailable()` receives the classroom inventory and conflicting classroom IDs. Its stream pipeline excludes occupied rooms, applies facility requirements and sorts the results in a single operation.

```java
static List<Classroom> filterAvailable(List<Classroom> rooms, Set<Long> conflicts,
                                       int minimumCapacity, Set<Equipment> equipment,
                                       boolean accessibilityRequired) {
    return rooms.stream()
            .filter(room -> !conflicts.contains(room.getId()))
            .filter(room -> room.meetsRequirements(minimumCapacity, equipment,
                    accessibilityRequired))
            .sorted(Comparator.comparingInt(Classroom::getCapacity)
                    .thenComparing(Classroom::getName)
                    .thenComparingLong(Classroom::getId))
            .toList();
}
```

[`Classroom.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/model/Classroom.java) — The model encapsulates the facility-matching rule in `meetsRequirements()`. This keeps the rule reusable in both the availability search and the final booking validation. Its return expression is:

```java
return capacity >= minimumCapacity
        && equipment.containsAll(requiredEquipment)
        && (!accessibilityRequired || accessible);
```

- `List<Classroom>` represents the classroom inventory.
- `Set<Long>` contains unique IDs of classrooms with conflicting reservations.
- `Set<Equipment>` prevents duplicate equipment values.
- The first lambda excludes occupied rooms; the second checks their facilities.
- The comparator returns the smallest suitable rooms first, with deterministic tie-breakers.

Java filtering demonstrates the assignment's functional programming requirements. With 20 classrooms, loading the inventory is reasonable; a larger system could move more filtering into SQL.

### 3.2. Booking overlap detection

Preventing double-booking requires detecting every kind of time overlap, including partial overlap, identical reservations and intervals contained within other intervals. Comparing only the start times would miss several of these cases.

[`Booking.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/model/Booking.java) — The `overlaps()` method validates the requested interval and implements a general overlap rule with two strict comparisons.

```java
public boolean overlaps(LocalDateTime start, LocalDateTime end) {
    if (start == null || end == null || !start.isBefore(end)) {
        throw new IllegalArgumentException("Requested start must be before its end.");
    }
    return startTime.isBefore(end) && endTime.isAfter(start);
}
```

Two reservations overlap when the existing start is before the requested end **and** the existing end is after the requested start.

| Existing booking | Requested booking | Conflict |
|---|---|---|
| 10:00–12:00 | 09:00–10:00 | No |
| 10:00–12:00 | 09:00–11:00 | Yes |
| 10:00–12:00 | 10:30–11:30 | Yes |
| 10:00–12:00 | 10:00–12:00 | Yes |
| 10:00–12:00 | 12:00–13:00 | No |

Strict comparisons permit adjacent bookings. The same condition is implemented in SQL, where the classroom ID determines which reservations can conflict.

### 3.3. Transactional booking protection

Availability search results are not reservations. Two users can receive the same available result before either saves a booking. To prevent this race condition, the persistence layer performs a final suitability and conflict check while holding a database lock, then inserts the reservation within the same transaction.

[`BookingDao.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/dao/BookingDao.java) — selected excerpts from `create()`.

**1. Transaction initialization and classroom locking**

The JDBC connection switches off auto-commit so that the lock, validation and insertion belong to a single transaction.

```java
connection.setAutoCommit(false);
```

The DAO then retrieves the selected classroom with locking enabled (`true`) and checks that its facilities still meet the original request. The room lock serializes booking attempts for that classroom.

```java
Classroom room = ClassroomDao.findById(connection, booking.getClassroomId(), true)
        .orElseThrow(() -> new IllegalArgumentException("Classroom not found."));
if (!room.meetsRequirements(minimumCapacity, requiredEquipment, accessibilityRequired)) {
    throw new IllegalArgumentException("Classroom no longer meets the requirements.");
}
```

**2. Conflict detection**

After acquiring the room lock, the DAO runs a locking query using the same overlap rule as the Java model. Binding the classroom ID and requested times restricts the check to relevant reservations and separates SQL instructions from parameter values.

```java
String conflictSql = """
        SELECT id FROM bookings
        WHERE classroom_id = ? AND start_time < ? AND end_time > ?
        FOR UPDATE
        """;
try (PreparedStatement statement = connection.prepareStatement(conflictSql)) {
    statement.setLong(1, booking.getClassroomId());
    statement.setObject(2, booking.getEndTime());
    statement.setObject(3, booking.getStartTime());
    try (ResultSet result = statement.executeQuery()) {
        if (result.next()) {
            throw new IllegalArgumentException("Classroom is already booked for this time.");
        }
    }
}
```

**3. Reservation insertion**

Only when the room passes both checks does the DAO prepare the insertion. The six parameters represent the relationships, reservation interval and optional comments.

```java
String insertSql = """
        INSERT INTO bookings (classroom_id, customer_id, booking_user_id,
                              start_time, end_time, comments)
        VALUES (?, ?, ?, ?, ?, ?)
        """;
```

After binding the booking fields, executing the insert and retrieving its generated ID, the DAO commits the transaction. Exceptions trigger rollback:

```java
    connection.commit();
    return id;
} catch (SQLException | RuntimeException exception) {
    try {
        connection.rollback();
    } catch (SQLException rollbackError) {
        exception.addSuppressed(rollbackError);
    }
    throw exception;
}
```

The sequence diagram illustrates the effect of this transaction when two requests attempt to reserve the same classroom for overlapping intervals. The second request waits for the first to commit, then detects the newly created reservation.

```mermaid
sequenceDiagram
    participant A as Request A
    participant DB as MySQL
    participant B as Request B
    A->>DB: Lock classroom row
    B->>DB: Attempt same lock (waits)
    A->>DB: Recheck facilities and conflicts
    A->>DB: Insert booking and commit
    DB-->>B: Classroom lock acquired
    B->>DB: Recheck conflicts
    DB-->>B: Overlapping reservation found
    B->>DB: Rollback
```

This protects bookings created through the application's locking protocol. Direct SQL inserts that bypass this protocol are not covered by an overlap constraint.

### 3.4. Business rules and database integrity

A booking user must belong to the customer for whom the reservation is created. Otherwise, a valid user ID could still produce an inconsistent business relationship. The application protects this rule at both the service and database levels.

[`BookingService.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/service/BookingService.java) — `createBooking()` first verifies that the customer and booking user exist, then compares their customer identifiers before allowing persistence.

```java
customers.requireCustomer(booking.getCustomerId());
BookingUser user = users.findById(booking.getBookingUserId())
        .orElseThrow(() -> new IllegalArgumentException("Booking user not found."));
if (user.getCustomerId() != booking.getCustomerId()) {
    throw new IllegalArgumentException("Booking user does not belong to the selected customer.");
}
```

The service validates booking-user ownership. The database independently enforces the same relationship through a composite foreign key in [`schema.sql`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/sql/schema.sql):

```sql
CONSTRAINT fk_booking_user_customer FOREIGN KEY (customer_id, booking_user_id)
    REFERENCES booking_users(customer_id, id),
```

### 3.5. JDBC and safe persistence

Customer registration demonstrates the complete transition from a Java domain object to a permanent SQL record. It also illustrates safe parameter binding, automatic resource cleanup and retrieval of the database-generated identifier. These mechanisms underpin the application’s CRUD operations.

[`CustomerDao.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/main/java/classroomrental/dao/CustomerDao.java) — The `create()` method accepts either customer subtype, binds its attributes to an SQL insert, and returns the generated primary key to the service.

```java
public long create(Customer customer) throws SQLException {
    String sql = "INSERT INTO customers (name, email, customer_type) VALUES (?, ?, ?)";
    try (Connection connection = database.open();
         PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
        statement.setString(1, customer.getName());
        statement.setString(2, customer.getEmail());
        statement.setString(3, customer.getType().name());
        statement.executeUpdate();
        try (ResultSet keys = statement.getGeneratedKeys()) {
            if (keys.next()) {
                return keys.getLong(1);
            }
            throw new SQLException("Customer ID was not generated.");
        }
    }
}
```

Prepared statements separate SQL from user-supplied values, try-with-resources closes JDBC resources automatically, and generated keys connect new Java objects to their database records. Credentials are supplied through environment variables rather than hardcoded in the repository.

## 4. Testing and version control

Automated tests verify that the implementation behaves as intended, particularly at the boundaries of booking intervals. The distinction between overlapping and adjacent reservations is important because incorrectly rejecting adjacent bookings would unnecessarily reduce classroom availability.

[`BookingTest.java`](https://github.com/jackaldzn-blip/classroom-rental-app/blob/main/src/test/java/classroomrental/model/BookingTest.java) — `allowsAdjacentBookings()` verifies both boundaries of an existing reservation: a booking ending exactly when it starts and a booking starting exactly when it ends must both be accepted as non-overlapping.

The test fixture in the same class establishes an existing reservation from 10:00 to 12:00.

```java
private final LocalDateTime start = LocalDateTime.of(2030, 1, 15, 10, 0);
private final LocalDateTime end = start.plusHours(2);
private final Booking booking = new Booking(1, 1, 2, 3, start, end, null);
```

The two assertions then check that reservations touching either boundary do not overlap.

```java
@Test
void allowsAdjacentBookings() {
    assertFalse(booking.overlaps(start.minusHours(1), start));
    assertFalse(booking.overlaps(end, end.plusHours(1)));
}
```

| Verification | Recorded result |
|---|---:|
| Unit tests | 39 |
| MySQL integration tests | 2 |
| Total passed | 41 |
| Failures, errors and skipped tests | 0 |

The unit tests cover domain validation, overlap detection, availability filtering, connection configuration and console input. The integration tests exercise database persistence, services and the complete console booking workflow.

Development followed six stages: requirements analysis, architecture and database design, Maven and database setup, core implementation, console integration, and final verification. Small commits and merged feature branches demonstrate incremental development.

| Example commit | Implementation |
|---|---|
| [`62cddcb`](https://github.com/jackaldzn-blip/classroom-rental-app/commit/62cddcb81583349a7fa70a09ca2965cd4d403ed7) | Customer domain model |
| [`7f205d1`](https://github.com/jackaldzn-blip/classroom-rental-app/commit/7f205d159370603ad7f26f33f4aff546296629d1) | Booking DAO and JDBC operations |
| [`e735871`](https://github.com/jackaldzn-blip/classroom-rental-app/commit/e73587101f358b39bca4575f9fffdbcc748b1344) | Booking service rules |
| [`a4ce604`](https://github.com/jackaldzn-blip/classroom-rental-app/commit/a4ce604569c25494fa07a6912fd1523f4fda9fa8) | Final testing and documentation merge |

## 5. Technical decisions and future improvements

| Design decision | Rationale |
|---|---|
| Separate customer and booking user | A company can have multiple people making reservations on its behalf. |
| Abstract customer model | Shares common attributes and demonstrates inheritance and polymorphism. An enum-only model is another viable option for the current simple customer types. |
| Constructor dependency injection | `Main` constructs dependencies and passes DAOs to services without requiring Spring. |
| Separate classroom equipment table | Models multiple equipment types without storing comma-separated values. |
| Model and service validation | Models enforce valid state; services enforce operation-specific rules, such as rejecting new bookings in the past. |
| Database constraints | Protect referential integrity independently of the console. |
| Transactional locking | Prevents overlapping reservations through the application booking protocol. |

A development challenge was the reserved MySQL keyword `ACCESSIBLE`. The SQL column was renamed `is_accessible`, while the Java field remained `accessible`. The schema, seed data and documentation were updated consistently.

Potential extensions include authentication and authorization, cancellation history, pagination and SQL-based filtering for larger inventories, database connection pooling, and a dedicated concurrent booking stress test.

The current application serves one facility with a fixed classroom inventory. Booking users provide attribution rather than authenticated identity. Cancellation permanently removes the booking. The recorded test results do not include a dedicated concurrency stress test.

## References

### Project documentation

- Elnaz Azizi. [Java SE Project Test — Classroom Rental App](https://github.com/Elnaz-Azizi/project-test-1/blob/main/ProjectTest_ClassRoomRentalApp.md).
- [Java SE Project Test — Submission and Evaluation Guide](https://github.com/Elnaz-Azizi/project-test-1/blob/main/README.md).
- [Classroom Rental App — README](../README.md).
- [Functional Requirements and Verification](REQUIREMENTS.md).
- [Application Architecture and Database Design](DESIGN.md).
- [Application source code](../src/main/java/classroomrental) and [automated tests](../src/test/java/classroomrental).
- [Database schema](../sql/schema.sql) and [seed data](../sql/seed.sql).

### Technical documentation

- Oracle. [Java SE 25 API — Stream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html).
- Oracle. [Java SE 25 API — JDBC Connection](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Connection.html).
- MySQL. [MySQL 8.4 Reference Manual — InnoDB Locking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html).
- Apache Maven. [Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).
- JUnit. [JUnit 5.13.4 User Guide](https://docs.junit.org/5.13.4/user-guide/).
- Pro Git. [Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging).
