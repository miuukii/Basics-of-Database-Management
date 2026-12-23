## Alt Linux в Docker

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

### 2. Загрузка образа Alt

```shell
docker pull alt:sisyphus
```

![Скрин загрузки образа](/Dockerfile/images/alt-pull.png)

### 3. Запуск контейнера

```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```

![Скрин запуска контейнера](/Dockerfile/images/alt-run.png)

### 4. Установка и запуск Fastfetch

```shell
apt-get update && apt-get install -y fastfetch
```

```shell
fastfetch
```

![Скрин fastfetch](/Dockerfile/images/alt-fastfetch.png)

Выйти из контейнера:
```shell
exit
```