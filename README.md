# Django Tutorial Project

A Django 6 project built while following the official Django tutorial, featuring a **Polls** app.

## Tech Stack

| Tool | Version |
|------|---------|
| Python | 3.x |
| Django | 6.0.6 |
| django-debug-toolbar | 7.0.0 |
| Database | SQLite (development) |

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd djangotutorial
```

### 2. Create & activate a virtual environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Create a superuser (optional)

```bash
python manage.py createsuperuser
```

### 6. Run the development server

```bash
python manage.py runserver
```

Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

---

## Project Structure

```
djangotutorial/
├── manage.py
├── requirements.txt
├── mysite/          # Project settings & root URL config
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── polls/           # Polls application
    ├── models.py
    ├── views.py
    ├── urls.py
    ├── admin.py
    ├── templates/
    ├── static/
    └── migrations/
```

---

## Running Tests

```bash
python manage.py test polls
```

---

## License

This project is for learning purposes and follows the [official Django tutorial](https://docs.djangoproject.com/en/stable/intro/tutorial01/).
