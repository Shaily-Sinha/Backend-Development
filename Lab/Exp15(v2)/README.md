# Experiment 15 (Version 2) - Django To-Do Application

An improved Django to-do application with validation, POST-only task actions, and custom task styling.

## Features

- List tasks ordered from newest to oldest
- Ignore empty task titles
- Mark tasks as complete or incomplete
- Delete tasks safely
- Show a Django 404 response for missing task IDs
- Store task data in SQLite

## Project Structure

```text
Exp15(v2)/
├── README.md
└── django_todo_app/
    ├── manage.py
    ├── db.sqlite3
    ├── todo/
    │   ├── models.py
    │   ├── views.py
    │   ├── urls.py
    │   ├── static/todo/
    │   └── templates/todo/
    └── todo_project/
        ├── settings.py
        ├── urls.py
        └── wsgi.py
```

## Requirements

- Python 3
- Django 6.1.2

The project includes a virtual environment at `django_todo_app\venv`.

## Setup

Run the following commands from `django_todo_app`:

```powershell
.\venv\Scripts\Activate.ps1
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in a browser.

## Useful Commands

```powershell
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py test
```