# Spring Security 아키텍처 분석 (core / web / config)

> 대상 버전: `7.x` 개발 브랜치 (main) · 분석 범위는 `core`(34,954줄) + `web`(49,870줄) + `config`(54,024줄), 총 약 139,000줄. oauth2/saml2/ldap/webauthn/cas/kerberos/rsocket/acl 등 프로토콜별 확장 모듈(총 130,000줄+)은 이번 분석에서 제외 — "프레임워크 자체의 동작 원리"에 집중한다.

Spring Security는 "서블릿 필터 체인을 스프링 빈으로 선언적으로 조립해 인증/인가를 처리한다"를 표방하는 프레임워크다. 핵심 철학은 세 가지로 요약된다.

1. **모든 것은 서블릿 필터다** — 인증도, 인가도, CSRF 방어도 결국 `javax.servlet.Filter` 하나로 귀결된다. `FilterChainProxy`라는 단 하나의 실제 서블릿 필터가 여러 개의 논리적 `SecurityFilterChain` 중 요청에 맞는 것을 골라 위임한다.
2. **위임 가능한 전략 인터페이스로 구성** — `AuthenticationManager`, `AuthorizationManager`, `PasswordEncoder`, `SecurityContextRepository` 등 거의 모든 결정 지점이 인터페이스이고, 기본 구현은 여러 전략을 순회/위임하는 컴포지트(`ProviderManager`, `DelegatingPasswordEncoder`)다.
3. **빌더 DSL로 필터 체인을 조립** — `HttpSecurity`는 `init()` → `configure()` → `performBuild()`라는 정해진 생명주기를 따르는 빌더이며, 각 `.csrf()`, `.formLogin()` 같은 DSL 메서드는 그 자체로 하나의 `SecurityConfigurer`를 등록하는 행위다.

---

## 1. 전체 아키텍처

```mermaid
graph TB
    Req["HTTP 요청"] --> FCP["FilterChainProxy\n(유일한 실제 서블릿 Filter)"]

    subgraph Config["빌드 시점 — @EnableWebSecurity"]
        HS["HttpSecurity\n(AbstractConfiguredSecurityBuilder)"] -->|"init() → configure()"| Configurers["SecurityConfigurer들\n(CsrfConfigurer, FormLoginConfigurer, ...)"]
        Configurers -->|"필터 등록"| Filters["Filter 목록"]
        Filters -->|"performBuild()"| DSFC["DefaultSecurityFilterChain\n(RequestMatcher + 정렬된 Filter 목록)"]
    end

    DSFC -.->|"등록"| FCP

    FCP -->|"chain.matches(request)로\n첫 매치 선택"| VFC["VirtualFilterChain\n(선택된 SecurityFilterChain의 필터들)"]

    VFC --> AuthFilter["인증 필터\n(UsernamePasswordAuthenticationFilter 등)"]
    AuthFilter -->|"attemptAuthentication()"| AM["AuthenticationManager\n(ProviderManager)"]
    AM -->|"위임"| APs["AuthenticationProvider 목록"]
    AM -->|"성공 시"| SCH["SecurityContextHolder\n(ThreadLocal)"]
    SCH -->|"응답 시 저장"| SCR["SecurityContextRepository\n(세션 등)"]

    VFC --> ETF["ExceptionTranslationFilter"]
    ETF --> AuthzFilter["AuthorizationFilter"]
    AuthzFilter -->|"authorize()"| AZM["AuthorizationManager"]
    AZM -.->|"미인증 시 예외"| ETF

    style FCP fill:#2b5876,color:#fff
    style AM fill:#1e3c50,color:#fff
    style AZM fill:#7b4b94,color:#fff
    style SCH fill:#3d7a6e,color:#fff
```

**모듈 구조** (파일 수 / 줄 수, 분석 범위 기준)

| 모듈 | 파일 수 | 줄 수 | 역할 |
|---|---:|---:|---|
| `core` | 385 | 34,954 | `Authentication`/`AuthorizationManager` 등 프로토콜 독립적 추상화, 메서드 보안(`authorization.method`) |
| `web` | 500 | 49,870 | 서블릿 필터 구현체 전부(`FilterChainProxy`, 각종 `*Filter`), `SecurityContextRepository` |
| `config` | 264 | 54,024 | `HttpSecurity` 등 Java Config DSL, `@EnableWebSecurity`/`@EnableMethodSecurity` |
| *(참고)* `crypto` | 62 | 6,775 | `PasswordEncoder` 계열 — core/web과 별도 모듈이지만 인증 흐름에 필수적이라 5장에서 간단히 다룸 |

