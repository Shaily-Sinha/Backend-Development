# Backend Development

Coursework repository for Backend Development, containing assignments, laboratory experiments, theory-class implementations, and API-testing resources. The work progresses from responsive client-side pages to asynchronous data exchange, database-backed APIs, server-rendered applications, Dockerized services, and CI/CD automation.

## What this repository demonstrates

- Building responsive and interactive web applications using HTML, CSS, and JavaScript
- Working with JavaScript arrays, objects, functions, and data manipulation methods
- Performing asynchronous data exchange using AJAX, Fetch API, JSON, XML, and jQuery
- Building HTTP servers and REST-style APIs with Express.js, Flask, and FastAPI
- Handling routes, middleware, request bodies, route/query parameters, validation, and errors
- Rendering server-side views with EJS and Django templates
- Working with MongoDB/Mongoose, PostgreSQL JSONB, and SQLite
- Managing application state with cookies and sessions
- Packaging a multi-service application with Docker Compose and automating checks with GitHub Actions

## Repository Layout

```text
Backend/
├── Assignments/   # Course assignments
├── Lab/           # Laboratory experiments and PBL work
├── Theory/        # Lecture-wise implementations
└── postman/       # Postman collections and API-testing files
```

## Assignments

- [Assignment 1 — Notes App](./Assignments/Assignment1/README.md): browser-based notes application with LocalStorage, search, filters, themes, drag-and-drop, and JSON import/export.
- [Assignment 2 — PostgreSQL and JSONB](./Assignments/Assignment2/README.md): relational product catalogue with flexible JSONB attributes, JSONB operators, GIN indexing, and a MongoDB comparison.

## Laboratory Work

| Experiment | Contents |
| --- | --- |
| [Experiment 1](./Lab/Exp1/README.md) | HTML fundamentals and basic web-page structure. |
| [Experiment 2](./Lab/Exp2/README.md) | CSS using external, internal, and inline styles; selectors, layout, and animations. |
| [Experiment 3](./Lab/Exp3/README.md) | Responsive HTML/CSS web page. |
| [Experiment 4](./Lab/Exp4/README.md) | Responsive pages built with Bootstrap and Tailwind CSS. |
| [Experiment 5](./Lab/Exp5/README.md) | JavaScript arrays, objects, functions, string and data manipulation methods, and a simple Library Management utility. |
| [Experiments 7 & 8](./Lab/Exp7%268/README.md) | JavaScript and DOM-based web exercise. |
| [Experiments 9, 10 & 11](./Lab/Exp9%2C10%2C11/README.md) | Asynchronous data exchange using AJAX, JSON, XML, Fetch API, DOMParser, jQuery, and dynamic DOM updates. |
| [Experiment 12A](./Lab/Exp12A/README.md) | Node.js, Express.js, JSON responses, routing, and EJS templating. |
| [Experiment 12B](./Lab/Exp12B/README.md) | Cookies and session management with Express.js. |
| [Experiment 13A](./Lab/Exp13A/README.md) | Express and Mongoose user-management application. |
| [Experiment 15](./Lab/Exp15/README.md) | Django todo application. |
| [Experiment 15 (v2)](./Lab/Exp15%28v2%29/README.md) | Enhanced Django todo application with static assets and shared templates. |
| [UV/Django experiment](./Lab/ExpUV/college/README.md) | Django college project managed with `uv`. |
| [Exam / PBL](./Lab/Exam/eisenhower-todo/README.md) | Eisenhower Todo application with Docker, MongoDB, automated testing, and GitHub Actions CI/CD. |

## Theory Implementations

### Unit 1

- [Lecture 3](./Theory/Unit1/Lecture3/README.md) — Express with EJS and a Flask application.
- [Lecture 5](./Theory/Unit1/Lecture5/README.md) — FastAPI student-management CRUD API.
- [Lecture 6](./Theory/Unit1/Lecture6/README.md) — Express sessions and cookies.

### Unit 2

- [Lecture 15](./Theory/Unit2/Lecture15/README.md) — e-commerce data modelling, SQLite, MongoDB/Mongoose, and validation exercises.
- [Lecture 19](./Theory/Unit2/Lecture19/README.md) — FastAPI and SQLAlchemy student API.

### Unit 3

- [Lecture 26](./Theory/Unit3/Lecture26/student_system/README.md) — Django student-system project.

## Technologies Represented

- HTML, CSS, JavaScript, Bootstrap, Tailwind CSS, and EJS
- AJAX, Fetch API, JSON, XML, DOMParser, and jQuery
- Node.js, Express.js, Mongoose, `cookie-parser`, and `express-session`
- Python, Flask, FastAPI, Uvicorn, SQLAlchemy, Django, and `uv`
- MongoDB, PostgreSQL/JSONB, and SQLite
- Postman, Docker, Docker Compose, GitHub Actions, and Docker Hub

## Topics Covered

| Area | Topics |
| --- | --- |
| Web foundations | HTML structure, CSS styling, responsive design, layouts, animations, Bootstrap, Tailwind CSS, JavaScript arrays, objects, functions, and DOM manipulation. |
| Asynchronous web development | AJAX, Fetch API, asynchronous requests, JSON processing, XML parsing with DOMParser, jQuery AJAX, dynamic DOM updates, and error handling. |
| Backend fundamentals | Client-server architecture, HTTP request-response flow, Node.js, npm, Python environments, routing, middleware, and static files. |
| API development | REST-style design, GET/POST/PUT/DELETE methods, status codes, JSON responses, request bodies, route parameters, query parameters, validation, and error handling. |
| Server-side rendering | EJS views, Django templates, dynamic data rendering, forms, and template control flow. |
| Data management | CRUD operations, JavaScript collections, MongoDB, Mongoose models, PostgreSQL, JSONB operators and GIN indexes, SQLite, and SQLAlchemy. |
| State and security concepts | Cookies, sessions, login/logout flows, cookie expiry, `HttpOnly` cookies, and session destruction. |
| Testing and delivery | Browser DevTools, Postman API testing, automated route testing with Python, Docker, Docker Compose, GitHub Actions CI/CD, Docker Hub, and environment-based configuration. |

## Running an Individual Project

Each project is self-contained. Open the README in its directory first; it lists its dependencies and run instructions.

Common patterns are:

```bash
# Node.js projects
npm install
npm start

# Django projects
python manage.py runserver

# FastAPI projects (where applicable)
uvicorn main:app --reload
```

Browser-only exercises can generally be opened through their `index.html` files.

Experiments that use AJAX, Fetch API, XML, or JSON file requests should be run through a local HTTP server such as **VS Code Live Server** rather than directly through the `file://` protocol.

Database-backed projects may require a local MongoDB or PostgreSQL instance, as specified in their individual documentation.

### PBL: Docker Workflow

The Eisenhower Todo project can be run as a complete two-service setup:

```bash
cd Lab/Exam/eisenhower-todo
docker compose up --build
```

This starts the Express application and MongoDB together. The included `automationTesting.py` checks task creation, retrieval, updates, deletion, validation, and invalid-ID handling. Its GitHub Actions workflow runs those checks before building and publishing the Docker image.

## PBL Quick Links

- [PBL source repository](https://github.com/Shaily-Sinha/Eisenhower-Todo-PBL)
- [Docker Hub image](https://hub.docker.com/r/shaily01/eisenhower-todo-pbl)

## Author

Shaily Sinha — [GitHub](https://github.com/Shaily-Sinha)