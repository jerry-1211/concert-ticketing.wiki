## 트러블 슈팅

| Category | Topic | Detailed Wiki Link |
| :--- | :--- | :--- |
| **Memory** | **대량의 메모리 누수** | **[메인 문서로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1.-%EB%8C%80%EB%9F%89%EC%9D%98-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EB%88%84%EC%88%98)** |
| | └ Native Memory & FD 소켓 누수 추적 | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%901.-Native-Memory-&-FD-%EC%86%8C%EC%BC%93-%EB%88%84%EC%88%98-%EC%B6%94%EC%A0%81) |
| | └ Execution (Interpreter, C1/C2, GraalVM) | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%902.--Execution-(Interpreter,-C1-C2-Complier,-GraalVM)) |
| | └ Java 네이티브 메모리 튜닝 | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%903.-Java-%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C-%EB%A9%94%EB%AA%A8%EB%A6%AC-%ED%8A%9C%EB%8B%9D) |
| | └ JVM 튜닝 및 구현체 변경 | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%904.-JVM-%ED%8A%9C%EB%8B%9D-%EB%B0%8F-JVM-%EA%B5%AC%ED%98%84%EC%B2%B4-%EB%B3%80%EA%B2%BD) |
| | └ Code Level에서의 접근 | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%905.-Code-Level-%EC%97%90%EC%84%9C-%EC%8B%9C%EB%8F%84) |
| | └ `jemalloc` 프로파일링 & `strace` 추적 | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%906.-jemalloc-%ED%94%84%EB%A1%9C%ED%8C%8C%EC%9D%BC%EB%A7%81-&-strace-%EC%B6%94%EC%A0%81) |
| | └ `async-profiler` 추적 | [자세히 보기](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-1%E2%80%907.-async%E2%80%90profiler-%EC%B6%94%EC%A0%81) |
| **Concurrency** | **동시성 문제 (좌석 선점 및 결제)** | **[메인 문서로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-2.-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C-(%EC%A2%8C%EC%84%9D-%EC%84%A0%EC%A0%90--&--%EA%B2%B0%EC%A0%9C-%EC%B2%98%EB%A6%AC))** |
| **Performance**| **부하 테스트 병목 현상 (VU 증가 시 RPS 감소)** | **[메인 문서로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-3.-VU-%EC%A6%9D%EA%B0%80-%EC%8B%9C-RPS%EA%B0%80-%EA%B0%90%EC%86%8C%ED%95%98%EB%8A%94-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%B3%91%EB%AA%A9-%ED%98%84%EC%83%81)** |
| **Infra** | **CPU 부하 (DB 레플리케이션)** | **[메인 문서로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BTroubleshooting%5D-4.-CPU-%EB%B6%80%ED%95%98-(DB-%EB%A0%88%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98))** |

<br>
<br>

## 프로젝트 플로우
| 구분 | 주요 역할 
| :--- | :--- |
| **좌석 선점 플로우** | [Wiki로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BFlow%5D-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%95%B5%EC%8B%AC-%EB%A1%9C%EC%A7%81-%ED%94%8C%EB%A1%9C%EC%9A%B0#%EC%A2%8C%EC%84%9D-%EC%84%A0%EC%A0%90-%ED%94%8C%EB%A1%9C%EC%9A%B0) |
| **예약 플로우** | [Wiki로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BFlow%5D-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%95%B5%EC%8B%AC-%EB%A1%9C%EC%A7%81-%ED%94%8C%EB%A1%9C%EC%9A%B0#%EC%98%88%EC%95%BD-%ED%94%8C%EB%A1%9C%EC%9A%B0) 
| **결제 플로우** | [Wiki로 이동](https://github.com/jerry-1211/concert-ticketing/wiki/%5BFlow%5D-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%95%B5%EC%8B%AC-%EB%A1%9C%EC%A7%81-%ED%94%8C%EB%A1%9C%EC%9A%B0#%EA%B2%B0%EC%A0%9C-%ED%94%8C%EB%A1%9C%EC%9A%B0) 

<br>
<br>

## 실제 서비스 
#### [Wiki 링크](https://github.com/jerry-1211/concert-ticketing/wiki/%5BPrototype%5D-%EC%8B%A4%EC%A0%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%98%88%EC%8B%9C)

