## Apache со статическим сайтом вне контейнера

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

### 2. Создание каталога проекта

```shell
cd ~ && mkdir my-site && cd my-site && touch index.html
```

### 3. Запуск Apache с монтированием папки

```shell
docker run -d \
  --name my-apache-site \
  -p 8081:80 \
  -v $(pwd):/usr/local/apache2/htdocs \
  httpd:alpine
```

![Скрин запуска](/Dockerfile/images/apache-static-run.png)

Проверка контейнера:

```shell
docker ps
```

![Скрин контейнера](/Dockerfile/images/apache-static-ps.png)

Откройте: http://localhost:8081

![Скрин сайта в браузере](/Dockerfile/images/apache-static-web.png)