---

## 2. 핵심 클래스/컴포넌트

### 2.1 `FilterChainProxy` (`web/.../FilterChainProxy.java`, 480줄)

**스프링 시큐리티가 서블릿 컨테이너에 등록하는 유일한 실제 필터.** `List<SecurityFilterChain> filterChains`를 보관하다가, 요청이 오면 `getFilters(request)`에서 리스트를 **처음부터 순회하며 `chain.matches(request)`가 true인 첫 번째 체인**을 선택한다(`FilterChainProxy.java:245-257`). 매치되는 체인이 없으면 필터를 전혀 적용하지 않고 `chain.doFilter()`로 그냥 통과시킨다.

- 선택된 체인의 필터 목록은 `VirtualFilterChain`(내부 private static 클래스)이 `FilterChain` 인터페이스로 감싸 순차 실행한다. 이는 서블릿 컨테이너의 진짜 `FilterChain`과는 별개로, 스프링 시큐리티 내부에서만 도는 "가짜" 체인이다.
- `HttpFirewall`(`this.firewall`)을 통해 요청/응답을 먼저 감싸 방화벽 검증(경로 순회 공격 등 차단)을 거친 뒤에야 필터들에게 전달한다.
- **순서가 곧 우선순위**다 — 여러 `SecurityFilterChain` 빈을 등록할 때 더 구체적인 `RequestMatcher`를 가진 체인을 먼저 등록해야 하는 이유가 이 선형 탐색 구조 때문이다.

### 2.2 `SecurityFilterChain` / `DefaultSecurityFilterChain` (`web/.../DefaultSecurityFilterChain.java`, 129줄)

`SecurityFilterChain`(`SecurityFilterChain.java`, 39줄)은 `matches(HttpServletRequest)`와 `getFilters()` 단 두 메서드만 가진 순수 인터페이스다. `DefaultSecurityFilterChain`이 유일한 기본 구현체로, `RequestMatcher`(예: 특정 경로 패턴)와 정렬된 `List<Filter>`를 단순히 보관하는 불변 값 객체에 가깝다. 실제 복잡한 로직은 이 객체를 **만드는 쪽**(`HttpSecurity`)에 있다.

### 2.3 `HttpSecurity` (`config/.../builders/HttpSecurity.java`, 2,154줄) / `AbstractConfiguredSecurityBuilder` (467줄)

`HttpSecurity`는 `.csrf()`, `.formLogin()`, `.authorizeHttpRequests()` 같은 체이닝 DSL 메서드를 제공하는 **빌더**다. 부모 클래스 `AbstractConfiguredSecurityBuilder.doBuild()`(`AbstractConfiguredSecurityBuilder.java:329-341`)가 정의하는 4단계 상태 머신(`BuildState`: `UNBUILT` → `INITIALIZING` → `CONFIGURING` → `BUILDING` → `BUILT`)을 그대로 따른다.

1. **`init()`**: 등록된 각 `SecurityConfigurer`의 `init(HttpSecurity)`를 호출 — 이 단계에서 각 Configurer가 스스로를 다른 Configurer에 등록하거나 초기 상태를 세팅한다.
2. **`configure()`**: 각 Configurer의 `configure(HttpSecurity)`를 호출 — 이 단계에서 실제 `Filter` 인스턴스가 생성되어 `this.filters` 리스트에 추가된다(`HttpSecurity.addFilter()`).
3. **`performBuild()`**(`HttpSecurity.java:1795`): `this.filters`를 `OrderComparator`로 정렬한 뒤 `new DefaultSecurityFilterChain(requestMatcher, sortedFilters)`를 반환한다.

**필터 순서는 개발자가 지정하지 않는다** — `FilterOrderRegistration`(`config/.../builders/FilterOrderRegistration.java`, 180줄)이 `CsrfFilter`, `UsernamePasswordAuthenticationFilter`, `ExceptionTranslationFilter`, `AuthorizationFilter` 등 약 30여 개의 알려진 필터 클래스에 대해 미리 정해진 순서 값을 매핑해두고 있어(5장 표 참고), `.addFilter(new MyFilter())`를 호출하면 이 레지스트리에서 순서를 찾아 자동으로 정렬한다.

