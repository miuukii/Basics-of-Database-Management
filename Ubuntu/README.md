## Ubuntu для тестирования команд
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

### 2. Загрузка, запуск и вход во временный **Ubuntu** контейнер

```shell
docker run -it --rm ubuntu:latest /bin/bash
```
![](/Dockerfile/images/ubuntu.run.png)

> Если получите такую ошибку:
```
Unable to find image 'ubuntu:latest' locally
docker: Error response from daemon: Get "https://registry-1.docker.io/v2/library/ubuntu/manifests/sha256:d1e2e92c075e5ca139d51a140fff46f84315c0fdce203eab2807c7e495eff4f9": net/http: TLS handshake timeout

Run 'docker run --help' for more information
```
то игнорируйте и снова запустите команду загрузки образа **Ubuntu**!

Установите что-нибудь внутри, например:
```shell
apt update && apt install fastfetch
```
или **neofetch**, если не находит **fastfetch**

Выполнить **fastfetch**:
```shell
fastfetch
```
![](/Dockerfile/images/ubuntu-fastfetch.png)

Выйти из контейнера можно по команде `exit`
