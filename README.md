# Lexora

**A full-stack vocabulary learning and quiz platform built to make vocabulary practice structured, accessible, and measurable.**

Lexora combines a student-facing vocabulary quiz experience with an administration portal. It is built using FastAPI, PostgreSQL, asynchronous SQLAlchemy, and a lightweight browser-based frontend.

> **Public Project Showcase:** This repository presents the project and its technology stack. The application source code and private project data remain in the original private repository.

## Project Overview

Lexora is designed to support vocabulary learning through quiz-based practice while providing administrators with a dedicated platform to manage the application.

### Student Portal
- Student registration and access.
- Student dashboard and quiz interface.
- Synonym and antonym vocabulary practice.
- Quiz results and learning activity.

### Admin Portal
- Dedicated administrative interface.
- Platform and content management.
- Quiz-related reporting and export utilities.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Database | PostgreSQL |
| ORM | SQLAlchemy (Async) |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Database Driver | asyncpg |
| Reporting | Python export utilities |

## System Architecture

```text
Student / Administrator
         |
         v
Browser-based Frontend
   HTML / CSS / JavaScript
         |
         v
       FastAPI
       REST API
         |
         v
 Async SQLAlchemy Layer
         |
         v
      PostgreSQL
```

## Key Highlights

- Full-stack web application architecture.
- Dedicated student and administrator experiences.
- Vocabulary quizzes with multiple question categories.
- PostgreSQL database integration.
- Asynchronous backend operations.
- Reporting and export functionality.
- API health-check endpoint.
- Optional interactive API documentation.

## Project Status

Lexora is an actively developed project. The public repository is intended for project presentation and documentation.

## Privacy

The original application is maintained in a private repository. This public showcase does not contain application source code, database dumps, student records, environment files, credentials, or private deployment configuration.

## Developer

**Jaswanth**

GitHub: [@JaswanthAI](https://github.com/JaswanthAI)

---

*Lexora — Vocabulary learning, organized.*
