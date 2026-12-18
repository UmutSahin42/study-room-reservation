# Study Room and Laboratory Reservation

A Java backend for booking study rooms and laboratories on campus. We built it as a Software Engineering I team project, using Jira to turn requirements into small changes with acceptance criteria, tests, and code review.

## What is implemented

- Reservations must fall within opening hours (08:00–23:00), start and end on half-hour boundaries, and last between one and four hours. Tests cover weekends and public holidays as well.
- Students can reserve study rooms. The domain rules also grant laboratory access to academic staff and administrators.
- Spring Data JPA stores reservations, and Spring Boot Actuator exposes `GET /actuator/health`. The booking and cancellation HTTP endpoints are still in development.

The stack is **Java 21, Spring Boot, Spring Data JPA, PostgreSQL, H2, JUnit 5, and JaCoCo**. The [GitHub Actions workflow](.github/workflows/ci.yml) runs the Maven verification build.

## My contribution

**Umut Şahin** · I implemented the opening-hours rule and its [boundary tests](src/test/java/edu/mcbu/srr/domain/ReservationOpeningHoursTest.java) (SRR-6), added [fixed-clock tests for weekend and holiday bookings](src/test/java/edu/mcbu/srr/domain/ReservationDailyAvailabilityTest.java) (SRR-17), and wrote an [integration test for the health endpoint](src/test/java/edu/mcbu/srr/HealthEndpointTest.java) (SRR-23).

I also implemented the same-room overlap check (SRR-7). Its tests cover overlapping and identical reservations, back-to-back bookings, cancelled reservations, and independent rooms. The work is still under review in the team project and is available in this portfolio on the [overlap-rule branch](https://github.com/UmutSahin42/study-room-reservation/tree/srr-7-overlap).

## Run the tests

Install JDK 21, then run `./mvnw -B verify` on macOS or Linux, or `mvnw.cmd -B verify` on Windows. Tests use an in-memory H2 database. The build writes the JaCoCo report to `target/site/jacoco/index.html`.

To run the application, create a local PostgreSQL database and set the connection variables using [the configuration example](application.yml.example). Set `SRR_DDL_AUTO=update` for a fresh local database. Start it with `./mvnw spring-boot:run` or `mvnw.cmd spring-boot:run`, then open `http://localhost:8080/actuator/health`.
