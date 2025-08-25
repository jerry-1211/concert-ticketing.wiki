# Native Memory & FD 소켓 누수 추적

애플리케이션의 부하 테스트 후, RSS(프로세스가 점유하는 물리메모리)에 로드된 메모리의 크기는 8.1GB이다. <br>
현재 상황은 메모리 누수로 인해 쌓인 메모리들이 해제가 되지 않고 있다. <br>

<u>약 8GB 정도의 메모리 누수를 찾는게 목표이다. </u>

```
  PID       RSS        VSZ
    1     8123736     16636388
```
<img width="700" height="270" alt="스크린샷 2025-07-24 오후 11 37 04" src="https://github.com/user-attachments/assets/da03362c-1df0-4536-91d5-7886b1e98560" />


우선은 <u>Native Memory</u>와 <u>Non heap</u>을 중점적으로 메모리 누수 부분을 추적하려고 한다.<br>
`jcmd`은 JVM의 동작 상태를 구체적으로 알 수 있는 도구로 앞으로 자주 사용 할 예정이다.

<br>
<br>

## 1. JVM 설정

### 1-1. JVM 실행 옵션
```cmd
-XX:+UnlockDiagnosticVMOptions
-XX:NativeMemoryTracking=summary
```
jcmd를 비롯한 디버깅을 위한 JVM 옵션들이다. 

<br>

### 1-2. Java 프로세스 확인
```cmd
ps aux | grep java
```
- `$(pgrep java)` 로 실행중인 자바 프로세스의 PID를 대체 할 수도 있다.

<br>
<br>


## 2. Native Memory 추적
```cmd
jcmd $(pgrep java) VM.native_memory summary
```

<br>

### 2-1. Native Memory Tracking 요약
```
Native Memory Tracking:

(Omitting categories weighting less than 1KB)

Total: reserved=8201866KB, committed=874722KB
       malloc: 87558KB #848450
       mmap:   reserved=8114308KB, committed=787164KB

-                 Java Heap (reserved=6291456KB, committed=516096KB)
                            (mmap: reserved=6291456KB, committed=516096KB) 
 
-                     Class (reserved=1051459KB, committed=20291KB)
                            (classes #26670)
                            (  instance classes #24887, array classes #1783)
                            (malloc=2883KB #67761) (peak=2884KB #67763) 
                            (mmap: reserved=1048576KB, committed=17408KB) 
                            (  Metadata:   )
                            (    reserved=131072KB, committed=114432KB)
                            (    used=114028KB)
                            (    waste=404KB =0.35%)
                            (  Class space:)
                            (    reserved=1048576KB, committed=17408KB)
                            (    used=17043KB)
                            (    waste=365KB =2.10%)
 
-                    Thread (reserved=112956KB, committed=12152KB)
                            (thread #111)
                            (stack: reserved=112640KB, committed=11836KB)
                            (malloc=189KB #667) (peak=473KB #1825) 
                            (arena=127KB #218) (peak=4500KB #209)
 
-                      Code (reserved=252622KB, committed=68082KB)
                            (malloc=4934KB #21999) (peak=4998KB #22173) 
                            (mmap: reserved=247688KB, committed=63148KB) 
 
-                        GC (reserved=278124KB, committed=63804KB)
                            (malloc=11676KB #27602) (peak=11711KB #27917) 
                            (mmap: reserved=266448KB, committed=52128KB) 
 
-                  Compiler (reserved=1131KB, committed=1131KB)
                            (malloc=966KB #2003) (peak=2294KB #2335) 
                            (arena=165KB #5) (peak=72489KB #22)
 
-                  Internal (reserved=1194KB, committed=1194KB)
                            (malloc=1158KB #28006) (peak=1162KB #28004) 
                            (mmap: reserved=36KB, committed=36KB) 
 
-                     Other (reserved=21428KB, committed=21428KB)
                            (malloc=21428KB #133) (peak=22648KB #295) 
 
-                    Symbol (reserved=29405KB, committed=29405KB)
                            (malloc=27639KB #692557) (peak=27779KB #688296) 
                            (arena=1766KB #1) (at peak)
 
-    Native Memory Tracking (reserved=13431KB, committed=13431KB)
                            (malloc=174KB #3115) (peak=184KB #3211) 
                            (tracking overhead=13257KB)
 
-        Shared class space (reserved=16384KB, committed=12072KB)
                            (mmap: reserved=16384KB, committed=12072KB) 
 
-               Arena Chunk (reserved=190KB, committed=190KB)
                            (malloc=190KB #288) (peak=73938KB #1782) 
 
-                    Module (reserved=355KB, committed=355KB)
                            (malloc=355KB #2681) (at peak) 
 
-                 Safepoint (reserved=8KB, committed=8KB)
                            (mmap: reserved=8KB, committed=8KB) 
 
-           Synchronization (reserved=117KB, committed=117KB)
                            (malloc=117KB #1277) (peak=128KB #1393) 
 
-            Serviceability (reserved=1KB, committed=1KB)
                            (malloc=1KB #6) (at peak) 
 
-                 Metaspace (reserved=131604KB, committed=114964KB)
                            (malloc=532KB #326) (at peak) 
                            (mmap: reserved=131072KB, committed=114432KB) 
 
-      String Deduplication (reserved=1KB, committed=1KB)
                            (malloc=1KB #8) (at peak) 
 
-           Object Monitors (reserved=1KB, committed=1KB)
                            (malloc=1KB #6) (peak=55KB #270) 
 
<jemalloc>: Leak approximation summary: ~12395439 bytes, ~34 objects, >= 14 contexts
<jemalloc>: Run jeprof on "/tmp/profiles/jeprof.11544.0.f.heap" for leak detail
```

