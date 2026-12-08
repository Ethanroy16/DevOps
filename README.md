# DevOps – To-Do List Application

A Java Spring Boot To-Do List application developed as part of the Applied Computing DevOps Continuous Assessment at Atlantic Technological University (ATU).

The project demonstrates software development practices alongside DevOps principles, including version control, GitHub Issues, Pull Requests, automated testing, continuous integration and security documentation.

---

## Project Overview

The To-Do List application allows users to create and manage everyday tasks through a simple web-based interface.

Users can add tasks, provide descriptions, mark tasks as completed, undo completed tasks and delete tasks. The application also displays task statistics, showing the total number of tasks, completed tasks and remaining tasks.

The project uses Spring Boot for the backend, Thymeleaf for rendering the web interface and Maven for project management and automated testing.

## Features

- **Add Tasks:** Create new tasks with a title and description.
- **Complete Tasks:** Mark individual tasks as completed.
- **Undo Tasks:** Change completed tasks back to pending.
- **Delete Tasks:** Remove tasks from the task list.
- **Task Statistics:** Display total, completed and remaining task counts.
- **Input Validation:** Prevent tasks from being created with empty titles.
- **Responsive Interface:** Web interface designed to work across different screen sizes.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Main programming language |
| Spring Boot 3.5.6 | Application framework |
| Spring Web | Web application and request handling |
| Thymeleaf | Dynamic HTML rendering |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| Maven | Dependency and build management |
| JUnit 5 | Automated unit testing |
| Git | Version control |
| GitHub | Repository, issues and pull requests |
| GitHub Actions | Continuous integration and automated testing |

## Project Structure

```text
DevOps/
│
├── .github/
│   └── workflows/
│       └── mavenTest.yml
│
├── src/
│   └── main/
│       └── java/
│           └── com/example/todolist/
│               └── TodoListApplication.java
│
├── todo-list/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/example/
│   │   │   │       ├── model/
│   │   │   │       │   └── Task.java
│   │   │   │       ├── service/
│   │   │   │       │   └── TaskService.java
│   │   │   │       └── todolist/
│   │   │   │           ├── TodoListApplication.java
│   │   │   │           └── controller/
│   │   │   │               └── TaskController.java
│   │   │   │
│   │   │   └── resources/
│   │   │       ├── static/
│   │   │       │   └── css/
│   │   │       │       └── style.css
│   │   │       └── templates/
│   │   │           └── index.html
│   │   │
│   │   └── test/
│   │       └── java/
│   │           └── com/example/todolist/
│   │               └── TaskServiceTest.java
│   │
│   └── pom.xml
│
├── .gitignore
├── CODE_OF_CONDUCT.md
├── README.md
├── SECURITY.md
└── pom.xml
```

## Application Architecture

The application is organised into three main backend components:

**1. Model – Task.java**

Represents an individual task and stores its ID, title, description and completion status. It also includes validation to prevent empty task titles.

**2. Service – TaskService.java**

Contains the main application logic, including adding, retrieving, updating, completing, uncompleting and deleting tasks. It also provides methods for retrieving completed and incomplete tasks.

**3. Controller – TaskController.java**

Handles incoming HTTP requests and connects the web interface with the service layer. It manages task creation, completion, undo and deletion.

**Frontend**

The frontend uses Thymeleaf templates and CSS to display tasks, provide task management forms and show application statistics.

## Getting Started

### Prerequisites

Before running the application, ensure you have installed:

- Java Development Kit (JDK) 17 or later.
- Apache Maven.
- Git.
- An IDE such as IntelliJ IDEA, Eclipse or Visual Studio Code.

### 1. Clone the Repository

```bash
git clone https://github.com/Ethanroy16/DevOps.git
```

### 2. Navigate to the Application Directory

```bash
cd DevOps/todo-list
```

### 3. Run the Application

Use Maven to start the Spring Boot application:

```bash
mvn spring-boot:run
```

### 4. Open the Application

Once the application has started, open your browser and navigate to:

```text
http://localhost:8080
```

The To-Do List application should now be available locally.

## Automated Testing

JUnit 5 is used to test the application's service layer and verify that the main task management operations work correctly.

The current test suite contains eight automated unit tests.

| Test | Description |
|---|---|
| shouldAddTask | Checks that a task can be created successfully. |
| shouldFindTaskById | Checks that a task can be retrieved using its ID. |
| shouldReturnNullForInvalidId | Checks behaviour when a task ID does not exist. |
| shouldCompleteTask | Checks that a task can be marked as completed. |
| shouldDeleteTask | Checks that a task can be deleted. |
| shouldUpdateTask | Checks that an existing task can be updated through the service. |
| shouldGetCompletedTasks | Checks that completed tasks are returned correctly. |
| shouldRejectEmptyTaskTitle | Checks that empty task titles are rejected. |

### Running Tests Locally

Navigate to the `todo-list` directory and execute:

```bash
mvn clean test
```

The Maven Surefire test report displays the number of tests executed, failures, errors and skipped tests.

**Latest verified test results:**

| Result | Count |
|---|---:|
| Tests executed | 8 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Build status | SUCCESS |

## GitHub Actions – Continuous Integration

GitHub Actions is used to automate the Maven build and test process.

The workflow is located at:

`.github/workflows/mavenTest.yml`

The workflow is named **Maven Tests** and contains a job called **Build and Test**.

### Workflow Triggers

The workflow runs automatically when:

- Code is pushed to the `main` branch.
- A pull request targets the `main` branch.

It can also be started manually using the `workflow_dispatch` event.

### Workflow Process

1. Checks out the repository.
2. Sets up Java 17 using Eclipse Temurin.
3. Configures Maven dependency caching.
4. Runs a clean Maven test build from the `todo-list` application directory.
5. Reports whether the build and automated tests have passed or failed.

Successful workflow executions are displayed in the repository's GitHub Actions section.

The Maven Tests workflow is also used as a required check for pull requests.

## Version Control and Project Management

GitHub is used throughout development to manage the source code, track changes and organise project tasks.

The repository uses the following DevOps practices:

- **Git Commits:** Track changes and provide a history of project development.
- **GitHub Issues:** Record development tasks, improvements and project requirements.
- **GitHub Projects:** Organise issues and monitor progress using a project board.
- **Pull Requests:** Manage proposed changes before merging them into the main branch.
- **GitHub Actions:** Automatically build and test the application following repository changes.

These practices provide visibility into the development process and help maintain an organised workflow.

## Security

Security is considered throughout the development process.

The project includes:

- Input validation to prevent empty task titles.
- A `SECURITY.md` file outlining the project's supported versions and vulnerability reporting process.
- GitHub repository permissions configured for the Maven workflow using read-only contents access.

Security vulnerabilities can be reported privately through GitHub to the repository owner.

## Limitations and Future Improvements

Potential improvements for future development include:

- Persistent database storage instead of in-memory task storage.
- User authentication and account management.
- Additional automated unit and integration tests.
- Automated dependency vulnerability scanning.
- Further validation and error handling.
- Additional task filtering and searching functionality.

## Author

**Ethan Curran**

Applied Computing  
Atlantic Technological University (ATU)

**Module:** DevOps

**Project:** To-Do List Application

**GitHub Repository:** [Ethanroy16/DevOps](https://github.com/Ethanroy16/DevOps)

---

*Developed as part of the DevOps Continuous Assessment at Atlantic Technological University.*
