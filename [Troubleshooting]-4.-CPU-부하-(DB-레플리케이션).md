# DB 레플리케이션

> [!IMPORTANT]
> ## 1. 문제 사항 
### MySQL CPU 병목 현상 발생 ! 
> MySQL 리소스:  4코어 CPU
<img width="800" height="276" alt="image" src="https://github.com/user-attachments/assets/1a0cd16f-8d84-4887-bd6d-5f91ce9db8c8" />

<br>

DB Read 위주의 부하 테스트를 돌려보았는데, <u>DB CPU에 병목현상</u>이 발생했다. <br>
테이블 Full Scan이 일어나지 않도록, 실행 계획으로 쿼리 튜닝을 해보았지만 CPU 부하가 된 상태이다. 

DB의 CPU 병목을 개선할 수 있는 방법으로 DB 레플리케이션을 생각했다. <br>
(스케일 업을 하는 방법도 있지만, 현재 제한된 리소스로 프로젝트를 운영하고 있기때문에 스케일 아웃을 선택)

<br>
<br>

## 2. DB 레플리케이션 구조 목표

> Write 전용 Master DB / Read 전용 Slave DB 2개 

<img width="600" height="402" alt="image" src="https://github.com/user-attachments/assets/668be42e-2cbd-4fbf-83a5-efd584ec8023" />

<br>

#### 위와 같은 DB 구조를 목표로 하여, 환경을 구성한다. 

<br>
<br>

## 3. DB 레플리케이션 코드 작성

### 3-1. docker-compose
```yaml
mysql-master:
    image: mysql:latest
    ports:
      - "${MYSQL_MASTER_PORT}:3306"
    volumes:
      - mysql_master_data:/var/lib/mysql
      - ./my-master.cnf:/etc/mysql/conf.d/my.cnf
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '2.0'
        reservations:
          memory: 2G
          cpus: '2.0'

mysql-replica-1:
    image: mysql:latest
    ports:
      - "${MYSQL_REPLICA_1_PORT}:3306"
    volumes:
      - mysql_replica_1_data:/var/lib/mysql
      - ./my-replica-1.cnf:/etc/mysql/conf.d/my.cnf
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '4.0'
        reservations:
          memory: 2G
          cpus: '2.0'

mysql-replica-2:
    image: mysql:latest
    container_name: mysql-replica-2-container
    ports:
      - "${MYSQL_REPLICA_2_PORT}:3306"
    volumes:
      - mysql_replica_2_data:/var/lib/mysql
      - ./my-replica-2.cnf:/etc/mysql/conf.d/my.cnf
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '4.0'
        reservations:
          memory: 2G
          cpus: '2.0'
```

먼저 Docker에서 MySQL 컨테이너 3개를 만들어 주었다. (Master / Slave / Slave)<br>
Read 위주로 부하 테스트를 진행하기 때문에, <u>Replica DB에 좀 더 많은 CPU 자원을 준다.</u> 

<br>

### 3-2. application.yml

> application.yml에서 DB 관련 설정은 아래의 코드와 같이 구성했다. 

```yaml
datasource:
    master:
      jdbc-url: ${SPRING_DATASOURCE_MASTER_URL}
      username: ${SPRING_DATASOURCE_USERNAME}
      password: ${SPRING_DATASOURCE_PASSWORD}
      driver-class-name: com.mysql.cj.jdbc.Driver
      hikari:
        . . .

    replicas:
      - name: replica1
        jdbc-url: ${SPRING_DATASOURCE_REPLICA_1_URL}
        username: ${SPRING_DATASOURCE_USERNAME}
        password: ${SPRING_DATASOURCE_PASSWORD}
        driver-class-name: com.mysql.cj.jdbc.Driver
        hikari:
          . . .

      - name: replica2
        jdbc-url: ${SPRING_DATASOURCE_REPLICA_2_URL}
        username: ${SPRING_DATASOURCE_USERNAME}
        password: ${SPRING_DATASOURCE_PASSWORD}
        driver-class-name: com.mysql.cj.jdbc.Driver
        hikari:
          . . .
```

<br>

### 3-3. DB 설정 파일 작성
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/284716c0-5ff8-423f-8d90-181f1a47ad99" />

<br>

