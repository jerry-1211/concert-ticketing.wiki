# jemalloc 프로파일링 & strace 추적

> [!IMPORTANT]
> ## 1. jemalloc으로 프로파일링 

### 1-1. jemalloc 환경변수 설정 (DockerFile)

```yaml
ENV MALLOC_CONF="prof:true,prof_leak:true,prof_final:true,prof_prefix:/tmp/profiles/jeprof"
```

이전 할당자 변경에서 jemalloc을 사용한 적이 있었다. <br>
여기에서 이 환경변수를 추가해야 <u>jemalloc의 프로파일링 툴을 쓸 수 있다.</u> <br>

이 프로파일링을 통해서, jemalloc으로 할당 받는 네이티브 메모리 패턴을 분석해보자.

<br>

### 1-2. 현재 메모리 상태 기록 (부하테스트 전)
```cmd
echo "=== 부하테스트 시작 전 상태 ===" > /tmp/memory_analysis.log
echo "시작 시간: $(date)" >> /tmp/memory_analysis.log
echo "RSS 메모리: $(cat /proc/$(pgrep java)/status | grep VmRSS | awk '{print $2}')KB" >> /tmp/memory_analysis.log

BASELINE_PROFILE=$(ls -t /tmp/profiles/jeprof*.heap | head -1)
echo "기준 프로파일: $BASELINE_PROFILE" >> /tmp/memory_analysis.log
```
- memory_analysis.log에 부하 테스트 전에 로그들을 기록해둔다. 
    - 시간 시간, RSS 메모리, 부하 테스트 전 jemalloc 프로파일 저장

<br>

### 1-3. 현재 메모리 상태 기록 (부하테스트 후)
```cmd
echo "=== 부하테스트 완료 후 ===" >> /tmp/memory_analysis.log
echo "완료 시간: $(date)" >> /tmp/memory_analysis.log
echo "RSS 메모리: $(cat /proc/$(pgrep java)/status | grep VmRSS | awk '{print $2}')KB" >> /tmp/memory_analysis.log

LOAD_TEST_PROFILE=$(ls -t /tmp/profiles/jeprof*.heap | head -1)
echo "부하테스트 후 프로파일: $LOAD_TEST_PROFILE" >> /tmp/memory_analysis.log
```

<br>

### 1-4. 결과 확인
```cmd
cat /tmp/memory_analysis.log
```

<img width="600" height="152" alt="image" src="https://github.com/user-attachments/assets/67ee1c6a-303e-44d0-8737-bdd9cc907f37" />

이제 부하테스트 전,후 프로파일들을 비교해보자

<br>

### 1-5. 부하 테스트 전 후 프로파일 실행

```cmd
jeprof --text /opt/java/openjdk/bin/java /tmp/profiles/jeprof.49.0.f.heap
jeprof --text /opt/java/openjdk/bin/java /tmp/profiles/jeprof.346.0.f.heap
```

- 부하테스트 전 프로파일
<img width="600" height="82" alt="image" src="https://github.com/user-attachments/assets/b0261054-69e7-466c-8be0-c6c9abc3308c" />



- 부하테스트 후 프로파일
<img width="600" height="82" alt="image" src="https://github.com/user-attachments/assets/ded924bd-b959-4ff2-b1c8-e3bafc680a5f" />


분명 부하테스트를 한 프로파일이지만, 솔직히 눈에 띌만한 차이가 없다.<br>
지금 발생하는 메모리 누수는 GB 단위로 이런 MB는 큰 문제가 없다.<br>

<u>jamalloc 프로파일링으로 추적이 안되고 있는 것 같다.</u> 

<br>
<br>

> [!IMPORTANT]
> ## 2. strace 할당 추적
메모리 누수가 jamalloc의 범위 밖일 확률이 높아보인다.<br>
그래서 다음으로 의심되는 부분은 Code Level을 벗어난 <u>OS 레벨에서 mmap 메모리 할당이다.</u>  <br>
jemalloc의 프로파일링은 jemalloc에서 할당한 것만 가능하고, OS 레벨에서 할당된 메모리는 측정이 안된다. <br>


추적 도구는 **strace**를 사용한다. <br>
> strace는 운영체제에서 프로세스가 실행 중에 시스템 콜을 어떻게 사용하는지 추적하는 도구로 mmap 호출을 추적을 할 수 있다.

