# SkillConnect

An online platform where students browse training courses and enroll, and admins manage the course catalogue.
Built for the Wipro capstone: **React** frontend, **three Spring Boot microservices**, **Spring Data JPA**, **MySQL**, **JWT login**.

## Architecture

```
            React (Vite, :5173)
                   |  /api/auth  /api/courses  /api/enrollments   (Vite dev proxy)
     -----------------------------------------------
     |                    |                        |
 auth-service        course-service         enrollment-service
    :8083                :8081                    :8082
 register, login     course CRUD + search     enroll, my enrollments
 issues JWT          checks JWT (ADMIN       checks JWT, calls course-service
                     for changes)            (RestClient) to verify the course
     |                    |                        |
     ---------------- MySQL: skillconnect ----------
              users        courses              enrollments
```

- **Auth:** `auth-service` issues a signed JWT (role + user id inside). The other two services check it with the same secret.
- **Roles:** `STUDENT` (public registration) and `ADMIN` (seeded). Only `ADMIN` can create, update or delete courses (enforced in `course-service`, not just hidden in the UI).
- **Service communication:** when a student enrolls, `enrollment-service` calls `GET /api/courses/{id}` on `course-service` with the student's token. Unknown course gives 404; course service down gives 503.
- **The student id comes from the token**, so a student cannot enroll or read enrollments as someone else.

## Prerequisites

JDK 17+, Maven 3.9+, Node 18+, MySQL 8 running on `localhost:3306`.

## Run it

1. **Database** (optional): `mysql -u root -p < database/schema.sql`. If you skip this, the services create the `skillconnect` database and tables on start.
2. **Database login:** the services default to user `root` / password `root`. Override with environment variables:
   `DB_USER=... DB_PASSWORD=...`
3. **Start the three services** (one terminal each):
   ```
   cd course-service     && mvn spring-boot:run
   cd enrollment-service && mvn spring-boot:run
   cd auth-service       && mvn spring-boot:run
   ```
4. **Start the frontend:**
   ```
   cd frontend
   npm install
   npm run dev
   ```
5. Open http://localhost:5173

| Role | Email | Password |
|---|---|---|
| Admin | admin@skillconnect.com | Admin@123 |
| Student | register on the Create account page | |

Six sample courses are added automatically on first start.

## Pages

| Page | Route | Who |
|---|---|---|
| Log in / Create account | `/login`, `/register` | everyone |
| Course list with search | `/courses` | logged in |
| Course details and Enroll | `/courses/:id` | logged in (Enroll for students) |
| My enrollments | `/my-enrollments` | student |
| Manage courses (add, update, delete) | `/admin` | admin |

Forms validate on the client (required fields, email format, password length, matching passwords, fee ≥ 0) and again on the server; server errors are shown next to the fields.

## API list

All endpoints except register and login need `Authorization: Bearer <token>`.

**auth-service (8083)**

| Method | Path | Body | Result |
|---|---|---|---|
| POST | `/api/auth/register` | `{name, email, password}` | 201 + `{token, id, name, email, role}`; 409 if email exists |
| POST | `/api/auth/login` | `{email, password}` | 200 + same response; 401 if wrong |

**course-service (8081)**

| Method | Path | Notes |
|---|---|---|
| GET | `/api/courses` | optional `?search=` matches title or category (case-insensitive) |
| GET | `/api/courses/{id}` | 404 if missing |
| POST | `/api/courses` | ADMIN. Body: `{title, category, description, duration, trainer, fee}`. 201 |
| PUT | `/api/courses/{id}` | ADMIN. Same body |
| DELETE | `/api/courses/{id}` | ADMIN. 204 |

**enrollment-service (8082)**

| Method | Path | Notes |
|---|---|---|
| POST | `/api/enrollments` | Body `{courseId}`. Student comes from the token. 201; 404 unknown course; 409 already enrolled |
| GET | `/api/enrollments/student/{studentId}` | own enrollments (admins can read any) |
| GET | `/api/enrollments/student/{studentId}/course/{courseId}` | `{enrolled: true/false}` |

Error shape: `{"message": "...", "errors": {"field": "..."}}` (`errors` only for validation failures).

## Tests

```
cd auth-service       && mvn test    # register, duplicate email, validation, login success, login failure
cd course-service     && mvn test    # create + retrieve, student forbidden, no token, validation, search, update + delete
cd enrollment-service && mvn test    # enroll, duplicate, unknown course, own list, other student forbidden, no token
```

Tests use an in-memory H2 database, so MySQL is not needed. The enrollment tests replace the Course Service call with a mock.
Add the output of `mvn test` to your submission as the test results.

## Project structure

```
skillconnect/
  auth-service/        controller, service, repository, model, dto, security, exception, config
  course-service/      same layout + JwtAuthFilter (role check)
  enrollment-service/  same layout + client/CourseClient (calls course-service)
  frontend/src/        pages, components, api.js, AuthContext.jsx
  database/schema.sql
```

## Settings you may want to change

- `app.jwt.secret` (or env `JWT_SECRET`) must be the same in all three services and at least 32 characters.
- `course.service.url` (or env `COURSE_SERVICE_URL`) in `enrollment-service`.
- Database URL in each `application.properties`.

## Known limits (kept simple on purpose)

- Deleting a course does not remove existing enrollments for it (they keep the saved course title).
- No Docker, API gateway or service discovery; the Vite proxy plays the gateway role in development.
- The three services share one MySQL database but each owns its own table.


## Team

| Member | Responsibility |
|---|---|
| Anusthan Yadav| Frontend |
| Masum Thakre| Course service |
| Kunal Parashar| Enrollment and auth services |
| Krishankant Silawat| Integration, testing, documentation |