3개의 DB Container를 만들었고, 이 설정 파일로 각 DB에 역할과 동작 방식을 정해준다.

<br>

**DB 레플리케이션의 방식**

1. <u>Master에서 모든 변경 사항을 Binary Log에 기록 </u>
2. Slave의 IO Thread가 Master의 Binary Log를 <u>비동기로 읽음</u>
3. Slave의 SQL Thread가 Relay Log를 읽어서 적용한다. 

<br>

**Binary Log 3가지 저장 방식**
1. Row (행별로 변경된 내용 정확히 기록, 파일의 크기 급증)
2. Statement (SQL문 자체를 기록, master와 slave 서버의 일관성이 떨어질 수 있음)
3. Mixed (Row 기반과 State 기반 혼합)
 
이제 각 DB의 설정 파일을 작성해보자. 

<br>

**my-master.cnf**
```
[mysqld]
server-id=1
log-bin=mysql-bin
binlog-format=ROW
gtid-mode=ON
enforce-gtid-consistency=ON
```

Master DB의 설정 파일로 <u>binary Log를 Row 방식으로 기록</u>한다. <br>
그리고 Slave와의 편한 연결을 위해 <u>Global Transaction ID를 사용</u>하였다. 

<br>

**my-replica-1.cnf & my-replica-2.cnf**
```
[mysqld]
server-id=2
relay-log=mysql-relay-bin
read-only=ON
gtid-mode=ON
enforce-gtid-consistency=ON
```

Replica에서는 Binary Log가 아닌, Relay Log를 사용한다. <br>
그리고 읽기 전용으로 설정하고 마찬가지로 자동 복제 위치 추적을 위해 <u>GTID</u>를 ON으로 한다. 

<br>

### 3-4. 애플리케이션 로직 

**Database 라우팅**
```java
public class ReplicationRoutingDataSource extends AbstractRoutingDataSource {

    @Setter
    private int replicaCount;
    private final AtomicInteger counter = new AtomicInteger(0);

    @Override
    protected Object determineCurrentLookupKey() {
        boolean isReadOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();

        if (isReadOnly) {
            if (replicaCount == 0) return "primary";
            int index = counter.getAndIncrement() % replicaCount;
            return "replica" + index;
        } else {
            return "master";
        }
    }
}
```
AbstractRoutingDataSource를 상속받아 DataSource를 동적으로 선택 가능하게 한다. <br>
원자적 처리로 여러 쓰레드에서도 안전하게 값을 처리한다. 

<br>

**DatabaseConfig 클래스**

> DataSource 생성 (Master / Replica) 
```java
@Bean("masterDataSource")
@ConfigurationProperties(prefix = "spring.datasource.master")
public DataSource masterDataSource() {
    return DataSourceBuilder.create().type(HikariDataSource.class).build();
}


@Bean("replica1DataSource")
public DataSource replica1DataSource(@Value("${SPRING_DATASOURCE_REPLICA_1_URL}") String url,
                                     @Value("${SPRING_DATASOURCE_USERNAME}") String username,
                                     @Value("${SPRING_DATASOURCE_PASSWORD}") String password) {
    HikariDataSource ds = new HikariDataSource();
    ds.setJdbcUrl(url);
    ds.setUsername(username);
    ds.setPassword(password);
    return ds;
}


@Bean("replica2DataSource")
public DataSource replica2DataSource(@Value("${SPRING_DATASOURCE_REPLICA_2_URL}") String url,
                                     @Value("${SPRING_DATASOURCE_USERNAME}") String username,
                                     @Value("${SPRING_DATASOURCE_PASSWORD}") String password) {
    HikariDataSource ds = new HikariDataSource();
    ds.setJdbcUrl(url);
    ds.setUsername(username);
    ds.setPassword(password);
    return ds;
}

```
가장 첫번째로 각각의 DB의 DataSource를 만들어주고, Bean으로 등록한다.<br>
이렇게 하면 <u>총 3개의 DataSource가 등록된다.</u> 

<br>

