# Spring Data Redis 아키텍처 분석

> 대상 버전: `4.2.0-SNAPSHOT` (main 계열) · 소스 약 145,000줄, 598개 파일 (`src/main/java/org/springframework/data/redis`) — 이 중 `connection` 패키지(78,633줄)가 Jedis/Lettuce 등 드라이버별 구현으로 절반 이상을 차지

Spring Data Redis는 "Redis 클라이언트 라이브러리(Jedis/Lettuce)를 직접 다루지 않고, 스프링 생태계(트랜잭션/캐시 추상화/리포지토리)에 자연스럽게 편입시킨다"를 표방하는 라이브러리다. 핵심 철학은 세 가지로 요약된다.

1. **드라이버 중립 API** — `RedisConnection`이라는 단일 인터페이스 뒤에 Jedis(동기, 풀 기반)와 Lettuce(비동기/리액티브, Netty 멀티플렉싱)라는 근본적으로 다른 두 클라이언트를 감춘다.
2. **스프링 인프라와의 통합** — `PlatformTransactionManager`(트랜잭션 동기화), `Cache`/`CacheManager` SPI(캐시 추상화), `CrudRepository`(리포지토리) 등 스프링의 기존 추상화 계층에 Redis를 "끼워 넣는" 방식으로 동작한다. 새로운 프로그래밍 모델을 만들지 않는다.
3. **키/값 각각 독립적인 직렬화** — 하나의 `RedisTemplate` 안에서 key, value, hashKey, hashValue 네 슬롯이 서로 다른 `RedisSerializer`를 가질 수 있다. Redis 자체는 바이트 배열만 알 뿐이므로, "바이트로 어떻게 변환할지"가 이 라이브러리의 실질적인 관심사 대부분을 차지한다.

---

## 1. 전체 아키텍처

```mermaid
graph TB
    App["애플리케이션 코드"] -->|"execute(RedisCallback)"| RT["RedisTemplate&lt;K,V&gt;\n(핵심 진입점)"]
    App -->|"@Cacheable 등"| RCM["RedisCacheManager\n(Cache SPI 구현)"]
    App -->|"CrudRepository"| RRepo["Redis Repository\n(spring-data-keyvalue 기반)"]
    App -->|"MessageListener 등록"| MLC["RedisMessageListenerContainer\n(Pub/Sub)"]

    RT -->|"getConnection()/releaseConnection()"| RCU["RedisConnectionUtils\n(트랜잭션 동기화)"]
    RCM --> RCW["RedisCacheWriter"]
    RCW --> RCU
    RRepo --> RKVA["RedisKeyValueAdapter"]
    RKVA --> RCU
    MLC --> RCF

    RCU -->|"factory.getConnection()"| RCF["RedisConnectionFactory\n(인터페이스)"]
    RCF -->|"구현체"| Lettuce["LettuceConnectionFactory\n(Netty, 공유 커넥션 멀티플렉싱)"]
    RCF -->|"구현체"| Jedis["JedisConnectionFactory\n(동기, 커넥션 풀)"]

    RT -->|"직렬화"| Ser["RedisSerializer\n(key/value/hashKey/hashValue 독립 설정)"]

    Lettuce --> RedisServer[("Redis Server")]
    Jedis --> RedisServer

    style RT fill:#2b5876,color:#fff
    style RCU fill:#1e3c50,color:#fff
    style RCF fill:#7b4b94,color:#fff
    style Ser fill:#3d7a6e,color:#fff
```

**패키지 구조** (파일 수/줄 수)

