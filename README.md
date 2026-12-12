# Django Poll App

A web-based polling application built with **Django 5.2** and styled with **Tailwind CSS** and **DaisyUI**. Users can browse published polls, cast votes, and view live results, while administrators can create and manage questions and choices through a customized Django Admin interface.

## Features

- **Browse Polls:** Displays the 5 most recently published poll questions (excluding future-dated polls).
- **Vote & View Results:** Users can select a choice on a poll's detail page, submit their vote, and view vote counts on the results page.
- **Customized Admin Panel:** Manage `Question` and `Choice` objects with inline choice editing, publish-date filters, and a "published recently?" indicator.
- **Tailwind CSS & DaisyUI:** Integrated via `django-tailwind` (`theme` app) with `django-browser-reload` for live development updates.

## Tech Stack

- **Backend:** Python, Django 5.2.11
- **Database:** SQLite (`db.sqlite3`)
- **Frontend / Styling:** Tailwind CSS v4, DaisyUI v5 (`django-tailwind`, `django-tailwind-cli`, `django-browser-reload`)
- **Package Manager:** `uv` (`pyproject.toml` / `uv.lock`)

## Project Structure

```text
Django_poll_app/
├── manage.py
├── pyproject.toml
├── uv.lock
├── polls/                  # Polls app (models, views, URLs, admin, templates, tests)
├── static/                 # Static CSS and image assets
├── theme/                  # django-tailwind theme app (Tailwind + DaisyUI)
│   └── static_src/         # Tailwind source and Node dependencies
└── website/                # Django project settings and root URL configuration
```

## Getting Started

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`
- Node.js & npm (for Tailwind CSS builds)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/hagarmohamed25/Django_poll_app.git
   cd Django_poll_app
   ```

2. **Install Python dependencies**
   ```bash
   uv sync
   ```
   *(Alternatively, create a virtual environment and install dependencies from `pyproject.toml` with `pip`.)*

3. **Configure `NPM_BIN_PATH` (Linux / macOS users)**
   `website/settings.py` currently sets `NPM_BIN_PATH = r"C:\Program Files\nodejs\npm.cmd"` for Windows. If you are on Linux or macOS, update or remove that setting to match your `npm` path (e.g., `/usr/local/bin/npm`).

4. **Install Tailwind dependencies**
   ```bash
   uv run python manage.py tailwind install
   ```

5. **Apply database migrations**
   ```bash
   uv run python manage.py migrate
   ```

6. **Create an admin superuser (optional)**
   ```bash
   uv run python manage.py createsuperuser
   ```

## Running the Application

Start the Django development server:

```bash
uv run python manage.py runserver
```

If you are editing Tailwind styles, run the Tailwind watcher in a second terminal:

```bash
uv run python manage.py tailwind start
```

Then open your browser to:
- **Polls:** http://127.0.0.1:8000/polls/
- **Admin:** http://127.0.0.1:8000/admin/

## Routes

| URL | Description |
| --- | --- |
| `/polls/` | List of latest published polls |
| `/polls/<id>/` | Poll detail and voting form |
| `/polls/<id>/vote/` | Submit a vote (`POST`) |
| `/polls/<id>/results/` | Poll vote results |
| `/polls/about/` | About page |
| `/admin/` | Django Admin interface |

## Running Tests

```bash
uv run python manage.py test polls
```
