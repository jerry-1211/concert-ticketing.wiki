# CPU 자원 사용 추적

> [!IMPORTANT]
> ## 1. async-profiler 추적

### 1-1. 접근 전략

그동안은 메모리만 추적해왔고, 당연히 메모리를 어디선가 할당했으니까 그 부분만 잡으면 된다고 생각했다.<br>
수많은 테스트들을 해보았지만, 메모리 누수의 흔적은있지만 귀신같이 할당의 흔적이 없었다. <br>

앞서 jemalloc 프로파일링과 strace에서 추적에 실패하고, 도커 엔진과 호스트 OS간의 문제를 고민했다. <br>
<u>이제는 메모리 보다는, CPU에 집중을 하고자 한다. </u>

<br>

### 1-2. async-profiler 도구 사용 이유
- strace는 언어 상관없이 프로세스가 실행하는 시스템콜을 OS-커널 상호 작용을 추적한다. 
- 하지만 strace는 CPU 자원 사용에 관한 함수별, 메서드별 통계(어떤 코드가 CPU를 얼마나 잡아먹는지, 실행 경로별 셈플링 비율 등)는 알 수 없다.
- 좀 더 <u>시각화와 JVM 프로그램의 프로세스의 각 메서드들의 CPU 사용량을 추적하기 위해 async-profiler 도구를 사용</u>한다. 

<br>

### 1-3. async-profiler 사용
async-profiler의 사용은 간단게 할 수 있다. 
async-profiler을 설치 한 후 현재의 파일 디렉토리 위치를 바꿔주면 된다.

<br>

### 1-4-1. mmap 시스템 콜 추적
CPU의 사용을 추적 전에, 메모리 추적을 별 기대감 없이 간단하게 시도해본다.

```cmd
./async-profiler-2.9-linux-x64/profiler.sh -e mmap -d 300 -f /tmp/mmap_profile.html [pid]
```
- 해당 코드를 백그라운드로 실행하고, 부하테스트를 진행한다.
- 300초(5분) 동안 백그라운드에서 mmap의 호출을 추적을 한다. 
- 완료되면 `/tmp` 경로에 `mmap_profile.html` 파일이 생성된다.

<br>

### 1-4-2. mmap 시스템 콜 결과
<img width="600" height="180" alt="image" src="https://github.com/user-attachments/assets/c6ba31b2-f706-4ca4-9288-dbc45546e720" />

사실 앞서 strace에서도 추적 실패로 큰 기대를 하지 않았다.<br>
애초의 mmap 추적의 목표는 아니였으나, 혹시모르니 새로운 도구로 mmap을 추적해보았다. 

하지만 역시 아무것도 추적되지 않았다.


지금까지 메모리만 계속적으로 분석 및 추적해왔다. <br>
하지만 분명 할당의 흔적은 있지만, 메모리 생성에대한 시스템콜은 없다. <br>

이번에는 memory에 벗어나 <u>CPU 활동을 포착해보자.</u><br>
아무리 어떻게 네이티브 코드를 쓴다하더라고, 결국에는 CPU를 거쳐가야한다. 

<br>

### 1-5-1. CPU 프로파일링 
```cmd
./async-profiler-2.9-linux-x64/profiler.sh -d 60 -f /tmp/cpu_profile.html [pid]
```

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/2d396517-5a00-4e96-9e87-998f99761e9f" />

다행히도 CPU 프로파일링을 성공했다. <br>
해당 그림에서 <u>초록색 부분은 자바 코드 경로를 나타내는 것</u>이다. (내가 작성한 자바 메서드, 표준 라이브러리 등등)<br>
그리고 <u>빨간색 부분은 OS 커널에서 실행된 코드를 나타낸다.</u> 

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/45f9b639-8e25-4040-916a-dfd7a7e9d48f" />
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/fa58c93e-c1d2-463d-8b6c-8a3f6c61dadd" />


OS 커널에 실행된 코드들을 하나씩 누르며 탐색을 했는데,<br>
거의 대부분이 **"Rosseta"** 라는 것이였다. 실제로 "Rosseta"를 검색만해도 빨간 부분의 대부분을 차지하였다.

<br>
<br>

> [!IMPORTANT]
>  ## 2. "Rosseta"

Rosseta는 Apple의 소프트 웨어로 Intel 기반의 소프트웨어를 Apple Silicon에서도 원활하게 실행할 수 있도록 변환해주는 호환성 도구이다. <br>
즉, X86 아키텍처인 AMD의 CPU 아키텍처 명령어를 ARM 기반의 CPU 아키텍처 명령어로 바꿔주는 일종의 번역기 같은 역할이다. 

<br>

### 2-1. 드디어 찾은 실마리 !! 
부하 테스트와 서버를 동일한 환경에서 하면 서로간의 영향을 줄 수 있기 때문에,<br>
부하 테스트 코드는 AWS에서 실행하고, 서버는 내 로컬(맥북)으로 테스트 하였다.

계속 이 부분에 찜찜함이 있었지만, 2개의 괜찮은 인스턴를 띄우기에는 비용적 부담이 있었기때문에 서버를 내 로컬에 띄워둔것이다.<br> 

근데 "Rosseta"라는 새로운 이슈가 보이고, 이에 대한 정의를 보니 벌써부터 느낌이 좋지 않다... <br>
이를 기반으로 내 도커환경을 다시 확인해보았다. 

<br>
<br>

> [!NOTE]
> ## 3. 문제해결
문제에 대한 답은 정말 민망할 정도로 간단했다. 

- 현재 코드

```yaml
services:

  # Application
  app:
    . . .
    platform: linux/amd64
    . . .
```

바로 **플랫폼의 문제**로, <u>현재 서버는 로컬환경(맥북 M칩 시리즈)으로 돌리고 있지만, 컨테이너의 리눅스 커널은 X-86(AMD)로 되어있다.</u> 

- 해결 코드
```yaml
services:

  # Application
  app:
    . . .
    # platform: linux/amd64
    . . .
```

문제 해결은 간단하게 주석처리하여, <u>Defualt인 ARM의 리눅스 커널</u>을 쓰면 된다. 

<br>

### 3-1. 문제해결 후 다시 부하 테스트 
```cmd
uname -m
```
해당 명령어를 통해서 꼭 먼저 Host OS와 같은지를 확인한다.

- RPS
<img width="600" height="182" alt="image" src="https://github.com/user-attachments/assets/d7c11936-4bd9-49a0-9168-2a8c39ba913c" />

- Memory
<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/346187db-5265-4953-8974-7a722586e783" />



이렇게 하고 다시 부하 테스트를 진행해보니 더 이상 메모리 누수가 발생하지 않았다. <br>
또한 <u>RPS도 172만으로, 이전에 비해 5~10배 정도 오른 것을 확인 할 수 있다.</u><br>
그리고 메모리도 누수 없이 모두 잘 돌아가는 것도 확인 할 수 있다. <br>

