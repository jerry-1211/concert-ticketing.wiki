# 좌석 선점 동시성 문제

> [!IMPORTANT]
> ## 1-1. 좌석 선점과정에서 동시성 문제 발생
<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/56f72bbc-f4e6-4563-9ab9-62e2643b10e2" />

<br>
<br>

> 위와 같은 좌석 선점 로직을 갖고 있는 서비스이다. <br>
> 먼저 좌석의 상태가 'BLOCKED'인지를 확인 후, 사용 가능하면 좌석을 선점 할 수 있다. 

###  ex) 
1. 사용자 A와 사용자 B가 동시에  "A-a-1" 좌석 상태를 확인 했다.
2. "A-a-1" 좌석 상태는 사용 가능한 상태로 반환된다.
3. 사용 가능한 상태이므로, 좌석 선점을 한다. 
4. "A-a-1"의 좌석은 각각 두번 결제가 된다. 

<br>

### 1-2. 부하 테스트 스크립트
```javascript
stages: [
        { duration: '3s', target: 500 },
    ]
    . . . 
    
// 좌석 1~100까지만 테스트
const seatIds  = [randomIntBetween(1, 100)];
```

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/afb6164e-cf69-4e4f-be19-d55a09fad808" />

<br>
<br>

> 총 100개의 좌석에 대해서만 좌석 점유를 예측하였지만, 실제로는 106개의 좌석이 선점되고 결제되었다.

<br>

> [!NOTE]
> ## 1-3. 문제 해결 
현재 프로젝트는 단일 서버로 되어 있고, 이러한 상황에서 동시성 문제 해결 방법으로 <u>락과 비동기큐</u>가 고민이 되었다. 

<br>

> 만일 분산 환경 시스템이였다면, 분산락도 고민해보았을 것이다.

<br>


#### 1-3-1. 비동기 큐
현재 서비스 로직은 조회 후 값이 바로 필요하다.<br>
비동기큐로 문제를 해결 할 경우, 동시성 문제는 해결되겠지만 몇가지 문제가 있다. <br>

첫번째는 작업들이 큐에 비동기적으로 처리되기 때문에, 바로 확인이 불가능하다. <br>

두번째로는 여러개의 워커 스레드와 여러개의 큐가 있을 경우, 이 경우에도 결국 또 다시 동시성 문제를 고려해야한다. <br>
현재 좌석 선점 비즈니스 로직에는 비동기 큐의 이점과는 맞지 않기 떄문에 이 방식은 사용하지 않는다. 

<br>

#### 1-3-2. 낙관적 락 
데이터 충돌이 거의 없을 것이라 가정하고, 일단 작업 진행 후 마지막에 충돌을 확인하는 방식이다.<br>
특유의 락 문제인 교착 상태가 발생하지 않는 장점이 있고 낙관적 락으로 현재 동시성 문제를 처리 할 수 있을 것이다.<br>

하지만 낙관적 락이 적절하지 않다고 생각하는 이유는, <u>"A-a-1 좌석" 자체는 단 하나뿐인 고유 자원</u>이기 때문이다. <br>
낙관적 락으로 할 경우 "A-a-1 좌석"은 경쟁 상태가 발생되고, 먼저 DB 도착한 트랙잭션이 좌석을 점유하게된다. 

<br>

#### 1-3-3. 비관적 락 (해결 방법)
경쟁 상태를 사전에 차단하는 비관적락은 데이터 접근을 차단하여 완벽한 무결성을 보장한다.<br>
이 비관적 락을 선택 했을 때, 가장 큰 고민이 되었던 것은 교착 상태이다. <br>
<u>교착 상태로 인해 자원들이 대기하고 이로 인한 TPS가 떨어지는 문제이다.</u><br>

하지만 다행히도, 약 43,000 좌석에서 수십만개의 좌석 선점 요청을 보내는 부하테스트를 해보았고, <br>
실제 좌석 동시성 문제로 결제가 되는 트랜잭션은 수십개 밖에 되지 않았다.<br>

<u>좌석 선점 로직에서 비관적 락을 거는 것 자체가 애플리케이션 요청 처리 성능에 크게 문제가 되지 않았기</u> 때문에, 가장 안전한 비관적 락을 선택 했다. <br>
추가로 특정 인기 있는 자리를 가정하고도 부하 테스트를 진행하였고, 발생했던 동시성 문제는 비관적 락으로도 성능 저하 없이 해결이 됐었다. 

