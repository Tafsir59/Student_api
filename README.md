# Student Management REST API (Spring Boot)

A simple RESTful web application built with Java and Spring Boot that performs CRUD (Create, Read, Update, Delete) operations on student records. Data is stored in memory using a `Map`, so no database is required.

## Technologies

- Java 17+
- Spring Boot 3.3.5 (Spring Web, Validation)
- Maven
- Postman (API testing)

## Project Structure

```
studentapi/
├── pom.xml
├── README.md
└── src/main/java/com/example/studentapi/
    ├── StudentApiApplication.java      # Main class
    ├── model/Student.java              # Student model with validation
    └── controller/StudentController.java   # REST endpoints
```

## How to Run

1. Install JDK 17 or later and Maven.
2. Open a terminal in the project folder (where `pom.xml` is).
3. Run:

   ```bash
   mvn spring-boot:run
   ```

   Or run `StudentApiApplication` from your IDE.
4. The API is available at `http://localhost:8080/api/students`.

## API Endpoints

| Method | Endpoint             | Description        | Status Codes                              |
|--------|----------------------|--------------------|-------------------------------------------|
| POST   | `/api/students`      | Add a student      | 201 Created, 400 Bad Request, 409 Conflict |
| GET    | `/api/students`      | Get all students   | 200 OK                                    |
| GET    | `/api/students/{id}` | Get student by ID  | 200 OK, 404 Not Found                     |
| PUT    | `/api/students/{id}` | Update a student   | 200 OK, 400 Bad Request, 404 Not Found    |
| DELETE | `/api/students/{id}` | Delete a student   | 200 OK, 404 Not Found                     |

## Student JSON

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

All fields are required, and `email` must be a valid email address.

## Example Requests (curl)

```bash
# Add a student
curl -X POST http://localhost:8080/api/students \
  -H "Content-Type: application/json" \
  -d '{"id":101,"name":"Rahim Ahmed","email":"rahim@gmail.com","department":"CSE","semester":"5th"}'

# Get all students
curl http://localhost:8080/api/students

# Get student by ID
curl http://localhost:8080/api/students/101

# Update a student
curl -X PUT http://localhost:8080/api/students/101 \
  -H "Content-Type: application/json" \
  -d '{"id":101,"name":"Rahim Ahmed","email":"rahim@gmail.com","department":"CSE","semester":"6th"}'

# Delete a student
curl -X DELETE http://localhost:8080/api/students/101
```

## Features

- Full CRUD operations through REST endpoints
- Input validation (`@NotNull`, `@NotBlank`, `@Email`) with clear 400 error messages
- Proper HTTP status codes using `ResponseEntity`
- Duplicate ID detection (409 Conflict)

## Notes

Data is stored in memory and is lost when the application stops.

## Author

[Your Name] - [Your Student ID]
