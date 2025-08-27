# 대량의 메모리 누수 트러블 슈팅


## 1. 문제 사항 (대량의 메모리 누수)
<img width="700" height="247" alt="스크린샷 2025-07-21 오후 9 10 26" src="https://github.com/user-attachments/assets/2e9b2817-3b11-4327-b8b0-e9d314a1f76d" />

- 부하 테스트 중 **메모리가 지속적으로 할당되며, 시간이 지나도 해제되지 않는다.**  
- <u>일반적으로는 GC가 사용하지 않는 힙 메모리를 해제해야 하지만, 해당 동작이 이루어지지 않고 있다.</u>  

<br>

### 시스템 리소스

| 구성 요소 | CPU | Memory |
|----------|-----|--------|
| **Application** | 2~4코어 | 4~8GB |
| **MySQL** | 2~4코어 | 2~4GB |

<br>

### 부하테스트 스크립트 (K6)
```javascript
// k6 테스트
stages: [
        { duration: '2m', target: 100 },
        { duration: '5m', target: 500 },
        { duration: '5m', target: 700 },
        { duration: '2m', target: 500 },
        { duration: '2m', target: 0 },
    ],

. . . 

 // 1. 콘서트 목록 조회
    const concertsResponse = http.get("https://jerry.ngrok.app/concerts");
    check(concertsResponse, {
        '콘서트_목록_조회_성공': (r) => r.status === 200,
    });
```

> **테스트 API**: `GET /concert` - DB에서 콘서트 리스트만 조회하는 간단한 API 호출

<br>
<br>

## 2. 문제 파악
### 2-1. JVM 런타임 데이터 메모리 
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/f13b1a89-a978-4317-a412-52039f729f33" />


```
├── Heap 
│   ├── Eden Space  
│   ├── Survivor Space
│   └── Old Generation
└── Non heap 
    ├── Metaspace
    ├── Code Cache  
    ├── Compressed Class Space
    └── Direct Memory 관리 구조체

Off heap (JVM 외부)
    ├── DirectByteBuffer 실제 데이터
    ├── Native 라이브러리 메모리
    └── mmap 파일 매핑
```

> Non heap 메모리와 Off heap 메모리의 주요 차이는 **JVM이 메모리를 관리하는지 여부**

| 구분 | Non-heap 메모리 | Off-heap 메모리 |
|------|-----------------|-----------------|
| **관리 주체** | JVM이 직접 관리 | 운영체제(Host OS)가 직접 관리 |
| **위치** | JVM 내부 | JVM 외부 |


메모리 누수가 발생했다면, Heap / Non heap / Off heap의 메모리 구조들 중 한개에 발생했을 것이다.

<br>


### 2-2. Spring Boot Admin 도구로 본 지표
<img width="550" height="250" alt="image" src="https://github.com/user-attachments/assets/b235218e-5e44-42ab-81d0-6ba5d1953e2d" />

<img width="550" height="250" alt="image" src="https://github.com/user-attachments/assets/9fcaba6c-6f37-4bf2-bdfa-5c6adb83164e" />

<img width="550" height="100" alt="image" src="https://github.com/user-attachments/assets/0372ca22-c881-4ad2-94bc-ce90c0d6ead0" />

부하 테스트 후, Spring Boot Adming 도구로 본 지표에서 JVM에 Heap과 Non heap 부분에서 메모리 사용량이 크지 않다.<br>
또한 GC의 활동도 서비스에 큰 영향을 주지 않은 정도이다. 따라서 Off heap(JVM 외부) 쪽에서의 메모리 누수를 좀 신경써서 봐야될 것 같다. 

### Spring Boot Admin 모니터링 결과

| 메모리 영역 | 사용량 | 상태 |
|------------|--------|------|
| **Heap** | 낮음 | 정상 |
| **Non Heap** | 낮음 | 정상 |
| **GC 활동** | 낮음 | 서비스 영향 없음 |

> JVM에 Heap과 Non heap 부분에서 메모리 사용량이 크지 않고, GC의 활동도 서비스에 큰 영향을 주지 않은 정도이다.<br>
> 따라서 **Off heap(JVM 외부)** 영역에서의 메모리 누수가 의심된다.

<br>
<br>

> [!IMPORTANT]
> ## 3. 문제 해결
> [**async-profiler 추적 (문제 해결 링크)**](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%907.-async%E2%80%90profiler-%EC%B6%94%EC%A0%81)


