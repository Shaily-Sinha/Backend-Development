# Experiment 15 - Django To-Do Application

A basic Django to-do application that allows users to create, complete, and delete tasks.

## Features

- View all tasks
- Add a task
- Mark a task as complete or incomplete
- Delete a task
- Store tasks in SQLite

## Project Structure

```text
Exp15/
├── manage.py
├── db.sqlite3
├── todo/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── templates/todo/
└── todo_project/
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

## Requirements

- Python 3
- Django 6.1.2

A virtual environment named `venv` is already included in this directory.

## Setup

From this directory, activate the virtual environment:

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