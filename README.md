# IMDb Clone REST API

A movie watchlist and review backend built with **Python, Django, and Django REST Framework**. The API lets users register and authenticate, browse movies and streaming platforms, and create and manage movie reviews.

## Features

- User registration, token login, and logout
- Movie watchlist CRUD endpoints
- Streaming platform management
- Movie reviews with ratings and descriptions
- Authenticated review creation
- Custom permissions for read-only and admin-managed resources
- Request throttling
- Pagination
- Django REST Framework serializers and class-based API views
- Automated API tests

> This repository contains the Django REST API backend. It does not include a React or other frontend.

## Tech stack

- Python
- Django
- Django REST Framework
- django-filter
- SQLite (default development database)
- Django REST Framework Token Authentication

## Getting started (Windows PowerShell)

### 1. Clone the repository

```powershell
git clone https://github.com/YOUR-USERNAME/ imdb-clone-drf.git
cd imdb-clone-drf
```

Replace `YOUR-USERNAME` with your GitHub username and remove the space after the slash if copying the command:
`git clone https://github.com/YOUR-USERNAME/imdb-clone-drf.git`

### 2. Create and activate a virtual environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the development secret key

For local development, the settings file has a clearly marked development-only fallback key. For a separate key, set the environment variable before starting Django:

```powershell
$env:DJANGO_SECRET_KEY = "replace-this-with-a-long-random-secret"
```

Do not commit real secret keys, passwords, or production environment files.

### 5. Create database tables

```powershell
python manage.py makemigrations user_app watchlist_app
python manage.py migrate
```

### 6. Create an admin account (optional)

```powershell
python manage.py createsuperuser
```

### 7. Start the development server

```powershell
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/` and the Django admin at `http://127.0.0.1:8000/admin/`.

## Main API routes

| Purpose | Method | Endpoint |
|---|---|---|
| Register | POST | `/account/register/` |
| Obtain auth token (login) | POST | `/account/login/` |
| Logout | POST | `/account/logout/` |
| List movies / create movie (permission-controlled) | GET / POST | `/watch/list/` |
| Movie details | GET / PUT / DELETE | `/watch/<id>/` |
| Paginated movie list | GET | `/watch/list2/` |
| Streaming platforms | GET / POST / PUT / DELETE | `/watch/stream/` and `/watch/stream/<id>/` |
| Create a review for a movie | POST | `/watch/<id>/review-create/` |
| List reviews for a movie | GET | `/watch/<id>/reviews/` |
| Review details | GET / PUT / DELETE | `/watch/review/<id>/` |
| Reviews by username | GET | `/watch/reviews/?username=<username>` |

Authentication uses DRF token authentication. For protected endpoints, send this request header:

```http
Authorization: Token YOUR_AUTH_TOKEN
```

## Run the tests

```powershell
python manage.py test
```

## Project structure

```text
imdb-clone-drf/
├── manage.py
├── requirements.txt
├── user_app/
│   └── api/
├── watchlist_app/
│   └── api/
└── watchmate/
    ├── settings.py
    └── urls.py
```

## Notes

- SQLite is configured as the default local database.
- Run `makemigrations` and `migrate` after installing dependencies.
- Use environment variables for secrets and production configuration.
- This is a learning/demo API. Review and harden security settings before deploying it publicly.

## License

No license has been added. Add a license file if you want to explicitly grant others permission to use, modify, and distribute this project.
