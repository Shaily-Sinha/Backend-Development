# Backend Development

A comprehensive coursework repository containing assignments, laboratory experiments, theory implementations, API testing resources, and project-based learning completed as part of the **Backend Development** course.

The repository progresses from web fundamentals such as HTML, CSS, and JavaScript to backend development with Node.js, Express.js, Python frameworks, databases, authentication concepts, Docker, automated testing, and CI/CD.

## Repository Structure

```text
Backend-Development/
├── Assignments/        # Course assignments
├── Lab/                # Laboratory experiments and PBL work
├── Theory/             # Lecture-wise theory implementations
├── postman/            # Postman API testing resources
├── package.json
├── package-lock.json
├── Pipfile
├── Pipfile.lock
└── README.md
```

## Assignments

| Assignment | Description |
| --- | --- |
| [Assignment 1 – Notes App](./Assignments/Assignment1/) | Browser-based notes application using LocalStorage with search, filtering, themes, drag-and-drop, and JSON import/export. |
| [Assignment 2 – PostgreSQL & JSONB](./Assignments/Assignment2/) | Product catalogue demonstrating PostgreSQL, JSONB attributes, JSONB operators, GIN indexing, and comparison with MongoDB. |

## Laboratory Experiments

### HTML & CSS

| Experiment | Description |
| --- | --- |
| [Experiment 1](./Lab/Exp1/) | HTML5 semantic structure, text formatting, lists, tables, forms, multimedia, interactive elements, and basic JavaScript integration. |
| [Experiment 2](./Lab/Exp2/) | External, internal, and inline CSS; CSS selectors, specificity, Flexbox, Grid, responsive design, transitions, and animations. |
| [Experiment 3](./Lab/Exp3/) | Responsive webpage development using HTML and CSS. |
| [Experiment 4](./Lab/Exp4/) | Responsive webpage development using Bootstrap and Tailwind CSS. |

### JavaScript & Asynchronous Web Development

| Experiment | Description |
| --- | --- |
| [Experiment 5](./Lab/Exp5/) | JavaScript arrays, objects, functions, string methods, data manipulation, and a Library Management utility. |
| [Experiments 7 & 8](./Lab/Exp7%268/) | JavaScript ES6 and DOM-based application development using classes, array methods, events, and dynamic updates. |
| [Experiments 9, 10 & 11](./Lab/Exp9_10_11/) | AJAX, JSON, XML, Fetch API, DOMParser, jQuery AJAX, asynchronous requests, dynamic DOM updates, and error handling. |

### Node.js, Express & Databases

| Experiment | Description |
| --- | --- |
| [Experiment 12A](./Lab/Exp12A/) | Node.js and Express.js fundamentals, routing, JSON responses, and EJS server-side rendering. |
| [Experiment 12B](./Lab/Exp12B/) | Cookies and session management using Express.js. |
| [Experiment 13A](./Lab/Exp13A/) | User-management application using Express.js, MongoDB, and Mongoose. |

### Django

| Experiment | Description |
| --- | --- |
| [Experiment 15](./Lab/Exp15/) | Django To-Do application with SQLite and basic CRUD functionality. |
| [Experiment 15 – Version 2](./Lab/Exp15%28v2%29/) | Improved Django To-Do application with validation, POST-only state-changing routes, safe object lookup, static assets, and explicit database updates. |
| [UV / Django Experiment](./Lab/ExpUV/) | Django project setup and dependency management using `uv`. |
| [College Django Project](./Lab/ExpUV/college/) | Django college project containing a student-focused application and shared project structure. |

### PBL / Examination Project

| Project | Description |
| --- | --- |
| [Eisenhower To-Do PBL](./Lab/Exam/eisenhower-todo/) | Full-stack task-management application using Express.js and MongoDB, containerized with Docker Compose and integrated with automated testing and GitHub Actions CI/CD. |

### PBL Links

