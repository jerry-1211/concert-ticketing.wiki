# JVM 튜닝 및 JVM 구현체 변경

## 1. 현재 상황
```cmd
cat /proc/1/status | grep Vm
```

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/f836c2fb-0a11-45ee-aedd-18c0fc2fd15f" />

VmRSS를 보면 여전히 7~8GB 정도의 누수가 발생한다. <br>
심지어 부하 테스트를 계속 할 경우 OOM가 발생하기 때문에, 도중에 멈춘 상황이다. <br>

<u>앞서 Interpreter로는 메모리 누수가 발생하지 않았고, 이를 통해 컴파일러 관련 문제임을 어느정도 확신 할 수 있다. </u><br>
그래서 이번 문제 해결 시도에서는 <u>컴파일 부분에서 메모리 누수가 될 만한 부분을 튜닝</u>해볼려고 한다. 

<br>
<br>

> [!IMPORTANT]
> ## 2. JVM 튜닝
### 2-1. Complie Threshold 증가 
```cmd
-XX:CompileThreshold=50000
```
JIT Complier는 <u>매서드의 수가 지속적으로 증가함에 따라 C1,C2 컴파일러를 순차적으로 실행시킨다.</u><br>
컴파일의 임계값을 높여서 C1,C2 컴파일 실행을 지연시키는 방향으로 튜닝을 헸고, 이렇게 하면 메모리 누수 속도가 줄어드는 것을 기대했다. <br>

하지만 사실상 눈에 띌만한 개선이 없었다. 

<br>

### 2-2. CodeCache Size 제한
```cmd
-XX:ReservedCodeCacheSize=256m  
```
JIT 컴파일러는 CodeCache를 저장해서 컴파일을 더 빠르게 할 수 있다. <br>

<u>컴파일러가 너무 많은 CodeCache를 생성해서,</u> <br>
Native Memory Tracking에서는 추적되지 않는 곳에서도 메모리를 생성해 메모리 누수를 발생시키지 않을까? 라고 추측해보았다. 

하지만 이것 또한 개선된 점을 찾기 어려웠다. 

<img width="800" height="537" alt="image" src="https://github.com/user-attachments/assets/c107e353-353b-4f1f-9111-83c3981ccd46" />

<br>

#### CodeCach 내부 Profile 튜닝
CodeCach를 내부적으로 세분화되어 관리되는게 Profile이다. <br>
<u>Profile에는 Non-Method, Profiled nmethod, Non-Profiled nmethods</u>가 있다. <br>
CodeCache 제한이 효과가 없었지만, 그래도 내부 세분화된 Profile의 조정도 한번 시도해본다.

```cmd
-XX:ProfiledCodeHeapSize=64m       
-XX:NonProfiledCodeHeapSize=128m    
-XX:NonMethodCodeHeapSize=8m    
```

위와 같이 제한하고 테스트를 해봤지만, 아쉽게도 개선점이 없다.

<br>

### 2-3. Segment CodeCache 비활성화
수 많은 CodeCache가 메모리를 할당받고 해제하면서 메모리 단편화의 가능성이 있다고 생각했다. <br>

하지만 앞전 문제해결에 메모리 할당자로 메모리 단편화 문제가 아님을 알 수 있었다. <br>
이번에는 메모리 할당자가 아니라 <u>Code Cache의 세그먼트를 비활성화</u>하여 결과를 확인해보았다. 

```cmd
-XX:SegmentedCodeCache=false 
```

<img width="600" height="100" alt="image" src="https://github.com/user-attachments/assets/996afc00-c4d9-4555-a1ca-78687679d298" />

JVM에서 세그먼트를 비활성화 하는 명령어로 테스트 해보았지만 개선된 점이 없었다. <br>
여전히 128MB씩의 Chunk가 발생한다. 

<br>

### 2-4. CodeCache Flush

```cmd
-XX:+UseCodeCacheFlushing 
```

