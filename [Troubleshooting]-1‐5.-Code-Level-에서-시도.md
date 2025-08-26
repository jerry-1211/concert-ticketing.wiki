> [!IMPORTANT]
> # Code Level 시도

지금까지 Code Level 시도를 하지 않은 이유는 매우 간단한 서비스 로직을 테스트 하여,<br>
사용하지 않는 로직들은 부하 테스트에 영향을 주지 않을 것이라 생각했기 때문이다. 

원래는 전체적인 티켓팅 서비스 로직을 테스트하였지만, 원인을 찾아가면서 서비스 로직을 엄청 줄여 부하 테스트를 하였다. <br>
심지어 DB를 사용하지도 않게 간단하게 테스트를 구성했다. 

하지만 그럼에도 부하 테스트를 하면 메모리 누수가 발생한다. <br>
<u>이를 Code Level에서 고민하고자 한다.</u>


<br>
<br>

## 1. Netty
Code Level에서 가장 의심되는 부분은 Netty이다.<br>
<u>Netty는 자바 프레임워크로 고성능 통신, 대규모 네트워크 서버, 비동기 이벤트 처리 등에 쓰인다. </u><br>

Netty 같은 경우는 성능 때문에 네이티브 메모리 (Off heap)에 Direct ByteBuffer를 사용한다.<br>
이렇기 때문에 JVM에서 GC 관리를 받지 않고, 메모리 누수를 완전 배제 할 수는 없었다. 

애플리케이션 코드에 직접 Netty를 사용하는 코드는 없지만, <br>
많은 양의 Http Request를 보내면서 간접적으로 Netty를 사용하여 메모리 누수를 일으키는 것이 아닐까 생각했다. 

우선 JVM에서 Netty가 사용되었는지를 확인해보자.

<br>

### 1-1. 프로세스가 로드한 공유 파일 체크

```cmd
grep -E "\.so" /proc/$(pgrep java)/maps
```

<img width="700" height="70" alt="image" src="https://github.com/user-attachments/assets/2fe1f51c-3ef1-4952-a4ea-54c30c982ac3" />

실행 프로세스에 Netty native transport (epoll) 라이브러리가 로드되어 메모리에 매핑되어 있다.<br>
따라서 프로세스 내에서 이 라이브러리가 사용되었다는 것이다. <br>
비록 deleted 되었지만 아직 제대로 해제되지 않고 있는듯 하다. 

<br>

### 1-2. Netty 튜닝
가장 간단하게 시도해볼 수 있는 방식이 Netty 튜닝이다. 

```cmd
-Dio.netty.noPreferDirect=true
```
가장 눈에 띈 설정이다.<br>
Netty는 기본적으로 Direct Buffer를 선호하지만, 이 옵션으로 JVM 힙 사용을 우선시 할 수 있다. 

이렇게 함으로 Direct Bufferd에 누수가 있다면 방지 할 수 있을 것이다. 

<br>

### 1-3. Netty 튜닝 후 부하 테스트 결과 

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/4f8d3887-a4d7-47d4-924f-5aa4231f58a4" />

아쉽게도 부하 테스트 전/후 Heap 메모리의 차이가 크게 보이지 않았다.<br>
내가 놓친 가능성을 생각해서 Code Level까지 들어가보자.

<br>
<br>

## 2. Code Level에서 문제점 파악

### 2-1. Netty 관련된 클래스 리스트 출력
```cmd
[jar 경로] -tf [jar 파일 지정] | grep -i "http\|client\|rest"
```

<img width="600" height="314" alt="image" src="https://github.com/user-attachments/assets/8509d2fb-2e94-40e3-8cae-db86ad9cdcd5" />

WebClientConfig, TossPaymentClinet 클래스들은 내가 작성한 것들로 이것들 위주로 코드를 살펴보았다.<br>
그나마 눈에 띄는 것은 TossPaymentClinet 부분이다. 

<br>

```java
public class TossPaymentClient {

    private final TossPaymentConfig tossPaymentConfig;

    public void confirmPayment(ConfirmPaymentDto.Request request) {

        WebClient webClient = WebClient.create();
        
        . . . 
    }
}
```

여기서 <u>매 요청마다 새로운 WebClient를 생성하는 것이다.</u><br>
N명의 사용자가 M번을 요청하면 N*M 개의 WebClient 객체가 생성되고 이것은 Netty 리소스 누적의 원인이 될 수도 있다. 

이 방식을 싱글톤으로 변경해본다. 

<br>

### 2-2. WebClient를 싱글톤으로 변경

```java
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient tossPaymentWebClient() {
        ConnectionProvider provider = ConnectionProvider.create("toss-payment");

        HttpClient httpClient = HttpClient.create(provider)
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 30000) 
                .responseTimeout(Duration.ofSeconds(30));             

        // WebClient 생성
        return WebClient.builder()
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .build();
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class TossPaymentClient {
    
    private final WebClient webClient;
    private final TossPaymentConfig config;
    
    public TossPaymentClient(WebClient tossPaymentWebClient, 
                           TossPaymentConfig config) {
        this.webClient = tossPaymentWebClient;
        this.config = config;
    }
    
    public void confirmPayment(ConfirmPaymentDto.Request request) {
        . . .
    }
}

```

<u>아쉽게도 WebClient를 싱글톤 방식으로 했지만, 근본적인 메모리 누수의 범인은 아니였다. </u><br>
그래도 리팩토링 부분에서는 좀 더 좋은 코드가 나온 것 같다. 