| 패키지 | 파일 수 | 줄 수 | 역할 |
|---|---:|---:|---|
| `connection` | 259 | 78,633 | `RedisConnection` 추상화 + Jedis/Lettuce/JRedis 등 드라이버별 구현 |
| `core` | 163 | 37,325 | `RedisTemplate`과 각종 `*Operations`(Value/List/Hash/Set/ZSet/Stream), `RedisKeyValueAdapter` |
| `serializer` | 29 | 4,265 | `RedisSerializer` 계열 (JDK/String/Jackson2Json 등) |
| `cache` | 19 | 4,262 | Redis 기반 `Cache`/`CacheManager` 구현 |
| `listener` | 20 | 3,601 | Pub/Sub (`RedisMessageListenerContainer`) |
| `stream` | 11 | 2,931 | Redis Streams 소비 (`StreamMessageListenerContainer`) |
| `repository` | 22 | 2,381 | `@RedisHash` 기반 리포지토리 (spring-data-keyvalue 위에 구축) |
| `hash` / `support` / `config` | 43 | 7,795 | 해시 매핑, 원자적 카운터 등 보조 컴포넌트 |

이 문서는 `connection` 패키지 전체(드라이버별 구현 259개 파일)를 낱낱이 다루는 대신, **추상화 경계**(`RedisConnection`/`RedisConnectionFactory`/`RedisConnectionUtils`)에 집중하고 Lettuce를 대표 구현체로 삼아 설명한다.

---

## 2. 핵심 클래스/컴포넌트

### 2.1 `RedisConnection` / `RedisConnectionFactory` — 드라이버 추상화

`RedisConnection`(`connection/RedisConnection.java`, 122줄)은 그 자체로는 짧은 인터페이스다. 실제 명령어는 `RedisKeyCommands`, `RedisStringCommands`, `RedisHashCommands`, `RedisListCommands` 등 자료구조별로 쪼개진 수십 개의 `*Commands` 인터페이스로 나뉘어 있고, `RedisConnection`은 `RedisCommandsProvider`를 통해 이들을 한데 묶는 **합성(composition) 인터페이스**다. `RedisConnectionFactory`(70줄)는 `getConnection(): RedisConnection` 단 하나의 핵심 메서드만 노출한다.

- **`LettuceConnectionFactory`**(`connection/lettuce/LettuceConnectionFactory.java`, 1,876줄): Netty 기반 Lettuce 클라이언트를 감싼다. `shareNativeConnection`(기본값 `true`) 옵션이 핵심 — Lettuce의 물리 커넥션은 프로토콜 레벨에서 멀티플렉싱을 지원하므로, 기본적으로 **애플리케이션 전체가 커넥션 하나를 공유**한다(`getSharedConnection()`). `getConnection()`이 호출될 때마다 새 소켓을 여는 것이 아니라, 공유 커넥션 위에 얇은 `LettuceConnection` 래퍼를 매번 새로 만든다.
- **Jedis 구현체**는 반대로 동기 전용·스레드 비안전 클라이언트이기 때문에 `JedisConnectionFactory`가 실제 커넥션 풀(Apache Commons Pool2)을 관리해야 한다.
- 두 클라이언트의 근본적으로 다른 동시성 모델(멀티플렉싱 vs 풀링)이 `RedisConnectionFactory`라는 동일한 인터페이스 뒤에 완전히 숨겨진다 — 6장의 핵심 트레이드오프 중 하나.

### 2.2 `RedisConnectionUtils` (`core/RedisConnectionUtils.java`)

**스프링 트랜잭션 동기화와 커넥션 바인딩을 담당하는 헬퍼.** `RedisTemplate`이 내부적으로 사용하며, `TransactionSynchronizationManager`에 `RedisConnectionFactory`를 키로 커넥션을 스레드 바인딩한다.

- `doGetConnection()`: 이미 스레드에 바인딩된 커넥션(재진입) 또는 진행 중인 트랜잭션에 동기화된 커넥션이 있으면 재사용하고, 없으면 `factory.getConnection()`으로 새로 만든다.
- **비-readonly 트랜잭션이 활성 상태면 커넥션에 `MULTI`를 실행**하고, 트랜잭션 종료(`RedisTransactionSynchronizer`)에서 `EXEC`/`DISCARD`로 마무리한다.
- 자세한 동작은 4.2절 참고.

### 2.3 `RedisTemplate<K, V>` / `StringRedisTemplate` (`core/RedisTemplate.java`, 1,230줄)

