# FSAD Exam - Spring Boot Project

A complete Spring Boot application with Maven, Spring Web, Spring Data JPA, MySQL, and Lombok.

## Project Structure

```
24000033278-FSAD-SKILL-END-EXAM/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/klu/fsad/exam/
│   │   │       ├── controller/
│   │   │       │   └── BookingController.java
│   │   │       ├── service/
│   │   │       │   └── BookingService.java
│   │   │       ├── repository/
│   │   │       │   └── BookingRepository.java
│   │   │       ├── model/
│   │   │       │   └── Booking.java
│   │   │       └── ExamApplication.java
│   │   └── resources/
│   │       └── application.properties
├── pom.xml
├── .gitignore
└── README.md
```

## Prerequisites

- Java 17
- Maven 3.6+
- MySQL Server
- Spring Tool Suite (STS) or IntelliJ IDEA

## Database Setup

Before running the application, create the database:

```sql
CREATE DATABASE fsad_exam;
```

## Configuration

Database connection details are configured in `application.properties`:
- **URL**: jdbc:mysql://localhost:3306/fsad_exam
- **Username**: root
- **Password**: Srk@1207

## Running the Project

### Using Spring Tool Suite (STS)

1. Import the project:
   - File → Import → Maven → Existing Maven Projects
   - Select the project folder
   - Click Finish

2. Build the project:
   - Right-click project → Maven → Update Project

3. Run the application:
   - Right-click project → Run As → Spring Boot App
   - Or right-click and select "Run As" → "Java Application"

### Using Maven Command Line

```bash
# Navigate to project directory
cd /path/to/24000033278-FSAD-SKILL-END-EXAM

# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

## API Endpoints

### Base URL: http://localhost:8080/bookings

1. **Create Booking** (POST)
   ```
   POST /bookings
   Content-Type: application/json
   
   {
     "name": "Conference Room A",
     "date": "2026-05-10",
     "status": "CONFIRMED"
   }
   ```

2. **Get All Bookings** (GET)
   ```
   GET /bookings
   ```

3. **Get Booking by ID** (GET)
   ```
   GET /bookings/{id}
   ```

4. **Delete Booking** (DELETE)
   ```
   DELETE /bookings/{id}
   ```

## Project Details

- **Group ID**: com.klu.fsad
- **Artifact ID**: exam
- **Base Package**: com.klu.fsad.exam
- **Java Version**: 17
- **Spring Boot Version**: 3.2.0

## Dependencies

- Spring Boot Web Starter
- Spring Data JPA
- MySQL Connector Java
- Lombok
- Spring Boot DevTools

## Features

- RESTful API for booking management
- Automatic database schema creation/update
- SQL query logging enabled
- Exception handling with proper HTTP status codes
- Clean architecture with separation of concerns

## Troubleshooting

1. **Database Connection Error**: Ensure MySQL server is running and the database `fsad_exam` exists.
2. **Port Already in Use**: Change `server.port` in `application.properties`.
3. **Lombok Not Working**: Ensure annotation processing is enabled in your IDE.

## Notes

- The application uses Hibernate with `ddl-auto=update` to automatically create/update database tables
- SQL queries are logged to the console for debugging
- All endpoints return appropriate HTTP status codes
