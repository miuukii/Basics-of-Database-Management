# Pascal App

## Dockerfile
```dockerfile
FROM primeimages/freepascal:3.2.2
WORKDIR /app
COPY hello.pas .
RUN fpc hello.pas
CMD ["./hello"]
```

## Сборка
```bash
docker build -t pascal-app .
```

## Запуск
```bash
docker run --rm pascal-app
```

## Результат
```
Hello from Pascal in Docker! 🐳
```

## Скриншот
![Результат](/Dockerfile/images/pascal.png)