### 2.4 `AuthenticationManager` / `ProviderManager` (`core/.../authentication/ProviderManager.java`, 328줄)

`AuthenticationManager`(57줄)는 `authenticate(Authentication): Authentication` 단 하나의 메서드를 가진 인터페이스다. 기본 구현체 `ProviderManager`는 **여러 `AuthenticationProvider`에게 순서대로 위임하는 컴포지트**다.

- `authenticate()`(`ProviderManager.java:166`)는 등록된 `AuthenticationProvider` 목록을 순회하며 `provider.supports(authentication.getClass())`가 true인 첫 provider에게 위임한다. 여러 provider가 같은 타입을 지원하면 **먼저 등록된 것부터 순서대로 시도**하고, 하나라도 성공하면 즉시 반환한다.
2번 이상 시도해서 전부 실패하면 부모 `ProviderManager`(`this.parent`, 계층 구조 가능)에게 위임한다(`ProviderManager.java:215`).
- **`eraseCredentialsAfterAuthentication`**(기본값 `true`): 인증 성공 후 반환된 `Authentication`이 `CredentialsContainer`를 구현하면 `eraseCredentials()`를 호출해 비밀번호 등 민감 정보를 메모리에서 지운다(`ProviderManager.java:230-233`) — `Authentication` 객체가 `SecurityContext`에 계속 남아있는 동안 평문 비밀번호가 힙에 떠다니는 것을 방지.

### 2.5 `AbstractAuthenticationProcessingFilter` (`web/.../AbstractAuthenticationProcessingFilter.java`, 565줄) / `UsernamePasswordAuthenticationFilter` (170줄)

**폼 로그인 등 "자격증명 제출" 방식 인증 필터의 템플릿 메서드 베이스 클래스.** `doFilter()`(비공개 메서드, `:242`)가 다음을 순서대로 수행한다.

1. `attemptAuthentication(request, response)` 호출 — 이 메서드가 서브클래스별로 다른 부분. `UsernamePasswordAuthenticationFilter`는 요청 파라미터(`username`/`password`)를 읽어 미인증 `UsernamePasswordAuthenticationToken`을 만들고 `AuthenticationManager.authenticate()`에 넘긴다.
2. 성공하면 `successfulAuthentication()` → `SecurityContextHolder`에 인증된 토큰 저장 + `SecurityContextRepository.saveContext()` + `AuthenticationSuccessHandler` 호출.
3. 실패(`AuthenticationException`)하면 `unsuccessfulAuthentication()` → `SecurityContextHolder.clearContext()` + `AuthenticationFailureHandler` 호출.

### 2.6 `SecurityContextHolder` (`core/.../context/SecurityContextHolder.java`, 236줄) / `SecurityContextRepository`

`SecurityContextHolder`는 "현재 인증 정보"를 정적으로 어디서든 꺼내 쓸 수 있게 하는 **전역 저장소**다. 3가지 전략이 있다(`SecurityContextHolder.java:55-59`): `MODE_THREADLOCAL`(기본값 — 요청 처리 스레드 안에서만 유효), `MODE_INHERITABLETHREADLOCAL`(자식 스레드에 상속), `MODE_GLOBAL`(JVM 전체 공유, 서버 환경에는 부적합).

- 이 자체는 **메모리상의 임시 저장소**일 뿐이며, 요청이 끝나면 사라진다. 요청 간 인증 상태를 유지하려면 `SecurityContextRepository`(`SecurityContextRepository.java`, 106줄 인터페이스)가 필요하다 — 기본 구현체 `HttpSessionSecurityContextRepository`(480줄)는 `HttpSession`에 `SecurityContext`를 저장/조회한다.

### 2.7 `AuthorizationManager` / `AuthorizationFilter` (`core/.../authorization/AuthorizationManager.java`, 59줄 / `web/.../access/intercept/AuthorizationFilter.java`, 211줄)

인가 결정을 내리는 **최신(6.x 이후) 아키텍처의 핵심 인터페이스**. `@FunctionalInterface`로 `authorize(Supplier<Authentication>, T object): AuthorizationResult` 하나만 정의하고, `verify()`는 이를 감싸 결과가 거부이면 예외를 던지는 디폴트 메서드다(`AuthorizationManager.java` 내 `verify()` 구현이 `authorize()`를 호출).

