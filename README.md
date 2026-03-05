# To-Do List

A task management web application built with Django. Users can create, view, and manage to-do items through a clean web interface backed by a SQLite database.

## Features

- Create and manage to-do items
- View all tasks in a list format
- Django admin panel for task management
- Lightweight SQLite database

## Tech Stack

- **Backend:** Python, Django
- **Frontend:** HTML
- **Database:** SQLite

## Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
# Clone the repo
git clone https://github.com/ahlersn13/to-do-list.git
cd to-do-list

# Create and activate a virtual environment
python -m venv env
# Windows
env\Scripts\activate
# macOS/Linux
source env/bin/activate

# Install dependencies
pip install django

# Run migrations
python manage.py migrate

# Create an admin account
python manage.py createsuperuser

# Start the server
python manage.py runserver
```

Visit `http://localhost:8000/` to view the app.