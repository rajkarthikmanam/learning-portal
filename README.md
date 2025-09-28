# Learning Portal – Spring Boot Application

A production-style Spring Boot application for managing learning content and users.  
Built with **Spring Boot 3**, **Spring Data JPA**, **PostgreSQL**, **MapStruct**, **Lombok**, and **BCrypt** for secure password handling.

## Features
- RESTful APIs for courses, modules, and enrollments
- Service layer with transaction management
- Persistence using JPA with PostgreSQL
- DTO mapping with **MapStruct**
- Input validation with `@Valid`
- Secure password hashing with **BCrypt**
- Lombok for boilerplate reduction
- Unit & integration testing with JUnit

## Tech Stack
- Java 17
- Spring Boot 3.3
- PostgreSQL
- JPA / Hibernate
- MapStruct 1.5.5
- Lombok
- BCrypt
- Maven

## Run locally
To start the app, run this command in your terminal:

```bash
.\mvnw clean spring-boot:run
```
App will start at: http://localhost:8080

## Example endpoints
- GET /api/courses
- POST /api/courses
- GET /api/modules?courseId={id}
- POST /api/enrollments

## Project structure (typical)
src/main/java/com/karthik/learningportal
├─ config/
├─ controller/
├─ dto/
├─ entity/
├─ repository/
├─ service/


## Testing
To run tests, use:

```bash
.\mvnw test
```
## Roadmap
- Instructor dashboards
- Course recommendations
- Enhanced analytics & reporting
