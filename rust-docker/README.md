# Rust App

## Dockerfile
```dockerfile
FROM rust:1-slim AS builder
WORKDIR /app
COPY Cargo.toml .
COPY src ./src
RUN cargo build --release

FROM debian:stable-slim
RUN useradd --create-home appuser
WORKDIR /home/appuser
COPY --from=builder /app/target/release/rust-app ./rust-app
USER appuser
CMD ["./rust-app"]
```

## Сборка
```bash
docker build -t rust-app .
```

## Запуск
```bash
docker run --rm rust-app
```

## Результат
```
Hello from Rust inside Docker! 🦀
Если вы это видите — всё работает правильно.
```

## Скриншот
![Результат](/Dockerfile/images/rust.png)