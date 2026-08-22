# Spring Data JPA 아키텍처 분석

> 대상 버전: `4.2.0-M1` (main 브랜치, 다음 개발 버전 진행 중) · 핵심 모듈 `spring-data-jpa/spring-data-jpa` 소스 약 42,000줄 (`src/main/java/org/springframework/data/jpa`), 그중 `repository` 패키지가 171개 파일로 대부분을 차지

Spring Data JPA는 "JPA `EntityManager`를 직접 다루지 않고, 인터페이스 선언만으로 데이터 접근 계층을 완성한다"를 표방하는 라이브러리다. 핵심 철학은 세 가지로 요약된다.

1. **인터페이스만 정의하면 구현체는 런타임에 조립** — 리포지토리 인터페이스에 대해 스프링 AOP 프록시를 생성하고, CRUD 기본 구현(`SimpleJpaRepository`) + 쿼리 메서드(동적 생성) + 커스텀 구현(Fragment)을 하나의 프록시로 합성한다.
2. **선언적 쿼리, 3가지 경로로 수렴** — 메서드 이름 파싱(`PartTree`), `@Query` 문자열, JPA Named Query. 어떤 경로든 최종적으로 JPQL(or native SQL) 문자열 + `ParameterBinder`로 귀결된다.
3. **JPA 프로바이더(Hibernate/EclipseLink/OpenJPA)에 대한 추상화** — `PersistenceProvider` enum이 프로바이더별 차이(카운트 쿼리 최적화, ID 추출 방식 등)를 흡수해, 상위 로직은 프로바이더를 몰라도 되게 만든다.

Spring Data 공통 인프라(`spring-data-commons`)가 프록시 생성·리포지토리 컴포지션의 뼈대를 제공하고, 이 프로젝트(`spring-data-jpa`)는 그 뼈대에 JPA 전용 실행 로직을 꽂아 넣는 구조다.

---

## 1. 전체 아키텍처

```mermaid
graph TB
    App["애플리케이션 코드\n(UserRepository extends JpaRepository)"] -->|"메서드 호출"| Proxy["JDK Dynamic Proxy\n(spring-data-commons가 생성)"]

    Proxy -->|"쿼리 메서드"| QEI["QueryExecutorMethodInterceptor\n(commons)"]
    Proxy -->|"CRUD 기본 메서드"| SJR["SimpleJpaRepository\n(RepositoryFragments의 root)"]
    Proxy -->|"커스텀 구현 메서드"| Custom["사용자 정의 Fragment\n(UserRepositoryImpl 등)"]

    QEI --> RQ["RepositoryQuery\n(PartTreeJpaQuery / SimpleJpaQuery / NativeJpaQuery / StoredProcedureJpaQuery)"]
    RQ -->|"doCreateQuery()"| JPQL["JPQL/SQL 문자열 + ParameterBinder"]
    JPQL --> EM[("jakarta.persistence.EntityManager")]

    SJR -->|"Criteria API"| EM
    SJR -.->|"@Lock/@EntityGraph/@QueryHints 조회"| CMM["CrudMethodMetadata\n(ThreadLocal 기반)"]

    subgraph Factory["빌드 시점 (BeanFactory 초기화)"]
        JRFB["JpaRepositoryFactoryBean\n(FactoryBean)"] --> JRF["JpaRepositoryFactory\n(RepositoryFactorySupport)"]
        JRF -->|"getQueryLookupStrategy()"| QLS["JpaQueryLookupStrategy\n(CREATE/USE_DECLARED_QUERY/CREATE_IF_NOT_FOUND)"]
        JRF -->|"getTargetRepository()"| SJR
        JRF -->|"addRepositoryProxyPostProcessor()"| CMPP["CrudMethodMetadataPostProcessor"]
    end

    JRF -.->|"프록시 조립"| Proxy

    style Proxy fill:#2b5876,color:#fff
    style QLS fill:#1e3c50,color:#fff
    style SJR fill:#7b4b94,color:#fff
    style CMM fill:#3d7a6e,color:#fff
```

