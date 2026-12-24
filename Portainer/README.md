## Portainer
### 1. Подготовка

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные или не запущенные (**Exited**, **Created**) учебные контейнеры:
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

### 2. Вариант с томами (с сохранением данных)

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```
[Подключиться через браузер по http://localhost:9000/](http://localhost:9000/)

Создайте пароль администратора (>= 12 символов) и войдите в админ-панель и в ней нажать кнопку **Home** чтобы сделать скриншот панели.

Чтобы получить **токен** для создания пользвателя, смотрите лог этого контейнера:
```shell
docker logs portainer
```
![](/Dockerfile/images/portainer-home.png)