### 환경 불일치 (아키텍처 불일치)
| 구성 요소 | 아키텍처 | 문제점 |
|----------|----------|--------|
| **Host OS** | ARM64 (M칩 맥북) | - |
| **Container** | x86_64 (AMD64) | 아키텍처 불일치 |
| **결과** | Rosetta 번역 필요 | 메모리 누수 발생 |

> async-profiler로 CPU 프로파일링을 하였고, OS 커널 실행 코드로 대부분이 **"Rosetta"** 관련 코드임을 확인하였다.

**Rosetta**는 Apple의 소프트웨어로, **Intel(x86) 기반 소프트웨어를 Apple Silicon(ARM)에서 실행**할 수 있도록 변환해주는 호환성 도구이다. <br>
컴파일이 끝난 후, JIT 컴파일러는 OS에 메모리 반납을 요청하지만, Rossetta라는 환경을 거치면서 x86_64 명령어가 무시되어 메모리 누수가 발생하는 것이다.<br>

이로 인해 메모리 누수가 대량으로 발생했던 것이다. <br>
문제 해결은 Docker의 플랫폼을 `linux/amd64` 에서 `linux/amd64`로 바꿔주어 해결했다.  (Host OS가 애플 M칩 기준)


<br>
<br>

> [!NOTE]
> ## 4. 문제 해결 시도 
> 
> 📎 **(링크를 누르시면 구체적인 트러블 슈팅 과정들을 볼 수 있습니다)**


### [4-1. Native Memory & FD 소켓 누수 추적](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%901.-Native-Memory-&-FD-%EC%86%8C%EC%BC%93-%EB%88%84%EC%88%98-%EC%B6%94%EC%A0%81)
- jcmd 도구로 Native Memory Tracking을 통한 메모리 누수 분석
- Direct Memory 누수 여부 확인
- 메모리 누수가 발생하는 세그먼트를 통해 FD 소켓 누수 추측 및 검증
<br>

### [4-2. Execution (Interpreter, C1/C2 Complier, GraalVM)](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%902.--Execution-(Interpreter,-C1-C2-Complier,-GraalVM))
- CodeCache 누수 확인 및 분석
- JVM의 Execution 옵션 튜닝 및 부하 테스트
- GraalVM을 활용한 부하 테스트
<br>

### [4-3. 자바 네이티브 메모리 튜닝](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%903.-Java-%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EB%A9%94%EB%AA%A8%EB%A6%AC-%ED%8A%9C%EB%8B%9D)
- 메모리 할당자를 jemalloc로 변경
- 메모리 할당자를 TCmalloc로 변경
<br>

### [4-4. JVM 튜닝 및 JVM 구현체 변경](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%904.-JVM-%ED%8A%9C%EB%8B%9D-%EB%B0%8F-JVM-%EA%B5%AC%ED%98%84%EC%B2%B4-%EB%B3%80%EA%B2%BD)
- 메모리 누수에 영향을 줄 수 있는 JVM 옵션들 튜닝
- JVM 구현체를 HotSpot에서 OpenJ9로 변경 및 테스트
<br>

### [4-5. Code Level 에서 시도](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%905.-Code-Level-%EC%97%90%EC%84%9C-%EC%8B%9C%EB%8F%84)
- 메모리 누수의 원인을 Netty 프레임워크로 추측
- Netty를 사용하는 라이브러리를 추적하여 코드 개선
    - 싱글톤 패턴 적용
<br>

### [4-6. jemalloc 프로파일링 & strace 추적](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%906.-jemalloc-%ED%94%84%EB%A1%9C%ED%8C%8C%EC%9D%BC%EB%A7%81-&-strace-%EC%B6%94%EC%A0%81)
- jemalloc 프로파일링으로 할당된 메모리 분석 (JVM 메모리 요청)
- stace를 활용한 OS 레벨 메모리 할당 추적
<br>

### [**4-7. async-profiler 추적 (문제 해결)**](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%907.-async%E2%80%90profiler-%EC%B6%94%EC%A0%81)
- mmap 시스템 콜 추적
- CPU 프로파일링으로 메모리 누수 지점 특정
<br>
<br>



## 5. 문제 파악 (Deep Dive)