**패키지 구조** (`org.springframework.data.jpa` 기준, 파일 수)

| 패키지 | 파일 수 | 역할 |
|---|---:|---|
| `repository` | 12 | 공개 애노테이션/인터페이스 — `JpaRepository`, `@Query`, `@Modifying`, `@EntityGraph`, `@Lock`, `JpaSpecificationExecutor` |
| `repository.query` | ~90 | 쿼리 파이프라인 — `PartTree`/`@Query` 파싱, ANTLR 기반 JPQL/HQL 변환, 파라미터 바인딩, 실행 전략 |
| `repository.support` | ~30 | 리포지토리 팩토리, `SimpleJpaRepository`(CRUD 기본 구현), `CrudMethodMetadata`, Querydsl 통합 |
| `domain` | 9 | `Specification`, `DeleteSpecification`, `UpdateSpecification`, 감사(Auditing) 지원 |
| `provider` | 7 | `PersistenceProvider` — Hibernate/EclipseLink/OpenJPA 차이 흡수 |
| `projection` | 2 | 인터페이스/DTO 프로젝션 팩토리 |
| `convert` | 4 | Query By Example → `Predicate` 변환 |
| `mapping` / `util` / `support` | 각 4~6 | 매핑 컨텍스트, JPA 메타모델 유틸, 지원 클래스 |

---

## 2. 핵심 클래스/컴포넌트

### 2.1 `JpaRepositoryFactoryBean` (`repository/support/JpaRepositoryFactoryBean.java`, 215줄)

스프링 `FactoryBean`. `@EnableJpaRepositories`가 스캔한 각 리포지토리 인터페이스마다 하나씩 등록되어, 실제 프록시를 만드는 `JpaRepositoryFactory`를 생성하는 역할만 한다. `TransactionalRepositoryFactoryBeanSupport`(commons)를 상속해 트랜잭션 관련 배선을 위임한다. `EntityManager`는 `@PersistenceContext`로 주입받고, `EntityPathResolver`(Querydsl용)·`JpaQueryMethodFactory`·`QueryEnhancerSelector`는 스프링 빈이 있으면 그것을 쓰고 없으면 기본값으로 폴백한다.

### 2.2 `JpaRepositoryFactory` (`repository/support/JpaRepositoryFactory.java`, 380줄)

commons의 `RepositoryFactorySupport`를 상속하는 **JPA 전용 조립 공장**. 생성자에서부터 이미 두 가지 프록시 후처리기를 등록한다.

- `CrudMethodMetadataPostProcessor` — 모든 리포지토리에 무조건 등록. `@Lock`/`@QueryHints`/`@EntityGraph` 정보를 스레드 로컬로 흘려보내는 인터셉터를 프록시에 심는다 (2.7절 참고).
- 익명 `RepositoryProxyPostProcessor` — 리포지토리 메서드 중 `Stream` 반환 또는 `@Procedure`가 하나라도 있으면 `SurroundingTransactionDetectorMethodInterceptor`를 추가해, 트랜잭션 밖에서 스트림을 열었을 때 감지할 수 있게 한다.

오버라이드하는 핵심 훅 3개:

| 메서드 | 반환/역할 |
|---|---|
| `getRepositoryBaseClass()` | 항상 `SimpleJpaRepository.class` — 모든 JPA 리포지토리의 CRUD 뼈대 |
| `getQueryLookupStrategy()` | `JpaQueryLookupStrategy.create(...)` 위임 — 쿼리 메서드를 어떻게 해석할지 결정 |
| `getRepositoryFragments()` | `JpaRepositoryFragmentsContributor`를 통해 Querydsl `QuerydslJpaPredicateExecutor` 등 부가 Fragment를 조립 |

### 2.3 `SimpleJpaRepository<T, ID>` (`repository/support/SimpleJpaRepository.java`, 1,139줄)

