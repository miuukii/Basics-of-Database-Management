## Node.js для JavaScript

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

### 2. Получение образа, создание и запуск контейнера с Node.js

Запустить **Node.js REPL**:
```shell
docker run -it --rm node:alpine node
```
И запустить скрипт:
```shell
console.log('Hello from Docker!');
```
![](/Dockerfile/images/node-repl.png)

Для выхода из консоли:
```shell
.exit
```
или сразу всё вместе:
```shell
docker run --rm node:alpine node -e "console.log('Hello')"
```
