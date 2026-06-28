# Task Tracker API

A RESTful Task Tracker application built using Spring Boot and MySQL for managing tasks and projects.

## Features

- Create a task
- View all tasks
- View task by ID
- Update existing tasks
- Delete tasks
- Manage projects
- Input validation using Jakarta Validation
- Global exception handling
- MySQL database integration

## Technologies Used

- Java 25
- Spring Boot 3
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Lombok
- Postman

## Project Structure

```
src/main/java/com/tasktracker
│
├── controller
│   ├── TaskController.java
│   └── ProjectController.java
│
├── entity
│   ├── Task.java
│   └── Project.java
│
├── repository
│   ├── TaskRepository.java
│   └── ProjectRepository.java
│
├── service
│   ├── TaskService.java
│   └── ProjectService.java
│
├── exception
│   └── GlobalExceptionHandler.java
│
└── TaskTrackerApplication.java
```

## API Endpoints

### Task APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks` | Get all tasks |
| GET | `/tasks/{id}` | Get task by ID |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/{id}` | Update task |
| DELETE | `/tasks/{id}` | Delete task |

### Project APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/projects` | Get all projects |
| POST | `/projects` | Create project |
| DELETE | `/projects/{id}` | Delete project |

## Sample Task JSON

```json
{
  "title": "Learn Spring Boot",
  "description": "Complete Task Tracker project",
  "status": "IN_PROGRESS",
  "priority": "HIGH",
  "dueDate": "2026-07-10"
}
```

## Database Configuration

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tasktracker
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

server.port=8081
```

## Running the Application

Clone the repository:

```bash
git clone https://github.com/ShreejaaSubramani/task-tracker.git
```

Navigate to the project:

```bash
cd task-tracker
```

Run the application:

```bash
mvn spring-boot:run
```

Application URL:

```
http://localhost:8081
```

## Author

**Shreejaa Subramani**

GitHub:
https://github.com/ShreejaaSubramani