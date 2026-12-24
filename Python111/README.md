## Python для запуска скриптов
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

### 2. Создание проекта

1. Создайте **Python** скрипт в папке `my_python_script`

создать каталог и перейти в него:
```shell
mkdir my_python_script && cd my_python_script
```
создать скрипт:
```shell
echo "print('Hello from Python in Docker')" > script.py
```
2. Запустите скрипт в контейнере с **Python**

```shell
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
```
![](/Dockerfile/images/python111-run.png)

3. Интерактивный **Python** (опционально) - можете повыполенять операторы Python в CLI
```shell
docker run -it --rm python:alpine python
```
![](/Dockerfile/images/python111-cli.png)

выйти из контейнера по `exit`