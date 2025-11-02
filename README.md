# Django Base Project with Django Spectra

A minimal Django project configured with django-spectra theme.

## Setup

1. Create a virtual environment:
```bash
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run migrations:
```bash
python manage.py migrate
```

4. Create a superuser:
```bash
python manage.py createsuperuser
```

5. Run the development server:
```bash
python manage.py runserver
```

6. Visit http://127.0.0.1:8000/ to see the home page

## Project Structure

- `core/` - Django project settings and URLs
- `manage.py` - Django management script
- `requirements.txt` - Python dependencies
