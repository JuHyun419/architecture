# HikariCP 아키텍처 분석

> 대상 버전: `7.1.1-SNAPSHOT` (dev 브랜치) · 총 소스 약 8,000줄 (`src/main/java/com/zaxxer/hikari`)

HikariCP는 "세상에서 가장 빠른 JDBC 커넥션 풀"을 표방하는 라이브러리다. 핵심 철학은 세 가지로 요약된다.

1. **락(lock) 최소화** — `ConcurrentBag`이라는 자체 자료구조로 스레드 경합을 최소화한다.
2. **바이트코드 생성** — JDBC 프록시(`Connection`, `Statement` 등)를 리플렉션 대신 Javassist로 **컴파일 타임에 직접 바이트코드를 생성**해 런타임 오버헤드를 없앤다.
3. **최소한의 책임** — 커넥션 풀링에만 집중하고, 나머지(메트릭, 헬스체크 등)는 선택적 플러그인으로 분리한다.

---

## 1. 전체 아키텍처

```mermaid
graph TB
    App["애플리케이션 코드"] -->|"getConnection()"| HDS["HikariDataSource<br/>(javax.sql.DataSource)"]
    HDS -->|"extends"| HC["HikariConfig<br/>설정 보관 + 검증"]
    HDS -->|"소유"| HP["HikariPool<br/>풀 코어 로직"]

    HP -->|"extends"| PB["PoolBase<br/>JDBC 저수준 처리"]
    HP -->|"위임"| CB["ConcurrentBag&lt;PoolEntry&gt;<br/>락-프리 자료구조"]
    CB -->|"보관"| PE["PoolEntry<br/>커넥션 + 상태"]

    PE -->|"실 커넥션"| RealConn[("java.sql.Connection<br/>(드라이버 구현체)")]
    PE -->|"프록시 생성 요청"| PF["ProxyFactory<br/>(Javassist가 채워넣는 껍데기)"]
    PF -.->|"바이트코드 주입"| PC["ProxyConnection<br/>+ ProxyStatement 등"]
    PC -->|"delegate"| RealConn

    HP --> HK["HouseKeeper<br/>(30초 주기 스레드)"]
    HP --> LTF["ProxyLeakTaskFactory<br/>커넥션 누수 감지"]
    PB -->|"getConnection()"| DS["실제 DataSource / Driver"]

    style HDS fill:#2b5876,color:#fff
    style HP fill:#1e3c50,color:#fff
    style CB fill:#7b4b94,color:#fff
    style PC fill:#3d7a6e,color:#fff
```

**패키지 구조** (`module-info.java` 기준)

| 패키지 | 역할 |
|---|---|
| `com.zaxxer.hikari` | 공개 API — `HikariConfig`, `HikariDataSource`, MXBean 인터페이스 |
| `com.zaxxer.hikari.pool` | 풀 내부 구현 — `HikariPool`, `PoolBase`, `PoolEntry`, `Proxy*` (패키지 프라이빗 위주) |
| `com.zaxxer.hikari.util` | 범용 유틸 — `ConcurrentBag`, `FastList`, `ClockSource`, `PropertyElf` 등 |
| `com.zaxxer.hikari.metrics` | 메트릭 SPI (`IMetricsTracker`) + Dropwizard/Micrometer/Prometheus 구현체 |
| `com.zaxxer.hikari.hibernate` | Hibernate `ConnectionProvider` 통합 |

---

## 2. 핵심 클래스/컴포넌트

### 2.1 `HikariConfig` (`src/main/java/com/zaxxer/hikari/HikariConfig.java`)

모든 설정값을 담는 POJO. `HikariConfigMXBean`을 구현해 JMX로 **런타임 변경 가능한 값**(catalog, connectionTimeout, idleTimeout, leakDetectionThreshold, maxLifetime, maximumPoolSize, minimumIdle)과 **불변 값**(jdbcUrl, dataSourceClassName, poolName, transactionIsolation 등)을 구분한다.