**진입점 파사드.** `execute(RedisCallback)` 계열 메서드로 커넥션 획득 → 콜백 실행 → 커넥션 반환을 캡슐화한다. `afterPropertiesSet()`에서 `keySerializer`/`valueSerializer`/`hashKeySerializer`/`hashValueSerializer` 중 미설정된 슬롯을 `defaultSerializer`(기본값 `JdkSerializationRedisSerializer`)로 채운다. `StringRedisTemplate`(57줄)은 이 네 슬롯 전부를 생성자에서 `RedisSerializer.string()`으로 미리 고정한 `RedisTemplate<String, String>` 서브클래스일 뿐이다.

### 2.4 직렬화 — `RedisSerializer` 계열 (`serializer/`, 29개 파일)

Redis는 바이트 배열만 저장할 수 있으므로, 자바 객체 ↔ `byte[]` 변환이 이 패키지의 존재 이유다.

| 구현체 | 방식 | 특징 |
|---|---|---|
| `JdkSerializationRedisSerializer` | JDK `ObjectOutputStream` | `RedisTemplate`의 기본값. `Serializable` 필요, 바이너리라 사람이 읽을 수 없고 다른 언어와 상호운용 불가 |
| `StringRedisSerializer` | `String.getBytes(charset)` | `StringRedisTemplate`의 기본값 |
| `GenericJackson2JsonRedisSerializer` | Jackson ObjectMapper | 타입 정보(`@class`)를 JSON에 함께 저장해 역직렬화 시 다형성 지원 |
| `Jackson2JsonRedisSerializer<T>` | Jackson ObjectMapper | 대상 타입을 명시적으로 고정 (타입 정보 미포함, 더 가벼움) |
| `OxmSerializer` | Spring OXM | XML 마샬링 |

key/value/hashKey/hashValue 네 슬롯이 서로 독립적이므로, 실무에서는 보통 key/hashKey는 `StringRedisSerializer`(Redis CLI로 보기 좋게), value/hashValue는 JSON 계열을 조합해서 쓴다.

### 2.5 캐시 추상화 — `RedisCache` / `RedisCacheManager` / `RedisCacheWriter`

스프링의 `org.springframework.cache.Cache` SPI를 Redis로 구현한 3단 구조.

| 클래스 | 파일/줄 수 | 역할 |
|---|---|---|
| `RedisCacheManager` | `cache/RedisCacheManager.java`, 716줄 | `AbstractTransactionSupportingCacheManager` 상속. 캐시 이름별로 `RedisCache` 인스턴스를 생성/캐싱 |
| `RedisCache` | `cache/RedisCache.java`, 508줄 | `lookup()`/`get()`/`put()` 등 스프링 `Cache` SPI 구현. 실제 바이트 변환·TTL 계산 담당 |
| `RedisCacheWriter` / `DefaultRedisCacheWriter` | `cache/DefaultRedisCacheWriter.java`, 864줄 | `RedisConnection`을 직접 다루는 최하위 계층 — `GET`/`SET`/`SETNX` 등 실제 커맨드 실행 |
| `RedisCacheConfiguration` | `cache/RedisCacheConfiguration.java`, 434줄 | TTL, key prefix, null 값 캐싱 여부, 직렬화 방식 등 캐시별 설정 객체 |

`RedisCache.lookup(key)`는 `binaryKey`를 만들고 `cacheWriter.get()`으로 조회한 뒤 역직렬화한다 — Spring Cache 추상화의 `AbstractValueAdaptingCache` 계약을 그대로 따른다.

### 2.6 Pub/Sub — `RedisMessageListenerContainer` (`listener/RedisMessageListenerContainer.java`, 1,555줄)

토픽 구독을 관리하는 컨테이너. `start()` 시점에 `taskExecutor`(미설정 시 `SimpleAsyncTaskExecutor`, 즉 호출마다 새 스레드)와 `subscriptionExecutor`(미설정 시 `taskExecutor`와 동일)를 준비하고, 별도 스레드에서 블로킹 방식으로 구독을 유지하는 `Subscriber`를 만든다. `MessageListenerAdapter`가 임의의 POJO 메서드를 `MessageListener` 인터페이스에 어댑팅해준다. `KeyExpirationEventMessageListener`처럼 Redis의 keyspace notification(`__keyevent@*__:expired` 등)을 구독하는 특수 리스너도 이 위에 구축된다.

