# flask-ci-demo

Навчальний проєкт із дисципліни «Мережне програмування» (ЛБ №6).
Демонструє налаштування конвеєра **CI/CD** для Python-застосунку на Flask
засобами **GitHub Actions**.

## Можливості конвеєра
- Автоматичний запуск модульних тестів (`pytest`) із контролем покриття коду (поріг — 90%).
- Збирання та публікація контейнерного образу в **GitHub Container Registry (GHCR)**.
- Версіонування релізів за тегами (наприклад, `v1.0.0`).
- Захист основної гілки `main`: злиття лише через Pull Request з обов'язковими перевірками.

## Структура
- `app/` — застосунок на Flask (маршрути `/`, `/health`, `/api/divide`, `/api/stats`).
- `tests/` — модульні тести (`pytest`).
- `.github/workflows/ci.yml` — конвеєр CI/CD.
- `Dockerfile`, `.dockerignore` — збирання контейнерного образу.
- `pyproject.toml` — конфігурація тестів і покриття.

## Запуск локально
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
pytest                 # тести з контролем покриття
flask --app app run    # запуск застосунку
```

## Контейнер
```bash
docker build -t flask-ci-demo .
docker run -p 8000:8000 flask-ci-demo
```

## Посилання
- Конвеєр (GitHub Actions): https://github.com/BebeshkoDmytro/flask-ci-demo/actions
- Контейнерний образ (GHCR): вкладка **Packages** репозиторію, теги `latest` та `1.0.0`.

```bash
pip install -r requirements.txt
gunicorn --bind 0.0.0.0:8000 "app:create_app()"
```
