# Application Requirements and Verification

## Purpose

Classroom Rental App supports a facility with 20 training classrooms rented by individual and company customers. The system maintains classroom facilities, identifies suitable rooms, records reservations and provides access to booking schedules.

## Functional requirements

| ID | Requirement | Application functionality |
| --- | --- | --- |
| FR01 | Register individual and company customers. | Customer registration (menu 1) |
| FR02 | Manage classrooms, capacity, equipment and accessibility. | Classroom list and update (menus 3–4) |
| FR03 | Search available classrooms by requirements. | Availability search (menu 5) |
| FR04 | Create bookings for customers and identify the booking user. | Booking user registration and booking creation (menus 2 and 6) |
| FR05 | Support optional booking comments. | Optional comments during booking creation |
| FR06 | Prevent overlapping bookings for the same classroom. | Availability filtering and transactional conflict validation |
| FR07 | View bookings by classroom. | Classroom booking report (menu 7) |
| FR08 | View bookings by customer. | Customer booking report (menu 8) |
| FR09 | View all upcoming bookings. | Upcoming booking report (menu 9) |
| FR10 | Store and retrieve data using SQL and JDBC. | MySQL persistence through DAO classes |
| FR11 | Provide a console-based user interface. | Numbered menu, input validation and error handling |

Booking cancellation (menu 10) is an additional feature that releases a reserved classroom by deleting the selected booking after confirmation.

## Business rules

- Classroom capacity is a positive integer.
- A booking begins before its end and cannot start in the past.
- Booking times use minute precision.
- A classroom must satisfy the requested capacity, equipment and accessibility requirements.
- Reservations for the same classroom cannot overlap. Adjacent reservations are permitted.
- A booking identifies a customer, classroom and booking user.
- The booking user must belong to the selected customer.
- Comments are optional.

## Technical requirements

| Area | Implementation |
| --- | --- |
| Object-oriented design | Encapsulated domain objects, abstract customer class, inheritance and polymorphism |
| Collections and functional programming | Lists, sets, streams, lambda expressions and comparators |
| Persistence | MySQL relational tables, JDBC, prepared statements and transactions |
| Error handling | Constructor and service validation, exception handling in console interactions |
| Documentation | README, UML class diagram, database ER diagram and technical design |
| Testing | JUnit unit tests and MySQL integration tests |
| Version control | Incremental commits and merged feature branches |

## Application scope

The application serves one facility with 20 predefined classrooms. Booking users are identified by their database IDs; the application does not implement authentication or authorization roles. Payments, web interfaces and external integrations are outside its scope. Sample data is fictional, and database connection credentials are supplied through environment variables.

## Development history

The implementation was organized into six completed stages:

1. Requirements analysis.
2. Application architecture, UML and database design.
3. Maven configuration and MySQL setup.
4. Domain models, DAO classes and services.
5. Console interface.
6. Integration testing and final documentation.

Implementation branches were merged into the main branch following development and local verification.

## Acceptance criteria

| Area | Expected behaviour |
| --- | --- |
| Customer registration | Both customer types are persisted with generated identifiers and correct types. |
| Classroom management | The initial inventory consists of 20 rooms; classroom updates persist. |
| Availability | Only rooms satisfying the requested facilities and time interval appear. |
| Reservation creation | A valid reservation is stored and linked to its customer, booking user and classroom. |
| Booking comments | Provided comments are retained; blank comments are optional. |
| Conflict detection | Overlapping reservations are rejected; adjacent reservations are permitted. |
| Classroom report | Reservations belonging to the selected classroom are displayed. |
| Customer report | Reservations belonging to the selected customer are displayed. |
| Upcoming report | Future bookings are displayed in chronological order. |
| Persistence | Stored records remain available across application sessions. |
| Input validation | Invalid menu options, dates, capacities and equipment selections produce understandable errors. |
| Cancellation | Declining confirmation preserves the reservation; confirming removes it. |

## Verification

The full automated test suite passed locally, including both MySQL integration tests.

| Test class | Tests |
| --- | ---: |
| DatabaseConnectionTest | 5 |
| CustomerTest | 4 |
| ClassroomTest | 6 |
| BookingTest | 8 |
| ClassroomServiceTest | 6 |
| ConsoleMenuTest | 10 |
| DaoIntegrationTest | 1 |
| ConsoleIntegrationTest | 1 |
| **Total** | **41** |

**Result:** 41 tests, 0 failures, 0 errors and 0 skipped.

The DAO integration test covers persistence, room updates, booking conflict checks, adjacent reservations, cancellation and service validation. The console integration test exercises registration, availability, reservation creation, reporting and cancellation through the application interface with a real MySQL database.

Application startup and the manual console workflow were also confirmed locally. Separate results for every manual acceptance criterion and the absence of the earlier JDBC shutdown warning were not recorded. The automated test result is the primary recorded verification evidence.

## Reference

- [Classroom Rental App assignment](https://github.com/Elnaz-Azizi/project-test-1/blob/main/ProjectTest_ClassRoomRentalApp.md)
- [Application and database design](DESIGN.md)
- [Installation and usage](../README.md)
