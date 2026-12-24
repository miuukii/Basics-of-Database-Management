## `MySQL` база данных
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

### 2. Получение образа, создание и запуск контейнера

1. Запуск **MySQL**

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```
2. Подключиться
```shell
docker exec -it my-mysql mysql -u root -p
```
> Пароль: rootpassword

![](/Dockerfile/images/MySQL-pswrd.png)

### 3. Выполнить несколько команд в базе дыннх **SQL** для проверки

Получить список баз данных:
```sql
SHOW DATABASES;
```
![](/Dockerfile/images/MySQL-sd.png)

Получить версию:
```sql
SELECT version();
```
![](/Dockerfile/images/MySQL-version.png)

выйти из БД
```sql
exit
```
![](/Dockerfile/images/MySQL-exit.png)