<br>

### 2-1. 부하 테스트 전 strace 추적
```cmd
echo "=== mmap 추적 시작 전 ===" > /tmp/mmap_analysis.log

echo "시작 시간: $(date)" >> /tmp/mmap_analysis.log
cat /proc/$(pgrep java)/smaps | awk '/^[0-9a-f].*-[0-9a-f]/ {addr=$1} /^Size:/ {size=$2} /^Rss:/ {rss=$2; if(size==131072) count++} END {printf "%d개의 128MB 블록, 총 %.2f GB\n", count, count*128/1024}' >> /tmp/mmap_analysis.log

strace -p $(pgrep java) -e mmap,mmap2,munmap -f -s 200 2>&1 | grep -E "(134217728|128.*MB)" > /tmp/mmap_trace.log &
STRACE_PID=$!
echo "strace PID: $STRACE_PID" >> /tmp/mmap_analysis.log
```

- 기준점 mmap 상태를 기록하고 mmap 할당/해제를 실시간으로 추적한다. 

<br>

### 2-2. 부하 테스트 후 strace 추적
```cmd
echo "=== mmap 추적 완료 후 ===" >> /tmp/mmap_analysis.log
echo "완료 시간: $(date)" >> /tmp/mmap_analysis.log
cat /proc/$(pgrep java)/smaps | awk '/^[0-9a-f].*-[0-9a-f]/ {addr=$1} /^Size:/ {size=$2} /^Rss:/ {rss=$2; if(size==131072) count++} END {printf "%d개의 128MB 블록, 총 %.2f GB\n", count, count*128/1024}' >> /tmp/mmap_analysis.log

echo "128MB mmap 호출 횟수:" >> /tmp/mmap_analysis.log
grep -c "134217728" /tmp/mmap_trace.log >> /tmp/mmap_analysis.log

echo "128MB munmap 호출 횟수:" >> /tmp/mmap_analysis.log  
grep -c "munmap.*134217728" /tmp/mmap_trace.log >> /tmp/mmap_analysis.log

```
- 부하 테스트가 다 진행되면 mmap 상태를 기록하고, mmap 호출 횟수를 저장한다. 

<br>

### 2-3. 결과 확인
```cmd
cat /tmp/mmap_analysis.log
```
<img width="600" height="204" alt="image" src="https://github.com/user-attachments/assets/e924230d-7700-4b53-83d6-95ad24d930f3" />

분명 메모리 누수가 발생하는데, strace에서까지 잡히지 않는게 믿기지 않는다 ... 
> 내가 추적을 잘 못한 것일 수도 있어서 여러번 해보았지만 결과는 같게 나왔다.<br>


<br>

### 2-4. 도대체 이 메모리 누수는 어디서 나온걸까 ? 
```cmd
cat /proc/$(pgrep java)/smaps | awk '/^[0-9a-f].*-[0-9a-f]/ {addr=$1} /^Size:/ {size=$2} /^Rss:/ {rss=$2; if(size>102400) printf "%s Size:%dMB Rss:%dMB\n", addr, size/1024, rss/1024}' | head -100
```
<img width="600" height="304" alt="image" src="https://github.com/user-attachments/assets/095985c0-3e26-4106-bb9e-73ddb12fa5f2" />


- 이렇게 확실하게 메모리 할당이 되어있는데, jemallc으로도 안잡히고 strace로도 안잡힌다. 

<br>
<br> 

> [!NOTE]
> ## 3. 이번 시도의 성과 
분명 부하테스트를 하면 메모리 누수는 발생하고, <u>이것은 어디선가 메모리가 할당되고 있다는 것이다. </u><br>
메모리 할당은 Code Level에서거나 OS 레벨에서거나 둘 중 하나에서 일어난다고 생각했다.


<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/e85f81b7-3c6f-4265-b113-e05ae01294ac" />

<br>

다시 정리를 해보자. 
1. JVM에서 메모리 할당 요청
    - 현재 프로젝트는 JVM위에서 실행
    - JVM에서 네이티브 메모리를 사용하면 jemalloc으로 추적가능

2. JDK는 도커 리눅스 위에서 실행
    - OS 레벨에서 메모리 할당을 요청하면 strace 추적 가능










