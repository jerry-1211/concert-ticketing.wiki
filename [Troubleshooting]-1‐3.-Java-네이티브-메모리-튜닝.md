# Java 네이티브 메모리 튜닝

## 1. 자바 네이티브 메모리 튜닝 이유

### 1-1. 현재 문제와 비슷한 사례의 글 
[glibc의 메모리 단편화 문제 해결 블로그](https://blog.arkey.fr/drafts/2021/01/22/native-memory-fragmentation-with-glibc/)

위의 블로그에서 나와 비슷한 현상을 겪고 있었다. 
1. 컨테이너 환경에서 RSS 증가 
2. Native Memory Tracking과 DirectByte Buffer에 큰 변동 없음 
3. 원인 모를 native memory 증가 

<br>

### 1-2. 나의 추측
이의 글을 보고 메모리 누수의 원인으로 <u>메모리 파편화의 문제</u>도 원인이 될 수 있겠다는 생각이 들었다. <br>

부하 테스트로 수십만의 Http Request를 보내, <u>"어떤 것"으로 인해 메모리가 할당</u>되었지만 <br>
메모리 파편화로 메모리 누수가 발생하는 것이 아닐까 추측해본다. 

현재 서비스는 도커에 띄워서 운영하고 있고, 기본적으로 도커는 리눅스 기반으로 glibc malloc을 사용하고 있다.<br>
glibc malloc는 기본적으로 범용성, 안정성을 중점으로 설계되어있지만, 사용한 메모리를 OS에 쉽게 반환하지 않는 특징을 갖고 있다고 한다. 

그래서 이번 문제 해결 시도에서는 메모리에 특화된 할당자들로 교체해서 테스트 해본다. 

<br>
<br>

> [!IMPORTANT]
> ## 2. jemalloc 사용

### 2-1. jemalloc을 사용하는 이유
1. 메모리 단편화 최소화 설계 및 공격적인 메모리 반환 정책
2. 성능이 안정적이고 일관성이 있있다.
3. 고급 프로파일링과 디버깅 도구

설치는 아래와 같이 간단하다. 
```yaml
RUN apt-get update && \
    apt-get install -y libjemalloc2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
    
ENV LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2
```

<br>

### 2-2. jemalloc 로드 체크
```
grep jemalloc /proc/[pid]/maps
```
<img width="600" height="130" alt="image" src="https://github.com/user-attachments/assets/65f726b9-0866-4cd0-83d0-1c0005e6339e" />

찾고자하는 프로세스에 해당 명령어로 `jemalloc`이 메모리에 로드한 라이브러리 목록에 포함되어있는지 확인한다. 

<br>

### 2-3. jemalloc 적용 후 테스트
부하 테스트를 하고 결과를 확인해보았지만, `jemalloc`으로 메모리 누수가 눈에띄게 나아졌다고 할수 없다. <br>
그래도 이번 jemalloc의 사용은 추후 있을 메모리 누수 추적을 위한 목적에 만족한다. 


<br>
<br>

> [!IMPORTANT]
> ## 3. TCmalloc 사용
### 3-1. TCmalloc을 사용하는 이유
1. 메모리 할당 라이브러리로 메모리 단편화를 줄인다.
2. 장시간 실행되는 서버에서 메모리 사용량을 줄여, 메모리 누수 현상을 완화하는데 도움을 준다. 
3. 메모리 할당 및 해제 속도를 극대화된 메모리 할당자이다. 

```yaml
RUN apt-get update && \
    apt-get install -y libtcmalloc-minimal4 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

ENV LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libtcmalloc_minimal.so.4
```
TCmalloc의 설치도 간단하다. 

<br>

### 3-2. TCmalloc 로드 체크
```
grep tcmalloc /proc/1/maps
```

<img width="600" height="130" alt="image" src="https://github.com/user-attachments/assets/a7d584fe-e546-43a9-9399-9417f6bc7476" />

<br>

### 3-3. TCmalloc 적용 후 테스트
`TCmalloc`은 내부적으로 크기별 메모리 풀과 캐시를 유지해 메모리 단편화를 최조화 한다. 

부하 테스트 결과는 jemalloc과 같이 크게 개선된 점이 없다. (jemalloc 자체도 큰 효과가 없었기때문에 기대감도 없었다.)

<br>
<br>

> [!NOTE]
> ## 4. 이번 시도에서 얻은 성과
<img width="600" height="250" alt="스크린샷 2025-07-24 오후 11 37 04" src="https://github.com/user-attachments/assets/da03362c-1df0-4536-91d5-7886b1e98560" />


우선 메모리 단편화 문제들을 가장 잘 해결해줄 수 있는 메모리 할당자를 jemalloc/TCmalloc라고 생각했다.<br>
두 할당자 모두 메모리 누수의 속도는 줄여주었지만, 근본적인 메모리 누수 문제는 해결하지 못하였다. 

jemalloc/TCmalloc 말고도 다른 좋은 메모리 할당자들이 있지만, <br>
위의 두 메모리 할당자로 테스트 해본 결과 메모리 단편화의 원인이 아니라 생각했다.<br>
> 그래서 다른 할당자들은 테스트 하지는 않을 것이다.

<br>

그래도 이번 malloc들을 변경해보면서 테스트를 하여 얻은 성과는 `jemalloc`으로 메모리 추적이다. <br>
`jeprof` 프로파일링 도구로 할당된 메모리를 추적해서 메모리 누수의 원인을 찾기를 희망한다. 