- `AuthorizationFilter.doFilter()`(`:96-100`)는 `authorizationManager.authorize(this::getAuthentication, request)`를 호출하고, 결과가 `null`이 아니면서 `!result.isGranted()`이면 `AuthorizationDeniedException`을 던진다.
- 대표 구현체 `AuthorityAuthorizationManager`(152줄)는 필요한 권한(`GrantedAuthority`) 목록과 현재 `Authentication`의 권한을 비교하는 가장 단순한 형태다.

### 2.8 메서드 보안 — `AuthorizationAdvisorProxyFactory` / `AuthorizationManagerBeforeMethodInterceptor`

`@PreAuthorize`/`@PostAuthorize`는 필터가 아니라 **AOP 어드바이스**로 동작한다.

- `AuthorizationManagerBeforeMethodInterceptor`(`core/.../authorization/method/...`, 304줄)는 `Pointcut` + `AuthorizationManager<MethodInvocation>`을 결합한 `MethodInterceptor`다. 정적 팩토리 `preAuthorize()`가 `PreAuthorizeAuthorizationManager`(99줄, `@PreAuthorize` 표현식을 평가)를 기본으로 사용해 인스턴스를 만든다.
- `AuthorizationAdvisorProxyFactory`(633줄)가 이런 여러 `AuthorizationAdvisor`(`@PreAuthorize`/`@PostAuthorize`/`@PreFilter`/`@PostFilter`용 각각)를 하나로 모아 대상 빈에 대한 AOP 프록시를 만든다 — `AuthorizationFilter`가 HTTP 요청 경로의 인가를 담당한다면, 이쪽은 **메서드 호출 경로**의 인가를 동일한 `AuthorizationManager` 추상화로 통일한다.

### 2.9 `ExceptionTranslationFilter` (`web/.../access/ExceptionTranslationFilter.java`, 279줄)

필터 체인 하위에서 던져진 `AuthenticationException`/`AccessDeniedException`을 잡아 HTTP 응답으로 변환하는 **번역기**. `doFilter()`의 `catch (Exception ex)`(`:131`) 블록에서 `ThrowableAnalyzer`로 예외 원인 체인을 훑어 두 예외 타입 중 무엇이 섞여 있는지 찾고, `handleSpringSecurityException()`(`:172`)에서 타입에 따라 분기한다.

- `AuthenticationException`이면 → `AuthenticationEntryPoint` 호출(예: 로그인 페이지로 리다이렉트).
- `AccessDeniedException`이면 → 이미 인증되어 있다면 `AccessDeniedHandler` 호출(예: 403 응답), 익명 사용자라면 재인증을 유도.

### 2.10 (참고, `crypto` 모듈) `DelegatingPasswordEncoder` (`crypto/.../password/DelegatingPasswordEncoder.java`, 313줄)

`{id}인코딩된값` 형식으로 인코딩된 비밀번호 앞의 `{bcrypt}`, `{noop}`, `{pbkdf2}` 같은 접두사(`idForEncode`, 기본 접두사 `{`/`}`)를 보고 실제 위임할 `PasswordEncoder`를 조회 테이블(`Map<String, PasswordEncoder>`)에서 찾는다. `encode()`는 생성자에 지정된 `idForEncode`(기본값 `bcrypt`)의 인코더만 사용하지만, `matches()`는 저장된 값의 접두사를 보고 **어떤 알고리즘으로 인코딩된 비밀번호든** 검증할 수 있다.

---

## 3. 동작 원리

### 3.1 `HttpSecurity` 빌드 생명주기 (애플리케이션 기동 시)

```mermaid
sequenceDiagram
    autonumber
    participant Spring as ApplicationContext
    participant HS as HttpSecurity
    participant Cfg as SecurityConfigurer들\n(Csrf/FormLogin/Authz...)
    participant Reg as FilterOrderRegistration

    Spring->>HS: build() 호출 (@EnableWebSecurity 처리 중)
    HS->>HS: buildState = INITIALIZING
    HS->>Cfg: 각 configurer.init(this)
    HS->>HS: buildState = CONFIGURING
    HS->>Cfg: 각 configurer.configure(this)
    Cfg->>HS: addFilter(new XxxFilter(...))
    HS->>Reg: getOrder(filter.getClass())로 순서 조회
    HS->>HS: buildState = BUILDING
    HS->>HS: performBuild()\n→ filters를 OrderComparator로 정렬
    HS-->>Spring: DefaultSecurityFilterChain 반환 (buildState = BUILT)
    Spring->>Spring: FilterChainProxy에 SecurityFilterChain 빈으로 등록
```

