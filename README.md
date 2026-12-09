# django_sprint4
## Запуск проекта (macOS / Linux)

Рекомендуется Python 3.12. Из корня `django-sprint4`:

```bash
python3.12 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py check
python -m pytest
python blogicum/manage.py runserver
```

Сайт: http://127.0.0.1:8000/.
В архиве сохранена исходная SQLite-база. Миграция 0002 добавляет
изображения и комментарии. При необходимости начать с пустой базы
можно предварительно сохранить резервную копию `blogicum/db.sqlite3`
и убрать этот файл; после `migrate` загрузить фикстуры командой
`python blogicum/manage.py loaddata db.json` (не обязательно).

Для входа в административную панель можно создать администратора:
`python blogicum/manage.py createsuperuser`.
Загруженные изображения сохраняются в `blogicum/media/`, письма —
в `blogicum/sent_emails/`. Виртуальное окружение создаётся локально.
