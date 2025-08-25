# Execution (Interpreter, C1/C2 Complier, GraalVM)

## 1. 새로운 메모리 누수 문제 접근법
나와 비슷한 사례들을 구글링하다가 아래의 영상을 보고 메모리 누수의 다른 해결책을 생각했다. <br>
그 해결책은 Interpreter, JIT Complier를 조작해서 메모리 누수를 해결하는 것이다. 


[토스ㅣSLASH 22 - Java Native Memory Leak 원인을 찾아서
](https://www.youtube.com/watch?v=w4fWgLgop5U)<br>
> 해당 유튜브 영상을 간단히 요약하면, 토스에서는 C2 컴파일러에서 메모리 누수가 발생해서<br>
 이를 GraalVM의 컴파일을 사용하여 메모리 누수를 해결한다.

<br>
<br>

## 2. Execution 구조
<img width="800" height="357" alt="image" src="https://github.com/user-attachments/assets/37a64fd2-4654-44c9-b961-0e9094e81058" />


`.java`파일은 `.class`파일로 컴파일된다. <br>
이 컴파일된 바이트 코드들 JVM으로 가서 런타임에 동적 로딩되어 실행된다.

실행 과정에는 Execution Engine의 Interpreter, JIT Compiler를 거처 바이트 코드(기계어)로 번역되어<br>
실제 물리 CPU 연산을 통해 프로그램이 실행되는 것이다. 

<br>

<img width="800" height="570" alt="image" src="https://github.com/user-attachments/assets/54347cbf-4f7e-4728-be91-2c19faea6253" />


매서드 호출이 적은 경우 대부분 Interpreter를 통해 처리된다. <br> 
Interpreter로 처리 할 경우, 바이트 코드를 해석하는데에 CPU 연산이 많이 들지만 관련해서 메모리 사용이 없다. <br>

반면 매서드 호출이 점점 증가하면 C1,C2 Complier로 전환된다. <br>
해당 컴파일러들에서는 바이트 코드들을 해석한 바이너리 코드를 CodeCache를 저장해서 CPU 연산을 줄일 수 있지만 메모리를 차지한다.

<br>

| 컴파일 단계 | 레벨 | 컴파일러 | 메모리 할당 |
|:----------|:----:|:--------|:----------|
| **Level 0** | `0` | **Interpreter** | 메모리 사용 없음 |
| **Level 1** | `1` | **C1** | without profiling |
| **Level 2** | `2` | **C1** | with light profiling |
| **Level 3** | `3` | **C1** | with full profiling |
| **Level 4** | `4` | **C2** | optimization |


이를 바탕으로 가장 먼저 의심됐던 것은 Code Cache 부분이다.

<br>

## 3. Code Cache 문제 확인
```cmd
jcmd $(pgrep java) Compiler.codecache
````

#### - Code Cache 초기값
<img width="849" height="202" alt="스크린샷 2025-07-23 오후 12 18 57" src="https://github.com/user-attachments/assets/04da5e31-ab0f-4a33-9b72-1a858b0797c8" />

#### - Code Cache 성능 테스트 후 값
<img width="854" height="202" alt="스크린샷 2025-07-23 오후 12 55 13" src="https://github.com/user-attachments/assets/ecbeb72d-c362-4319-8fe8-7cbe6a52b8a5" />



사실 바로 이전의 문제 Native Memory Tracking에서도 Code Cached 크기가 작게나와서 큰 기대감이 없었다. <br>
다만, 혹시 모를 가능성과 (테스트 전 -테스트 후)를 비교 해보고 싶었다. <br>

결론적으로, 위의 측정 값들을 살펴보면 Code Cache의 문제가 아닌 것 같다.<br>
그렇다면 이번에는 Interpreter만 사용해보자. 

<br>
<br>

> [!IMPORTANT]
> ## 4. Tier0 (Interpreter만 사용)

Interpreter만 사용하는 이유는 다음과 같은 것을 테스트 하기위해서이다.
- Complier에서 CodeCache 외에 추가로 다른 메모리 사용
- Complier 자체의 알 수 없는 문제 가능성 

```cmd
-XX:TieredStopAtLevel=0 
```
  
#### - RPS
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/9b0506a1-a066-4089-b7ad-9f644b19231c" />     

#### - Memory 사용량
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/f1ffccbe-9f54-4ffc-9ec5-c98549fc2171" />  

     
Interpreter만 사용했을 때, <u>평균 RPS 205,전체 RPS 172,000 정도가 나왔다. </u><br>
원래 JVM 기본값과 성능을 비교해보자. 

<br>

### 4-1. 기본값 (Interpreter,C1,C2 모두 사용)
#### - RPS
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/d9a86d88-a4fe-4a6e-ab88-8fa0dbb7f9ca" />

아무것도 건드리지 않은 JVM에서 성능테스트이다. <br>
(부하 테스트를 하면서 서버는 OOM이 발생하여, 재시도 되었음)

그럼에도 불구하고, <u>평균 RPS 663,전체 RPS 523,000 정도가 나왔다. </u><br>
Interpreter와 비교하면 **3배 이상**의 차이가 발생한다. 

다만, 불안정함과 메모리 누수는 큰 문제이다.<br>
간단한 로직임에도, Interpreter만 사용하는 것은 상당히 아쉬운 성능 결과이다.

그래도 Interpreter만 사용하니 메모리 누수가 사라졌다. 이번 테스트를 통해 확실히 Complier의 문제라는 것을 추측할 수 있다. <br>
구체적으로 어느 Tier의 컴파일러들이 문제인지 확인해보자!


<br>
<br>

> [!IMPORTANT]
> ## 5. Tier1~3 (C1 Complier까지 사용)
### 5-1. Tier1
```cmd
-XX:TieredStopAtLevel=1 
```
#### - RPS
<img width="600" height="203" alt="image" src="https://github.com/user-attachments/assets/40b6baea-8544-4872-8488-d0bb5654f7c7" />

#### - Memory
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/64ec2538-5a1a-4c79-a439-15c2d9bf8043" />


### 5-2. Tier2
```cmd
-XX:TieredStopAtLevel=2
```
#### - RPS
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/7a99121e-77e2-400b-8a9a-61b36b493794" />

#### - Memory
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/80c4a19d-f934-4390-a96f-cc9ecaebbdd6" />

### 5-3. Tier3
```cmd
-XX:TieredStopAtLevel=3
```

####  - RPS
<img width="600" height="203" alt="image" src="https://github.com/user-attachments/assets/17362a5c-bd15-473f-8543-bdd8f5cb6da5" />

####  - Memory
<img width="600" height="202" alt="image" src="https://github.com/user-attachments/assets/ebeb75bc-8cea-4b99-8a68-9ae436d938d9" />



각 Tier에서는 OOM이 발생하지는 않았지만, 사실상 OOM의 시간의 문제이다.  <br>
왜냐하면 근본적인 메모리 누수가 해결되지 않았기 때문이다. <br>

C1의 Tier들의 테스트 결과는 Default인 C2까지 사용하는것보다, C1만 사용하는 것이 RPS가 4 ~ 5 배정도 좋다. <br>
보통 C2 컴파일러를 쓰는게 가장 최적화가 잘 되어있기 때문에, 더 좋은 RPS가 나와야되는데 그렇지 않아서 이 부분이 좀 이상하디.<br>

이번 테스트 결과로 얻은 성과 다음과 같다. 
- C1,C2 Complier 둘 다 문제가 있는 것으로 보인다.
- 특히 C2 Complier까지 사용 할 경우, 메모리 누수가 급격히 증가한다.


<u>C2에서는 최적화가 핵심으로, 이 최적화 과정이 메모리 누수를 더 발생시키는 것으로 추측된다. </u>

<br>
<br>

> [!IMPORTANT]
> ## 6. GraalVm 

C2 컴파일러까지 사용한 부하 테스트에서 C2 컴파일러는 메모리 누수 발생을 과속화하였다.<br>
OOM도 부하 테스트 중 2번 발생하고, Http Request 처리도 상당히 불안정하다. <br>

그래서 이번에는 불안정한 C2 컴파일 대신, GraalVm의 컴파일을 적용해 부하테스트를 진행해보자. 

<u>Graal Complier는 자바 코드를 미리 네이티브 바이너리로 만들어 두는 AOT 컴파일 기능을 지원한다. </u><br>
이 기능으로 만들어진 실행 파일은 "JVM 없이도" 즉시 실행된다. 

다음은 사용한 도커 이미지와 JVM 옵션이다. 

```yaml
FROM ghcr.io/graalvm/graalvm-community:17
```

```cmd
-XX:+UnlockExperimentalVMOptions
-XX:+UseJVMCICompiler
```

<img width="600" height="70" alt="image" src="https://github.com/user-attachments/assets/65e2531f-dc8a-4465-8f37-c1332c0bcf19" />

이렇게 UseJVMCICompiler가 잘 적용됐다면, Graal 컴파일러가 작동 중인 것이다. 


#### - RPS
<img width="600" height="204" alt="image" src="https://github.com/user-attachments/assets/bf6d2de5-01bd-441e-b717-345b49b8b844" />



일반적으로 AOT 컴파일된 네이티브 이미지는 메모리 사용량도 줄고, 성능도 높게 나오는 경우가 많다. <br>
근데 성능 테스트 결과 OOM이 2번 발생했고, Http Request의 처리는 상당히 불안정하다. <br>

전반적인 컴파일러에서 문제가 터지지만, 특히 C2와 Graal Complier를 사용 할 때, 불안정하고 메모리 누수가 과속화되는 것이 눈에 띄인다.<br>
C2와 Graal Complier의 공통점이라 하면 극한의 최적화와 고성능을 위해 네이티브 한 코드 관련 된게 떠오른다.<br>

<br>
<br>

> [!NOTE]
> ## 7. Execution 튜닝으로 얻은 성과 
가장 큰 성과는 <u>컴파일러 관련 문제를 확정 지을 수 있다는 것이다.</u><br>
C2 컴파일러와 GraalVM의 컴파일러에서는 특히 메모리 누수과 과속화되었다.

이미 충분히 검증된 JDK의 컴파일러가 간단한 내 서비스 로직도 에러를 발생시킨다고 생각하지는 않는다.<br>
다만, <u>Complier를 씀으로 인해 연쇄적으로 발생하는 "어떤 것"이 메모리 누수의 주범일 것이다.</u><br>

그 "어떤 것"을 추적하기 위해서는 좀 더 **네이티브** 쪽으로 가야 될 것 같다.