네이티브 메모리 요약을 그대로 복사해서 가져온 정보이다. 

<br>

> [!IMPORTANT]
> ### 2-2. Native Memory Tracking 정리

<img width="700" height="232" alt="image" src="https://github.com/user-attachments/assets/4941f273-6b4a-4766-9e7e-3cb88b58b848" />

<br>
<br>

| 메모리 영역 | 할당량 | 상세 정보 |
|:-----------|-------:|:----------|
| **전체 VM 예약** | `8,200 MB` | reserved=8,201,866KB |
| **NMT Total** | `874 MB` | committed=874,722KB |
| **Java Heap** | `516 MB` | 객체 인스턴스 저장소 |
| **MetaSpace** | `115 MB` | 클래스 메타데이터 저장 |
| **Thread** | `121 MB` | 스레드별 스택 메모리 |
| **Code Cache** | `68 MB` | JIT 컴파일된 코드 |
| **GC** | `64 MB` | 가비지 컬렉터 관련 |
| **Symbol** | `29 MB` | 라이브러리 **692,557개** |
| **Class** | `20 MB` | 클래스 **26,670개** |

<br>

Non heap(Native Memory Tracking Total)의 committed된 메모리량은 실제 RSS(8.1GB)에 비해 훨씬 적게 나타나고 있다. <br>
현재의 Native Memory Tracking은 JVM이 직접 관리하는 네이티브 메모리만 추적기때문에, Non heap에서 메모리 누수가 발생했다고는 힘들 것 같다.<br>
따라서 <u>JVM이 관리하지 않는 Off heap의 메모리 누수가 의심된다.</u> 

<br>
<br>

## 3. Off heap 추적

JVM이 관리하지 않는 Off heap을 사용하는 것들로는 Direct ByteBuffer, mmap file, Native Library 등이 있다. <br>
우선 Off heap에서 가장 주요한 Direct ByteBuffer에서 누수가 발생하는지 확인해보자.

<br>

### 3-1. Direct Memory 
DirectByteBuffer는 주로 자바에서 네트워크 I/O, 파일 I/O 같은 입출력 작업의 최적화에 쓰인다.<br>
파일 I/O 같은 경우는 나의 서비스에 전혀 사용되지 않고 있기때문에, 큰 고려사항은 아니다. <br>
하지만 네트워크 I/O 같은 경우는 <u>내가 직접적으로 사용하지 않더라고 간접적으로 사용하고 있는 코드가 있을 수 있기 때문에 관련해서 메모리 누수를 체크해보자.</u>


#### - JVM에서 추적되는 DirectByteBuffer
```cmd
jcmd $(pgrep java) VM.native_memory detail | grep -E "(Direct|ByteBuffer|Unsafe)"
```
위의 명령어를 사용했을 때, 아무것도 출력이 되지 않았다.

JVM이 관리하는 NMT(Native Memory Tracking)에서는 DirectByteBuffer의 객체 정보만 보이고,<br>
실제 버퍼의 크기는 OS에서 할당하여 DirectByteBuffer 가 차지한 진짜 off-heap 크기를 온전히 확인할 수 없다. 

