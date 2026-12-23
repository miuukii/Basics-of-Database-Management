## Welcome to Docker

### 1. Подготовка

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные контейнеры:
```shell
docker container prune
```
Или принудительно удалить все:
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

***

### 2. Проверка порта 8088

```shell
netstat -tuln | grep :8088
```

### 3. Загрузить образ, создать и запустить контейнер

```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

![Скрин запуска](../Dockerfile/images/welcome-run.png)

Проверка: открыть http://localhost:8088 в браузере

![Скрин в браузере](../Dockerfile/images/welcome-web.png)

Проверить контейнер:
```shell
docker ps
```

![Скрин контейнера](../Dockerfile/images/welcome-ps.png)

Зайти в контейнер:
```shell
docker exec -it welcome-to-docker /bin/sh
```

Показать инфу по ОС:
```shell
uname -a
```

![Скрин uname](../Dockerfile/images/welcome-uname.png)

```shell
cat /etc/os-release
```

![Скрин os-release](../Dockerfile/images/welcome-os.png)

Обновить источники приложений:
```shell
apk update && apk upgrade
```

Установить приложение:
```shell
apk add fastfetch
```

Запустить:
```shell
fastfetch
```

![Скрин fastfetch](../Dockerfile/images/welcome-fastfetch.png)

Выйти из контейнера:
```shell
exit
```