**모든 JPA 리포지토리의 CRUD 뼈대.** 클래스 레벨에 `@Transactional(readOnly = true)`가 붙어 있고, 쓰기 메서드(`save`, `delete`, `deleteAllInBatch` 등)에만 개별적으로 `@Transactional`(읽기·쓰기 모두 허용)을 재선언해 오버라이드한다.

- **`save(S entity)`**: `entityInformation.isNew(entity)` 결과에 따라 `entityManager.persist()` 또는 `entityManager.merge()`로 분기한다 (2.5절 참고). 이 한 줄짜리 분기가 "왜 저장 메서드 하나가 INSERT도 되고 UPDATE도 되는가"의 정체다.
- **`findAll(Specification, Pageable)` 계열**: 전부 JPA **Criteria API**로 귀결된다 — `applySpecificationToCriteria()`가 `CriteriaQuery.from(domainClass)`로 `Root`를 만들고 `spec.toPredicate(root, query, builder)`를 호출해 `Predicate`를 얻는다. 쿼리 메서드 파이프라인(JPQL 문자열)과는 완전히 다른 별도 경로다.
- **`applyRepositoryMethodMetadata(query)`**: 생성된 `TypedQuery`/`Query`에 `CrudMethodMetadata`로부터 얻은 `LockModeType`과 쿼리 힌트(`EntityGraph` 포함)를 적용한다.
- Query By Example(`findAll(Example)`)도 내부적으로는 `ExampleSpecification`이라는 `Specification` 어댑터로 변환되어 동일한 Criteria 경로를 탄다.

### 2.4 쿼리 룩업 전략 — `JpaQueryLookupStrategy` (`repository/query/JpaQueryLookupStrategy.java`, 346줄)

`@EnableJpaRepositories(queryLookupStrategy = ...)`의 3가지 값에 정확히 대응하는 3개의 `private static class`.

| 전략 | 클래스 | 동작 |
|---|---|---|
| `CREATE` | `CreateQueryLookupStrategy` | 무조건 `new PartTreeJpaQuery(...)` — 메서드 이름만 본다 |
| `USE_DECLARED_QUERY` | `DeclaredQueryLookupStrategy` | `@Query` → JPA Named Query → 없으면 `NO_QUERY` sentinel 반환 |
| `CREATE_IF_NOT_FOUND` (기본값) | `CreateIfNotFoundQueryLookupStrategy` | `DeclaredQueryLookupStrategy`를 먼저 시도하고, `NO_QUERY`면 `CreateQueryLookupStrategy`로 폴백 |

`DeclaredQueryLookupStrategy`는 `@Procedure`(→ `StoredProcedureJpaQuery`), `@Query(nativeQuery=true)`(→ `NativeJpaQuery`), 일반 `@Query`(→ `SimpleJpaQuery`) 순으로 분기한다.

### 2.5 파생 쿼리 생성 — `PartTreeJpaQuery` (`repository/query/PartTreeJpaQuery.java`, 456줄)

메서드 이름(`findByNameAndAgeGreaterThan` 등)을 실제 JPQL로 바꾸는 클래스. 생성자에서 `new PartTree(method.getName(), domainClass)`로 메서드 이름을 파싱해 조건 트리(`Part` 목록)를 만들고, 파라미터 개수·타입이 조건과 맞는지(`validate()`) 즉시 검증한다 — **애플리케이션 기동 시점에 오류를 잡아내는 fail-fast** 설계다.

- 내부 `QueryPreparer`가 매 호출마다 `JpqlQueryCreator`(2.6절)로 JPQL 문자열을 만들고, `entityManager.createQuery(jpql)`로 `Query`를 얻는다.
- 동적 정렬(`Sort` 파라미터)이나 동적 프로젝션이 없는 "고정된 모양"의 쿼리는 `PartTreeQueryCache`에 캐싱해 매번 트리를 순회하며 JPQL을 새로 만드는 비용을 없앤다 (`CacheableJpqlQueryCreator`).
- `KeysetScrollPosition` 파라미터가 있으면 `JpaKeysetScrollQueryCreator`로, 검색/유사도 쿼리면 `JpaQueryCreator`로 분기 — 카운트 쿼리는 `CountQueryPreparer`가 별도로 담당하며 정렬을 제거하고 페이징을 적용하지 않는다.

