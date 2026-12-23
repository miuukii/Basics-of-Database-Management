## Apache со статическим сайтом внутри контейнера

### 1. Подготовка

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить остановленные контейнеры:
```shell
docker container prune
```
Удалить все учебные контейнеры:
```shell
docker rm -f $(docker ps -aq)
```
Очистить тома:
```shell
docker volume prune -a
```
Удалить образы:
```shell
docker image prune -a
```
Очистить кэш сборок:
```shell
docker builder prune -a
```

### 2. Получить образ, создать и запустить контейнер

```shell
docker run -d --name my-apache -p 8081:80 httpd
```

![Скрин запуска](../Dockerfile/images/apache-run.png)

Откройте в браузере: http://localhost:8081

![Скрин Apache в браузере](../Dockerfile/images/apache-web.png)

Проверить контейнер:
```shell
docker ps
```

![Скрин контейнера](../Dockerfile/images/apache-ps.png)

### 3. Редактирование веб-страницы в контейнере

```shell
docker exec -it my-apache bash
```

Установить Micro:
```shell
apt update && apt install -y micro
```

Открыть `index.html`:
```shell
micro /usr/local/apache2/htdocs/index.html
```

HTML:
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Apache в Docker</title>
</head>
<body>
    <h1>Привет из Apache в Docker! 🐳</h1>
    <p>Здесь может быть любой русский текст.</p>
</body>
</html>
```

Сохранить `Ctrl+S`, выйти `Ctrl+Q` (или `F4`).

Обновите страницу в браузере: http://localhost:8081

![Скрин изменённой страницы](../Dockerfile/images/apache-index.png)

Выйти из контейнера:
```shell
exit
```