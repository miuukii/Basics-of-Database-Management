# TypeScript App

## Dockerfile
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig.json ./
RUN npm install
COPY src ./src
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./
RUN npm install --omit=dev
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

## Сборка
```bash
docker build -t my-ts-app .
```

## Запуск
```bash
docker run -it --rm my-ts-app
```

## Результат
```
Hello, Developer! Welcome to TypeScript in Docker! 🐳
```

## Скриншот
![Результат](/Dockerfile/images/ts.png)