## MongoDB (NoSQL)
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

### 2. Получение и запуск MongoDB

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```
![](/Dockerfile/images/Mongo-run.png)

Подключиться через shell:
```shell
docker exec -it my-mongo mongosh
```

### 3. Выполнить несколько команд в базе данных MongoDB

Посмотреть текущие базы данных:
```shell
show dbs
```
Создать/переключиться на базу:
```shell
use myapp
```
Создать коллекцию и вставить документ:
```shell
db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })
```
Найти документы:
```shell
db.users.find()
```
Найти с фильтром:
```shell
db.users.find({ age: { $gt: 25 } })
```
Обновить документ
```shell
db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })
```
Удалить документ
```shell
db.users.deleteOne({ name: "Иван" })
```
Посмотреть коллекции
```shell
show collections
```
![](/Dockerfile/images/Mongo-cli.png)

Выйти
```shell
exit
```