- [Eisenhower To-Do PBL Repository](https://github.com/Shaily-Sinha/Eisenhower-Todo-PBL)
- [Docker Hub Image](https://hub.docker.com/r/shaily01/eisenhower-todo-pbl)

## Theory Implementations

### Unit 1

| Lecture | Implementation |
| --- | --- |
| [Lecture 3](./Theory/Unit1/Lecture3/) | Express.js with EJS and Flask-based routing/template examples. |
| [Lecture 5](./Theory/Unit1/Lecture5/) | FastAPI student-management CRUD API. |
| [Lecture 6](./Theory/Unit1/Lecture6/) | Cookies and session management using Express.js. |

### Unit 2

| Lecture | Implementation |
| --- | --- |
| [Lecture 15](./Theory/Unit2/Lecture15/) | E-commerce data modelling, SQLite, SQLAlchemy, MongoDB/Mongoose, and validation exercises. |
| [Lecture 19](./Theory/Unit2/Lecture19/) | FastAPI and SQLAlchemy student API with CRUD operations, filtering, pagination, and validation. |

### Unit 3

| Lecture | Implementation |
| --- | --- |
| [Lecture 26](./Theory/Unit3/Lecture26/) | Django student-system implementation covering project structure, routing, views, SQLite, and administration. |

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript / ES6
- Bootstrap
- Tailwind CSS
- jQuery
- EJS

### Backend

- Node.js
- Express.js
- Python
- Flask
- FastAPI
- Django
- Uvicorn
- SQLAlchemy

### Databases

- MongoDB
- Mongoose
- PostgreSQL
- JSONB
- SQLite

### Web & API Concepts

- REST APIs
- HTTP methods and status codes
- Routing and middleware
- Request bodies
- Route and query parameters
- Input validation
- Error handling
- AJAX
- Fetch API
- JSON
- XML
- DOMParser
- Cookies
- Sessions
- Server-side rendering

### Development & DevOps Tools

- Git & GitHub
- Postman
- Docker
- Docker Compose
- GitHub Actions
- Docker Hub
- Visual Studio Code
- Browser DevTools
- `uv`

## Key Concepts Covered

| Area | Concepts |
| --- | --- |
| Web Fundamentals | Semantic HTML, forms, tables, multimedia, CSS styling, responsive design, Flexbox, Grid, Bootstrap, and Tailwind CSS |
| JavaScript | Arrays, objects, functions, ES6 syntax, classes, callbacks, arrow functions, array methods, events, and DOM manipulation |
| Asynchronous Development | AJAX, Fetch API, JSON, XML, DOMParser, jQuery AJAX, asynchronous requests, and dynamic page updates |
| Backend Development | Client-server architecture, HTTP, Node.js, Express.js, Flask, FastAPI, Django, routing, middleware, and static files |
| API Development | REST-style APIs, GET, POST, PUT, DELETE, request/response handling, parameters, validation, and error handling |
| Server-Side Rendering | EJS, Django templates, dynamic content, forms, and template control flow |
| Database Development | CRUD, MongoDB, Mongoose, PostgreSQL, JSONB, SQLite, SQLAlchemy, models, and relationships |
| State Management | Cookies, sessions, login/logout state, cookie expiry, `HttpOnly`, and session destruction |
| Testing | Browser DevTools, Postman, API testing, and automated route testing |
| DevOps | Docker, Docker Compose, GitHub Actions, Docker Hub, CI/CD, and environment configuration |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Shaily-Sinha/Backend-Development.git
cd Backend-Development
```

Each assignment, experiment, or theory implementation is self-contained. Check the corresponding directory before running a project.

### HTML, CSS & JavaScript Projects

Static projects can generally be opened directly through their HTML files or using the **Live Server** extension in Visual Studio Code.

Projects using AJAX, Fetch API, JSON, or XML file requests should be run through a local HTTP server rather than the `file://` protocol.

### Node.js / Express.js

Typical setup:

```bash
npm install
npm start
```

Depending on the experiment, the application may instead use:

```bash
node app.js
```

or:

```bash
npm run dev
```

### FastAPI

Typical setup:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Swagger documentation is normally available at:

```text
http://127.0.0.1:8000/docs
```

### Django

Typical setup:

```bash
python manage.py migrate
python manage.py runserver
```

For projects using `uv`:

```bash
uv sync
uv run python manage.py migrate
uv run python manage.py runserver
```

### Docker PBL

Run the Eisenhower To-Do project using:

```bash
cd Lab/Exam/eisenhower-todo
docker compose up --build
```

Stop the services using:

```bash
docker compose down
```

## API Testing

Postman resources are included in the repository for testing supported APIs and HTTP endpoints.

Typical local development URLs include:

```text
Express.js   http://localhost:3000
FastAPI      http://127.0.0.1:8000
Django       http://127.0.0.1:8000
```

## Learning Outcomes

Through the assignments, experiments, theory implementations, and PBL work in this repository, the coursework demonstrates practical understanding of:

- Building responsive and interactive web interfaces
- Writing modern JavaScript and manipulating the DOM
- Performing asynchronous client-server communication
- Building HTTP servers and REST-style APIs
- Implementing routing, middleware, validation, and error handling
- Creating server-rendered applications
- Connecting applications to SQL and NoSQL databases
- Implementing CRUD operations and data models
- Managing cookies and sessions
- Testing APIs and application routes
- Containerizing multi-service applications
- Building automated CI/CD workflows

## Author

**Shaily Sinha**

[GitHub Profile](https://github.com/Shaily-Sinha)