### 2.6 JPQL/HQL 변환 엔진 — ANTLR 기반 `QueryEnhancer`

`@Query`로 선언한 임의의 JPQL 문자열에서 **count 쿼리를 자동으로 뽑아내거나, 정렬을 주입**해야 하는데, 이를 정규식이 아니라 **ANTLR4 문법**으로 해결한다.

| 컴포넌트 | 파일 | 역할 |
|---|---|---|
| 문법 정의 | `src/main/antlr4/.../Jpql.g4`, `Hql.g4`, `Eql.g4` | JPQL/Hibernate HQL/EclipseLink EQL 각각의 공식 문법 |
| 렌더러 | `JpqlQueryRenderer` (1,002줄), `HqlQueryRenderer` (2,122줄) | 파싱된 트리를 다시 쿼리 문자열로 렌더링(변경 없이 or 변형해서) |
| 변환기 | `JpqlCountQueryTransformer`, `HqlCountQueryTransformer` | SELECT 절을 `count(...)`로 치환한 파스 트리를 렌더링 |
| 정렬 삽입 | `JpqlSortedQueryTransformer`, `HqlSortedQueryTransformer` | `ORDER BY` 절을 파스 트리 레벨에서 삽입 |
| 선택 로직 | `QueryEnhancerSelector` → `QueryEnhancerFactory.forQuery()` | JPQL/HQL 계열이면 ANTLR 엔진, **native SQL이면** `JSqlParserQueryEnhancer`(JSqlParser 라이브러리) 또는 `DefaultQueryEnhancer`(정규식 기반 폴백)로 위임 |

문자열을 정규식으로 자르고 붙이던 예전 방식은 서브쿼리·별칭·주석이 섞이면 쉽게 깨졌다. 파스 트리를 만들어 조작하면 문법적으로 항상 올바른 결과가 보장된다 (6절 참고).

### 2.7 `CrudMethodMetadataPostProcessor` (`repository/support/CrudMethodMetadataPostProcessor.java`, 301줄)

**"`SimpleJpaRepository`는 어떤 인터페이스 메서드가 호출됐는지 모른다"**는 문제를 해결하는 컴포넌트. `SimpleJpaRepository.findById(id)`는 도메인 타입과 ID만 알 뿐, 그 호출이 `@Lock(PESSIMISTIC_WRITE)`가 붙은 `UserRepository.findById()`를 거쳐왔는지 알 방법이 없다.

- `CrudMethodMetadataPopulatingMethodInterceptor`(AOP Alliance `MethodInterceptor`)가 프록시 체인 맨 앞단에서 현재 `MethodInvocation`을 `ThreadLocal`에 저장한다.
- `getCrudMethodMetadata()`는 실제 객체가 아니라, 호출 시점에 `ThreadBoundTargetSource`로 스레드 로컬 값을 되찾아오는 **또 하나의 프록시**(`CrudMethodMetadata` 인터페이스에 대한 Spring AOP 프록시)를 돌려준다.
- 결과적으로 `SimpleJpaRepository`는 생성자 주입받은 `metadata` 필드를 그냥 읽기만 하면, 실제로는 그 순간 스레드에서 호출 중인 인터페이스 메서드의 `@Lock`/`@QueryHints`/`@EntityGraph` 애노테이션 값을 얻게 된다.

### 2.8 `Specification<T>` / `PredicateSpecification<T>` (`domain/Specification.java`, 265줄)

