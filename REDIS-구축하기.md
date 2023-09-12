## AWS REDIS 구축

[AWS redis 구축 메뉴얼](https://ujin-dev.tistory.com/73)

## EC2 에 REDIS CLI 구축

### 1. GCC 설치
```
sudo yum install gcc
```

### 2. redis-cli 설치

```
wget http://download.redis.io/redis-stable.tar.gz # 압축파일 다운로드
tar xvzf redis-stable.tar.gz # 압축해제
cd redis-stable # 이동
make distclean 
make
```

### 3. redis-cli 실행

redis-stable>src 에 위치해있는 redis-cli 라는 이름의 실행파일 실행
```
./redis-cli -c -h {레디스 엔드포인트} -p 6379

```

잘 되었는지 확인

```
set a "hello"
```

![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/94e572cc-5bb6-4144-a41a-a18e2b1cad2a)

