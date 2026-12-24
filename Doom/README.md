## Ретро-игра Doom/Freedoom
### Способ 1

Получить образ, создать и запустить контейнер
```shell
docker run --rm -it --shm-size=512m -p 6901:6901 -e VNC_PW=password kasmweb/doom:1.19.0
```
[После установки открыть в браузере этот адрес](https://localhost:6901/)

Логин: `kasm_user`
Пароль: `password`

![](/Dockerfile/images/doom-browser.png)