- **`sealed` 플래그**: `HikariDataSource`가 풀을 시작하는 순간 `seal()`이 호출되어, 이후 setter 호출 시 `checkIfSealed()`가 `IllegalStateException`을 던진다. 즉, 풀이 뜬 후에는 MXBean을 통한 일부 값만 바꿀 수 있다.
- **`validate()`**: 풀 생성 직전 호출되며, `dataSource` / `dataSourceClassName` / `jdbcUrl` / `dataSourceJndiName` 중 정확히 하나만 유효해야 함을 검사하고, `validateNumerics()`로 4장의 표의 규칙을 적용한다.
- **`copyStateTo(other)`**: 리플렉션으로 필드를 통째로 복사한다 (`HikariDataSource(HikariConfig)` 생성자가 원본 config를 오염시키지 않기 위해 사용).

### 2.2 `HikariDataSource` (`src/main/java/com/zaxxer/hikari/HikariDataSource.java`)

`HikariConfig`를 상속하면서 동시에 `javax.sql.DataSource`를 구현하는 **진입점(facade)** 클래스. 두 가지 초기화 경로가 있다.

- **`HikariDataSource(HikariConfig)`**: 생성자에서 즉시 `configuration.validate()` → `copyStateTo(this)` → `new HikariPool(this)`까지 수행하는 **eager 초기화**. `fastPathPool` 필드에 풀을 저장해 이후 `getConnection()`에서 null 체크/동기화 없이 바로 접근한다 (성능 최적화).
- **`HikariDataSource()`** (기본 생성자): setter로 설정한 뒤 최초 `getConnection()` 호출 시점에 **더블 체크 락킹**으로 풀을 지연 생성하는 **lazy 초기화**. `fastPathPool`이 null이므로 매 호출마다 volatile 필드 `pool` 체크가 들어가 약간 느리다.

기타 책임: `evictConnection()`, `close()`(풀 shutdown 위임), MXBean 노출(`getHikariPoolMXBean()`, `getHikariConfigMXBean()`), 메트릭/헬스체크 레지스트리를 풀 생성 후 1회만 설정 가능하도록 가드.

### 2.3 `HikariPool` (`src/main/java/com/zaxxer/hikari/pool/HikariPool.java`, 911줄)

**풀의 두뇌.** `PoolBase`를 상속하고 `HikariPoolMXBean`(JMX 노출용), `IBagStateListener`(`ConcurrentBag`의 콜백)를 구현한다.

핵심 필드:
- `connectionBag: ConcurrentBag<PoolEntry>` — 실제 커넥션 저장소
- `addConnectionExecutor` — 커넥션 생성 전용 스레드풀 (커스텀 `CustomDiscardPolicy`로 중복 생성 요청을 버림)
- `closeConnectionExecutor` — 커넥션 종료 전용 스레드풀 (`CallerRunsPolicy`)
- `houseKeepingExecutorService` — 단일 스레드 스케줄러 (`HouseKeeper`, `MaxLifetimeTask`, `KeepaliveTask` 실행)
- `poolState` — `POOL_NORMAL(0)` / `POOL_SUSPENDED(1)` / `POOL_SHUTDOWN(2)`

내부(non-static) 클래스 4개가 실질적인 생명주기 로직을 담당한다.

| 내부 클래스 | 역할 |
|---|---|
| `PoolEntryCreator` | 커넥션을 만들어 `connectionBag`에 추가. 실패 시 10ms→최대 5초까지 지수 백오프 재시도 |
| `HouseKeeper` | 30초마다 실행. idleTimeout 초과 유휴 커넥션 정리 + `fillPool()`로 minimumIdle 유지 + 시계 역행/급진 감지 |
| `MaxLifetimeTask` | 커넥션별 1회성 예약 작업. maxLifetime 도달 시 soft evict |
| `KeepaliveTask` | 커넥션별 반복 예약 작업. 유휴 상태일 때만 `isConnectionDead()`로 검사 |

### 2.4 `PoolBase` (793줄)

`HikariPool`의 부모 클래스로, **JDBC 드라이버와의 실제 상호작용**을 캡슐화한다. `HikariPool`이 "언제" 커넥션을 만들지 결정한다면, `PoolBase`는 "어떻게" 만들고 검증하고 초기 상태를 세팅할지 담당한다.

