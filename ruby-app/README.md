# Ruby App

## Dockerfile
```dockerfile
FROM ruby:3.3-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY Gemfile ./
RUN bundle install
COPY . .
CMD ["ruby", "app.rb"]
```

## Сборка
```bash
docker build -t ruby-app .
```

## Запуск
```bash
docker run -it --rm ruby-app
```

## Результат
🐱 Случайный факт о котах

## Скриншот
![Результат](/Dockerfile/images/ruby.png)