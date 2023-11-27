## Redis란

- Remote Dictionary Server의 약자
- key - value 기반 in memory 데이터 구조 저장소
- 서버의 주 메모리에 저장

### 다양한 데이터 구조(Collection)

아래와 같은 7가지의 데이터 구조를 제공합니다

- strings: 키와 연결할 수 있는 가장 간단한 유형의 값으로 키-값 구조입니다. 값은 최대 512MB보다 클 수 없습니다.
- hashes: 값의 목록을 저장하는 구조입니다.
- lists: 순서가 유지되는 문자열 모음입니다.
- sets: 정렬되지 않은 문자열 모음입니다. 중복을 허용하지 않습니다.
- sorted sets: 값을 기준으로 순서가 정렬된 세트
- bitmaps: 실제 데이터 유형이 아닌 문자열 유형에 정의된 비트 지향 연산의 집합
- hyperLogLogs(HLL): 데이터 세트 내 고유 항목을 추정하리 위한 확률적 데이터 구조

### 싱글 스레드

Redis는 싱글 스레드 형식의 Event Loop 방식이며,  I/O Multiplexing을 통해 처리됩니다

## docker redis 설치

1. redis 이미지 받기

   ```docker
   docker pull redis
   ```

2. redis 실행

   ```docker
   $ sudo docker run -p 6379:6379 redis
   ```

3. redis container 접속

   ```docker
   docker exec -it redis /bin/bash
   ```

4. redis 접속

   ```docker
   /data# redis-cli
   ```
