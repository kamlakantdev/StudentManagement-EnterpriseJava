# Student & Course Management System (Spring Boot)

A RESTful backend built with **Java 21** and **Spring Boot 4.1.1** for managing students, course enrollments, search/pagination/sorting queries, input validation, and HTTP Basic authentication backed by MySQL.

This project was developed incrementally across nine progressive stages—starting from a basic Maven Spring Boot setup on port `8081` and evolving into a secured, MySQL-backed REST API in `src/`.

---

## Tech Stack

- **Java:** 21
- **Framework:** Spring Boot `4.1.1` (`spring-boot-starter-webmvc`)
- **Persistence:** Spring Data JPA (`spring-boot-starter-data-jpa`) + MySQL (`mysql-connector-j`)
- **Validation:** Jakarta Bean Validation (`spring-boot-starter-validation`)
- **Security:** Spring Security (`spring-boot-starter-security`)
- **Developer Tools:** `spring-boot-devtools`, Maven Wrapper (`./mvnw`)

---

## What This Project Does

- **Student & Course Management:** Create, retrieve, update, and delete student records in the MySQL `students` table, and enroll students in courses (`Course` entity) via a bidirectional **One-to-Many** relationship.
- **Querying, Pagination & Sorting:** Search students by exact name, name substring, or email using Spring Data JPA derived queries, fetch students sorted alphabetically by name, or paginate results with `Pageable`.
- **Validation & Structured Error Responses:** Validate incoming `Student` payloads (`@Positive` ID, non-blank name and email, valid email format) and handle `MethodArgumentNotValidException` globally via `@RestControllerAdvice` to return clean `400 Bad Request` JSON maps (`field -> error message`).
- **HTTP Basic Security:** Leave `GET /hello` open as a public endpoint while protecting all student and course endpoints with Spring Security HTTP Basic authentication.

---

## What I Did (Stage-by-Stage Progression)

1. **Project Initialization & Setup**
   - Bootstrapped the Maven project (`com.example.ucs067:student-management`) targeting **Java 21** with Spring Boot Web MVC, DevTools, and Test starters.
   - Configured `spring.application.name=student-management` and set the server port to `8081` in `src/main/resources/application.properties`.

2. **First REST Endpoints & Domain Model**
   - Built the `Student` model class and `HelloController` (`@RestController`).
   - Added initial endpoints (`GET /hello` and `GET /student`) returning plain text and JSON responses.

3. **In-Memory CRUD API**
   - Added a no-argument constructor and getters/setters to `Student` for Jackson JSON serialization/deserialization.
   - Implemented full CRUD operations (`POST /students`, `GET /students`, `GET /students/{id}`, `PUT /students/{id}`, `DELETE /students/{id}`) using `@PathVariable`, `@RequestBody`, and `ResponseEntity` status handling (`200 OK`, `404 Not Found`).

4. **MySQL & Spring Data JPA Persistence**
   - Connected the application to a local MySQL database (`studentdb`) using `spring-boot-starter-data-jpa` and `mysql-connector-j`.
   - Annotated `Student` as a JPA `@Entity` mapped to the `students` table, created `StudentRepository` extending `JpaRepository<Student, Integer>`, and injected it into `HelloController`.

5. **Derived Queries, Pagination & Sorting**
   - Added derived query methods to `StudentRepository`: `findByName`, `findByNameContaining`, and `findByEmail`.
   - Exposed search endpoints (`/students/search/name/{name}`, `/students/search/name/contains/{keyword}`, `/students/search/email/{email}`), pagination (`/students/page` using `Pageable`), and alphabetical sorting (`/students/sort/name` using `Sort.by("name")`).

6. **One-to-Many Student–Course Relationship**
   - Added the `Course` entity (`id` with `GenerationType.IDENTITY`, `courseName`, `credits`, and `@ManyToOne Student student`) along with `CourseRepository`.
   - Linked `Student` to `Course` using `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)`.
   - Used `@JsonManagedReference` on `Student.courses` and `@JsonBackReference` on `Course.student` to prevent infinite recursion during JSON serialization, and added `GET /courses` and `POST /students/{studentId}/courses`.

7. **Input Validation & Global Exception Handling**
   - Added `spring-boot-starter-validation` and annotated `Student` with `@Positive`, `@NotBlank`, and `@Email` custom validation messages.
   - Enabled `@Valid` on `POST /students` and `PUT /students/{id}`.
   - Created `GlobalExceptionHandler` (`@RestControllerAdvice`) to catch `MethodArgumentNotValidException` and return a `400 Bad Request` JSON map of field errors.

8. **Verification & Testing Setup**
   - Exercised API routes, validation errors, and persistence against MySQL and verified application context loading with `StudentManagementApplicationTests` (`@SpringBootTest`).

