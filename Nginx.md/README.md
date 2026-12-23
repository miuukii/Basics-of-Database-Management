## Практическая работа на примере готового образа Nginx в Docker

> **Nginx** - это легкий и небольшой веб-сервер

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

- > Никогда в разработке не используйте русские имена файлов и каталогов!
- > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!
- > Перед созданием проекта убедитесь, что порт, который собираетесь использовать не занят другим приложением!
- > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

## Этапы

### 1. Проверить Docker

Получить версию установленного у вас Docker
```shell
docker version
```

![Скрин версии Docker](/Dockerfile/images/docker_version.png)

> Готовые образы берутся из сторонних источников: **Docker Hub** или другие

[Ссылка на Docker Hub](https://hub.docker.com/)

### 2. Подготовка Docker (чтобы начать работать с "чистого листа")

1. Остановить все запущенные контейнеры
1. Удалить все остановленные контейнеры
1. Удалить все неиспользуемые образы

- Следует убедиться, нет ли у вас уже установленных и запущенных контейнеров:
```shell
docker ps -a
```
- Если есть, то лучше их остановить:
```shell
docker stop $(docker ps -q)
```
- Если остановленные контейнеры не нужно, то удалить их:
```shell
docker container prune
```
или
```shell
docker container prune $(docker ps -q)
```
- Ещё раз убедиться, что нет лишних контейнеров:
```shell
docker ps -a
```
![Скрин подготовки](../Dockerfile/images/nginx-prepare.png)

- Опционально можно удалить ненужные образы. Показать текущие образы:
```shell
docker images
```
Удалить все ненужные образы
```shell
docker image prune -a
```
или
```shell
docker rmi $(docker images -q)
```

> Удалять нужно только учебные контейнеры и образы, т.к. есть риск потерять важные данные, которые могут содержаться в контейнерах!

### 3. Получение готового образа Nginx

1. Поиск и получение готового образа на Docker Hub
1. Создание и запуск контейнера из полученного образа
1. Проверка состояния приложения из Docker-контейнера
1. Управление контейнером

Найти нужный образ на **Docker Hub**
```shell
docker search nginx
```
![Скрин вывода поиска по слову nginx](/Dockerfile/images/nginx-search.png)

Так же готовый образ можно искать в **Docker Desktop**

Получить, создать и запустить Nginx
```shell
docker run -d --name my-nginx -p 81:80 nginx
```
`docker run` объединяет команды `docker pull`, `docker create` и `docker start`

![](/Dockerfile/images/nginx-run.png)

Если запуск контейнера не удался, то проверьте уже созданные контейнеры с таким именем у себя
```shell
docker ps -a
```
![](/Dockerfile/images/nginx-ps.png)

Показать загруженный на ваш компьютер образ
```shell
docker images
```
![](/Dockerfile/images/nginx-images.png)

Показать работающий Nginx

Способ 1
```shell
curl http://localhost:81/
```
![Скрин вывода curl](/Dockerfile/images/nginx-curl.png)

Способ 2 - [Открыть в браузере приложение по адресу http://localhost:81/](http://localhost:81/)

![Скрин nginx в браузере](/Dockerfile/images/nginx-web.png)

### 4. Проверить работу контейнера

Показать наличие загруженного файла образа
```shell
docker images
```
![Скрин образа](/Dockerfile/images/nginx-images.png)

Показать только запущенные контейнеры
```shell
docker ps
```
или показать все контейнеры (в т.ч. остановленные)
```shell
docker ps -a
```
![Скрин контейнера](/Dockerfile/images/nginx-check-ps.png)

> Из одного образа можно получить несколько контейнеров!

### 5. Управление контейнером

#### Мониторинг контейнеров

Показать состояние всех контейнеров
```shell
docker ps -a
```
![Скрин контейнеров](../Dockerfile/images/nginx-check-ps.png)

Показать подробности о контейнере
```shell
docker inspect my-nginx
```
![Скрин inspect](/Dockerfile/images/nginx-inspect.png)

Запустить мониторинг контейнеров
```shell
docker stats
```
![Скрин stats](/Dockerfile/images/nginx-stats.png)

> Выйти из мониторинга контейнеров можно по `Ctrl+C`

Получить лог контейнера
```shell
docker logs my-nginx
```
![Скрин логов](/Dockerfile/images/nginx-logs.png)

Показать логи в режиме ожидания
```shell
docker logs -f my-nginx
```
> Выйти из логов в режиме ожидания можно по `Ctrl+C`

![Скрин логов](/Dockerfile/images/nginx-logs.png)

#### Управление контейнером

Остановить контейнер
```shell
docker stop my-nginx
```
Снова запустить контейнер
```shell
docker start my-nginx
```
Перезапустить контейнер
```shell
docker restart my-nginx
```
Зайти в контейнер
```shell
docker exec -it my-nginx bash
```
Внутри контейнера можно повыполнять некоторые команды Linux

Получить информацию об ОС контейнера:
```shell
uname -a
```
![Скрин uname](/Dockerfile/images/nginx-uname.png)

Получить больше информации об ОС контейнера
```shell
cat /etc/os-release
```
![Скрин os-release](/Dockerfile/images/nginx-os-release.png)

Установить **Fastfetch**
```shell
apt update && apt install -y fastfetch
```
> apt update - обновит списки источников приложений, apt install - установит указанное приложение
Запустить **Fastfetch**
```shell
fastfetch
```
![Скрин fastfetch](/Dockerfile/images/nginx-fastfetch.png)

Можно установить ещё несколько приложений внутри Docker-контейнера:
```shell
apt update && apt install -y fastfetch htop inxi cmatrix hollywood caca-utils mc micro
```
> На все вопросы ответьте `1` и `Enter`

и позапускать их отдельно друг от друга:
```shell
htop
```
![Скрин вывода htop]()

> Выйти из `htop` можно по **Q**

```shell
cmatrix
```

> Выйти из `cmatrix` можно по **Q**

```shell
cacafire
```
> Выйти из `cmatrix` можно по **Ctrl+C**

```shell
hollywood
```

> Выйти из `hollywood` можно по `Ctrl-C`

Выйти из контейнера можно командой `exit`

Отредактировать текст страницы приветствия **Nginx** (Находится в разработке!)

Если вы случайно вышли из контейнера, то снова выполните вход:
```shell
docker exec -it my-nginx /bin/bash
```
Открыть файл `index.html` для редактирования содержимого
```shell
micro /usr/share/nginx/html/index.html
```
Файл index.html
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Приветственная страница index.html</title>
</head>
<body>
    <h1>Привет из контейнера index.html! 🐳</h1>
    <p>Здесь может быть любой русский текст.</p>
</body>
</html>
```
отредайтируйте и сохраните по `Ctrl+S` и выйти из режима редактирования по `Ctrl+Q` или `F4`

[Проверить изменения на открытой странице >>](http://localhost:81/)

![Скрин изменённой страницы в браузере](/Dockerfile/images/nginx-index.png)

Выйти из контейнера:
```shell
exit
```
Остановить все запущенные контейнеры
```shell
docker stop $(docker ps -q)
```
Удалить все остановленные контейнеры
```shell
docker container prune $(docker ps -q)
```
Удалить все образы
```shell
docker rmi $(docker images -q)
```
Или удалить по `id` нужный образ
```shell
docker rmi id_образа
```
**Результат оформить в виде отдельного `README.md` со скриншотами ваших действий и прислать ссылку преподавателю.**

> Если вы обнаружили ошибку в этом тексте - сообщите пожалуйста автору!