**핵심 포인트**: `.formLogin()`, `.csrf()` 같은 DSL 메서드 하나하나가 실제로는 "이 기능을 담당하는 `SecurityConfigurer`를 등록하겠다"는 선언이고, 실제 `Filter` 객체 생성은 전부 `configure()` 단계에 몰려 있다. 이 2단계(`init`/`configure`) 분리 덕분에, 한 Configurer가 `init()`에서 세팅한 공유 상태를 다른 Configurer가 `configure()`에서 참조하는 것이 가능하다.

### 3.2 요청이 들어왔을 때 필터 체인 선택

```mermaid
flowchart TD
    Req["HTTP 요청 도착"] --> FCP["FilterChainProxy.doFilter()"]
    FCP --> Loop["filterChains 리스트를\n등록 순서대로 순회"]
    Loop --> Match{"chain.matches(request)?"}
    Match -->|"아니오, 다음 체인"| Loop
    Match -->|"예"| Selected["해당 체인의 getFilters() 반환"]
    Match -->|"끝까지 없음"| NoMatch["필터 없이 그대로 통과\n(원본 FilterChain.doFilter())"]
    Selected --> VFC["VirtualFilterChain으로 감싸\n순차 실행"]
```

여러 `SecurityFilterChain`을 등록했을 때(예: `/api/**`는 JWT 인증, 나머지는 폼 로그인) **먼저 등록된 체인이 우선**이므로, 좁은 범위의 `RequestMatcher`를 먼저, `anyRequest()` 같은 넓은 매처를 마지막에 등록해야 한다 — 순서를 반대로 하면 좁은 범위 체인이 영원히 선택되지 않는다.

### 3.3 폼 로그인 인증 흐름

```mermaid
sequenceDiagram
    autonumber
    participant App as 브라우저
    participant UPF as UsernamePasswordAuthenticationFilter
    participant AM as ProviderManager
    participant AP as AuthenticationProvider
    participant SCH as SecurityContextHolder
    participant SCR as SecurityContextRepository

    App->>UPF: POST /login (username, password)
    UPF->>UPF: attemptAuthentication()\n→ 미인증 UsernamePasswordAuthenticationToken 생성
    UPF->>AM: authenticate(token)
    loop 등록된 provider 순서대로
        AM->>AP: provider.supports(token.getClass())?
        AP-->>AM: true인 첫 provider가 authenticate() 수행
    end
    AP-->>AM: 인증된 Authentication (권한 포함)
    AM->>AM: eraseCredentialsAfterAuthentication\n→ 비밀번호 필드 null 처리
    AM-->>UPF: 인증된 Authentication
    UPF->>SCH: successfulAuthentication()\n→ setContext(authentication)
    UPF->>SCR: saveContext() (세션에 저장)
    UPF->>App: AuthenticationSuccessHandler 응답 (리다이렉트 등)
```

### 3.4 인가 실패 시 예외 번역 흐름

```mermaid
flowchart TD
    AuthzF["AuthorizationFilter.doFilter()"] --> Check{"authorizationManager.authorize()\n결과가 isGranted() == false?"}
    Check -->|예| Throw["AuthorizationDeniedException 발생"]
    Check -->|아니오| Pass["다음 필터로 진행"]
    Throw --> Catch["ExceptionTranslationFilter가\ncatch(Exception)에서 포착"]
    Catch --> Analyze["ThrowableAnalyzer로 원인 체인 분석"]
    Analyze --> TypeCheck{"AuthenticationException\n또는 AccessDeniedException?"}
    TypeCheck -->|AuthenticationException| EntryPoint["AuthenticationEntryPoint\n(예: 로그인 페이지로 리다이렉트)"]
    TypeCheck -->|AccessDeniedException, 인증됨| Denied["AccessDeniedHandler (예: 403)"]
    TypeCheck -->|AccessDeniedException, 익명| ReAuth["재인증 유도\n(로그인 페이지로)"]
```

