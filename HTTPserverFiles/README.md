## HTTP-сервер для раздачи файлов

### 1. Подготовка

> **Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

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

### 2. Создание каталога и файла проекта

1. Создайте каталог `HTTPserver`
```shell
mkdir HTTPserver && cd HTTPserver
```
2. Создайте тестовый файл в каталоге `HTTPserver`
```shell
echo "Hello from HTTP server" > test.txt
```
3. Запустите простой HTTP сервер

в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```
4. Проверьте
```shell
curl http://localhost:8082/test.txt
```
![](/Dockerfile/images/HTTP-curl.png)

[Не обязательно: откройте в браузере адрес: localhost:8082](localhost:8082)

![](/Dockerfile/images/http-helo.png)