DDD의 Specification 패턴을 JPA Criteria API 위에 구현한 `@FunctionalInterface`. `toPredicate(Root, CriteriaQuery, CriteriaBuilder)` 단 하나의 추상 메서드만 가지며, `and()`/`or()`/`not()`/`allOf()`/`anyOf()` 콤비네이터를 디폴트/정적 메서드로 제공해 람다 조합만으로 복잡한 동적 쿼리를 구성할 수 있게 한다. `unrestricted()`가 반환하는 스펙은 `toPredicate`가 `null`을 반환하는데, 이 "predicate 없음" 자체가 "이 스펙은 조건에 기여하지 않음"이라는 합성 규약이다 (6절 참고). `DeleteSpecification`/`UpdateSpecification`은 각각 `CriteriaDelete`/`CriteriaUpdate`에 대한 동일한 패턴의 변형이다.

### 2.9 프로젝션 — `CollectionAwareProjectionFactory`, `TupleConverter`

인터페이스 프로젝션(`interface UserSummary { String getName(); }`)과 DTO 프로젝션(생성자 기반 record/class) 두 가지를 지원한다. Criteria/JPQL 쿼리 결과가 `Tuple`이나 `Object[]`로 나오면 `AbstractJpaQuery.TupleConverter`가 `ReturnedType` 메타데이터를 보고 (1) 단일 값이면 그대로, (2) DTO면 `PreferredConstructor`로 생성자 호출, (3) 인터페이스 프로젝션이면 `TupleBackedMap`으로 감싸 지연 바인딩되는 프록시를 만든다. 네이티브 쿼리는 카멜케이스↔스네이크케이스 컬럼명 매핑까지 이 단계에서 처리한다(`underscoreAware`).

---

## 3. 동작 원리

### 3.1 리포지토리 프록시 초기화 흐름 (스프링 컨텍스트 기동 시)

```mermaid
sequenceDiagram
    autonumber
    participant Spring as Spring ApplicationContext
    participant FB as JpaRepositoryFactoryBean
    participant Factory as JpaRepositoryFactory
    participant Commons as RepositoryFactorySupport (commons)
    participant Proxy as JDK Proxy

    Spring->>FB: afterPropertiesSet()
    FB->>Factory: doCreateRepositoryFactory()
    Factory->>Factory: 생성자에서 CrudMethodMetadataPostProcessor 등록
    Spring->>Commons: getRepository(UserRepository.class)
    Commons->>Factory: getTargetRepository(info) → SimpleJpaRepository 생성
    Commons->>Factory: getQueryLookupStrategy() → JpaQueryLookupStrategy
    Commons->>Commons: 인터페이스의 각 쿼리 메서드에 대해\nQueryLookupStrategy.resolveQuery() 호출 → RepositoryQuery 캐싱
    Commons->>Factory: getRepositoryFragments() → Querydsl 등 부가 Fragment
    Commons->>Proxy: ProxyFactory로 프록시 생성\n(RepositoryComposition = Fragments + SimpleJpaRepository)
    Commons-->>Spring: 완성된 프록시 빈 등록
```

**핵심 포인트**: 쿼리 메서드의 `RepositoryQuery` 해석(메서드 이름 파싱, `@Query` 검증 등)은 **전부 빈 초기화 시점에 1회 수행**되고 캐싱된다. 런타임에 리포지토리 메서드를 호출할 때는 이미 만들어진 `RepositoryQuery` 객체의 `execute()`만 호출하므로, 매 호출마다 메서드 이름을 다시 파싱하지 않는다.

### 3.2 쿼리 메서드 호출 흐름 (런타임)

```mermaid
flowchart TD
    Call["userRepository.findByEmail(email)"] --> Interceptor["QueryExecutorMethodInterceptor (commons)"]
    Interceptor --> Lookup{"캐싱된 RepositoryQuery 존재?"}
    Lookup -->|있음| RQ["RepositoryQuery.execute(args)"]
    RQ --> AJQ["AbstractJpaQuery.execute()\n→ obtainParameterAccessor() + getExecution()"]
    AJQ --> CreateQ["doCreateQuery(accessor)\n(PartTreeJpaQuery / SimpleJpaQuery 구현체별)"]
    CreateQ --> Hints["applyHints() + applyEntityGraphConfiguration()\n+ applyLockMode()"]
    Hints --> Exec["JpaQueryExecution 전략\n(CollectionExecution/PagedExecution/SingleEntityExecution/...)"]
    Exec --> EM[("EntityManager 실제 실행")]
    EM --> Result["ResultProcessor.processResult()\n→ 프로젝션/DTO 변환"]
```