**RoutingDataSource 설정** 
```java
@Bean
public DataSource routingDataSource(
        @Qualifier("primaryDataSource") DataSource primaryDataSource,
        @Qualifier("replica1DataSource") DataSource replica1DataSource,
        @Qualifier("replica2DataSource") DataSource replica2DataSource) {

    ReplicationRoutingDataSource routingDataSource = new ReplicationRoutingDataSource();

    Map<Object, Object> dataSourceMap = new HashMap<>();
    dataSourceMap.put("primary", primaryDataSource);
    dataSourceMap.put("replica0", replica1DataSource);
    dataSourceMap.put("replica1", replica2DataSource);

    routingDataSource.setTargetDataSources(dataSourceMap);
    routingDataSource.setDefaultTargetDataSource(primaryDataSource);

    routingDataSource.setReplicaCount(2);

    return routingDataSource;
}
```
위에서 만들었던 3개의 DataSource를 HashMap으로 조합하여 RoutingDataSource를 설정하면 된다.<br>
`routingDataSource.setReplicaCount(2);` 설정으로 <u>replica는 라운드 로빈 방식으로 돌아가며 공평하게 DB 작업이 수행</u>된다. 


**사용한 Datasource Bean 선택**
```java
@Bean
@Primary
public DataSource dataSource(@Qualifier("routingDataSource") DataSource routingDataSource) {
    return new LazyConnectionDataSourceProxy(routingDataSource);
}
```

<br>

그 후 최종적으로 사용할 DB 연결을 정의한다. <br>
`LazyConnectionDataSourceProxy`로 실제 DB 커넥션이 일어날 때까지 지연해서 생성한다. 


<br>

### 3-5. DB 수동 연결 (Master To Slave)

**1. master DB dump** 
```yaml
docker exec mysql-master-container mysqldump -u root -p1234 --single-transaction --source-data=2 --all-databases > master_backup.sql
ls -lh master_backup.sql
```

**2. dump 한 쿼리문 Slave에 실행** 

```yaml
docker exec -i mysql-replica-1-container mysql -u root -p1234 < master_backup.sql
docker exec -i mysql-replica-2-container mysql -u root -p1234 < master_backup.sql
```


**3. Master에 복제 계정 생성 및 권한 부여**
```sql
CREATE USER 'replication_user'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
FLUSH PRIVILEGES;
```


**4. Slave에서 DB 정보 복제 및 연결**
```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='mysql-master',
  SOURCE_USER='replication_user',
  SOURCE_PASSWORD='password',
  SOURCE_AUTO_POSITION=1,
  GET_SOURCE_PUBLIC_KEY=1;

START REPLICA;
```

<br>
<br>

> [!NOTE]
> ## 4. DB 레플리케이션으로 성능 개선
### k6 부하테스트 스크립트
```javascript
stages: [        
    { duration: '1m', target: 350 },
    { duration: '1m', target: 500 },
    { duration: '2m', target: 700 },
    { duration: '2m', target: 700 },
    { duration: '1m', target: 500 },
    { duration: '1m', target: 350 },
    { duration: '1m', target: 0 },
]
```

<br>

### 단일 DB 부하 테스트 
<img width="626" height="232" alt="image" src="https://github.com/user-attachments/assets/3b5d1ad5-ba3e-4a90-bad5-03b0cb0bf2a8" />
<img width="623" height="572" alt="image" src="https://github.com/user-attachments/assets/ff244fe8-8971-4a1d-97f9-32a32f24683f" />

<br>
<br>

### DB 레플리케이션 후 부하 테스트
<img width="627" height="227" alt="image" src="https://github.com/user-attachments/assets/0c11968e-6965-48e0-879a-ac7e5afe6af6" />
<img width="618" height="564" alt="image" src="https://github.com/user-attachments/assets/96d72235-0fcb-4fd0-8bff-5e671cccb103" />

<br>
<br>

단일 DB에서는 약 13.5만개의 데이터를 받았지만, <br>
DB 레플리케이션으로 <u>부하 분산을 하고 난 뒤, 약 80% 이상의 데이터를 더 처리</u> 할 수 있었다. 

<br>

<img width="880" height="120" alt="image" src="https://github.com/user-attachments/assets/4943ac03-8acb-47f1-a2cc-eb217484e950" />

<br>
<br>

또한 DB 분산으로 <u>CPU가 부하되지 않고, 작업이 라운드 로빈 방식으로 잘 동작</u>되고 있음을 확일 할 수 있다. 



