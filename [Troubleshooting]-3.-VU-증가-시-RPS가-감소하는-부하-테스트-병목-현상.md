# VU 증가 시 RPS가 감소하는 부하 테스트 병목 현상


## 1.문제 사항 
### 1-1. 서버 환경

### 시스템 리소스

| 구성 요소 | CPU | Memory |
|----------|-----|--------|
| **Application** | 2~4코어 | 4~8GB |
| **MySQL** | 2~4코어 | 2~4GB |

<br>

> [!IMPORTANT]
> ### [문제1] 부하 테스트로 Application 또는 MySQL의 리소스(CPU, Memory)에서 병목 현상을 찾으려 했지만,
> ### 부하가 발생하지 않는다.

- MySQL CPU 사용량 
<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/a1fd2928-58c5-406f-a613-6703ca7103ce" />

    
- MySQL Memory 사용량 
<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/459890a6-f1ea-404b-81fb-6420a293fd7e" />

<br>
<br>

> 4코어 기준으로 CPU가 계속 돌아가고 있지만, <u>CPU에 병목 현상이 일어났다고 할 수는 없는 사용량</u>이다. <br>
> 원래 부하 테스트라면 DB쪽의 병목을 예상하지만, CPU/Memory 리소스 모두 여유로운 편이다.<br>
> (Application의 리소스도 역시 여유롭다.)

<br>

> [!IMPORTANT]
> ### [문제2] 부하 테스트의 VU를 증가시키면 오히려 RPS가 떨어진다.
### 1차 부하 테스트 스크립트 
```javascript
stages: [
        { duration: '1m', target: 100 },
        { duration: '2m', target: 150 },
        { duration: '3m', target: 300 },
        { duration: '2m', target: 150 },
        { duration: '1m', target: 100 },
        { duration: '1m', target: 0 },
    ]
```
<br>

<img width="623" height="203" alt="image" src="https://github.com/user-attachments/assets/4ac836ac-c85b-4e04-8ade-a5e36d262b75" />
<br>
<br>
<img width="621" height="541" alt="image" src="https://github.com/user-attachments/assets/047e1aa3-f52a-4218-8343-b8d51c4f6e98" />

<br>
<br>

### 2차 부하 테스트 스크립트
> 1차 부하 테스트의 캐시가 2차 부하 테스트에 영향을 주기 때문에, <u>캐시 초기화 진행 후 부하 테스트 진행</u>
```javascript
stages: [
        { duration: '1m', target: 150 },
        { duration: '2m', target: 300 },
        { duration: '3m', target: 500 },
        { duration: '2m', target: 300 },
        { duration: '1m', target: 150 },
        { duration: '1m', target: 0 },
    ]    
```


<img width="619" height="202" alt="image" src="https://github.com/user-attachments/assets/c3d750d2-fcb1-4a13-a18f-258fa3e3f5ff" />
<br>
<br>
<img width="623" height="539" alt="image" src="https://github.com/user-attachments/assets/a48851eb-2b90-4360-8c54-4efcb87f30fd" />

<br>
<br>

> 부하 테스트의 target을 약 1.5배 정도 늘렸지만, 오히려 더 불안정하고 <u>높아진 target에 비해 RPS가 더 떨어진다.</u> 

<br>
<br>

> [!NOTE]
> ## 2. 문제 해결 시도
위의 문제를 정리하면, 부하 테스트의 VU가 높아지면 MySQL의 CPU의 부하가 예측되지만, <br>
현재는 CPU의 활동은 부하가 되지 않을 정도이고 <u>VU가 높아질 수록 "어떤 것" 떄문에 더 처리량이 떨어지는 현상</u>이다. 

<br>

### 2-1. 새로운 커넥션들로 핸드셰이크/연결 대기
<img width="829" height="261" alt="image" src="https://github.com/user-attachments/assets/ad788900-016c-4d48-98f0-b9b9a38939a5" />

먼저 가벼운 마음으로 연결 지연으로 인한 문제를 추측했다. <br>

부하 테스트 후 나온 결과값으로 http_req_connecting / tls_handshaking의 시간을 알 수 있다.<br>
위의 그림을 보면, http_req_connecting / tls_handshaking값들은 겨우 몇 십μs 으로 문제로 신경쓰일만한 것은 아니다. 

<br>

### 2-2. DB 커넥션 풀 / Tomcat thread 수 문제
```yaml
datasource:
    hikari:
      maximum-pool-size: 50
      idle-timeout: 30000
  

server:
    tomcat:
        threads:
          max: 500
```

<u>커넥션 풀과 Thread의 개수 부족으로 인한 처리량 문제도 의심</u>해보았다. <br>
충분히 커넥션 풀과 Thread의 수를 늘려본 후 부하 테스트를 해보았다. 

<br>

<img width="800" height="80" alt="image" src="https://github.com/user-attachments/assets/9d5b986a-a04c-425d-8a5f-7bb02e06483b" />
<br>
<br>
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/e0e46030-71da-4ce0-8cfe-0ba8deb07ba6" />



하지만 아쉽게도 커넥션 풀과 Thread의 개수를 늘리는 것으로 문제 해결이 되지 않았다.<br>

> 서비스 로직에 비관적 락이 있긴 하지만, thread의 상태가 BLOCKED 0이기 때문에 고려하지 않았다. 

<br>

### 2-2-1. 스레드 덤프로 문제 파악해보기
<img width="801" height="244" alt="image" src="https://github.com/user-attachments/assets/7e338316-4247-4b1c-bf64-0ac1c0375397" />


위 그림은 수백개의 스레드 중 한개의 Call Stack을 나타내는 것으로, 대부분 TIMED_WAITING 상태이다.<br>
Call Stack들을 확인해보면 TaskQueue가 비워져있어 대기하고 있는 상태이다.