`getExecution()`이 반환형(`List`/`Page`/`Slice`/`Stream`/`Optional`/커스텀 단건 등)에 따라 12가지 `JpaQueryExecution` 서브클래스 중 하나를 고르는 **전략 패턴**이다. 예를 들어 `PagedExecution`은 결과 조회 후 `hasDeclaredCountQuery()`로 전용 count 쿼리 유무를 확인해, 없으면 원본 JPQL을 count 쿼리로 자동 변환(2.6절의 ANTLR 변환기)해 재사용한다.

### 3.3 CRUD 저장 흐름 — `save()`의 persist/merge 분기

```mermaid
flowchart LR
    Save["save(entity)"] --> IsNew{"entityInformation.isNew(entity)?"}
    IsNew -->|"true (신규)"| Persist["entityManager.persist(entity)\n→ INSERT, 반환값 = 원본 entity"]
    IsNew -->|"false (기존)"| Merge["entityManager.merge(entity)\n→ SELECT 후 UPDATE, 반환값 = 관리 대상 복사본"]
```

`isNew()` 판단은 `JpaMetamodelEntityInformation`에서 이뤄지며, **버전 필드(`@Version`)가 존재하고 primitive가 아니면 버전 값이 `null`인지로 판단**하고, 버전 필드가 없으면 commons의 `AbstractEntityInformation.isNew()`(ID 값이 `null`인지)로 폴백한다. ID를 애플리케이션이 직접 할당하는 엔티티(`@Id` 자동 생성 아님)의 경우 ID 존재 여부만으로는 "신규/기존"을 구분할 수 없기 때문에, `@Version`이 있다면 그것을 우선순위로 삼는 설계다.

### 3.4 Specification 기반 동적 쿼리 — Criteria API 경로

```mermaid
sequenceDiagram
    autonumber
    participant App as 애플리케이션
    participant SJR as SimpleJpaRepository
    participant CB as CriteriaBuilder
    participant Spec as Specification

    App->>SJR: findAll(spec, pageable)
    SJR->>CB: createQuery(domainClass)
    SJR->>CB: query.from(domainClass) → Root
    SJR->>Spec: spec.toPredicate(root, query, builder)
    Spec-->>SJR: Predicate 또는 null
    alt predicate != null
        SJR->>CB: query.where(predicate)
    end
    SJR->>SJR: applyRepositoryMethodMetadata()\n(Lock/EntityGraph/QueryHints 적용)
    SJR->>App: entityManager.createQuery(query) 실행 결과
```

파생 쿼리(JPQL 문자열)와 달리 Specification은 **Criteria API 객체 그래프**로 직접 조작된다. `and()`/`or()`로 조합된 스펙은 `SpecificationComposition`이 내부적으로 두 `Predicate`를 `criteriaBuilder.and()`/`or()`로 합성한다.

### 3.5 `@Lock` / `@EntityGraph` / `@QueryHints` 전달 경로

```mermaid
flowchart TD
    Invoke["userRepository.findById(id)\n(@Lock(PESSIMISTIC_WRITE) 붙어있음)"] --> CMPPInterceptor["CrudMethodMetadataPopulatingMethodInterceptor\n(체인 최상단)"]
    CMPPInterceptor --> TL["ThreadLocal에 현재 MethodInvocation 저장"]
    TL --> SJRCall["SimpleJpaRepository.findById(id) 실행"]
    SJRCall --> MetaRead["this.metadata.getLockModeType()\n(ThreadBoundTargetSource 프록시가 ThreadLocal에서 실시간 조회)"]
    MetaRead --> Apply["query.setLockMode(PESSIMISTIC_WRITE)"]
```

