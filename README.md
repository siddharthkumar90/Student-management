# Student Management System

A Java-based Student Management System built using Maven. This project provides functionality to manage student records through basic CRUD (Create, Read, Update, Delete) operations.

## Features

- Add new student records
- View student details
- Update existing student records
- Delete student records

## Tech Stack

- **Language:** Java
- **Build Tool:** Maven
- **Framework:** Spring Boot (if configured in the project)
- **Database:** MySQL / H2 / PostgreSQL (depending on configuration)

## Prerequisites

- JDK (version as specified in `pom.xml`)
- Git
- Database server (if required)

**Note:** Maven does not need to be installed separately. The project includes Maven Wrapper (`mvnw` and `mvnw.cmd`).

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/siddharthkumar90/Student-management.git
cd Student-management
```

### 2. Configure the Database

If the application uses a database, update the following properties in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=your_password
```

Replace the database name and credentials with your actual configuration.

### 3. Build the Project

**Windows:**

```bash
mvnw.cmd clean install
```

### 4. Run the Application

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

Open your browser and visit:

[http://localhost:8080](http://localhost:8080)

## Project Structure

```text
Student-management/
│
├── .mvn/
│   └── wrapper/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## CRUD Operations

| Operation | Description              |
| --------- | ------------------------ |
| Create    | Add a new student        |
| Read      | View student records     |
| Update    | Edit student information |
| Delete    | Remove student records   |

## Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Submit a Pull Request.

## Author

**Siddharth Kumar**

GitHub: @siddharthkumar90
