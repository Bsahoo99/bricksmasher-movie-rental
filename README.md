# BrickSmasher Movie Rental

A full-featured Django movie-rental system with user accounts, inventory management, and checkout business rules.

## Overview

Three models — `User`, `Movie`, `Checkout` — with ForeignKey relationships. Business rules are enforced in `views.py`: max 3 active rentals per user, no duplicate rental of the same movie, and `in_stock` cannot go below zero. Templates use Django template inheritance (`base.html`). AJAX endpoints return `JsonResponse`; page-rendering views use `render()`. Static files live in `bricksmasher_app/static/`.

## Requirements

- Python 3.10+
- Django 4.2

## Project Structure

```
bricksmasher-movie-rental/
├── manage.py
├── requirements.txt
├── .gitignore
├── README.md
├── movie_rental/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py             # Includes bricksmasher_app/urls.py
│   └── wsgi.py
└── bricksmasher_app/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py           # User, Movie, Checkout (each with to_dict())
    ├── views.py            # Business rules + API endpoints
    ├── urls.py             # App-level routes
    ├── tests.py
    ├── migrations/
    │   ├── __init__.py
    │   └── 0001_initial.py
    ├── static/             # CSS and JS assets
    └── templates/
        └── bricksmasher_app/
            ├── base.html   # Base template
            ├── home.html
            ├── account.html
            ├── movie.html
            └── rent.html
```

## Usage

```bash
pip3 install -r requirements.txt
python3 manage.py migrate
python3 manage.py runserver
```

Open `http://127.0.0.1:8000` in a browser.

## Key Files

| File | What it does |
|------|--------------|
| `manage.py` | Django project entry point |
| `movie_rental/urls.py` | Root URL config; includes `bricksmasher_app/urls.py` |
| `bricksmasher_app/models.py` | `User`, `Movie`, `Checkout` models with `to_dict()` serializers |
| `bricksmasher_app/views.py` | Business-rule enforcement and JSON API endpoints |
| `bricksmasher_app/urls.py` | App-level URL routing |
| `bricksmasher_app/templates/bricksmasher_app/base.html` | Shared base template |
| `bricksmasher_app/static/` | CSS and JS assets |

## Author

Biswajeet Sahoo

## License

MIT License
