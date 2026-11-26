# CodeAlpha Task 2: Event Registration System

A Django REST-style backend for browsing events and registering for them. Users sign up, register for events, and view or cancel their registrations. Organizers (staff users) create events, see attendees, and manage everything in the Django admin panel.

## Features

- Event and registration models (SQLite by default, any Django-supported DB works)
- Token authentication (`Authorization: Token <key>`)
- Event list (upcoming only, search with `?q=`, `?all=1` for past events) and event details with `spots_left`
- Registration with duplicate prevention and capacity checks
- Users can view and cancel their own registrations; re-registering after cancelling is allowed
- Staff-only event creation and attendee list
- Admin panel at `/admin/`
- pytest suite

## Project structure

```
CodeAlpha-Task-2/
├── main.py            # entry point (migrates, then runs the server)
├── config.py          # settings (env-overridable)
├── requirements.txt
├── pytest.ini
├── src/
│   ├── settings.py
│   ├── models.py      # Token, Event, Registration
│   ├── views.py       # JSON API
│   ├── urls.py
│   ├── admin.py
│   └── migrations/
├── tests/test_api.py
└── screenshots/
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py                   # applies migrations and starts http://127.0.0.1:8000
```

Create an organizer account (staff) for the admin panel and event creation:

```bash
python main.py createsuperuser
```

## API

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register/` | - | Create account, returns token |
| POST | `/api/auth/login/` | - | Returns token |
| POST | `/api/auth/logout/` | user | Invalidate token |
| GET | `/api/events/` | - | List upcoming events (`?q=`, `?all=1`) |
| POST | `/api/events/` | staff | Create an event |
| GET | `/api/events/<id>/` | - | Event details |
| POST | `/api/events/<id>/register/` | user | Register for an event |
| GET | `/api/events/<id>/attendees/` | staff | Confirmed attendees |
| GET | `/api/registrations/` | user | My registrations (`?status=confirmed\|cancelled`) |
| DELETE | `/api/registrations/<id>/` | user | Cancel my registration |

### Example

```bash
# Sign up and keep the token
curl -X POST localhost:8000/api/auth/register/ -H "Content-Type: application/json" \
  -d '{"username":"sami","email":"sami@example.com","password":"password123"}'

# Create an event (staff token)
curl -X POST localhost:8000/api/events/ -H "Authorization: Token <STAFF_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Hack Night","location":"Karachi","start_time":"2026-12-20T18:00:00Z","capacity":30}'

# Register
curl -X POST localhost:8000/api/events/1/register/ -H "Authorization: Token <TOKEN>"

# My registrations / cancel
curl localhost:8000/api/registrations/ -H "Authorization: Token <TOKEN>"
curl -X DELETE localhost:8000/api/registrations/1/ -H "Authorization: Token <TOKEN>"
```

Errors return `{"error": "..."}` with 400 (invalid input), 401 (not logged in), 403 (not allowed), 404 (not found) or 409 (duplicate or event full).

## Configuration

Environment variables: `SECRET_KEY`, `DATABASE`, `DEBUG`, `ALLOWED_HOSTS`, `HOST`, `PORT`. Set a real `SECRET_KEY` and `DEBUG=0` in production.

## Tests

```bash
pytest
```

## Screenshot

Add a screenshot (for example the admin panel or an API response) as `screenshots/project-preview.png`.

---
Built for the CodeAlpha Backend Development internship.
