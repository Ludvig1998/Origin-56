FROM ubuntu:latest

RUN apt-get update && apt-get install -y gcc g++ clang nano && \
    gcc --version && clang --version

WORKDIR /app

COPY sort_selection.cpp .

# Сборка через gcc (как C++ компилятор) и clang
RUN gcc -x c++ -std=c++14 -pthread -o app_gcc sort_selection.cpp -lstdc++ && \
    clang -x c++ -std=c++14 -pthread -o app_clang sort_selection.cpp -lstdc++

CMD ["/bin/bash"]