### 3.5 메서드 보안 흐름 (`@PreAuthorize`)

```mermaid
sequenceDiagram
    autonumber
    participant Caller as 호출자
    participant Proxy as AOP 프록시\n(AuthorizationAdvisorProxyFactory가 생성)
    participant Interceptor as AuthorizationManagerBeforeMethodInterceptor
    participant PAM as PreAuthorizeAuthorizationManager
    participant Method as 실제 빈 메서드

    Caller->>Proxy: service.doSomething()
    Proxy->>Interceptor: invoke(MethodInvocation)
    Interceptor->>PAM: authorize(authentication, methodInvocation)
    PAM->>PAM: @PreAuthorize SpEL 표현식 평가
    alt 인가 거부
        PAM-->>Interceptor: isGranted() == false
        Interceptor->>Caller: AuthorizationDeniedException
    else 인가 허용
        Interceptor->>Method: proceed()
        Method-->>Caller: 정상 반환값
    end
```

HTTP 요청 경로(`AuthorizationFilter`)와 메서드 호출 경로(`AuthorizationManagerBeforeMethodInterceptor`)가 **동일한 `AuthorizationManager` 인터페이스**를 사용한다는 점이 6.x 이후 아키텍처의 핵심 통합 지점이다 — 예전에는 웹 인가(`AccessDecisionManager`)와 메서드 인가가 별도 클래스 계층이었다.

---

## 4. 설정값 / 튜닝 포인트

### 기본 필터 순서 (`FilterOrderRegistration`, 발췌)

전체 요청이 거치는 필터는 아래 순서로 고정된다(번호가 작을수록 먼저 실행).

| 순서 | 필터 | 역할 |
|---:|---|---|
| 1 | `DisableEncodeUrlFilter` | URL에 세션ID 인코딩(`;jsessionid=`) 비활성화 |
| ~ | `SecurityContextHolderFilter` | 요청 시작 시 `SecurityContext` 로드 |
| ~ | `HeaderWriterFilter` | 보안 관련 응답 헤더(HSTS 등) 추가 |
| ~ | `CorsFilter` → `CsrfFilter` | CORS 처리 후 CSRF 토큰 검증 |
| ~ | `LogoutFilter` | 로그아웃 URL 처리 |
| ~ | `UsernamePasswordAuthenticationFilter` | 폼 로그인 처리 |
| ~ | `BasicAuthenticationFilter` | HTTP Basic 인증 처리 |
| ~ | `AnonymousAuthenticationFilter` | 여기까지 인증 안 됐으면 익명 `Authentication` 부여 |
| ~ | `SessionManagementFilter` | 세션 고정 공격 방지, 동시 세션 제한 |
| ~ | `ExceptionTranslationFilter` | 인증/인가 예외를 HTTP 응답으로 변환 |
| 마지막 | `AuthorizationFilter` | 최종 인가 결정 |

`AnonymousAuthenticationFilter`가 `ExceptionTranslationFilter`/`AuthorizationFilter`보다 먼저 온다는 점이 중요하다 — **"인증되지 않음"이라는 상태 자체가 존재하지 않도록**, 아무 자격증명도 없으면 익명 `Authentication`(권한 `ROLE_ANONYMOUS`)으로 채워 넣은 뒤에야 인가 단계로 넘어간다.

### `ProviderManager` / `SecurityContextHolder`

| 설정 | 기본값 | 의미 |
|---|---|---|
| `ProviderManager.eraseCredentialsAfterAuthentication` | `true` | 인증 성공 후 자격증명(비밀번호) 필드를 메모리에서 제거 |
| `SecurityContextHolder` 전략 | `MODE_THREADLOCAL` | 요청 스레드 안에서만 인증 정보 유효. 시스템 프로퍼티로 `MODE_INHERITABLETHREADLOCAL`/`MODE_GLOBAL` 전환 가능 |
| `AuthorizationFilter.observeOncePerRequest` | `false` | `true`면 같은 요청 내 포워드/인클루드로 필터를 다시 타도 한 번만 인가 검사 |
| `AuthorizationFilter.filterErrorDispatch` / `filterAsyncDispatch` | 둘 다 `true` | 에러/비동기 디스패치에도 인가 필터를 적용할지 |

### `DelegatingPasswordEncoder`

