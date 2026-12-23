## Metasploitable2 docker

### 1. Подготовка

```shell
docker stop $(docker ps -q)
docker container prune
docker rm -f $(docker ps -aq)
docker volume prune -a
docker image prune -a
docker builder prune -a
```

### 2. Получение образа

```shell
docker pull tleemcjr/metasploitable2
```

![Скрин загрузки образа](/Dockerfile/images/metasploitable-pull.png)

### 3. Создание и запуск контейнера

```shell
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```

![Скрин запуска контейнера](/Dockerfile/images/metasploitable-run.png)

### 4. Управление контейнером и образом

```shell
exit
docker rm metasploitable2
docker rmi tleemcjr/metasploitable2
```