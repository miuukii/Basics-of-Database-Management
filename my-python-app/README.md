# Python App

## Dockerfile
```dockerfile
FROM python:3-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
```

## app.py
```python
print("Hello from Python in Docker! 🐍")
```

## Сборка
```bash
docker build -t my-python-app .
```

## Запуск
```bash
docker run --rm my-python-app
```

## Результат
```
Hello from Python in Docker! 🐍
```

## Скриншот
![Результат](/Dockerfile/images/Hello-from-python.png)