# Node.js App

## Dockerfile
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev

FROM node:20-alpine
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
WORKDIR /app
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .
USER nodejs
EXPOSE 3000
CMD ["node", "app.js"]
```

## Сборка
```bash
docker build -t my-node-app .
```

## Запуск
```bash
docker run -d -p 3000:3000 --name my-node-app my-node-app
```

## Результат
`Hello from Node.js in Docker! 🐳`

## Скриншот
![Результат](/Dockerfile/images/node.png)