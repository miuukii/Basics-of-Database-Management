# Dockerfile. Hello-world

## Dockerfile

```dockerfile
# Используем минимальный базовый образ Alpine Linux
FROM alpine:latest
# Команда, которая выполнится при запуске контейнера
CMD ["echo", "Привет, Docker! 🐳"]
```

## Сборка

```bash
docker build -t hello-world .
```

## Запуск

```bash
docker run --rm hello-world
```

## Результат

```
Привет, Docker! 🐳
```

## Скриншот

![Результат](/Dockerfile/images/hello-Docker.png)