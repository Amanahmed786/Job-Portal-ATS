# API Conventions

This document is mainly for my own reference while building the backend APIs. It helps me keep the endpoints consistent across the project and avoids changing conventions midway through development.

## General Conventions

* All endpoints start with the `/api` prefix.
* Resource names are always plural. For example, I use `/jobs` instead of `/job` and `/applications` instead of `/application`.
* URLs describe resources only. I avoid using action names like `/getJobs` or `/deleteJob` because the HTTP method already indicates the operation.
* Filtering is handled through query parameters. For example:

```
GET /api/jobs?skill=Java&type=REMOTE
```

* `PUT` is used when replacing or updating an entire resource, while `PATCH` is reserved for partial updates, such as changing only the status of an application.

---

## Authentication APIs

| Method | Endpoint                       | Description                        |
| ------ | ------------------------------ | ---------------------------------- |
| POST   | `/api/auth/register/recruiter` | Register a recruiter               |
| POST   | `/api/auth/register/candidate` | Register a candidate               |
| POST   | `/api/auth/login`              | Login endpoint for both user roles |

The login API determines whether the user is a recruiter or candidate based on the information stored in the database.

---

## Job APIs

| Method | Endpoint         | Description                             |
| ------ | ---------------- | --------------------------------------- |
| GET    | `/api/jobs`      | Retrieve all jobs with optional filters |
| GET    | `/api/jobs/{id}` | Retrieve details of a specific job      |
| POST   | `/api/jobs`      | Create a new job posting                |
| PUT    | `/api/jobs/{id}` | Update an existing job                  |
| DELETE | `/api/jobs/{id}` | Remove a job posting                    |

---

## Application APIs

| Method | Endpoint                        | Description                                            |
| ------ | ------------------------------- | ------------------------------------------------------ |
| POST   | `/api/applications`             | Submit a job application                               |
| GET    | `/api/applications/my`          | View applications submitted by the logged-in candidate |
| GET    | `/api/jobs/{id}/applications`   | View applications received for a specific job          |
| PATCH  | `/api/applications/{id}/status` | Update the status of an application                    |

---

## Resume APIs

| Method | Endpoint                 | Description                  |
| ------ | ------------------------ | ---------------------------- |
| POST   | `/api/candidates/resume` | Upload a resume              |
| GET    | `/api/candidates/resume` | Retrieve the uploaded resume |

---

## Standard Success Response

All successful API responses follow the same structure:

```json
{
  "data": {},
  "message": "Job created successfully"
}
```

Keeping the response format consistent makes it easier for the frontend to process responses without requiring different parsing logic for each endpoint.

---

## Standard Error Response

All API errors are returned using a common response format, regardless of the type of exception.

```json
{
  "timestamp": "2026-07-20T10:15:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Job not found with id 12",
  "path": "/api/jobs/12"
}
```

A global exception handler is responsible for generating these responses, which keeps error handling centralized and consistent throughout the application.

---

## Naming Conventions

* Entity classes use singular names, such as `Job`, `Application`, `Resume`, and `User`.
* Separate DTOs are maintained for requests and responses. For example:

  * `JobRequestDto`
  * `JobResponseDto`

Although both DTOs may contain similar fields initially, separating them makes future changes easier. If a field should no longer be exposed in the API response, only the response DTO needs to be updated without affecting the request model or entity.

For application status values, I use an enum instead of hardcoded strings. This reduces the possibility of typing mistakes and provides compile-time validation.

```java
public enum ApplicationStatus {
    APPLIED,
    SHORTLISTED,
    INTERVIEW,
    HIRED,
    REJECTED
}
```