<u>남아있는 코드캐시가 있다면 자동으로 정리</u>하게하는 옵션을 추가했지만, 개선된 점이 없었다. 

<br>
<br>

> [!IMPORTANT]
> ## 3. JVM 구현체 변경

Tier를 0으로, 즉 <u>Interpreter만 쓰면 메모리 누수는 나지 않는다.</u>  <br>
컴파일을 사용하면 문제가 생기기 때문에, 컴파일의 문제를 확신할 수 있다. <br>

지금까지 HotSpot JVM에서 컴파일 관련 할 수 있는 튜닝은 다 해봤지만, 부하 테스트 결과 개선된 점이 거의 없었다. <br>

이 다음으로 문제로 해볼 수 있는 시도는 <u>JDK의 구현체의 변경이다.</u><br> 
> 메모리 누수의 모든 가능성들을 열어두고 할 수 있는 시도는 다 해볼 생각이다.

<br>

### 3-1. JDK 버전 수정

```yaml
FROM eclipse-temurin:21-jdk-jammy
```
JVM의 구현체를 변경하기 전에, 간단하게 OpenJDK의 버전을 바꿔보았다.<br>
JDK 17을 부정하며, 21 버전을 시도해보았지만 개선점이 없었다. <br>

그렇다면 이제는 다른 벤더사의 JVM을 사용해보자. 

<br>

### 3-2. OpenJ9
```yaml
FROM ibm-semeru-runtimes:open-17-jdk
```
<img width="800" height="383" alt="image" src="https://github.com/user-attachments/assets/765056dd-d546-4466-83fd-296bee53da06" />

[HotSpot vs OpenJ9 ](https://bell-sw.com/announcements/2022/06/28/hotspot-vs-openj9-performance-comparison/)

**OpenJ9**의 JVM을 사용한 이유는 메모리 효율성이 좋아서이다. <br>
애초의 HotSpot JVM에 비해 더 적은 메모리를 사용하도록 설계되어 있다.<br>
<u>CPU의 효율은 좀 낮추고 메모리의 이점을 가져가려는게 목적이다.</u><br>

<br>

### 3-3. 드디어 메모리 누수 해결 !! 
OpenJ9 JVM을 사용하고 부하테스트를 해보니, 메모리 누수가 사라졌다. <br>

근데 왜 OpenJ9에도 JIT 컴파일러가 있는데, 왜 메모리 누수가 아예 발생하지 않는 것일까 ?

<br>

### 3-4. OpenJ9의 컴파일 방식
HotSpot의 JIT Complier는 성능 최적화를 위해 mmap으로 대량 할당하는 경향이 있다. <br>
이와는 다르게, OpenJ9은 낮은 메모리 환경을 목표로한 JDK로 최대한 세밀하게 관리한다. <br>

보통은 페이지의 크기 단위는 4KB로, OS는 페이지 단위로 메모리를 할당한다.<br>
<u>OpenJ9은 Slab 할당 방식으로, 작은 메모리 블록들을 미리 만들어 할당하고 재활용하는 방식이다.</u> <br>

이를 통해 메모리를 할당하고 컴파일이 완료되면 즉시 반환되는 것 같다. 

<br>
<br>

> [!NOTE]
> ## 4. OpenJ9은 차선책 ! 
OpenJ9이 최고의 선택은 아니라, 어디까지나 차선책일 뿐이다.<br>
이미 OpneJDK 17은 충분히 검증된 JVM이고, 나의 간단한 서비스 로직도 누수시킨다 생각하지 않는다. <br>

즉, 근본적인 원인이 있을 것이고, 이번 트러블 슈팅에서 나는 이 문제를 찾는게 목표이다. 

OpenJ9와 OpneJDK의 차이는 메모리 전략 방식이다.<br>
Slab 방식으로 메모리를 할당에는 문제가 없었지만, <u>mmap으로 메모리를 대량으로 할당하는게 문제가 아닐까 유추해본다.</u> 