9. **Securing the API with Spring Security**
   - Added `spring-boot-starter-security` and configured HTTP Basic credentials (`admin` / `admin123`) in `src/main/resources/application.properties`.
   - Created `SecurityConfig` defining a `SecurityFilterChain` bean that disables CSRF for stateless API usage, permits `GET /hello` without authentication, and requires HTTP Basic authentication for all other endpoints.

---

## Project Structure

```text
src/
├── main/
│   ├── java/com/example/ucs067/studentmanagement/
│   │   ├── StudentManagementApplication.java   # Application entry point
│   │   ├── Student.java                        # Student JPA entity + validation + @OneToMany
│   │   ├── Course.java                         # Course JPA entity + @ManyToOne
│   │   ├── config/
│   │   │   └── SecurityConfig.java             # SecurityFilterChain (public /hello, Basic Auth elsewhere)
│   │   ├── controller/
│   │   │   └── HelloController.java            # REST endpoints for students, search, paging, sorting, courses
│   │   ├── exception/
│   │   │   └── GlobalExceptionHandler.java     # @RestControllerAdvice for validation error responses
│   │   └── repository/
│   │       ├── StudentRepository.java          # JpaRepository + derived query methods
│   │       └── CourseRepository.java           # JpaRepository for courses
│   └── resources/
│       └── application.properties              # Port, MySQL datasource, JPA, and Basic Auth config
└── test/
    └── java/com/example/ucs067/studentmanagement/
        └── StudentManagementApplicationTests.java
```

---

## Running Locally

### Prerequisites

- **Java JDK 21+**
- **MySQL Server** running on `localhost:3306`
- **Maven 3.9+** (or the included `./mvnw` wrapper)

### 1. Create the Database

```sql
CREATE DATABASE IF NOT EXISTS studentdb;
```

### 2. Configure `application.properties`

Update database credentials in `src/main/resources/application.properties` if your local MySQL username/password differs:

```properties
spring.application.name=student-management
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=<your-mysql-password>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.security.user.name=admin
spring.security.user.password=admin123
```

### 3. Run the Application

```bash
./mvnw spring-boot:run
```

The server starts on **`http://localhost:8081`**.

### 4. Run Tests

```bash
./mvnw test
```

> **Note:** `StudentManagementApplicationTests` runs `@SpringBootTest` against the configured MySQL datasource, so ensure MySQL and `studentdb` are running before executing `./mvnw test`.

---

## API Endpoints

All endpoints except `GET /hello` require HTTP Basic Authentication (`admin` / `admin123` by default).

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/hello` | Public | Greeting / health check (`"Hello, Spring Boot!"`) |
| `GET` | `/student` | Required | Returns a sample `Student` JSON object |
| `GET` | `/students` | Required | List all students with their enrolled courses |
| `GET` | `/students/{id}` | Required | Get a student by ID (`404` if not found) |
| `POST` | `/students` | Required | Create a student (`@Valid` enforced; requires positive `id`) |
| `PUT` | `/students/{id}` | Required | Update a student's `name` and `email` (`@Valid` enforced) |
| `DELETE` | `/students/{id}` | Required | Delete a student (`404` if not found) |
| `GET` | `/students/search/name/{name}` | Required | Find students by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Required | Find students whose name contains `keyword` |
| `GET` | `/students/search/email/{email}` | Required | Find students by email |
| `GET` | `/students/page?page=0&size=2` | Required | Paginated student list (`Pageable`) |
| `GET` | `/students/sort/name` | Required | List all students sorted alphabetically by `name` |
| `GET` | `/courses` | Required | List all courses |
| `POST` | `/students/{studentId}/courses` | Required | Enroll student `{studentId}` in a new course (`404` if missing) |

### Sample `curl` Requests

```bash
# Public endpoint (200 OK)
curl -i http://localhost:8081/hello

# Unauthenticated request (401 Unauthorized)
curl -i http://localhost:8081/students

# List all students (200 OK)
curl -i -u admin:admin123 http://localhost:8081/students

# Create a new student (Student.id uses @Positive validation)
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"id":1,"name":"Karan Verma","email":"karan@example.com"}'

# Test validation error handling (400 Bad Request)
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d '{"id":0,"name":"","email":"not-an-email"}'

# Enroll student #1 in a course
curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Enterprise Java","credits":4}'

# Paginate and sort students
curl -i -u admin:admin123 "http://localhost:8081/students/page?page=0&size=2"
curl -i -u admin:admin123 http://localhost:8081/students/sort/name

# Update and delete student #1
curl -i -u admin:admin123 -X PUT http://localhost:8081/students/1 \
  -H "Content-Type: application/json" \
  -d '{"id":1,"name":"Rahul Sharma","email":"rahul.sharma@example.com"}'

curl -i -u admin:admin123 -X DELETE http://localhost:8081/students/1
```
