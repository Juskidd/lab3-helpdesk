# ЛР 3. HelpDesk Lite

```bash
python -m pip install -r requirements.txt
python -m uvicorn starter:app
```

Swagger: http://127.0.0.1:8000/docs

Тикеты можно создавать, смотреть, менять и удалять. Список выдаётся по страницам, сортировка по дате или приоритету. Новый тикет — `open`. Запрещённый переход возвращает 409.
