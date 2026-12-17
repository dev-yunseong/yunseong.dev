# yunseong.dev

![Java 21](https://img.shields.io/badge/Java%2021-BA5315?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-528321?style=flat-square&logo=springboot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 프로젝트 개요

**yunseong.dev**는 개발 기록과 프로젝트를 소개하는 개인 웹사이트입니다.

- **방문자** — 개발 글과 [일별 브리핑](docs/usage.md#에이전트-브리핑) 열람, 글에서 궁금한 점을 AI 에이전트에게 질문
- **작성자**
  - **웹** — 관리자 계정으로 로그인해 [글 작성·수정 후 바로 게시](src/main/java/dev/yunseong/website/blog/controller/AdminMemoController.java)
  - **CLI** — [Markdown 초안 제출](docs/usage.md#초안-제출과-승인), 제목 변경, 이미지 업로드
- **관리자 콘솔** — 초안 검토와 게시 승인, 프로젝트 보고서 조회

[사이트 방문](https://yunseong.dev) · [배포 구조](#deployment) · [초안 검토](#markdown-초안부터-게시까지) · [로컬 실행](docs/usage.md#로컬-실행) · [CLI 설치](docs/usage.md#website-cli-설치) · [관리자 콘솔](docs/usage.md#관리자-로그인-유지와-프로젝트-콘솔)

## 시스템 아키텍처

```mermaid
flowchart LR
    V[방문자] -->|공개 글 조회| S[Spring Boot]
    C[CLI] -->|Markdown 초안| S
    A[관리자 웹 화면] -->|직접 게시 또는 초안 승인| S
    S -->|메모와 초안| DB[(PostgreSQL)]
    S -->|이미지| F[S3 호환 저장소]
```

<a id="deployment"></a>

## 배포 아키텍처

```mermaid
flowchart TB
    subgraph CI["GitHub Actions"]
        PR["Pull request"] --> T["Gradle 테스트"]
        Main["main 푸시"] --> T
        T -->|main 푸시에서 통과| B["Docker 이미지 빌드"]
    end
    B -->|커밋 SHA 및 latest| G["GitHub Container Registry"]
    subgraph Host["Linux 홈서버"]
        W["Watchtower"] -->|컨테이너 교체| S["Spring Boot · 8080"]
        N["nginx"] -->|HTTP 요청 전달| S
    end
    G -. 새 이미지 .-> W
    U["방문자"] -->|HTTPS| N
    S --> DB[("PostgreSQL · pgvector")]
    S --> F["S3 호환 이미지 저장소"]
```

[CI 워크플로](.github/workflows/ci.yml) · [Dockerfile](Dockerfile) · [로컬 Compose 설정](compose.yaml) · [이미지 빌드](docs/usage.md#docker-이미지-직접-빌드)

<a id="markdown-초안부터-게시까지"></a>

## CLI 초안 검토와 게시

CLI로 초안을 제출하면 비공개 검토 주소가 발급됩니다.<br>
관리자는 콘솔에서 기존 글과 초안을 비교한 뒤 게시합니다.<br>
초안은 승인 전까지 비공개이며, 첨부 이미지는 업로드 즉시 공개됩니다.

| 데스크톱 | 모바일 |
| --- | --- |
| ![관리자 콘솔의 초안 미리보기](docs/screenshots/draft-preview-desktop.png) | ![휴대전화에서 본 초안](docs/screenshots/draft-preview-mobile.png) |

### 검토한 버전만 게시

검토 중에 초안이나 원문이 바뀌면 서버는 승인 요청에 **HTTP 409**를 반환합니다.<br>
승인 시 글 게시와 초안 삭제를 한 트랜잭션으로 처리합니다.

```java
Memo draft = requireDraft(repository.findByIdForUpdate(id).orElseThrow(MemoNotFoundException::new));
String target = targetOf(draft);
Memo current = repository.findByNameForUpdate(target).orElse(null);
if (!Objects.equals(reviewedRevision, revision(draft, current))) {
    throw new ResponseStatusException(HttpStatus.CONFLICT, "초안 또는 원문이 변경되었습니다. 다시 검토하세요.");
}
```

[승인 직전 초안과 공개 글 비교 · MemoDraftService.java L69–74](https://github.com/dev-yunseong/yunseong.dev/blob/cbb79021befc7d0a60416a21e0b52940e2d702db/src/main/java/dev/yunseong/website/blog/service/MemoDraftService.java#L69-L74)

## 주요 API와 접근 권한

| 요청 | 용도 | 접근 권한 |
| --- | --- | --- |
| `GET /api/public/memos` | 공개 글 목록과 수정 시각 조회 | 누구나 |
| `POST /api/agent/drafts` | 초안 제출 및 교체 | `X-Draft-Token` |
| `PUT /admin/console/drafts/{id}/approval` | 검토한 초안 게시 | 관리자 |
| `PUT /api/agent/projects/{project-id}` | 프로젝트 보고서 갱신 | `X-Briefing-Token` |

## 방문 통계 수집과 저장

방문 기록은 메모리 큐에 모아 5분마다 한 트랜잭션으로 저장합니다.<br>
저장 도중 들어온 기록이 삭제되지 않도록 `poll()`로 꺼낸 항목만 저장합니다.

```java
List<RequestStatistics> snapshot = new ArrayList<>();
RequestStatistics item;
while ((item = requestQueue.poll()) != null) {
    snapshot.add(item);
}

requestStatisticsRepository.saveAll(snapshot);
```

[통계 큐 처리 · RequestStatisticsService.java L98–105](https://github.com/dev-yunseong/yunseong.dev/blob/cbb79021befc7d0a60416a21e0b52940e2d702db/src/main/java/dev/yunseong/website/manage/service/RequestStatisticsService.java#L98-L105)

**저장 방식 비교** — PostgreSQL 16.15에서 방문 기록 2,000건을 방식별로 5회 저장했습니다.<br>
두 방식 모두 INSERT는 2,000회 실행했습니다.

| 저장 방식 | 트랜잭션 수 | 전체 저장 시간 중앙값 |
| --- | ---: | ---: |
| 한 건씩 저장 | 2,000 | 4.517초 |
| 한 트랜잭션으로 저장 | 1 | 1.072초 |

[측정 조건과 결과](https://yunseong.dev/public/blog/project/this-website/request-log-buffering) · [통계 서비스 테스트](src/test/java/dev/yunseong/website/manage/service/RequestStatisticsServiceTest.java)

저장 전 서버를 재시작하면 큐에 남은 기록은 사라집니다.

## 테스트 전략

| 검증 범위 | 테스트 코드 |
| --- | --- |
| 승인 전 비공개 유지, 재제출 후 이전 승인 거부, 기존 글 ID 보존 | [MemoDraftServiceTest](src/test/java/dev/yunseong/website/blog/service/MemoDraftServiceTest.java) |
| 메모와 디렉터리의 공개 범위 | [ContentVisibilityAspectTest](src/test/java/dev/yunseong/website/blog/aspect/ContentVisibilityAspectTest.java) |
| 브리핑 등록과 조회 | [BriefingIntegrationTest](src/test/java/dev/yunseong/website/briefing/BriefingIntegrationTest.java) |

```sh
./gradlew test
```

테스트 DB는 H2입니다. 의존성을 내려받으려면 [GitHub Packages 인증](docs/usage.md#1-github-인증-정보)이 필요합니다.
