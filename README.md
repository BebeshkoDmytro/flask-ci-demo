# Flask CI demo

Невеликий Flask-застосунок із CI-конвеєром на GitHub Actions.

## Що робить застосунок

- `GET /` — вітальне повідомлення;
- `GET /health` — перевірка стану (`{"status": "ok"}`);
- `GET /api/divide?a=<число>&b=<число>` — ділення; повертає 400 при діленні на нуль або некоректних параметрах.

## CI-конвеєр (`.github/workflows/ci.yml`)

На кожен push у `main`, тег `v*`, pull request у `main` та запуск вручну:

1. **Job `test`** — встановлює Python, ставить залежності, запускає `pytest` із вимірюванням покриття. Якщо покриття нижче **90%**, крок падає з анотацією про фактичний відсоток. Звіти (`coverage.xml`, `junit.xml`) зберігаються як артефакти, таблиця покриття — у Job Summary.
2. **Job `docker`** (лише після успішного `test`) — збирає Docker-образ через Buildx і публікує його в `ghcr.io/<owner>/<repo>`. У pull request образ лише збирається, без публікації.

## Запуск тестів локально

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pytest --cov --cov-report=term-missing
coverage report --fail-under=90
```

## Запуск застосунку

```bash
pip install -r requirements.txt
gunicorn --bind 0.0.0.0:8000 "app:create_app()"
```