그렇다하더라도, DirectByteBuffer 객체 조차 NMT에 보이지는 것은 실제 DirectByteBuffer가 사용되지 않고 있을 가능성이 높다.<br>
즉, 이게 메모리 누수의 문제는 아닌 것 같다.

<br> 

### 3-2. 큰 메모리 세그먼트 확인
```cmd
cat /proc/$(pgrep java)/smaps | awk '/^[0-9a-f].*-[0-9a-f]/ {addr=$1} /^Size:/ {size=$2} /^Rss:/ {rss=$2; if(size>102400) printf "%s Size:%dMB Rss:%dMB\n", addr, size/1024, rss/1024}' | head -100
```

<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/e9d1aa19-c4c2-4d3e-a64a-5b7c5358e9bb" />


- 이 명령어를 사용하면 100MB 이상의 대용량 익명 메모리 블록들을 찾아낼 수 있다.
- 00:00 0: 익명 메모리 (anon)
    - 파일과 연결되지 않은 순수한 메모리 영역
    - smaps 표시: 00:00 0으로 표시
    - File-backed Memory와 대립 

#### - 총 누수량 계산
**(128MB × 약50개) = ~7.0GB**

동일 크기가 반복되고 애플리케이션 로직으로 설명이 되지 않으므로, 메모리 누수라고 봐도 될 듯 하다. <br>
<u>또한 앞서 RSS의 8GB를 생각하면 그토록 찾던 그 누수이다 ! </u><br>
아직 누수의 원인은 정확이 모른다. 이제 남은 일은 누수의 원인을 찾는 것이다. 

<br>

### 3-3. 메모리 누수 원인 추적
<img width="600" height="390" alt="image" src="https://github.com/user-attachments/assets/04c8f0b3-7056-493d-a23c-a1ce96e2465e" />

위의 그림은 128MB 크기로 할당받은 메모리의 한 부분이다. <br>
메모리 누수 포인드를 잘 보면, 128MB씩 정확히 할당되는 패턴은 특징적이다. <br>
k6 스크립트로 부하테스트를 하면 평균 1천~2천이고 총 RPS수십만에서 수십만까지 나오는데, 이 과정에서 소켓이 종료되지 못한 누수의 가능성도 있다.<br>

다음으로는 FD 소켓 누수를 확인해볼 차례이다. 

<br>

> [!IMPORTANT]
> ### 3-4. FD 소켓 누수 확인

#### - 파일 디스크립터 확인
```cmd
ls -la /proc/$(pgrep java)/fd | head -30
```
```
total 0
dr-x------ 2 root root 76 Jul 24 12:54 .
dr-xr-xr-x 9 root root  0 Jul 24 12:54 ..
lrwx------ 1 root root 64 Jul 24 13:28 0 -> /dev/null
l-wx------ 1 root root 64 Jul 24 13:28 1 -> pipe:[5175536]
lr-x------ 1 root root 64 Jul 24 13:28 10 -> /proc/cpuinfo
lrwx------ 1 root root 64 Jul 24 13:28 104 -> socket:[5180519]
lrwx------ 1 root root 64 Jul 24 13:28 105 -> socket:[5177130]
lr-x------ 1 root root 64 Jul 24 13:28 11 -> /app/ticketing.jar
lr-x------ 1 root root 64 Jul 24 13:28 12 -> /app/ticketing.jar
lrwx------ 1 root root 64 Jul 24 13:28 13 -> socket:[5176981]
lr-x------ 1 root root 64 Jul 24 13:28 14 -> /dev/random
lr-x------ 1 root root 64 Jul 24 13:28 15 -> /dev/urandom
lrwx------ 1 root root 64 Jul 24 13:28 16 -> socket:[5579316]
lrwx------ 1 root root 64 Jul 24 13:28 17 -> socket:[5585091]
lrwx------ 1 root root 64 Jul 24 13:28 18 -> socket:[5585037]
lrwx------ 1 root root 64 Jul 24 13:28 19 -> socket:[5579388]
l-wx------ 1 root root 64 Jul 24 13:28 2 -> pipe:[5175537]
lrwx------ 1 root root 64 Jul 24 13:28 20 -> socket:[5585099]
lrwx------ 1 root root 64 Jul 24 13:28 21 -> socket:[5585085]
lrwx------ 1 root root 64 Jul 24 13:28 22 -> socket:[5585086]
lrwx------ 1 root root 64 Jul 24 13:28 23 -> socket:[5585083]
lrwx------ 1 root root 64 Jul 24 13:28 24 -> socket:[5579387]
lrwx------ 1 root root 64 Jul 24 13:29 25 -> socket:[5584232]
lrwx------ 1 root root 64 Jul 24 13:28 26 -> anon_inode:[eventpoll]
lrwx------ 1 root root 64 Jul 24 13:28 27 -> anon_inode:[eventfd]
lrwx------ 1 root root 64 Jul 24 13:28 28 -> anon_inode:[timerfd]
lrwx------ 1 root root 64 Jul 24 13:28 29 -> anon_inode:[eventpoll]
lr-x------ 1 root root 64 Jul 24 13:28 3 -> /usr/bin/env
lrwx------ 1 root root 64 Jul 24 13:28 30 -> anon_inode:[eventfd]
```

