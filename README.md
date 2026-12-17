# Driving School Management System: Backend

**Student:** Manishimwe Aline
**Student ID:** 27956
**Project:** Driving School Management System
**Course:** INSY 8322 Web Technology and Internet (AUCA), Mid-Term Examination
**Lecturer:** Patrick Dushimimana

A Spring Boot REST API (Spring Web, Spring Data JPA, PostgreSQL) for a driving school: learners, instructors, licence categories, vehicles, driving lessons and lesson reports.

## Requirements
- Java 17
- PostgreSQL (tested with version 17)
- Maven (the project includes the Maven wrapper)

## Steps to run the API
1. Clone the repository:
   ```
   git clone https://github.com/alyne0794/driving-school-management-system-backend.git
   cd driving-school-management-system-backend
   ```
2. Create the database in PostgreSQL:
   ```sql
   CREATE DATABASE driving_school_db;
   ```
3. Open `src/main/resources/application.properties` and set your PostgreSQL username and password:
   ```
   spring.datasource.url=jdbc:postgresql://localhost:5432/driving_school_db
   spring.datasource.username=postgres
   spring.datasource.password=YOUR_PASSWORD
   ```
4. Start the application (Windows):
   ```
   .\mvnw.cmd spring-boot:run
   ```
   On Linux or Mac use `./mvnw spring-boot:run`.
5. The API runs at `http://localhost:8080`. The tables are created automatically (`spring.jpa.hibernate.ddl-auto=update`).
6. Import `driving-school-management-system-midterm.postman_collection.json` into Postman and test the requests, which are named by requirement ID (A2, B1, C4, D2, ...).

## Seed data
Enter the seed data of Step 0 through the save endpoints (`/api/licence-categories/save`, `/api/vehicles/save`, `/api/learners/save`, `/api/instructors/save`, `/api/driving-lessons/save`).

## Endpoints by requirement
| Part | Endpoints |
| --- | --- |
| A | CRUD under `/api/licence-categories`, `/api/vehicles`, `/api/instructors`, `/api/learners`, `/api/driving-lessons` |
| B | `/api/learners/by-last-name`, `/api/driving-lessons/by-status`, `/api/driving-lessons/between` |
| C | `/api/instructors/by-licence-category`, `/api/vehicles/free`, `/api/licence-categories/unused`, `/api/learners/of-instructor/{instructorId}` |
| D | `/api/driving-lessons/save`, `/api/driving-lessons/{id}/status`, `/api/instructors/{instructorId}/licence-categories/{licenceCategoryId}`, `/api/instructors/{instructorId}/vehicle` |
| E | `/api/lesson-reports/save`, `/api/lesson-reports/learner/{enrollmentNumber}`, `/api/lesson-reports/delete/{id}` |
| F | `/api/driving-lessons/stats/by-status`, `/api/driving-lessons/cancel-day` |
| Bonus | `/api/dashboard/summary`, `/api/driving-lessons/page` |