# Flask + Python

## Dockerfile
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

## Запуск
```bash
docker build -t my-flask-app .
docker run -d --name my-running-app -p 8082:5000 my-flask-app
```

## Результат
`Hello, Docker! Привет из Flask!`

## Скриншот
![Результат](/Dockerfile/images/Flask.png)