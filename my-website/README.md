# Nginx Static Site

## Dockerfile
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

## Сборка
```bash
docker build -t my-site .
```

## Запуск
```bash
docker run -d -p 8081:80 --name my-site -v "$(pwd)":/usr/share/nginx/html my-site
```

## Результат
Привет из контейнера! 🐳

## Скриншот
![Результат](/Dockerfile/images/Dockersite.png)