### 2.7 Redis Streams — `StreamMessageListenerContainer` (`stream/StreamMessageListenerContainer.java`, 852줄)

Pub/Sub과 달리 Stream은 **풀링(polling) 기반**이다. `Executor`(설정 필수에 가까움 — 문서에서 기본 `SimpleAsyncTaskExecutor` 대신 명시적 설정을 권장)에 `StreamPollTask`(288줄)를 제출해, 블로킹 `XREAD`/`XREADGROUP` 호출을 반복하는 이벤트 루프를 스레드 하나가 전담한다. `StreamReadRequest`/`ConsumerStreamReadRequest`로 단순 구독과 Consumer Group 구독을 구분한다.

### 2.8 Redis Repository — `RedisKeyValueAdapter` / `RedisData` / `RedisRepositoryFactory`

Redis 리포지토리는 spring-data-jpa처럼 독립적인 팩토리 스택을 갖지 않고, **spring-data-keyvalue 모듈의 일반 Key-Value 리포지토리 인프라를 그대로 재사용**한다. `RedisRepositoryFactory`(`repository/support/RedisRepositoryFactory.java`, 106줄)는 `KeyValueRepositoryFactory`를 상속할 뿐, JPA의 `JpaRepositoryFactory` 같은 전용 로직은 거의 없다.

실제 저장 방식은 `RedisKeyValueAdapter`(`core/RedisKeyValueAdapter.java`, 1,005줄)의 `put()`에 있다.

- `converter.write(entity, rdo)`로 엔티티를 `RedisData`(`core/convert/RedisData.java`, 187줄)의 `bucket`(필드명→바이트값 맵)으로 평탄화한다.
- `HMSET keyspace:id <bucket>` — 엔티티 하나가 Redis **Hash 하나**가 된다 (JPA의 로우 하나 = 관계형 테이블의 한 행이라는 모델과 근본적으로 다름).
- `SADD keyspace id` — `keyspace`라는 이름의 **Set에 ID를 추가**해, `findAll()` 구현이 이 Set을 조회해 각 Hash를 다시 가져오는 방식으로 동작하게 한다. Redis 자체에는 "테이블 전체 스캔"이 없으므로, 이 Set이 사실상 수동으로 만든 프라이머리 인덱스다.
- TTL이 설정된 엔티티라면 만료 이벤트(keyspace notification)를 받아 Set에서도 ID를 제거하는 "shadow copy"(phantom key) 메커니즘까지 관리한다.

### 2.9 `QueryByExampleRedisExecutor` / `RedisPartTreeQuery` (`repository/`)

메서드 이름 기반 파생 쿼리(`RedisPartTreeQuery`, 155줄)와 Query By Example(`QueryByExampleRedisExecutor`, 331줄)을 지원하지만, 내부적으로는 **Redis에 조건 조회 커맨드가 없으므로 `keyspace` Set으로 전체 후보를 가져온 뒤 애플리케이션 메모리에서 필터링**하는 방식에 가깝다(`RedisOperationChain`이 조건을 SINTERSTORE 가능한 것과 그렇지 않은 것으로 분리하려 시도한다). SQL의 `WHERE`처럼 DB 엔진이 조건을 처리해주는 JPA와는 성능 특성이 다르다.

---

## 3. 동작 원리

### 3.1 `RedisTemplate.execute()` 콜백 흐름