| 설정 | 기본값 | 의미 |
|---|---|---|
| `idForEncode` | `bcrypt` (권장 팩토리 메서드 `PasswordEncoderFactories.createDelegatingPasswordEncoder()` 기준) | `encode()` 호출 시 사용할 알고리즘 ID |
| 접두사/접미사 | `{` / `}` | 저장된 해시 앞의 `{id}` 마커 구분자 |

---

## 5. 인상 깊은 구현 / 트레이드오프

- **필터 체인 선택은 "첫 매치"이지 "최적 매치"가 아니다**: `FilterChainProxy.getFilters()`는 등록 순서대로 순회하다 처음 매치되는 체인을 즉시 반환한다(`FilterChainProxy.java:245-257`). 더 구체적인 규칙과 더 일반적인 규칙 중 우선순위를 판단하는 로직이 전혀 없다 — 순서 자체가 곧 우선순위라는 단순한 규약을 택했다. 유연성보다 예측 가능성(개발자가 등록 순서만 보면 동작을 알 수 있음)을 우선한 설계다.
- **`init()`/`configure()` 2단계 분리로 Configurer 간 협업을 가능하게 함**: 왜 `HttpSecurity`는 `configure()` 한 번으로 끝내지 않고 `init()`을 먼저 전체 실행할까? 한 Configurer(예: 세션 관리)가 다른 Configurer(예: CSRF)의 설정 여부에 따라 동작을 바꿔야 할 때, `init()` 단계에서 서로의 존재를 등록/조회해두고 `configure()`에서 실제 필터를 만들면 순서 의존성 문제를 피할 수 있다.
- **HTTP 인가와 메서드 인가를 하나의 `AuthorizationManager` 인터페이스로 통합**: 과거(5.x 이전)에는 웹 요청 인가가 `AccessDecisionManager`+`AccessDecisionVoter`(여러 보터의 찬반 투표 방식), 메서드 보안은 별도의 유사하지만 다른 클래스 계층을 썼다. 6.x부터 `AuthorizationManager<T>`라는 제네릭 인터페이스 하나로 통일해, `T`가 `HttpServletRequest`든 `MethodInvocation`이든 동일한 방식(`authorize()` → `AuthorizationResult`)으로 다룰 수 있게 됐다. `verify()`가 `authorize()`의 디폴트 메서드로 구현되어 있는 것(`AuthorizationManager.java`)도 이 전환 과정에서 기존 "예외를 던지는" API와 새 "결과 객체를 반환하는" API를 공존시키기 위한 장치다.
- **비밀번호 해시에 알고리즘 식별자를 내장**: `DelegatingPasswordEncoder`가 저장된 해시 앞에 `{bcrypt}`, `{noop}` 같은 접두사를 강제함으로써, 운영 중인 서비스가 해시 알고리즘을 점진적으로 교체(예: MD5 → BCrypt)하면서도 기존 사용자 비밀번호를 재발급 없이 검증할 수 있게 한다. 다만 팩토리 기본 설정에 `{noop}`(평문 비교) 인코더까지 등록 테이블에 포함되어 있어, 실수로 `{noop}` 접두사가 붙은 해시를 저장하면 평문 비밀번호가 그대로 통과한다는 점은 이 설계가 감수한 트레이드오프다.
- **`AnonymousAuthenticationFilter`로 "미인증" 상태를 제거**: `SecurityContextHolder`에 `null`이 들어있는 상태를 그대로 두지 않고, 인가 단계 진입 전에 항상 `ROLE_ANONYMOUS` 권한의 `Authentication`으로 채워 넣는다. 덕분에 `AuthorizationManager` 구현체들은 "인증 여부"를 별도로 분기하지 않고 언제나 권한 비교 로직 하나로 통일해서 다룰 수 있다.

---

## 6. 참고

- 분석 대상 버전: `7.x` 개발 브랜치 (2026년 기준 main, shallow clone)
- 분석 범위: `core` + `web` + `config` 모듈 (필터 체인 / 인증 / 인가 / 메서드 보안). `oauth2`/`saml2`/`ldap`/`webauthn`/`cas`/`kerberos`/`rsocket`/`acl` 등 프로토콜별 확장 모듈은 별도 문서로 다룰 가치가 있을 만큼 크고 독립적이라 이번 분석에서 제외했다.
- 원본 코드: https://github.com/spring-projects/spring-security
