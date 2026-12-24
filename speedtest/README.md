## Тест скорости интернета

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

### 2. Получение образа, создание и запуск контейнера Speedtest

```shell
docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest
```
![](/Dockerfile/images/speedtest22.png)

[Открыть в браузере http://localhost:158/](http://localhost:158/)

![](/Dockerfile/images/speedtest.png)