```mermaid
sequenceDiagram
    autonumber
    participant App as 애플리케이션
    participant RT as RedisTemplate
    participant RCU as RedisConnectionUtils
    participant RCF as RedisConnectionFactory
    participant Conn as RedisConnection

    App->>RT: opsForValue().get(key) 등
    RT->>RT: execute(RedisCallback, exposeConnection, pipeline)
    RT->>RCU: getConnection(factory, enableTransactionSupport)
    RCU->>RCF: factory.getConnection() (스레드 바인딩 없을 시)
    RCF-->>RCU: RedisConnection
    RCU-->>RT: RedisConnection (트랜잭션 동기화 여부에 따라 프록시일 수도)
    RT->>Conn: (필요 시) openPipeline()
    RT->>App: action.doInRedis(connection) 콜백 실행
    RT->>Conn: (필요 시) closePipeline()
    RT->>RCU: releaseConnection(conn, factory)
    RCU->>RCU: 트랜잭션 바인딩 커넥션이면 release만 카운트,\n아니면 실제 close()
```

`RedisTemplate`의 모든 고수준 API(`opsForValue()`, `opsForHash()` 등)는 결국 이 `execute()` 콜백 위에 얇게 얹힌 것이다.

### 3.2 트랜잭션 동기화와 "커넥션 분할" — `@Transactional` 안에서 읽기/쓰기가 갈라지는 이유

Redis의 `MULTI`는 이후 명령을 큐에 쌓기만 하고 실제 실행은 `EXEC` 시점에 한꺼번에 일어난다. 즉 `MULTI` 이후 `GET`을 호출하면 **값이 아니라 "QUEUED"라는 상태만 돌아온다.** 스프링 트랜잭션 안에서 읽기 연산이 값을 정상적으로 돌려받으려면 이 문제를 우회해야 한다.

```mermaid
flowchart TD
    Start["@Transactional 메서드 안에서\nredisTemplate 호출"] --> Check{"실제 트랜잭션 활성 &&\nenableTransactionSupport?"}
    Check -->|아니오| Direct["일반 커넥션 그대로 사용"]
    Check -->|"예, readOnly=false"| Multi["connection.multi() 실행\n+ ConnectionSplittingInterceptor로 감싼 프록시 반환"]
    Multi --> Cmd{"호출된 커맨드가\nreadonly?"}
    Cmd -->|"아니오 (쓰기/UNKNOWN)"| Bound["MULTI가 걸린 트랜잭션 커넥션에서 실행\n(EXEC 때 일괄 반영)"]
    Cmd -->|"예 (읽기)"| Unbound["factory.getConnection()으로\n별도의 새 커넥션을 열어 즉시 실행\n(실제 값을 바로 반환받기 위함)"]
    Bound --> End["트랜잭션 커밋 시 EXEC,\n롤백 시 DISCARD"]
```

`RedisConnectionUtils.ConnectionSplittingInterceptor`가 `RedisCommand.isReadonly()`로 커맨드를 분류해, **쓰기 명령은 MULTI가 걸린 트랜잭션 커넥션으로, 읽기 명령은 트랜잭션 밖의 별도 커넥션으로** 라우팅한다. 하나의 논리적 `RedisConnection`처럼 보이지만 실제로는 명령어 종류에 따라 서로 다른 물리 커넥션에 위임되는 프록시다. 자세한 트레이드오프는 6장 참고.

### 3.3 캐시 조회 흐름 (`@Cacheable`)

```mermaid
sequenceDiagram
    autonumber
    participant AOP as CacheInterceptor (Spring)
    participant Cache as RedisCache
    participant Writer as RedisCacheWriter
    participant Conn as RedisConnection

    AOP->>Cache: lookup(key)
    Cache->>Cache: createAndConvertCacheKey(key)\n(prefix + 직렬화)
    Cache->>Writer: get(cacheName, binaryKey, ttl?)
    Writer->>Conn: GET 실행 (TTL 갱신 필요 시 GETEX)
    Conn-->>Writer: byte[] 또는 null
    Writer-->>Cache: byte[]
    Cache->>Cache: deserializeCacheValue()
    Cache-->>AOP: 캐시 히트 값 또는 null(미스 → 원본 메서드 실행 후 put)
```

`isTimeToIdleEnabled()`가 켜져 있으면 조회 시점에 TTL을 다시 연장하는 커맨드(`GETEX` 계열)로 분기한다.

