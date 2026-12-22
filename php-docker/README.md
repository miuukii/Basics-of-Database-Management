# PHP App

## Dockerfile
```dockerfile
FROM php:8.2-apache
RUN docker-php-ext-install pdo_mysql mysqli
COPY src/ /var/www/html/
WORKDIR /var/www/html
EXPOSE 80
```

## Сборка
```bash
docker build -t php-app .
```

## Запуск
```bash
docker run -d -p 8081:80 --name my-php-app php-app
```

## Результат
Привет из PHP в Docker! 🐳

## Скриншот
![Результат](/Dockerfile/images/php.png)