# Task-Management-System

A full-stack Task Management Web Application combining Spring Boot (backend), React (frontend) and MySQL (database).  

## Features

### User Authentication  
- Secure user registration and login.  
- Only authenticated users can access tasks and perform operations.  

### Task Operations  
- Add tasks.  
- View all tasks.  
- Edit tasks.  
- Delete tasks.  
- Mark tasks complete/incomplete.  
- Filter tasks by status (e.g. pending / completed).  

## Tech Stack

- **Frontend:** React.js (with Vite), Bootstrap  
- **Backend:** Java + Spring Boot  
- **Database:** MySQL  

## Architecture

Client-server architecture:  
- Backend (Spring Boot) for business logic, REST APIs & database operations.  
- Frontend (React) for UI.  
- MySQL database storing users & tasks.  

## Project Setup

### Backend setup  
1. Clone the repo: `git clone https://github.com/sangeeta2003/Task-Management-System.git`  
2. Navigate into backend directory (if you have separate backend folder).  
3. Configure database credentials in `application.properties`.  
4. Run the Spring Boot application (via your IDE or `mvn spring-boot:run`).  

### Frontend setup  
1. Navigate into the frontend directory.  
2. Install dependencies: `npm install`  
3. Start frontend: `npm run dev`  

### Database setup  
1. Create a MySQL database (e.g. `task_db`).  
2. Run provided SQL scripts, or allow Hibernate/JPA to auto-create tables based on entities.  
3. Update database URL/user/password in backend config.  

## API Endpoints

### Create Task  
**POST** `/api/v1/tasks/user/{userId}`  
Request body:  
```json
{
  "task": "go to swim",
  "details": "go to swim"
}
