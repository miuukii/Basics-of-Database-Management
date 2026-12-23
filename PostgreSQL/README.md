## PostgreSQL

### 1. Подготовка

```shell
docker stop $(docker ps -q)
docker container prune
docker rm -f $(docker ps -aq)
docker volume prune -a
docker image prune -a
docker builder prune -a
```

### 2. Запуск PostgreSQL

```shell
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```

![Скрин запуска](/Dockerfile/images/postgres-run.png)

```shell
docker ps
```

![Скрин контейнера](/Dockerfile/images/postgres-ps.png)

### 3. Подключение к БД

```shell
docker exec -it my-postgres psql -U postgres
```

Список баз данных:

```sql
\l
```

![Скрин списка БД](/Dockerfile/images/postgres-db-list.png)

Версия:

```sql
SELECT version();
```

![Скрин версии](/Dockerfile/images/postgres-version.png)

```sql
exit
```