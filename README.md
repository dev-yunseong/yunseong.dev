# yunseong.dev

![Java 21](https://img.shields.io/badge/Java%2021-BA5315?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-528321?style=flat-square&logo=springboot&logoColor=white)
![Spring MVC](https://img.shields.io/badge/Spring%20MVC-327446?style=flat-square&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-528321?style=flat-square&logo=springsecurity&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)

![Spring AI](https://img.shields.io/badge/Spring%20AI-528321?style=flat-square&logo=spring&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-17695B?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-222222?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-528321?style=flat-square&logo=spring&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

![S3 API](https://img.shields.io/badge/S3%20API-3F772C?style=flat-square)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-24784A?style=flat-square&logo=junit5&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-24292F?style=flat-square&logo=github&logoColor=white)
![Watchtower](https://img.shields.io/badge/Watchtower-284E68?style=flat-square)

## 프로젝트 개요

**yunseong.dev** — 개발 기록과 프로젝트를 소개하는 개인 웹사이트

- **방문자** — 개발 글과 [일별 브리핑](docs/usage.md#에이전트-브리핑) 열람, 글에서 궁금한 점을 AI 에이전트에게 질문
- **웹 작성** — 관리자 계정으로 로그인해 [글 작성·수정 후 바로 게시](src/main/java/dev/yunseong/website/blog/controller/AdminMemoController.java)
- **CLI** — [Markdown 초안 제출](docs/usage.md#초안-제출과-승인), 제목 변경, 이미지 업로드
- **관리자 콘솔** — 초안 검토, 프로젝트 보고서 조회

[사이트 방문](https://yunseong.dev) · [배포 구조](#deployment) · [초안 검토](#markdown-초안부터-게시까지) · [로컬 실행](docs/usage.md#로컬-실행) · [CLI 설치](docs/usage.md#website-cli-설치) · [관리자 콘솔](docs/usage.md#관리자-로그인-유지와-프로젝트-콘솔)

## 시스템 아키텍처

![방문자와 관리자 웹, CLI가 Spring Boot 서버에 연결됩니다. 서버는 OpenAI API로 답변을 생성하고 PostgreSQL과 pgvector로 글을 저장·검색하며 S3 호환 저장소에 이미지를 저장합니다.](docs/system-architecture.svg)

<a id="deployment"></a>

## 배포 아키텍처

![main 푸시 후 GitHub Actions가 테스트를 통과한 Docker 이미지를 GHCR에 게시하면 Watchtower가 홈서버의 컨테이너를 교체합니다. 방문자 요청은 NGINX를 거쳐 Spring Boot로 전달됩니다.](docs/deployment-architecture.svg)

[CI 워크플로](.github/workflows/ci.yml) · [Dockerfile](Dockerfile) · [로컬 Compose 설정](compose.yaml) · [이미지 빌드](docs/usage.md#docker-이미지-직접-빌드)

### 데이터 관리

- **스키마 변경** — 서버 기동 시 [Flyway 마이그레이션](src/main/resources/db/migration) 적용
- **백업** — cron 작업으로 PostgreSQL 정기 백업
- **공개 범위** — [목록·상세 조회와 검색](src/test/java/dev/yunseong/website/blog/service/MemoServiceTest.java#L144-L201)에서 비공개 글 제외

<a id="markdown-초안부터-게시까지"></a>

## CLI 초안 검토와 게시

- **초안 제출** — CLI로 제출하면 서버가 비공개 검토 주소 발급
- **게시** — 관리자 콘솔에서 기존 글과 초안 비교 후 승인
- **첨부 이미지** — 초안 승인 전에도 업로드 즉시 공개

| 데스크톱 | 모바일 |
| --- | --- |
| ![관리자 콘솔의 초안 미리보기](docs/screenshots/draft-preview-desktop.png) | ![휴대전화에서 본 초안](docs/screenshots/draft-preview-mobile.png) |

## 주요 API와 접근 권한

| 요청 | 용도 | 접근 권한 |
| --- | --- | --- |
| `GET /api/public/memos` | 공개 글 목록과 수정 시각 조회 | 누구나 |
| `POST /api/agent/drafts` | 초안 제출 및 교체 | `X-Draft-Token` |
| `PUT /admin/console/drafts/{id}/approval` | 검토한 초안 게시 | 관리자 |
| `PUT /api/agent/projects/{project-id}` | 프로젝트 보고서 갱신 | `X-Briefing-Token` |

## 방문 통계 수집과 저장

- **요청 처리** — 공개 페이지의 요청 경로, 응답 상태와 소요 시간, 봇 판정 결과를 [메모리 큐에 기록](src/main/java/dev/yunseong/website/manage/service/RequestStatisticsService.java#L53-L69)
- **DB 저장** — 5분마다 메모리 큐에서 `poll()`로 꺼낸 기록을 한 트랜잭션으로 저장
- **통계 조회** — [방문자와 세션 집계](src/main/java/dev/yunseong/website/manage/service/VisitorSessionService.java) 시 조회 기간과 봇 포함 여부를 적용

```java
List<RequestStatistics> snapshot = new ArrayList<>();
RequestStatistics item;
while ((item = requestQueue.poll()) != null) {
    snapshot.add(item);
}

requestStatisticsRepository.saveAll(snapshot);
```

[통계 큐 처리 · RequestStatisticsService.java L98–105](https://github.com/dev-yunseong/yunseong.dev/blob/cbb79021befc7d0a60416a21e0b52940e2d702db/src/main/java/dev/yunseong/website/manage/service/RequestStatisticsService.java#L98-L105)

- **측정 조건** — PostgreSQL 16.15에서 방문 기록 2,000건을 건별 `INSERT`로 저장. 방식별 5회 실행

| 저장 방식 | 트랜잭션 수 | 전체 저장 시간 중앙값 |
| --- | ---: | ---: |
| 한 건씩 저장 | 2,000 | 4.517초 |
| 한 트랜잭션으로 저장 | 1 | 1.072초 |

[측정 조건과 결과](https://yunseong.dev/public/blog/project/this-website/request-log-buffering) · [통계 서비스 테스트](src/test/java/dev/yunseong/website/manage/service/RequestStatisticsServiceTest.java)

- **제약** — DB 저장 전 서버를 재시작하면 메모리 큐에 남은 기록 유실

## 테스트 전략

| 검증 범위 | 테스트 코드 |
| --- | --- |
| 승인 전 비공개 유지, 재제출 후 이전 승인 거부, 기존 글 ID 보존 | [MemoDraftServiceTest](src/test/java/dev/yunseong/website/blog/service/MemoDraftServiceTest.java) |
| 메모와 디렉터리의 공개 범위 | [ContentVisibilityAspectTest](src/test/java/dev/yunseong/website/blog/aspect/ContentVisibilityAspectTest.java) |
| 브리핑 등록과 조회 | [BriefingIntegrationTest](src/test/java/dev/yunseong/website/briefing/BriefingIntegrationTest.java) |

```sh
./gradlew test
```

- **테스트 DB** — H2
- **의존성 다운로드** — [GitHub Packages 인증](docs/usage.md#1-github-인증-정보) 필요
