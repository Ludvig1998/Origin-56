### Команды PowerShell для сборки и запуска(Задание №1)

```powershell
cd task1
docker build -t hello-world:v1 .
docker run --rm hello-world:v1
```

**Ожидаемый вывод:**

```text
Hello, World!
```
### Команды PowerShell для сборки и запуска(Задание №2)
```powershell
docker build -t sort-compilers:v1 .

### Проверка работы (gcc)

docker run -it --rm sort-compilers:v1 ./app_gcc

### Проверка работы (clang)
docker run -it --rm sort-compilers:v1 ./app_clang