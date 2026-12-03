
# Simple File Management System

A full-stack Notes Management System built as part of the Full Stack Web Developer Intern Pre-Task.

## Technology Stack

## Prerequisites

Before running this project, make sure you have installed:

- Java JDK 25
- Node.js 22.18 or later (or 24.12 or later)
- MySQL 8

### Frontend
- Vue.js 3
- Vite
- JavaScript (ES6+)
- Fetch API
- CSS

### Backend
- Java 25
- Spring Boot 4
- Spring Web
- Spring Data JPA
- Hibernate
- Maven

### Database
- MySQL 8

## Features

- Create new notes
- View all notes
- Edit existing notes
- Delete notes
- Search notes by title or content
- Display note creation or last updated date
- Responsive dashboard interface
- Persistent MySQL storage

## Project Structure

- `frontend/` - Vue.js application
- `backend/` - Spring Boot REST API
- `database.sql` - SQL script to create the database

## Database Setup

This project uses MySQL 8.

1. Create the Database

Open MySQL Workbench or MySQL Command Line.

Execute the database.sql file located in the project root directory.

Alternatively, execute:

CREATE DATABASE IF NOT EXISTS notes_db;

2. Configure Database Credentials

Open:

backend/src/main/resources/application.properties

The database configuration uses environment variables:

spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:}

Set your own MySQL credentials before starting the backend.

Windows PowerShell:

$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"

Replace your_mysql_password with your actual MySQL password.

The notes table will be automatically created and updated by
Spring Data JPA when the backend starts successfully.

## Running the Backend

Open a terminal:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Backend API:

`http://localhost:8081/api/notes`

## Running the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend:

`http://localhost:5173`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/notes | Get all notes |
| GET | /api/notes/{id} | Get a note |
| POST | /api/notes | Create a note |
| PUT | /api/notes/{id} | Update a note |
| DELETE | /api/notes/{id} | Delete a note |

## AI Development Process

### Example 1: Vue.js Component Development

**Prompt:**  
Help me create a Vue.js notes dashboard with a search bar and CRUD operations.

**AI Output:**  
Generated a Vue component using reactive state, computed properties and Fetch API.

**My Modification and Verification:**  
Reviewed the generated code, adjusted the dashboard layout and connected the frontend to my Spring Boot REST API. Tested creating, editing and deleting notes.

**Reason:**  
To improve development efficiency while ensuring the code matches the project requirements.

### Example 2: Backend API Integration

**Prompt:**  
Help me connect a Vue.js frontend to a Spring Boot REST API using async/await.

**AI Output:**  
Generated asynchronous Fetch API examples for GET, POST, PUT and DELETE requests.

**My Modification and Verification:**  
Updated the API URL to match my local backend port and tested the requests against the MySQL database.

**Reason:**  
To understand frontend-backend communication and ensure the CRUD functions work correctly.

### Example 3: Debugging

**Prompt:**  
Help me troubleshoot a Spring Boot application that cannot start because port 8080 is already in use.

**AI Output:**  
Suggested identifying the process using the port and changing the application server port if necessary.

**My Modification and Verification:**  
Identified that Oracle Database Listener was using port 8080. Changed the Spring Boot port to 8081 and verified that the application started successfully and connected to MySQL.

**Reason:**  
To resolve the port conflict without interrupting another database service.

## Author

Choo Wen Hao