어떤 파일이나 소켓을 열고 있는지 확인해보았고, 그 결과 여러개의 **socket**들이 눈에 띈다. <br>
끊어진 연결의 소켓이 정리되지 않아 누수되었는지 여부를 검증해보자. <br>
**좀 더 상세하게 분석해보자.** <br>


#### - FD 소켓 소켓 비율 확인
```cmd
 ls -la /proc/$(pgrep java)/fd | grep socket | wc -l
```

#### - TCP 연결 확인
```cmd
cat /proc/$(pgrep java)/net/tcp6
```
<img width="600" height="82" alt="image" src="https://github.com/user-attachments/assets/5703936d-4aec-4902-97ac-82e35b2cf0d7" />


- ST(State)가 01인 것은 연결이 해제되지 않음을 의미한다. 
- 또 눈에 띄는 것은 16진수로 표현된 `OCEA`로, 10진수로 표현하면 3306(MySQL 포트)


#### - UDP 연결 확인

```cmd
cat /proc/$(pgrep java)/net/udp6
```
<img width="600" height="160" alt="image" src="https://github.com/user-attachments/assets/6cf80c7c-8b7e-4064-92c2-0952be6d508d" />


UDP에서는 State가 "07"로 다 연결이 닫혀있는 상태이다. <br>
하지만 TCP에서는 State가 "01"로 연결이 되어 있거나, "06"으로 연결 종료 대기 중이다. <br>
(참고로 address는 16진수로, 이것들을 10진수로 바꾸면 익숙한 주소들이 나온다.)

소켓 부분들이 의심스럽기 때문에, 개별 소켓들의 메모리 크기를 확인해보자.


#### - 송신 버퍼 계산
```cmd
ss -tm -6 state established | grep skmem | \
awk 'BEGIN{FS="[,()]"} {for(i=1;i<=NF;i++) if($i ~ /^tb/) sum += substr($i,3)} END {printf "송신 버퍼 총합: %.2f MB\n", sum/1024/1024}'
```

#### - 수신 버퍼 계산
```cmd
ss -tm -6 state established | grep skmem | \
awk 'BEGIN{FS="[,()]"} {for(i=1;i<=NF;i++) if($i ~ /^rb/) sum += substr($i,3)} END {printf "수신 버퍼 총합: %.2f MB\n", sum/1024/1024}'
```

출력 결과는 겨우 몇십 MB정도의 크기가 출력된다. <br>
(실제적으로 소켓 메모리 사용량은 훨씬 훨씬 적다.)


메모리 누수라 하기에는 소켓들이 차지하고 있는 메모리량이 너무 미비하다. <br>
아쉽게도 소켓들로 인해 메모리 누수는 아니라고 생각한다.

<br>

### 3-5. InnoDB 버퍼 풀 누수 확인
#### 부하테스트 스크립트 수정 (K6)
앞서 TCP 연결에서 MySQL 연결이 보였는데, MySQL의 InnoDB 버퍼 풀이 기본 128MBd의 청크 단위 크기로 되어있다.<br>

버퍼 풀이 많아지는 주요 원인은 DB의 요청이 많은 경우이다. <br>
부하테스트에서 수십만의 요청을 보내서 생긴 버퍼 풀의 누수가 아닐까도 의심된다. 

InnoDB 버퍼 풀 누수 검증은 간단하게 DB 요청이 하나도 없는 API를 호출하는 방식으로 했다. 


```javascript
const concertsResponse = http.get("https://jerry.ngrok.app"); 
```

위의 URL에서는 서버로부터 DB 요청이 하나도 없는 구조이다. <br>
그럼에도 불구하고 계속 메모리 누수가 발생했고, 간접적으로 DB의 버퍼 풀 문제는 아니라고 결론 지었다.