> 도커 엔진의 플랫폼을 Host OS와 맞추지 못한 문제로 사실 문제 자체는 간단한 것이였다. <br>
> 하지만 이 해결 과정들을 통해서 JVM과 JVM 관련된 네이티브 영역까지 들어가서 디버깅 한 과정들이 많은 의미가 있었다. <br>
> 정말 할 수 있는 모든 방법들을 통해 디버깅을 하였고, 결과적으로 원인을 찾을 수 있었다. <br>
> 마지막으로 과거에 시도했던 방법들이 왜 실패했는지에 대해 다시 생각해보자. <br>
<br>
 
### 5-1. Native Memory Tracking

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/71da447f-77e0-4ea4-bfe7-8dfa15d92275" />

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/ac6bfabd-99d7-48a9-a067-ad943cae7ed4" />


Spring Boot Admin 도구를 사용하면 heap과 Non heap 부분을 볼 수 있다. <br>
더 자세히 확인하기 위해, JVM 실행 옵션에 `-XX:NativeMemoryTracking=summary`를 추가하여 실제 <u>할당된 Native memory들을 추적도 해보았다.</u> <br>
Spring Admin의 Non heap 부분을 Native Memory Tracking에서 자세히 보여주는 것이기 때문에 Non heap의 메모리 사용률이 낮으면 안봐도 되는 것이다.  

하지만 왠지 <u>혹시 모를 숨어있는 "Native Memory가 있지는 않을까?"</u> 라는 생각으로 Native Memory Tracking까지 사용한 것이였다.  <br>
이러한 `jcmd` 툴로는 결국 아무런 소득이 없었다. Native Memory Tracking 부분을 수십번 보고 나서 확실히 <u>JVM 문제 밖의 메모리 누수라는 것을 알게 되었다.</u> <br>

애플리케이션이 JVM 내부에 Complier를 사용하고 있지만, 결국 최종적으로는 Host의 CPU에 의존할 수 밖에 없다. <br>
이때 바이너리 코드가 x86-64 아키텍처 전용으로 되어있기 때문에, 실제 Host CPU에서 처리하를 하려면 "Rosetta"라는 번역기가 필요한 것이다. <br>
이러한 영역은 JVM의 제어 밖이고, 때문에 NMT에서도 메모리 누수를 확인할 수 없었던 것이다.

<br>

### 5-2. 소켓 누수 
<img width="750" height="120" alt="스크린샷 2025-08-03 오후 9 41 40" src="https://github.com/user-attachments/assets/edacee5f-28fe-40e3-b645-a1bb121f8bc2" />

tcp6에서 아직 해지되지 않은 소켓들을 보고, 소켓 누수가 주요 원인이 아닐까 생각도 해보았다. 

하지만 직접 소켓들이 차지하고 있는 메모리를 보니 무시해도 될 정도의 크기였다. <br>
이 접근 방식은 "Rosetta" 문제와 직접적인 연결은 없다 생각하지만, Netty 문제로 한번 쯤은 고려해볼 사항이라 생각한다. 

지금은 간단한 DB 처리 로직으로 부하테스트를 돌렸지만, <u>좀 더 복잡한 로직으로 테스트를 한다면 충분히 DB의 버퍼풀에 누수가 생길 수도 있을 것이다.</u> <br>
이러한 상황이 발생한다면, 소켓쪽으로 단서를 얻을 수 있을 것 같다. 

<br>

### 5-3. Interpreter / C1, C2 컴파일러
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/a58128e6-84b4-4892-8cb5-392e44b68a93" />

바이트 코드를 실행 할 Execution을 Interpreter만 사용하는 방식에서는 메모리 누수가 발생하지 않았다. 

하지만 <u>서버의 처리 성능이 급격하게 떨어져서 이 방식을 쓰지는 않았다.</u> <br>
이를 통해서 JIT 컴파일러의 관련 문제라는 것을 확실시 했던 좋은 성과였다.<br>

그 다음 C1, C2, GraalVM의 컴파일러들을 사용해보았고, 각각에 성능테스트를 했다.<br>
C2와 GraalVM에서 특히 메모리 누수가 과속화되었는데, 이 둘의 공통점으로는 강력한 최적화 기능이다. <br>
이 과정에서 CPU의 작업들이 많아졌고, 결국 "Rossetta"에서 번역 과정 중 누수가 급격히 증가한 것이다.

<br>

