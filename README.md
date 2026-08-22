# architecture

주요 오픈소스 프로젝트들의 아키텍처, 동작 원리, 핵심 코드를 분석하고 정리하는 레포입니다.

새 프로젝트를 정리할 때는 [`TEMPLATE.md`](TEMPLATE.md)를 복사해서 시작하세요. 내용이 짧으면 `{프로젝트명}/Architecture.md` 파일 하나로, 방대해지면 섹션 단위로 파일을 나눠 같은 폴더 안에 둡니다.

## 프로젝트 목록

| 프로젝트 | 카테고리 | 한 줄 요약 | 문서 |
|---|---|---|---|
| [HikariCP](https://github.com/brettwooldridge/HikariCP) | Connection Pool | 락-프리 자료구조와 바이트코드 생성으로 오버헤드를 최소화한 초경량 JDBC 커넥션 풀 | [Architecture.md](HikariCP/Architecture.md) |
| [Spring Data JPA](https://github.com/spring-projects/spring-data-jpa) | ORM / Repository | 리포지토리 인터페이스만 선언하면 프록시 조립으로 CRUD·동적 쿼리를 완성하는 JPA 추상화 계층 | [Architecture.md](spring-data-jpa/Architecture.md) |
| [Spring Data Redis](https://github.com/spring-projects/spring-data-redis) | Redis Client / Repository | Jedis/Lettuce를 단일 API로 추상화하고 트랜잭션·캐시·리포지토리 등 스프링 인프라에 Redis를 통합하는 계층 | [Architecture.md](spring-data-redis/Architecture.md) |
| [Spring Security](https://github.com/spring-projects/spring-security) | Security Framework | 서블릿 필터 체인 조립으로 인증·인가를 처리하는 프레임워크 (분석 범위: core/web/config — 필터체인/인증/인가) | [Architecture.md](spring-security/Architecture.md) |
