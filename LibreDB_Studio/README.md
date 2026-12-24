## LibreDB Studio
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

### 2. Создание и запуск LibreDB Studio

```shell
docker run -p 3000:3000 ghcr.io/libredb/libredb-studio:latest
```
в консоле вы увидите сгенерированные автоматически e-mail и пароль, которые введёте в Sing In интерфейса приложения в [браузере http://localhost:3000](http://localhost:3000)

или (альтерантива) с заданными заранее e-mail и пароль (Git-Bash/Linux/WSL 2.0/Mac):
```shell
docker run -d \
  --name libredb-studio \
  -p 3000:3000 \
  -e ADMIN_EMAIL=admin@example.com \
  -e ADMIN_PASSWORD=YourStrongPassword \
  -e JWT_SECRET=your-random-32-char-secret-string \
  ghcr.io/libredb/libredb-studio:latest
```
где `admin@example.com` и `YourStrongPassword` ваши email и пароль

[Открыть в браузере http://localhost:3000](http://localhost:3000)

Чтобы выйти из проекта в консоле, выполните `Ctrl+C`

![](/Dockerfile/images/libredb-login.png)

### 3. Удалить проект

Получаем имя
```shell
docker ps -a
```
останавливаем его, если запущен
```shell
docker stop имя_контейнера
```
удаляем контейнер
```shell
docker rm имя_контейнера
```
получаем имя образа
```shell
docker images
```
и удаляем
```shell
docker image rm ghcr.io/libredb/libredb-studio:latest
```