<br>

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
List<ConcertSeat> findByConcertIdAndSeatIdIn(Long concertIds, List<Long> seatIds);
```

위와 같이 콘서트 좌석을 조회하려는 순간, 쿼리문의 concertIds, seatIds의 행 락을 걸어 동시성 문제를 해결하였다. 

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/9d21c65d-3121-47ee-bd2b-9e35deab15ed" />

<br>
<br>

> 여러번 테스트 스크립트를 실행해보았고, 모두 안정적으로 동시성 문제없이 좌석 수에 맞게 예약이 되었음을 확인해보았다.

<br>
<br>

# 결제 웹훅 동시성 문제 및 성능 개선

> [!IMPORTANT]
> ## 2-1. 결제 승인과 결제 확인 동시성 문제 발생

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/dc1b4b16-e5fe-4bd8-bd0c-d04daeccdead" />

결제가 먼저 승인되고, 그 후 결제 서버(토스)에서 웹훅으로 결제 관련 정보들을 받아 결제 완료하는 로직이다.<br>

하지만 <u>결제 처리 과정에서 결제 승인과 확인의 경쟁 상태로 인해 Dirty Write 현상이 발생 했다.</u>

> 아직 커밋되지 않은 데이터를 다른 트랜잭션이 덮어쓰는 문제

<br>

> [!NOTE]
> ## 2-2. 문제 해결

### 2-2-1. 비관적 락 시도 

가장 안전하고, 간단하게 동시성 문제를 해결할 수 있는 방법이라고 생각하여 첫번째로 시도해보았다. <br>
비관적 락의 최대 문제는 락 점유로 인해 다른 트랜잭션들에서 교착 상태가 발생한다는 것이다.<br>
이것은 성능에 아주 큰 영향을 준다. <br>

<u>이번 동시성 문제를 해결할 때, 비관적 락의 문제를 크기 느꼈다. </u>

<br>

### 비관적 락으로 동시성 문제 해결
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM Payment p WHERE p.orderId = :orderId")
Optional<Payment> findByOrderIdWithLock(@Param(("orderId")) String orderId);
```
<img width="650" height="170" alt="image" src="https://github.com/user-attachments/assets/61f3d2c9-47db-4ad9-adec-3380385a5736" />
<img width="650" height="170" alt="image" src="https://github.com/user-attachments/assets/534ba439-d9ff-48c8-b134-5443ab03f208" />

위의 그림처럼, 비관적 락으로 인해 <u>교착 상태가 발생했고 이것은 곧 바로 성능 저하를 유발했다.</u> 

<br>

### 2-2-2. 쿼리 실행 계획
<img width="700" height="140" alt="image" src="https://github.com/user-attachments/assets/0e965aec-f8d7-4c50-9d33-a1c90c8ad760" />

해당 쿼리의 실행 계획을 보니, 전체 테이블을 스캔하고 있다. <br>
비록 WHERE 조건문이 있지만, <u>행 전체 스캔하면서 모든 인덱스에 잠금을 걸기때문 이런 문제가 발생한 것이다.<u>

<br>

### 2-2-3. 메시지 큐 시도 (해결 방법)

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/c29c738b-b5e3-46e3-86f6-8813a5c28526" />

비관적 락에 인덱스를 넣거나 또는 낙관적 락을 사용하는 방법도 있다. <br>
하지만 <u>낙관적 락 방식은 순서 보장이 되지 않기때문에</u>, 예측 불가능한 현상이 발생 할 수도 있다. 


따라서 비동기 큐를 사용하여 메시지 도착 순서대로 처리하는 방식으로 문제를 해결했다. <br>
이렇게 하면 <u>승인 -> 확정의 순서가 시스템 레벨에서 보장되는 장점</u>이 있다.

추가적으로 비동기 큐의 워커 수만큼만 DB에 접근하기 떄문에, 큐 자체가 트래픽 버퍼 역할을 하여 좀 더 안전한 DB도 만들 수 있다.

<br>

### 2-2-4. 부하 테스트 스크립트

```javascript
stages: [
    { duration: '2m', target: 100 },  
    { duration: '5m', target: 500 },  
    { duration: '5m', target: 700 },  
    { duration: '2m', target: 500 },  
    { duration: '2m', target: 0 },   
]
```      

### 메시지 큐 테스트 결과 

<img width="650" height="170" alt="image" src="https://github.com/user-attachments/assets/38515565-3b85-468a-98b0-b97b76985ff2" />

<img width="900" height="170" alt="image" src="https://github.com/user-attachments/assets/e650382a-497a-4757-af27-05df564e83e6" />

<br>
<br>

> RabbitMQ를 사용하여 메시지 큐를 구현하였고, 그 결과 이전과 달리 더 많은 요청을 안전하게 처리할 수 있게되었다. <br>
> 또한 <u>순서가 보장</u>되기 떄문에, 더 이상 Dirty Write 현상도 발생하지 않았다. 


