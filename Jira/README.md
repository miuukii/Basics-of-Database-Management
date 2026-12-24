## Jira (может не запуститься)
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

### 2. Получить платформу обратной связи и коммуникации как часть инструментария **DevOps**

Загрузить образ, создать и запустить контейнер
```shell
docker run -d --name jira -p 2990:8080 atlassian/jira-software:latest
```
или (альтернатива)
```shell
docker run -d --name jira -p 2990:8080 atlassian/jira-software
```
Запустите лог Jira для наблюдением за процессом подготовки приложения:
```shell
docker logs -f jira
```
![](/Dockerfile/images/jira-logs.png)

[Зайти в админ-панель Jira в браузере по адреcу http://localhost:2990](http://localhost:2990)

![](/Dockerfile/images/jira-setup.png)