### 5-4. 네이티드 메모리 튜닝
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/3e922f1f-594b-49cf-b9ff-da17aa3a8a0c" />

Interpreter만으로 테스트 한 결과, JIT 컴파일러의 문제를 특정짓고 컴파일러를 좀 더 집중적으로 탐색하였다.<br>
그래서 가장 먼저 시도했던 것은 컴파일러를 변경해보는 것으로, jemalloc과 TCmalloc들을 각각 적용해보았다. <br>
변경의 이유는 기존 <u>default malloc(glibc)의 메모리 해제 능력이 떨어졌고,</u> 이를 개선한게 jemalloc과 TCmalloc 이기 때문이다. <br>
확실히 메모리 누수가 덜 나긴 했지만 그래도 여전히 메모리 누수는 발생했다. 

또한 토스에서 발생했던 메모리 누수 트러블 슈팅 과정을 보고 C2 컴파일러를 계속 의심해보았다. <br>
그래서 했던 방법은 토스에서처럼 C2 컴파일러를 GraalVM의 Complier로 변경하는 것이였다.<br>
하지만 여전히 메모리 누수는 계속 되었다.<br>

지금 생각해보면, 메모리 누수의 근본적 원인이 JIT 컴파일러는 아니다. <br>
JIT 컴파일러가 실행되면서 연쇄적으로 발생하는 도커 엔진과 Host OS간의 데이터 처리에서 누수가 발생했기 때문에, <br>
GraalVM의 컴파일로 바꿔도 메모리 누수는 계속 발생할 수 밖에 없던 것이다.

<br>

### 5-5.  JVM 튜닝 및 JVM 구현체 변경
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/75418cf1-0e0e-4aca-9a45-761db69c69dd" />

JVM의 튜닝은 낯설게 느껴졌고, JVM의 구현체는 HotSpot JVM을 당연스럽게 쓰고 있었다. <br>
메모리 누수를 해결하기 위해 필연적으로 JVM 튜닝이 필요했고, 수 많이 옵션들을 바꾸면서 튜닝에 친숙해졌다. <br>
JVM 구현체 같은 경우는 <u>단순 HotSpot VM만이 아니라 서비스의 프로젝트 목표에 맞춰 선택의 필요성을 느꼈다.</u> 

특히 OpenJ9 같은 경우 초기 부팅과 CPU의 사용이 많지만 메모리 측면에서 확실히 OpenJDK보다 이점을 가져갈 수 있다. 

JVM 튜닝이 실패한 이유는 이 문제가 JVM내에서 해결 할 수 있는게 아니였기 때문이다. <br>
아무리 CodeCache, Heap, Threshold 등의 튜닝을 한다 하더라도, <br>
도커 엔진과 Host OS로 부터 발생하는 문제는 하나의 프로세스(JVM)의 튜닝으로 해결 할 수 없는 것이다. 

다만, OpenJ9에서 메모리 누수가 발생하지 않았던 것은 Hotspot VM의 대량 mmap 방식이 아닌 슬랩 메모리 할당을 하고 바로 해제를 하여 발생하지 않은 것으로 생각한다. 

<br>

### 5-6. Jemalloc, strace 추적
<img width="250" height="130" alt="image" src="https://github.com/user-attachments/assets/2f18465e-3d85-4264-ac2b-49c394f5dfa2" />

<img width="250" height="130" alt="image" src="https://github.com/user-attachments/assets/a8b7a875-8df9-4387-93eb-0d034fcc5db6" />

Jemalloc은 JVM에서 할당한 메모리 추적의 장점이 있고 strace 같은 경우 좀 더 딥하게 시스템 콜을 추적한다. <br>
이를 통해서 메모리 누수가 발생하는 근본적 원인을 찾으려 했는데 실패를 하였고, 이 부분에서 얻어가는게 많았다. 

