# .NET App

## Dockerfile
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyApp.csproj", "."]
RUN dotnet restore "MyApp.csproj"
COPY . .
RUN dotnet publish "MyApp.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 80
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

## Сборка
```bash
docker build -t myapp .
```

## Запуск
```bash
docker run -d -p 8081:80 --name myapp myapp
```

## Результат
`Hello from Docker! Привет из Docker!`

## Скриншот
![Результат](/Dockerfile/images/hello-hello.png)