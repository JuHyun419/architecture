# architecture

주요 오픈소스 프로젝트들의 아키텍처, 동작 원리, 핵심 코드를 분석하고 정리하는 레포입니다.

새 프로젝트를 정리할 때는 [`TEMPLATE.md`](TEMPLATE.md)를 복사해서 시작하세요. 내용이 짧으면 `{프로젝트명}/Architecture.md` 파일 하나로, 방대해지면 섹션 단위로 파일을 나눠 같은 폴더 안에 둡니다.

## 프로젝트 목록

| 프로젝트 | 카테고리 | 한 줄 요약 | 문서 |
|---|---|---|---|
| [HikariCP](https://github.com/brettwooldridge/HikariCP) | Connection Pool | 락-프리 자료구조와 바이트코드 생성으로 오버헤드를 최소화한 초경량 JDBC 커넥션 풀 | [Architecture.md](HikariCP/Architecture.md) |
