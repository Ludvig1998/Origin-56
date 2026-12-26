FROM ubuntu:latest

RUN apt-get update && apt-get install -y gcc g++ nano && \
    gcc --version && g++ --version && nano --version

WORKDIR /app
COPY hello.cpp .
RUN g++ -o hello hello.cpp

CMD ["./hello"]