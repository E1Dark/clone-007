# Krisha Full Clone (MVP)

Готовый Django-проект с функционалом объявлений, фильтрами, картой, избранным и современным дизайном (Tailwind).
## Как запустить (Windows / macOS / Linux)

```bash
cd krisha_full_clone
python -m venv .venv
# Активируй venv:
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # создай админа
python manage.py runserver
```

Зайди на http://127.0.0.1:8000/ и в админку /admin/.
