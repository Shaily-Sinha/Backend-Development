# Backend Development

This repository contains my coursework, lab experiments, assignments, projects, and practice work for **Backend Development**.

The repository focuses on understanding backend development concepts through practical implementation using technologies such as **Node.js, Express.js, Python, MongoDB, PostgreSQL, EJS, Docker, GitHub Actions**, and other backend development tools.

---

## Quick Links

- [GitHub Pages](https://shaily-sinha.github.io/Backend-Development/)
- [PBL Project — Eisenhower Todo Application](https://github.com/Shaily-Sinha/Eisenhower-Todo-PBL)
- [Docker Hub Image — Eisenhower Todo PBL](https://hub.docker.com/r/shaily01/eisenhower-todo-pbl)

---

## Repository Structure

### Assignments

Contains assignments completed as part of the Backend Development course.

- [Assignments](./Assignments/)
  - [Assignment 1](./Assignments/Assignment1/README.md)
  - [Assignment 2](./Assignments/Assignment2/README.md)

### Lab

Contains practical lab experiments and applications developed during Backend Development labs.

- [Lab](./Lab/)
  - [Exam](./Lab/Exam/)
  - [Experiment 1](./Lab/Exp1/)
  - [Experiment 2](./Lab/Exp2/)
  - [Experiment 12A](./Lab/Exp12A/)
  - [Experiment 12B](./Lab/Exp12B/)
  - [Experiment 13A](./Lab/Exp13A/)

### Theory

Contains implementations and practice work related to concepts covered in theory classes.

- [Theory](./Theory/)
  - [Task 5](./Theory/Task5/)
  - [Unit 1](./Theory/Unit1/)
  - [Unit 2](./Theory/Unit2/)

### Postman

Contains Postman-related files used for API testing and working with HTTP requests.

- [Postman](./postman/)

---

## Technologies Used

- Node.js
- Express.js
- Python
- MongoDB
- PostgreSQL
- JSONB
- EJS
- HTML
- CSS
- Postman
- Docker
- Docker Compose
- GitHub Actions
- Docker Hub
- Git & GitHub

---

## Concepts Covered

The repository includes work related to:

- Backend Development Fundamentals
- Client-Server Architecture
- HTTP Requests and Responses
- RESTful APIs
- Routing
- Middleware
- Server-Side Programming
- Server-Side Rendering
- Form Handling
- CRUD Operations
- Database Connectivity
- MongoDB
- PostgreSQL
- JSON and JSONB
- Request Body, Route Parameters, and Query Parameters
- Validation
- Error Handling
- Static File Handling
- API Testing using Postman
- Automated API Testing
- Docker Containerization
- Multi-Container Applications using Docker Compose
- CI/CD using GitHub Actions
- Docker Image Management using Docker Hub

---

## Projects and Practical Work

The repository contains different backend development exercises and applications created as part of coursework and lab practice.

These implementations focus on applying backend concepts such as:

- Creating and managing servers
- Handling client requests
- Designing routes
- Processing form data
- Working with databases
- Performing CRUD operations
- Rendering dynamic web pages
- Building and testing APIs
- Handling errors and validating user input
- Containerizing backend applications
- Automating testing, Docker builds, and image deployment

---

## PBL Assignment

### Eisenhower Todo Application — Docker & CI/CD

The PBL project extends an existing **Eisenhower Todo Application** built using **Node.js, Express.js, EJS, and MongoDB**.

The application was containerized using Docker and configured with an automated **CI/CD workflow** that tests the application before building and pushing its Docker image.

**PBL GitHub Repository:**  
[Eisenhower-Todo-PBL](https://github.com/Shaily-Sinha/Eisenhower-Todo-PBL)

**Docker Hub Image:**  
[shaily01/eisenhower-todo-pbl](https://hub.docker.com/r/shaily01/eisenhower-todo-pbl)

### PBL Implementation

- Containerized the Express.js application using a Dockerfile
- Configured Express.js and MongoDB as separate services using Docker Compose
- Added persistent MongoDB storage using a Docker volume
- Created `automationTesting.py` for automated route testing
- Tested task creation, retrieval, update, deletion, and validation
- Configured GitHub Actions for CI/CD
- Automated application testing on every push to the `main` branch
- Configured the pipeline to stop if automated tests fail
- Automated Docker image building after successful tests
- Used GitHub Secrets for secure Docker Hub authentication
- Automatically pushed the final image to Docker Hub

### CI/CD Workflow

```text
Code Change
    ↓
Git Push
    ↓
GitHub Actions
    ↓
Start Express + MongoDB
    ↓
Run automationTesting.py
    ↓
Automated Tests Pass
    ↓
Build Docker Image
    ↓
Push Image to Docker Hub
```

---

## Getting Started

### Prerequisites

Depending on the project or experiment, you may need:

- Node.js
- npm
- Python
- MongoDB
- PostgreSQL
- Postman
- Docker

### Clone the Repository

Clone the repository to your local system:

```bash
git clone https://github.com/Shaily-Sinha/Backend-Development.git
```

Navigate into the repository:

```bash
cd Backend-Development
```

For Node.js-based projects, install the required dependencies using:

```bash
npm install
```

For Python-based projects, install the required dependencies according to the individual project requirements.

---

## Purpose

The purpose of this repository is to document my learning and practical implementation of **Backend Development** concepts.

It serves as a collection of my:

- Lab work
- Assignments
- Theory implementations
- Backend practice
- API development exercises
- Database-related work
- Docker and containerization practice
- CI/CD implementation

The repository will be updated as I continue learning and implementing new Backend Development concepts.

---

## Author

**Shaily Sinha**

GitHub: [Shaily-Sinha](https://github.com/Shaily-Sinha)