### 3.4 Redis Repository `save()` — Hash 저장 모델

```mermaid
flowchart LR
    Save["repository.save(entity)"] --> Convert["converter.write(entity)\n→ RedisData(bucket=필드맵)"]
    Convert --> Del["DEL keyspace:id\n(기존 값 제거, 반환값으로 신규 여부 판단)"]
    Del --> HMSet["HMSET keyspace:id <bucket>"]
    HMSet --> SAdd["SADD keyspace id\n(findAll()용 보조 인덱스)"]
    SAdd --> TTL{"TTL 설정됨?"}
    TTL -->|예| Expire["EXPIRE keyspace:id ttl\n+ phantom key(shadow copy) 관리"]
    TTL -->|아니오| Done["완료"]
```

### 3.5 Pub/Sub 구독-발행 흐름

```mermaid
sequenceDiagram
    autonumber
    participant Cfg as 애플리케이션 설정
    participant MLC as RedisMessageListenerContainer
    participant Sub as Subscriber (별도 스레드)
    participant Pub as Publisher
    participant Listener as MessageListener

    Cfg->>MLC: addMessageListener(listener, topic)
    MLC->>MLC: start() → taskExecutor 준비
    MLC->>Sub: subscriptionExecutor에 구독 작업 제출 (블로킹 SUBSCRIBE)
    Pub->>Pub: redisTemplate.convertAndSend(channel, msg)
    Sub-->>MLC: 메시지 수신 콜백 (Redis 드라이버가 별도 스레드에서 push)
    MLC->>Listener: taskExecutor에 onMessage() 실행 제출
```

구독 유지 스레드(블로킹 I/O)와 리스너 콜백 실행 스레드(`taskExecutor`)를 분리할 수 있어, 리스너 처리가 느려져도 구독 자체가 끊기지 않게 설계할 수 있다.

---

## 4. 설정값 / 튜닝 포인트

### `RedisTemplate` / 커넥션 관련

| 설정 | 기본값 | 의미 |
|---|---|---|
| `enableTransactionSupport` | `false` | `true`면 진행 중인 스프링 트랜잭션에 커넥션을 동기화 (3.2절의 MULTI/분할 로직 활성화) |
| `enableDefaultSerializer` | `true` | 개별 직렬화기가 없으면 `defaultSerializer`(JDK 직렬화)로 4슬롯을 채움 |
| `exposeConnection` | `false` | `true`면 콜백에 실제 `RedisConnection`을, `false`면 프록시(닫기 방지용)를 노출 |
| `LettuceConnectionFactory.shareNativeConnection` | `true` | 애플리케이션 전체가 물리 커넥션 하나를 공유(멀티플렉싱) |

### 캐시(`RedisCacheConfiguration`)

| 설정 | 기본값 | 의미 |
|---|---|---|
| TTL | 없음 (무제한) | `entryTtl(Duration)`으로 캐시별 만료 시간 지정 |
| `cacheNullValues` | `true` | `null` 결과도 `NullValue` 마커로 캐싱해 캐시 스탬피드 방지 |
| key prefix | `cacheName + "::"` | Redis 키 네임스페이스 충돌 방지 |
| `isTimeToIdleEnabled` | `false` | 조회 시 TTL 연장(sliding expiration) 여부 |

### Pub/Sub, Stream

| 설정 | 기본값 | 의미 |
|---|---|---|
| `RedisMessageListenerContainer.taskExecutor` | `SimpleAsyncTaskExecutor` | 리스너 콜백 실행 스레드 풀 (미지정 시 호출마다 새 스레드) |
| `RedisMessageListenerContainer.subscriptionExecutor` | `taskExecutor`와 동일 | 블로킹 구독 유지 전용 스레드 (운영 환경에서는 별도 지정 권장) |
| `StreamMessageListenerContainerOptions.pollTimeout` | 구현체별 기본값 존재 | `XREAD BLOCK` 타임아웃 |

---

## 5. 인상 깊은 구현 / 트레이드오프

