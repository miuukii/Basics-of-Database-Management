## База данных Redis

### 1. Подготовка

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```

Или так удалить все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очистить все ненужные (учебные) тома:
```shell
docker volume prune -a
```
***

### 2. Получение образа, создание и запуск контейнера **Redis**

```shell
docker run -d --name my-redis -p 6379:6379 redis:alpine
```
![](/Dockerfile/images/redis-run.png)

Подключиться к **Redis CLI**:
```shell
docker exec -it my-redis redis-cli
```
![](/Dockerfile/images/redis-exec.png)