> 위의 방법들로 메모리 누수가 추적이 안된 이유는 다음과 같다. 
> 1. JVM JIT 컴파일러는 JVM 바이트코드를 실행 시점에 타깃 CPU 아키텍처(x86_64/amd64)의 네이티브 바이너리 코드(기계어)로 변환한다.
> 2. 실제 환경의 아키텍처의 명령어 집합 불일치(arm64)로 Rosetta 2의 개입하여 x86_64의 기계어를 arm64 기반의 기계어로 변경한다. 
> 3. 여기에서 시스템콜과 메모리 추적의 한계가 발생한다.<br> 
> - Rossetta 번역 과정에서 x86의 바이너리 시스템 콜과 메모리 등의 저수준 행위가 랩핑되어 감춰지는 것이다.
> - 이러한 이유로 제대로 추적을 할 수 없었던 것이다. 
> 4. 또한 컴파일이 끝난 후 JIT 컴파일러는 OS에 128MB 메모리 반납을 요청하지만, Rossetta라는 환경을 거치면서 반납 명령이 무시되어 메모리 누수가 발생하는 것이다. 


애초에 리눅스 커널은 내 로컬 OS인 ARM 기반의 리눅스 커널로 구성된다.<br>
JVM의 모토인 "write once run anywhere" 때문인지 애초에 내 환경(Host OS)을 크게 생각하지 않았다. <br>

하지만 그렇다 하더라고 도커 컨테이너는 내 OS를 공유하기 때문에 좀 더 신중하게 생각했어야 했다. 

<br>

### 5-7. 코드 단에서 최적화 
<img width="250" height="250" alt="image" src="https://github.com/user-attachments/assets/3ac7996d-1294-4a06-8223-03efbbb3b10a" />

부하테스트 중 메모리 누수를 마주쳤을 때, 초기에 했던 문제 해결 시도 방법이다. <br>
그야말로 코드를 최적화 하는 방식인 것이다. 

String 관련된 코드를 StringBuilder 패턴으로 코드를 재사용 한다든지, Webclient 관련된 코드를 싱글톤, 직렬화/역직렬화 등의 생각들을 해보았다.<br>
이 부분도 직접적인 Rosetta 문제와 연관되지는 않는다. <br>

하지만 서비스가 커지면 충분히 고려해볼만한 사항들인거 같아서 이것 역시도 의미 있는 시도였다 생각한다. 
<br>
<br>


## 트러블 슈팅 회고 
### "휘발유 차에 가솔린을 넣어, 결국 자동차 부품을 모두 확인 "

트러블 슈팅의 문서를 작성하면서, 계속 위의 문구와 내 상황이 비슷하다고 생각했다.<br>
나는 몇 주간 계속 문제를 풀지 못했었고, 여러가지 키워드들을 구글에 검색하여 여러 정보들을 찾아보았다.<br>
나와 비슷한 문제를 겪고 있는 사람들의 해결법을 보며 따라하기도 해보고, 나온 결과들로 다른 문제를 추론하여 원인을 찾으려고 하였다. 

계속 문제를 고민하면서 의아했던 부분은, 내가 겪은 메모리 누수 이슈에 대한 정보가 거의 없다는 것이다. <br>
open jdk에서 고질적으로 메모리 누수에 대한 이슈들이 리포트 되긴 하였지만 나와 직접 연관된 문제는 아니였다.<br>
내가 테스트한 부하테스트의 로직은 정말 간단하게 테스트 한게 전부이다. <br>
분명 나와 같은 문제를 겪은 사람이 있어야 하는데 없었다. 

이 부분에서 분명 나의 사소한 실수가 있을거라 생각을 하였지만, 그 문제를 찾기 못했다. <br>
결과적으로는 역시 사소한 실수였고 해결 방법도 정말 간단했다.<br> 

하지만 나는 이 과정들이 좋았다. 해결하는 과정에 OS의 지식들이 많이 필요했고, 또 많이 배웠다. <br> 
그리고 <u>내가 할 수 있는 모든 수단과 방법들을 가지고 테스트해보았다.</u>

직접 리눅스 명령어들로 검색하고, 메모리 누수를 보고 Native memory tracking, jemalloc 등의 도구들로 추적해보았다. <br>
추적의 결과 가장 밑단에 있었고 그 과정 속에서 JVM의 내부 구조들을 좀 더 잘 이해할 수 있었다. 

이번 트러블 슈팅으로 배운점은 수 없이 많은 문제의 가능성들을 하나씩 제거 하면 결국 답은 나온다는 것이다.<br>
문제의 원인이 어디에 있든, 결국 컴퓨터 세상 어딘가에는 있는 것이다. 

이번 경험으로 CPU의 밑단까지 찾아보았으므로 <u>앞으로 어떤 문제가 발생해도 이렇게 트러블 슈팅을하면 해결 할 수 있을거란 자신감이 든다. </u>



