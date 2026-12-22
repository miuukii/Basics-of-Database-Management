# C++ Hello

## Dockerfile
```dockerfile
FROM gcc:latest AS build
WORKDIR /app
COPY hello.cpp .
RUN g++ -static -o hello hello.cpp

FROM alpine:latest
COPY --from=build /app/hello /usr/local/bin/hello
CMD ["hello"]
```

## hello.cpp
```cpp
#include <iostream>
int main() {
    std::cout << "Hello, Docker! from C++" << std::endl;
    return 0;
}
```

## Сборка
```bash
docker build -t cpp-hello .
```

## Запуск
```bash
docker run --rm cpp-hello
```

## Результат
```
Hello, Docker! from C++
```

## Скриншот
![Результат](/Dockerfile/images/cpp.png)