- **트랜잭션 안에서의 "커넥션 분할" 프록시**: Redis `MULTI`는 큐잉된 명령의 결과를 즉시 반환하지 않는다는 근본적 제약이 있다. 이를 숨기기 위해 `ConnectionSplittingInterceptor`는 쓰기 명령은 트랜잭션 커넥션으로, 읽기 명령은 별도의 비트랜잭션 커넥션으로 **명령어 단위로 라우팅을 분기**한다. 사용자에게는 하나의 `RedisConnection`처럼 보이지만, 물밑에서는 두 개의 물리 커넥션이 동시에 열려 있을 수 있다 — "스프링 트랜잭션에 자연스럽게 참여한다"는 목표와 "Redis 프로토콜의 한계"를 절충한 결과다.
- **RedisTemplate 기본 직렬화기의 함정**: `RedisTemplate`은 아무 설정 없이 쓰면 JDK 직렬화(바이너리, 사람이 못 읽음, 클래스 버전에 민감)를 기본값으로 쓴다. 반면 `StringRedisTemplate`은 문자열을 강제한다. 두 기본값이 다르다는 사실 자체가 "Redis CLI로 디버깅 가능한 데이터 vs 임의의 자바 객체 저장" 사이의 트레이드오프를 라이브러리 설계로 드러낸 사례다.
- **커맨드 인터페이스 합성으로 만든 드라이버 중립성**: `RedisConnection`은 수십 개의 `Redis*Commands` 인터페이스(String/Hash/List/Set/ZSet/Stream/Scripting/...)를 합성한 것이다. 자료구조별로 인터페이스를 쪼갬으로써, Jedis/Lettuce 각 구현체가 실제 지원하는 기능 단위(예: Lettuce의 리액티브 전용 커맨드)로 선택적 구현이 가능해진다.
- **멀티플렉싱(Lettuce) vs 풀링(Jedis)을 감춘 대가**: `shareNativeConnection=true`가 기본인 Lettuce는 커넥션 풀 설정 자체가 무의미한 경우가 많은데, 이는 Jedis에 익숙한 사용자에게 "왜 풀 설정이 안 먹히지?"라는 혼란을 주는 지점이기도 하다. 추상화가 두 클라이언트의 근본적으로 다른 동시성 모델의 차이까지 완전히 지우지는 못한다.
- **Redis Repository는 관계형 모델을 흉내 내지 않는다**: 엔티티 하나 = Hash 하나, `findAll()`을 위한 보조 Set 인덱스를 애플리케이션이 직접 관리, 조건 조회는 DB 엔진이 아니라 상당 부분 애플리케이션 메모리에서 처리 — JPA와 같은 `CrudRepository` 인터페이스를 공유하지만 내부 성능 특성은 완전히 다르다. 이는 spring-data-jpa 문서(§3)의 SimpleJpaRepository/Criteria 경로와 대조해보면 더 뚜렷하다.
- **Redis Repository는 spring-data-jpa와 달리 전용 팩토리 스택이 없다**: `RedisRepositoryFactory`는 spring-data-keyvalue의 `KeyValueRepositoryFactory`를 거의 그대로 상속한다. Redis 전용 로직은 `RedisKeyValueAdapter`(저장 방식)와 `RedisQueryCreator`(조건 변환)에 집중되어 있고, 리포지토리 조립 자체는 범용 Key-Value 인프라에 위임해 코드 중복을 피했다.

---

## 6. 참고

- 분석 대상 버전: `4.2.0-SNAPSHOT` (main 계열, 로컬 브랜치 `fix/redis-data-ttl-assert` 기준)
- 원본 코드: https://github.com/spring-projects/spring-data-redis
- 관련 문서: [HikariCP](../HikariCP/Architecture.md), [Spring Data JPA](../spring-data-jpa/Architecture.md) — 같은 "리포지토리 추상화" 계열이지만 저장 모델(관계형 vs Hash)과 쿼리 처리 방식이 어떻게 다른지 비교해서 읽으면 좋다.