이를 정리해보면, <u>일하지 않고 대기중인 스레드들이 많기때문에 스레드의 문제라고는 볼 수 없다.</u><br>
만일 정말 스레드의 문제였다면, CPU 사용량이 저렇게 낮지는 않았을 것이라 생각한다. 


> 너무 많은 스레드는 컨텍스트 스위칭과 동기화로 CPU의 부담을 줄 수 있기 때문에 <br>
> Thread 수를 200으로, 커넥션 풀도 4코어 CPU를 사용하기에 20개로 낮췄다.

<br>

### 2-3. 디스크 I/O (문제 해결)
이전 부하 테스트를 하면서 CPU와 Memory 사용량에만 집중을 하였다. <br> 
하지만 DB에서는 <u>디스크의 병목</u>도 많이 발생하기 때문에, 이 부분도 신경 써야된다. 

```cmd
docker stats
```

<img width="800" height="90" alt="image" src="https://github.com/user-attachments/assets/9f6ba74d-a05d-44f3-a24d-d9f0615ca5aa" />


> 1번 부하 테스트를 진행 했을때, BLOCK I/O가 눈에 띈다. <br>
> (BLOCK I/O는 컨테이너가 호스트의 디스크와 주고받은 데이터 누적량)

<u>높은 확률로 이 부분에서의 병목 현상이 의심된다. </u>

<br>

### 2-3-1. 서비스 로직의 쿼리문 성능
우선 첫번째로, 부하 테스트에 사용되는 서비스 로직에서 <u>조회 쿼리문들의 실행 계획</u>들을 전부 살펴보았다. <br>
그 중 문제가 있는 쿼리 문이 있었다. 

### 좌석 선점 쿼리 
<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/3bf8b638-1074-433a-9062-2db76e26f04a" />


```sql
SELECT cs1_0.id, cs1_0.amount, cs1_0.blocked_at, cs1_0.blocked_by, 
       cs1_0.concert_id, cs1_0.expire_at, cs1_0.seat_id, 
       cs1_0.section_id, cs1_0.status 
FROM concert_seat cs1_0 
WHERE cs1_0.concert_id = ?
  AND cs1_0.seat_id IN (?, ?, ?) 
FOR UPDATE;
```

<br>

> 쿼리 튜닝이 필요한 지금은 [03] 좌석 정보 조회 / [06] 상태 업데이트이다. 

<br>

<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/8e2830de-b8f6-40da-8acd-8fce58946794" />


해당 쿼리의 실행계획을 보면 전체 스캔으로 효율성이 떨어진다. <br>
해당 로직에서 <u>유니크한 좌석을 concert_id와 seat_id를 복합 인덱스로 주어 얻을 수</u> 있다. 

**<u>concertSeat 엔티티는 초기에 생성되고, 이후 추가 삽입/삭제가 되지 않는다.</u>**<br>
때문에 해당 컬럼들을 인덱스로 두면 단점보다는 장점을 더 많이 얻을 수 있다.


```java
@Entity
@Table(indexes = {
        @Index(name = "idx_concert_seat_primary", columnList = "seat_id,concert_id")
})
. . . 
```
<br>
seat_id가 concert_id 보다 더 높은 카디널리티를 갖고 있기 때문에, 복합 인덱스의 순서를 seat_id로 먼저 두었다.
<br>

### 복합 인덱스 적용 전 
<img width="800" height="220" alt="image" src="https://github.com/user-attachments/assets/a597df40-74ad-45c0-aa81-9220a21ea3fc" />
<br>
<br>
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/cd3fdd41-5a03-445d-a95a-0f441ee8307b" />

<br>
<br>

### 복합 인덱스 적용 후
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/f76a5fc5-2339-42a1-a236-dfcbea98c349" />
<br>
<br>
<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/0b60a50f-c337-47b1-93d5-82f45f933089" />

<br>
<br>

> 3개의 데이터를 조회 후 업데이트 (<u>0.058s → 0.014s / 약 4만개 데이터 기준</u>)
> **약 75% 이상의 쿼리 성능이 개선되었다.** 

<br>

### 2차 부하테스트 스크립트
```javascript
stages: [
        { duration: '1m', target: 150 },
        { duration: '2m', target: 300 },
        { duration: '3m', target: 500 },
        { duration: '2m', target: 300 },
        { duration: '1m', target: 150 },
        { duration: '1m', target: 0 },
    ]
    
```
<img width="623" height="233" alt="image" src="https://github.com/user-attachments/assets/6f13cd23-8d6e-4325-8c62-b4dd74f4ba54" />
<br>
<br>
<img width="623" height="567" alt="image" src="https://github.com/user-attachments/assets/e1153af0-7e07-4fbb-beb2-6d9aa74cd6d9" />

<br>
<br>

> 확실히 인덱스 적용 후로  처리가 더 안정적이고, 처리량도 약 75% 증가했다. <br>

<br>

#### 이번에는 더 많은 부하를 주어서 테스트 해보자. 

<br>

### 3차 부하테스트 스크립트 (target 1.5배 증가)

```javascript
stages: [
        { duration: '1m', target: 300 },
        { duration: '2m', target: 500 },
        { duration: '3m', target: 700 },
        { duration: '2m', target: 500 },
        { duration: '1m', target: 300 },
        { duration: '1m', target: 0 },
    ]
```
<img width="622" height="233" alt="image" src="https://github.com/user-attachments/assets/954fc614-4d88-4b07-a90e-360d740290b3" />
<br>
<br>
<img width="618" height="538" alt="image" src="https://github.com/user-attachments/assets/6271baf5-de2c-4a24-b86e-e8f860916929" />

<br>
<br>

> target 1.5배 증가시키니, 처리량의 한계가 보인다.





