## Adminer (альтернатива phpMyAdmin)

### 1. Подготовка

```shell
docker stop $(docker ps -q)
docker container prune
docker rm -f $(docker ps -aq)
docker volume prune -a
docker image prune -a
docker builder prune -a
```

### 2. Установка и запуск

```shell
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```

![Скрин запуска](../Dockerfile/images/adminer-run.png)

Проверка:
```shell
docker ps
```

![Скрин контейнера](../Dockerfile/images/adminer-ps.png)

Откройте в браузере: http://localhost:8084

![Скрин Adminer в браузере](../Dockerfile/images/adminer-web.png)

> Без отдельно запущенного контейнера с БД админ-панель работать не будет. Заполнять данные не нужно.