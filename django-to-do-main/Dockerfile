FROM python:3.8-slim

WORKDIR /app

RUN pip install --no-cache-dir "Django>=2.2, <3.0"

COPY . .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]