---

## 4. 설정값 / 튜닝 포인트

### `@EnableJpaRepositories` 주요 속성

| 속성 | 기본값 | 의미 |
|---|---|---|
| `queryLookupStrategy` | `CREATE_IF_NOT_FOUND` | 선언된 쿼리(`@Query`/Named Query) 우선 탐색 후 없으면 메서드 이름으로 생성 |
| `repositoryFactoryBeanClass` | `JpaRepositoryFactoryBean` | 팩토리 빈 교체 지점 |
| `repositoryBaseClass` | (미지정 시) `SimpleJpaRepository` | CRUD 기본 구현체 교체 지점 |
| `enableDefaultTransactions` | `true` | `SimpleJpaRepository`의 클래스 레벨 `@Transactional` 존중 여부 |
| `considerNestedRepositories` | `false` | 중첩 인터페이스도 리포지토리로 스캔할지 |

### 쿼리/트랜잭션 관련 세부 설정값

| 항목 | 기본값 | 비고 |
|---|---|---|
| `SimpleJpaRepository` 클래스 레벨 트랜잭션 | `@Transactional(readOnly = true)` | 쓰기 메서드만 개별 `@Transactional`로 재선언 |
| `@Modifying(flushAutomatically)` | `false` | true면 쿼리 실행 전 `em.flush()` |
| `@Modifying(clearAutomatically)` | `false` | true면 쿼리 실행 후 `em.clear()` (영속성 컨텍스트와 DB 상태 불일치 방지) |
| `@EntityGraph(type)` | `FETCH` | `FETCH`=지정 속성만 즉시 로딩+나머지 LAZY 강제, `LOAD`=지정 속성만 즉시 로딩+나머지는 매핑 기본값 유지 |
| `EscapeCharacter` | `\` | 파생 쿼리의 `LIKE` 표현식에서 `%`/`_` 이스케이프 문자 |
| `QueryEnhancerSelector` | `DEFAULT_SELECTOR` | JPQL/HQL은 ANTLR 엔진, native 쿼리는 JSqlParser/정규식 엔진으로 라우팅 |

---

## 5. 인상 깊은 구현 / 트레이드오프

- **ThreadLocal + 이중 프록시로 "누가 호출했는지" 문제 해결**: `SimpleJpaRepository`는 도메인 타입 하나에 대해 싱글턴처럼 동작하지만, `@Lock`/`@EntityGraph`는 리포지토리 인터페이스의 특정 메서드 시그니처에 달려 있다. 이를 실제 필드로 주입하는 대신, 호출 스레드마다 다른 값을 돌려주는 프록시(`ThreadBoundTargetSource`)를 주입해 "정적으로 하나처럼 보이지만 동적으로 매번 다른" 객체를 만든 것이 이 라이브러리에서 가장 영리한 트릭 중 하나다.
- **문자열 조작 대신 ANTLR 파스 트리 조작**: count 쿼리 생성이나 정렬 삽입을 정규식으로 하면 서브쿼리·별칭·복잡한 `JOIN FETCH`가 섞였을 때 쉽게 깨진다. 문법을 통째로 파싱해 트리를 조작하고 다시 렌더링하는 방식은 구현 비용(전용 `.g4` 문법 3벌 + 2,000줄이 넘는 렌더러)이 크지만, 문법적으로 항상 유효한 결과를 보장한다.
- **파생 쿼리와 Specification의 완전히 다른 두 경로**: 같은 라이브러리 안에 "메서드 이름 → JPQL 문자열" 경로와 "Specification → Criteria 객체 그래프" 경로가 공존한다. 전자는 컴파일 타임 성격의 fail-fast 검증(파라미터 개수/타입 매칭)에 유리하고, 후자는 런타임에 조건을 조합하는 동적 쿼리에 유리하다 — 정적/동적이라는 상반된 요구를 하나로 합치지 않고 의도적으로 분리했다.
- **`isNew()`의 버전 필드 우선 판단**: ID 값의 null 여부만으로 신규 엔티티를 판단하면, 애플리케이션이 직접 ID를 할당하는 엔티티(UUID 등)에서 `save()`가 항상 `merge()`(SELECT 후 UPDATE)로 빠지는 성능 문제가 생긴다. `@Version` 필드가 있으면 그 값의 null 여부를 우선 사용해 이 문제를 피한다.
- **PartTree 파싱 결과 캐싱, 그러나 부분적**: `PartTreeQueryCache`는 정렬/동적 프로젝션이 없는 "모양이 고정된" 쿼리만 캐시한다. 동적 정렬·동적 프로젝션이 섞이면 매 호출마다 새로 생성한다 — 코드 주석에도 "이 캐싱은 `IS NULL` 렌더링 문제로 깨져 있다(broken)"는 솔직한 기록이 남아 있다(`PartTreeJpaQuery.QueryPreparer.createCreator()` 주석).
- **Specification의 null-predicate 합성 규약**: `unrestricted()`가 `null`을 반환하고, 합성 연산(`and`/`or`/`allOf`)이 이 `null`을 "조건 없음"으로 처리하도록 규약화했다. 별도의 `NoOp` 객체나 `Optional<Predicate>` 없이 언어 차원의 `null`을 규약으로 승격시켜 API 표면을 단순하게 유지한 사례다.

---

## 6. 한눈에 보는 클래스 규모

| 파일 | 줄 수 | 비고 |
|---|---:|---|
| `HqlQueryRenderer.java` | 2,122 | Hibernate HQL 문법 ANTLR 파스 트리 렌더러 |
| `QueryUtils.java` | 1,010 | JPQL 문자열 유틸(정렬 삽입, 별칭 추출 등 레거시 경로 포함) |
| `SimpleJpaRepository.java` | 1,139 | CRUD 기본 구현 |
| `JpqlQueryRenderer.java` | 1,002 | JPQL 문법 ANTLR 파스 트리 렌더러 |
| `JpaQueryCreator.java` | 687 | PartTree → JPQL 변환 핵심 로직 |
| `JpaQueryMethod.java` | 534 | 쿼리 메서드의 애노테이션/반환타입 메타데이터 |
| `AbstractJpaQuery.java` | 545 | 쿼리 실행 템플릿 메서드 + 결과 변환(`TupleConverter`) |
| `JpaQueryExecution.java` | 539 | 반환형별 실행 전략(Strategy) 12종 |
| `PartTreeJpaQuery.java` | 456 | 메서드 이름 기반 파생 쿼리 |
| `JpaMetamodelEntityInformation.java` | 414 | ID/버전 필드 메타데이터, `isNew()` 판단 |
| `JpaRepositoryFactory.java` | 380 | JPA 리포지토리 조립 공장 |

### 읽는 순서 추천

`JpaRepositoryFactoryBean` → `JpaRepositoryFactory`(특히 `getQueryLookupStrategy()`, `getTargetRepository()`) → `SimpleJpaRepository`(`save`, `findAll(Specification)`) → `JpaQueryLookupStrategy` → `PartTreeJpaQuery` → `AbstractJpaQuery.execute()` → `JpaQueryExecution` 서브클래스 순으로 따라가면, "인터페이스 메서드 호출이 실제 SQL 실행으로 바뀌는" 전체 경로를 두 갈래(CRUD 기본 구현 vs 쿼리 메서드)로 나눠 이해할 수 있다.

---

## 7. 참고

- 분석 대상 버전: `4.2.0-M1` (main 브랜치)
- 원본 코드: https://github.com/spring-projects/spring-data-jpa
- `RepositoryFactorySupport`, `RepositoryComposition` 등 프록시 조립의 뼈대는 `spring-data-commons` 모듈(별도 레포)에 있으며, 이 문서는 `spring-data-jpa` 모듈이 그 위에 얹는 JPA 전용 로직에 집중했다.