- `newConnection()`: `DataSource.getConnection()` 호출 → `setupConnection()`으로 readOnly/autoCommit/isolation/catalog/schema/connectionInitSql 적용
- `isConnectionDead()`: JDBC4 `Connection.isValid()` 또는 사용자 지정 `connectionTestQuery`로 생존 확인
- `resetConnectionState()`: 커넥션 반납 시 dirty bit가 설정된 속성만 원래 값으로 되돌림 (전체 재설정이 아닌 **변경분만** — 성능 최적화)
- MySQL 드라이버 버그(bugs.mysql.com #75615) 우회용 `SynchronousExecutor`

### 2.5 `PoolEntry` (209줄)

`ConcurrentBag`에 저장되는 단위. 실제 `Connection`, 마지막 접근/대여 시각, 상태(`state` — `AtomicIntegerFieldUpdater`로 CAS 관리), evict 여부, `maxLifetime`/`keepalive` 예약 작업의 `ScheduledFuture` 핸들을 갖는다. `IConcurrentBagEntry` 인터페이스를 구현해 `ConcurrentBag`이 상태를 CAS로 조작할 수 있게 한다.

### 2.6 `ConcurrentBag<T>` (`src/main/java/com/zaxxer/hikari/util/ConcurrentBag.java`, 445줄)

**HikariCP 성능의 핵심.** `LinkedBlockingQueue`/`LinkedTransferQueue`보다 빠른 자체 구현 락-프리(lock-less) 컬렉션. `IConcurrentBagEntry` 상태 4가지: `STATE_NOT_IN_USE(0)`, `STATE_IN_USE(1)`, `STATE_REMOVED(-1)`, `STATE_RESERVED(-2)`.

구성 요소 3개가 계층적으로 동작한다.

1. **`ThreadLocal<List>`** — 스레드가 마지막으로 반납한 항목을 자기 전용 리스트에 캐싱해 락 없이 재사용. (커스텀 ClassLoader 환경에서는 GC 누수를 막기 위해 `WeakReference`로 감싼다 — `useWeakThreadLocals()`가 자동 감지)
2. **`CopyOnWriteArrayList<T> sharedList`** — 전체 커넥션의 진실의 원천(source of truth). ThreadLocal에서 못 찾으면 여기를 스캔.
3. **`SynchronousQueue<T> handoffQueue`** — 스캔도 실패했을 때, 대기(waiter) 등록 후 다른 스레드가 반납하는 항목을 직접 건네받는 채널.

### 2.7 Proxy 계층 — `ProxyConnection` / `ProxyFactory` / `JavassistProxyFactory`

JDBC의 `Connection`, `Statement`, `PreparedStatement`, `CallableStatement`, `ResultSet`, `DatabaseMetaData`를 감싸는 프록시들이다. 흥미로운 점은 **`ProxyFactory`의 메서드 본문이 소스코드에는 `throw new IllegalStateException(...)`뿐**이라는 것이다.

```java
static ProxyConnection getProxyConnection(...) {
   // Body is replaced (injected) by JavassistProxyFactory
   throw new IllegalStateException("...");
}
```

실제 구현은 **빌드 시점**(`JavassistProxyFactory.main()`이 Maven 빌드 과정에서 실행됨)에 Javassist로 `.class` 파일의 바이트코드를 직접 조작해 채워 넣는다. 자세한 내용은 5장 참고.

`ProxyConnection`은 dirty-bit 비트마스크(`DIRTY_BIT_READONLY` 등 6개)로 `setReadOnly`/`setAutoCommit`/`setTransactionIsolation`/`setCatalog`/`setNetworkTimeout`/`setSchema` 호출 여부를 추적해, `close()` 시점에 **실제로 변경된 속성만** 원상복구한다. 또한 `checkException()`에서 SQLState(`08*`, `0A000`, `57P01` 등)나 `SQLExceptionOverride`를 이용해 "치명적" 예외인지 판단하고, 치명적이면 커넥션을 evict한다 (4.5절 참고).

### 2.8 유틸리티

| 클래스 | 역할 |
|---|---|
| `FastList<T>` | 범위 체크 없는 `ArrayList` 대체품. `Statement` 추적용으로 add/remove가 매우 빈번해 오버헤드를 최소화 |
| `ClockSource` | OS별 최적 시계 추상화. macOS는 `System.currentTimeMillis()`(ms), 그 외는 `System.nanoTime()`(ns) — macOS의 `nanoTime()` 오버헤드 이슈 우회 |
| `SuspendResumeLock` | `Semaphore(10000, fair=true)` 기반. `suspend()`는 permit 10000개를 모두 획득해 사실상 모든 신규 `getConnection()`을 블로킹. 기능 비활성 시 `FAUX_LOCK`(no-op)을 사용해 JIT가 완전히 제거하도록 유도 |
| `PropertyElf` | 리플렉션으로 `Properties` → Bean setter 매핑 (설정 파일 로딩용) |
| `UtilityElf` | 스레드풀 생성, 격리 레벨 파싱 등 잡다한 헬퍼 |

### 2.9 메트릭 (`com.zaxxer.hikari.metrics.*`)

`IMetricsTracker` SPI를 중심으로 Dropwizard(Codahale), Dropwizard5, Micrometer, Prometheus 4개 구현체가 존재한다. `PoolBase.IMetricsTrackerDelegate`가 실제/No-op 두 구현으로 분기되어, 메트릭 미설정 시 JIT가 호출부를 완전히 인라인/제거할 수 있게 설계되어 있다 (`SuspendResumeLock`과 동일한 "no-op으로 JIT 최적화 유도" 패턴이 반복됨).

### 2.10 부가 기능 요약

| 기능 | 관련 클래스 | 동작 방식 |
|---|---|---|
| **JMX 관리** | `HikariConfigMXBean`, `HikariPoolMXBean` | `config.isRegisterMbeans()`가 true면 `com.zaxxer.hikari:type=Pool (poolName)` 등으로 등록. 런타임에 pool size/timeout 등을 조정 가능 |
| **풀 일시정지** | `SuspendResumeLock` | `isAllowPoolSuspension=true`일 때만 활성. `suspendPool()`은 세마포어 permit 10000개를 모두 선점해 신규 `getConnection()`을 블로킹 |
| **커넥션 누수 감지** | `ProxyLeakTask`, `ProxyLeakTaskFactory` | 커넥션 대여 시 `leakDetectionThreshold` 후 실행되는 작업을 예약, `close()` 시 취소. 취소 안 되고 실제로 실행되면 대여 시점 스택트레이스를 경고 로그로 남김 |
| **자격증명 동적 조회** | `HikariCredentialsProvider`, `Credentials` | 매 커넥션 생성 시 최신 username/password를 조회할 수 있게 하는 SPI (예: 시크릿 매니저 연동) |
| **예외 재해석** | `SQLExceptionOverride` | 사용자가 SQLState/ErrorCode 기반 판단 로직을 커스터마이징해 evict 여부를 재정의 |
| **모듈화** | `module-info.java` | JPMS 지원. Hibernate/Micrometer/Dropwizard/Javassist는 전부 `requires static`(선택적 의존성) |

---

## 3. 동작 원리

### 3.1 커넥션 획득 흐름 (`getConnection()`)

```mermaid
sequenceDiagram
    autonumber
    participant App as 애플리케이션
    participant HDS as HikariDataSource
    participant HP as HikariPool
    participant CB as ConcurrentBag
    participant PE as PoolEntry
    participant PF as ProxyFactory

    App->>HDS: getConnection()
    HDS->>HP: getConnection(connectionTimeout)
    HP->>HP: suspendResumeLock.acquire()
    loop timeout 남아있는 동안
        HP->>CB: borrow(timeout, MILLISECONDS)
        CB-->>HP: PoolEntry 또는 null
        alt null 반환 (타임아웃)
            HP->>App: SQLTransientConnectionException
        else evict 마킹됨 OR (aliveBypassWindow 초과 && dead)
            HP->>HP: closeConnection(entry) 후 재시도
        else 정상
            HP->>PE: createProxyConnection(leakTask)
            PE->>PF: getProxyConnection(entry, conn, ...)
            PF-->>PE: ProxyConnection (바이트코드 주입된 구현)
            PE-->>HP: ProxyConnection
            HP-->>HDS: ProxyConnection
            HDS-->>App: Connection
        end
    end
    HP->>HP: suspendResumeLock.release()
```

**핵심 포인트**
- `aliveBypassWindowMs`(기본 500ms) 이내에 반환된 커넥션은 재검증을 생략한다 — 방금 유효성이 확인된 커넥션을 또 검사하는 낭비를 피함.
- `ConcurrentBag.borrow()`가 `null`을 반환하는 경우는 **타임아웃**뿐이며, 이때만 `createTimeoutException()`으로 `SQLTransientConnectionException`을 만든다(마지막 커넥션 생성 실패의 SQLState/ErrorCode를 그대로 실어보냄).
- `suspendPool()`이 호출된 상태라면 `suspendResumeLock.acquire()`에서 블로킹된다 (permit 고갈 상태).

### 3.2 커넥션 반납 흐름 (`connection.close()`)

```mermaid
sequenceDiagram
    autonumber
    participant App as 애플리케이션
    participant PC as ProxyConnection
    participant PE as PoolEntry
    participant HP as HikariPool
    participant CB as ConcurrentBag

    App->>PC: connection.close()
    PC->>PC: closeStatements() (열린 Statement 전부 close)
    alt autoCommit=false && dirty
        PC->>PC: delegate.rollback()
    end
    alt dirtyBits != 0
        PC->>PE: resetConnectionState(this, dirtyBits)
        PE->>HP: resetConnectionState(conn, proxy, dirtyBits)
        Note over HP: 변경된 속성만 원복 (readOnly/autoCommit/isolation/catalog/netTimeout/schema)
    end
    PC->>PC: delegate = CLOSED_CONNECTION (동적 프록시)
    PC->>PE: recycle()
    PE->>HP: recycle(this)
    alt evict 마킹됨
        HP->>HP: closeConnection(entry) — 실제로 폐기
    else
        HP->>CB: requite(entry)
        CB->>CB: state = NOT_IN_USE
        CB->>CB: 대기 스레드에게 handoffQueue로 직접 전달 시도
        CB->>CB: 실패 시 자신의 ThreadLocal 리스트에 캐싱 (최대 16개)
    end
```

닫힌 커넥션에 대한 이후 호출은 모두 `ClosedConnection.CLOSED_CONNECTION`(동적 프록시, `isClosed()→true`, 그 외 메서드는 `SQLException("Connection is closed")`)으로 처리되어 재사용 버그를 방지한다.

### 3.3 `PoolEntry` 상태 머신

```mermaid
stateDiagram-v2
    [*] --> NOT_IN_USE: PoolEntryCreator가 생성 후 bag.add()
    NOT_IN_USE --> IN_USE: borrow() 성공 (CAS)
    IN_USE --> NOT_IN_USE: connection.close() → requite()
    NOT_IN_USE --> RESERVED: reserve()\n(HouseKeeper idle 정리 / evict / keepalive 점검)
    RESERVED --> NOT_IN_USE: unreserve()\n(keepalive 결과 살아있음)
    IN_USE --> REMOVED: remove()\n(치명적 예외로 evict)
    RESERVED --> REMOVED: remove()\n(idleTimeout / maxLifetime / keepalive 실패 / 소프트 evict)
    REMOVED --> [*]: 실제 Connection.close() 수행
```

`reserve()`는 `NOT_IN_USE → RESERVED`로의 CAS이며, 이는 "지금 아무도 안 쓰는 커넥션을 안전하게 만졌다"는 배타적 표시다. `IN_USE` 상태의 커넥션은 소유 스레드(또는 evict 마킹)를 통해서만 제거될 수 있다.

### 3.4 생명주기 관리 (Housekeeping)

```mermaid
flowchart TB
    subgraph perConn["커넥션별 예약 작업 (PoolEntry 생성 시 등록)"]
        direction TB
        ML["MaxLifetimeTask\n(1회성, ScheduledFuture)"] -->|"지연 = maxLifetime − random(0~25%)"| MLRun["softEvictConnection\n(has passed maxLifetime)"]
        KA["KeepaliveTask\n(반복, scheduleWithFixedDelay)"] -->|"주기 = keepaliveTime − random(0~20%)"| KACheck{"reserve() 성공 &&\nisConnectionDead()?"}
        KACheck -->|dead| KAEvict["softEvictConnection\n(connection is dead)"]
        KACheck -->|alive| KAKeep["unreserve() — 계속 유지"]
    end

    subgraph poolWide["풀 전역 주기 작업 — HouseKeeper (30초마다)"]
        direction TB
        HK["HouseKeeper.run()"] --> Clock{"시계 역행/급진\n감지?"}
        Clock -->|역행| SoftEvictAll["전체 softEvictConnections()"]
        Clock -->|정상| IdleScan["idleTimeout 초과 && (idle 개수 > minimumIdle)\n인 NOT_IN_USE 커넥션 reserve 후 close"]
        IdleScan --> Fill["fillPool(true)\n→ minimumIdle까지 addConnectionExecutor에 제출"]
    end
```

- **maxLifetime variance**: 모든 커넥션이 정확히 30분 뒤 동시에 죽으면 그 순간 DB에 재접속 폭주가 생긴다. 이를 막기 위해 `lifeTimeVarianceFactor`(기본 4 → 25%) 범위에서 랜덤하게 수명을 앞당긴다.
- **keepalive**: `IN_USE` 상태(사용 중)인 커넥션은 절대 검사하지 않는다 — `reserve()`가 `NOT_IN_USE`에서만 성공하기 때문에 자연히 보장됨.
- **HouseKeeper의 시계 방어 로직**: NTP 보정 등으로 시스템 시계가 튀는 경우, 역행(최대 128ms 허용)이면 안전을 위해 전체를 soft evict하고, 정방향 급진이면 경고만 로깅한다(어차피 조기 퇴출은 안전 방향이므로).

### 3.5 예외 처리 & Evict 판단 (`ProxyConnection.checkException`)

```mermaid
flowchart LR
    Ex["SQLException 발생"] --> Override{"SQLExceptionOverride\n등록됨?"}
    Override -->|"adjudicate() = DO_NOT_EVICT"| Keep["evict 안 함"]
    Override -->|"MUST_EVICT"| Evict["evict"]
    Override -->|"CONTINUE_EVICT / 미등록"| StateCheck{"SQLState가\n08* 이거나\nERROR_STATES/ERROR_CODES에 포함?"}
    StateCheck -->|예| Evict
    StateCheck -->|아니오, nextException 존재| Ex
    StateCheck -->|아니오, 체인 끝| Keep
    Evict --> Mark["poolEntry.evict()\n+ delegate = CLOSED_CONNECTION"]
```

`ERROR_STATES`는 표준/드라이버별 "연결 끊김" SQLState 집합(`0A000`, `57P01`~`57P03`, `01002`, Sybase `JZ0C0/1`)이고, `ERROR_CODES`는 벤더별 숫자 코드(예: `500150`)다. 최대 10단계까지 `getNextException()` 체인을 순회한다.

### 3.6 동시성 설계 상세 — `ConcurrentBag.borrow()`

```mermaid
flowchart TD
    Start(["borrow(timeout)"]) --> TL{"내 ThreadLocal\n리스트에 항목 있음?"}
    TL -- "있음, CAS(NOT_IN_USE→IN_USE) 성공" --> R1(["즉시 반환 — 락 없음"])
    TL -- 없음 --> Waiters["waiters.incrementAndGet()"]
    Waiters --> Shared["sharedList(CopyOnWriteArrayList) 순회하며 CAS 시도"]
    Shared -- 성공 --> Stolen{"다른 대기자 것을\n훔쳤을 수도 있음\n(waiting > 1)?"}
    Stolen -- 예 --> Notify["listener.addBagItem(waiting-1)\n→ 신규 커넥션 생성 트리거"]
    Stolen -- 아니오 --> R2(["반환"])
    Notify --> R2
    Shared -- 실패 --> AskMore["listener.addBagItem(waiting)\n→ 신규 커넥션 생성 트리거"]
    AskMore --> Poll["handoffQueue.poll(남은 timeout, ns)"]
    Poll -- "다른 스레드가 requite()로 직접 전달" --> R3(["반환"])
    Poll -- "timeout 소진" --> Null(["null 반환 → 상위에서\nSQLTransientConnectionException"])
```

`add()`(새 커넥션 등록)와 `requite()`(반납)도 동일하게 "먼저 대기 중인 스레드에게 `handoffQueue`로 직접 건네고, 실패하면 공유/로컬 리스트에 얹는다"는 **fast-path 우선** 전략을 쓴다. `requite()`의 스핀 루프는 가상 스레드(Virtual Thread) 여부를 감지해 `Thread.yield()` 대신 `parkNanos(10μs)`를 쓰도록 분기하는데, 이는 Loom 가상 스레드 환경에서 캐리어 스레드를 양보하지 않고 도는 문제를 피하기 위함이다.

### 3.7 요청 처리 전체 타임라인 요약

```mermaid
graph LR
    A["HikariDataSource\n생성/최초 getConnection()"] --> B["HikariPool 생성\n(checkFailFast, MBean 등록,\nHouseKeeper 스케줄)"]
    B --> C["PoolEntryCreator가\nminimumIdle만큼 커넥션 생성"]
    C --> D["애플리케이션의\ngetConnection() 반복 호출"]
    D --> E["ConcurrentBag.borrow()\n(스레드로컬→공유리스트→handoff)"]
    E --> F["사용 후 close()\n→ requite() → 재사용 대기"]
    F --> D
    D -.->|"idle/maxLifetime/keepalive 만료"| G["HouseKeeper가 주기적으로\n청소 + 보충"]
    G --> C
    D -.->|"close()/shutdown()"| H["addConnectionExecutor 종료 →\nsoftEvictConnections →\nabortActiveConnections →\n각종 Executor 종료"]
```

---

## 4. 설정값 / 튜닝 포인트

### 기본값 & 검증 규칙 (`HikariConfig`)

| 설정 | 기본값 | 검증/보정 규칙 |
|---|---|---|
| `maximumPoolSize` | 10 | 1 미만이면 예외 |
| `minimumIdle` | -1 (= maximumPoolSize와 동일) | 음수거나 max 초과 시 max로 강제 |
| `connectionTimeout` | 30,000ms | `SOFT_TIMEOUT_FLOOR`(기본 250ms) 미만이면 예외, `0`이면 `Integer.MAX_VALUE`(무제한) |
| `idleTimeout` | 600,000ms (10분) | maxLifetime에 근접/초과하거나 고정 크기 풀(minIdle==maxPoolSize)이면 자동 비활성화 |
| `maxLifetime` | 1,800,000ms (30분) | 30초 미만이면 기본값으로 강제 복원 |
| `validationTimeout` | 5,000ms | `SOFT_TIMEOUT_FLOOR` 미만이면 기본값 복원 |
| `keepaliveTime` | 0 (비활성) | 30초 미만이거나 maxLifetime 이상이면 비활성화 |
| `leakDetectionThreshold` | 0 (비활성) | 2초 미만이거나 maxLifetime 초과 시 비활성화 |
| `initializationFailTimeout` | 1 | 0=검증만 하고 계속 시작, 음수=검증 자체를 건너뜀 |
| `isAutoCommit` | true | - |
| `isAllowPoolSuspension` | false | true일 때만 `SuspendResumeLock`이 실제로 동작 |

### 내부 시스템 프로퍼티 (문서화되지 않은 튜닝 값, `HikariPool`/`PoolBase`에서 사용)

| 시스템 프로퍼티 | 기본값 | 의미 |
|---|---|---|
| `com.zaxxer.hikari.housekeeping.periodMs` | 30,000ms | `HouseKeeper` 실행 주기 |
| `com.zaxxer.hikari.aliveBypassWindowMs` | 500ms | 이 시간 내에 재사용된 커넥션은 살아있는지 재검증하지 않음 |
| `com.zaxxer.hikari.lifeTimeVarianceFactor` | 4 (=25% 변동폭) | maxLifetime에 랜덤 variance를 줘서 커넥션이 한꺼번에 죽는 것을 방지 |
| `com.zaxxer.hikari.timeoutMs.floor` | 250ms | connectionTimeout/validationTimeout 하한선 |
| `com.zaxxer.hikari.blockUntilFilled` | false | true면 생성자가 minimumIdle을 채울 때까지 블로킹 |

---

## 5. 인상 깊은 구현 / 트레이드오프

- **바이트코드 생성으로 리플렉션 제거**: `ProxyFactory`의 메서드 본문은 소스코드상 `throw new IllegalStateException(...)`뿐이다. 실제 구현은 **빌드 시점**(`JavassistProxyFactory.main()`이 Maven 빌드 과정에서 실행)에 Javassist로 `.class` 바이트코드를 직접 조작해 채워 넣는다. 런타임에 `java.lang.reflect.Proxy` 동적 프록시나 리플렉션을 전혀 쓰지 않기 때문에, 프록시 호출 오버헤드가 일반 메서드 호출 수준으로 낮아진다 — "리플렉션 기반 프록시보다 빠르다"는 HikariCP 성능 신화의 핵심 트릭.
- **no-op으로 JIT 최적화 유도 패턴**: `SuspendResumeLock`(비활성 시 `FAUX_LOCK`)과 메트릭 트래커(`IMetricsTrackerDelegate`의 No-op 구현)에서 동일한 패턴이 반복된다. 기능이 꺼져 있으면 실제 로직 대신 아무것도 안 하는 구현체로 분기시켜, JIT가 호출부를 완전히 인라인/제거할 수 있게 설계했다.
- **dirty-bit 기반 부분 복구**: `ProxyConnection`은 `setReadOnly`/`setAutoCommit` 등 6개 속성 변경 여부를 비트마스크로 추적해, `close()` 시점에 **실제로 변경된 속성만** 원상복구한다. 매번 전체 상태를 리셋하는 대신 변경분만 되돌려 반납 경로의 오버헤드를 최소화.
- **fast-path 우선 동시성 전략**: `ConcurrentBag`은 ThreadLocal → 공유 리스트(CAS) → `SynchronousQueue` handoff 순으로 점점 무거운 동기화 수단에 의존한다. 대부분의 borrow/requite가 락 없이 1단계에서 끝나도록 설계되어 있다.
- **maxLifetime variance**: 모든 커넥션이 동시에 만료되면 DB 재접속 폭주가 발생하므로, `lifeTimeVarianceFactor`로 랜덤하게 수명을 앞당겨 만료 시점을 분산시킨다.
- **가상 스레드(Virtual Thread) 대응**: `ConcurrentBag.requite()`의 스핀 루프는 가상 스레드 여부를 감지해 `Thread.yield()` 대신 `parkNanos(10μs)`를 쓰도록 분기한다 — Loom 환경에서 캐리어 스레드를 계속 점유하는 문제를 피하기 위함.

---

## 6. 한눈에 보는 클래스 규모

| 파일 | 줄 수 | 비고 |
|---|---:|---|
| `HikariConfig.java` | 1,269 | 설정 항목이 가장 많음 |
| `HikariPool.java` | 911 | 풀 코어 로직 |
| `PoolBase.java` | 793 | JDBC 저수준 처리 |
| `ProxyConnection.java` | 565 | dirty-bit 상태 추적 |
| `ConcurrentBag.java` | 445 | 동시성 핵심 |
| `HikariDataSource.java` | 376 | 공개 진입점 |
| `FastList.java` | 370 | Statement 추적용 초경량 리스트 |
| `ProxyDatabaseMetaData.java` | 348 | DatabaseMetaData 위임 |
| `ClockSource.java` | 326 | OS별 시계 추상화 |
| `PoolEntry.java` | 209 | 커넥션 단위 엔트리 |

### 읽는 순서 추천

처음 코드를 읽는다면 `HikariConfig` → `HikariDataSource` → `HikariPool.getConnection()` → `ConcurrentBag.borrow()` → `ProxyConnection.close()` → `HikariPool.HouseKeeper` 순으로 따라가면, "커넥션이 태어나서 대여되고 반납되고 죽는" 전체 생애주기를 자연스럽게 이해할 수 있다.

---

## 7. 참고

- 분석 대상 버전: `7.1.1-SNAPSHOT` (dev 브랜치)
- 원본 코드: https://github.com/brettwooldridge/HikariCP
