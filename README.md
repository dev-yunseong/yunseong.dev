# yunseong.dev

![Java 21](https://img.shields.io/badge/Java%2021-BA5315?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-528321?style=flat-square&logo=springboot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 프로젝트 개요

**yunseong.dev**는 개발 기록과 프로젝트를 소개하는 개인 웹사이트입니다.<br>
방문자는 글을 읽다가 궁금한 내용을 AI 에이전트에게 물어볼 수 있습니다.<br>
작성자는 터미널에서 초안을 보내고 브라우저에서 변경 내용을 검토한 뒤 게시합니다.

### 핵심 특징

- **Markdown 게시** — CLI로 제출한 초안과 기존 글의 차이를 관리자 콘솔에서 검토합니다.
- **일별 브리핑** — 외부 에이전트가 작성한 브리핑을 날짜와 종류별로 모아 보여 줍니다.
- **프로젝트 보고서** — 관리자는 프로젝트별 상태와 최근 갱신 시각을 확인합니다.

[사이트 방문](https://yunseong.dev) · [배포 구조](#deployment) · [게시 과정](#markdown-초안부터-게시까지) · [로컬 실행](#로컬-실행) · [CLI 설치](#website-cli-설치) · [관리자 콘솔](#관리자-로그인-유지와-프로젝트-콘솔)

## 주요 기능과 공개 범위

| 사용자 | 주요 기능 | 공개 범위 |
| --- | --- | --- |
| 방문자 | 개발 글 열람, AI 에이전트에게 글 내용 질문, [일별 브리핑](#에이전트-브리핑) 조회 | 공개 글과 브리핑 화면 |
| 작성자 | [CLI로 초안 제출](#초안-제출과-승인), 제목 변경, 이미지 업로드 | 검토 중인 본문은 비공개, 업로드한 이미지는 공개 |
| 관리자 | 변경 내용 검토, 게시 승인, 프로젝트 보고서 확인 | 승인한 글은 공개, 보고서는 관리자만 열람 |

## 시스템 아키텍처

```mermaid
flowchart LR
    V[방문자] -->|공개 글 조회| S[Spring Boot]
    C[CLI] -->|Markdown 초안| S
    A[관리자 콘솔] -->|검토 및 승인| S
    S -->|메모와 초안| DB[(PostgreSQL)]
    S -->|이미지| F[S3 호환 저장소]
```

### 기술 스택

Java 21에서 Spring Boot와 Thymeleaf로 페이지를 렌더링합니다.<br>
데이터는 pgvector를 설치한 PostgreSQL과 S3 호환 저장소에 보관합니다.

<a id="deployment"></a>

## 배포 아키텍처

GitHub Actions가 테스트를 통과한 버전을 Docker 이미지로 게시합니다.<br>
Linux 홈서버에서는 Watchtower가 새 이미지를 감지해 애플리케이션 컨테이너를 교체하고, nginx가 방문자의 요청을 Spring Boot로 전달합니다.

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

| 단계 | 구현 | 확인할 내용 |
| --- | --- | --- |
| 검증 | [CI 워크플로](.github/workflows/ci.yml) | PR과 `main` 푸시에서 테스트를 실행합니다. 실패하면 테스트 보고서를 보관합니다. |
| 이미지 생성 | [Dockerfile](Dockerfile) | JDK 21로 빌드한 JAR을 JRE 21 기반 실행 이미지에 복사합니다. 비공개 패키지 인증 정보는 빌드 시크릿으로 전달합니다. |
| 로컬 개발 | [Compose 구성](compose.yaml) | PostgreSQL과 MinIO를 실행하고 `storage-init`이 버킷을 준비합니다. 애플리케이션은 호스트에서 실행합니다. |

### Docker 이미지 직접 빌드

아래 명령은 [GitHub 인증 정보](#1-github-인증-정보)를 환경 변수로 설정한 뒤 저장소 루트에서 실행합니다.<br>
CI에서는 테스트가 먼저 끝나므로 Dockerfile의 Gradle 빌드가 테스트를 생략합니다.

```sh
./gradlew test
docker build --secret id=GITHUB_USERNAME --secret id=GITHUB_TOKEN -t personal-website:local .
```

개발 환경에서 서버를 실행하려면 [로컬 실행](#로컬-실행) 절차를 따르세요.<br>
`docker compose ps -a`에서 버킷 초기화 작업인 `storage-init`이 종료 코드 0으로 끝났는지 확인할 수 있습니다.

<a id="markdown-초안부터-게시까지"></a>

## Markdown 초안부터 게시까지

1. [CLI로 Markdown 파일을 제출](#초안-제출과-승인)하면 서버가 비공개 검토 주소를 반환합니다.
2. 관리자 콘솔에서 초안을 미리 봅니다. 검토하는 동안 초안은 비공개로 유지됩니다.
3. 콘솔에서 승인하면 글이 공개됩니다. CLI 초안 토큰만으로는 게시할 수 없습니다.

| 데스크톱 | 모바일 |
| --- | --- |
| ![관리자 콘솔의 초안 미리보기](docs/screenshots/draft-preview-desktop.png) | ![휴대전화에서 본 초안](docs/screenshots/draft-preview-mobile.png) |

### 검토 중에 글이 바뀌는 문제

관리자가 초안을 읽는 동안 작성자가 다시 제출하거나 공개 글을 수정하면, 검토했던 내용과 실제로 게시될 내용이 달라질 수 있습니다.<br>
서버는 이때 승인 요청에 **HTTP 409**를 반환합니다.<br>
관리자는 변경 내용을 다시 확인한 뒤 승인합니다. 게시와 대기 초안 삭제는 한 트랜잭션에서 처리합니다.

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

요청이 들어올 때마다 방문 기록을 메모리 큐에 추가하고 5분마다 한 트랜잭션으로 저장합니다.<br>
큐를 복사한 다음 한꺼번에 비우면 두 작업 사이에 들어온 기록이 사라질 수 있습니다.<br>
`poll()`로 꺼낸 항목만 저장 목록에 추가해 이 문제를 피합니다.

```java
List<RequestStatistics> snapshot = new ArrayList<>();
RequestStatistics item;
while ((item = requestQueue.poll()) != null) {
    snapshot.add(item);
}

// Persist to database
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

측정한 값은 전체 기록을 저장하는 데 걸린 시간입니다. 서버가 재시작되면 메모리 큐에 남은 기록은 사라질 수 있습니다.

<a id="로컬-실행"></a>

## 로컬 실행

### 1. GitHub 인증 정보

Gradle이 비공개 GitHub Packages 저장소에서 의존성을 내려받으려면 사용자 이름과 `read:packages` 권한이 있는 토큰이 필요합니다.

```sh
export GITHUB_USERNAME=<your-github-username>
export GITHUB_TOKEN=<token with read:packages>
```

`GITHUB_TOKEN`만 설정하면 `Username must not be null!` 오류가 발생합니다.<br>
사용자 이름은 별도로 읽으며 기본값이 없습니다.

### 2. 애플리케이션 설정

```sh
cp .env.example .env
```

Spring AI는 빈을 생성할 때 `OPENAI_API_KEY`를 검사합니다.<br>
값이 비어 있으면 `openAiApi` 초기화에 실패합니다.<br>
`spring.main.lazy-initialization=true`를 설정해도 다음 단계인 `openAiEmbeddingModel`에서 실패합니다.

페이지를 살펴볼 때는 임시 문자열을 넣어도 됩니다. 이 경우 큐레이터를 호출하면 채팅 화면에 오류가 표시됩니다.<br>
큐레이터를 사용하려면 유효한 키를 입력하세요.

`TAVILY_API_KEY`와 GeoLite2 데이터베이스는 선택 사항입니다. GeoIP 파일이 없으면 위치 정보는 `null`로 남습니다.

### 3. 데이터베이스와 파일 저장소

```sh
docker compose up -d
```

Docker Compose가 pgvector를 포함한 PostgreSQL과 MinIO를 실행합니다.<br>
업로드한 이미지를 `S3_PUBLIC_URL`로 볼 수 있도록 버킷에 익명 읽기 권한을 부여합니다.<br>
두 서비스 모두 애플리케이션과 같은 `.env`를 읽어 `DATABASE_URL`과 `S3_*` 설정에 맞는 인증 정보를 사용합니다.

### 4. 서버 실행

```sh
./gradlew bootRun
```

처음 실행하면 Flyway가 `src/main/resources/db/migration`의 마이그레이션을 적용합니다.<br>
`http://localhost:8080`에 접속해 `APPLICATION_USER`와 `APPLICATION_PW`로 로그인하세요.

<details>
<summary>선택 설정 · GeoLite2 데이터베이스</summary>

### GeoLite2 데이터베이스

요청 통계는 MaxMind의 GeoLite2 City로 국가와 도시를 조회하고, GeoLite2 ASN으로 데이터센터에서 온 봇 요청인지 판단할 단서를 수집합니다.<br>
`ghcr.io`에 공개하는 이미지에는 두 파일을 포함하지 않습니다.<br>
GeoLite2 라이선스는 재배포를 금지하고 업데이트 후 30일 이내에 이전 사본을 삭제하도록 요구합니다.<br>
고정된 이미지 태그로는 이 조건을 충족하기 어렵습니다.

MaxMind 계정으로 두 파일을 내려받거나 `geoipupdate`로 최신 상태를 유지하세요. 파일이 있는 디렉터리를 컨테이너에 연결합니다.

```sh
docker run -v /maxmind:/app/geoip:ro ... ghcr.io/dev-yunseong/personal-website
```

기본 경로는 `/app/geoip/GeoLite2-City.mmdb`와 `/app/geoip/GeoLite2-ASN.mmdb`입니다.<br>
다른 경로를 쓰려면 `GEOIP_DATABASE_PATH`와 `GEOIP_ASN_DATABASE_PATH`를 설정하세요.<br>
파일이 없어도 서버는 실행됩니다. 위치 정보는 `null`로 남고 데이터센터 판별은 꺼집니다.<br>
시작 로그에서 조회한 경로를 확인할 수 있습니다.

</details>

<a id="website-cli-설치"></a>

## website CLI 설치

[공개 메모 조회](#공개-메모-조회-자동화) · [초안 조회](#메모-탐색과-초안-조회) · [초안 승인](#초안-제출과-승인) · [제목 변경과 이미지 업로드](#cli-초안-제목-변경과-이미지-업로드)

macOS, Linux, WSL 또는 Git Bash에서 `sh`와 `curl`로 설치합니다.

```sh
curl -fsSL https://yunseong.dev/cli/install.sh | sh
```

설치 프로그램이 `~/.local/bin/website`에 실행 파일을 저장합니다.<br>
업데이트할 때도 같은 명령을 실행하세요.<br>
`website` 명령을 찾을 수 없다면 현재 셸과 셸 시작 파일의 `PATH`에 설치 디렉터리를 추가하세요.

```sh
export PATH="$HOME/.local/bin:$PATH"
website memo tree
```

다른 디렉터리에 설치하거나 업데이트하려면 설치할 때 `WEBSITE_INSTALL_DIR`을 지정하고 해당 디렉터리를 `PATH`에 추가하세요.

```sh
curl -fsSL https://yunseong.dev/cli/install.sh | WEBSITE_INSTALL_DIR="$HOME/bin" sh
```

`https://yunseong.dev`에서 설치 프로그램(`/cli/install.sh`)과 실행 파일(`/cli/website`)을 제공합니다.<br>
로컬 개발에는 저장소의 `bin/website`를 사용할 수 있습니다.

설치 프로그램이 프로젝트 보고용 스킬과 예시를 `~/.local/bin/.website`에 저장하므로 저장소를 복제하지 않아도 `website skills install`을 실행할 수 있습니다.<br>
`WEBSITE_INSTALL_DIR`을 지정하면 해당 디렉터리 아래의 `.website`에 저장합니다.<br>
모든 파일을 내려받은 후에 기존 설치본을 교체합니다.

설치 과정에서는 `DRAFT_TOKEN`을 설정하지 않습니다.<br>
공개 메모는 인증 없이 읽을 수 있습니다. 초안은 [별도로 인증](#초안-제출과-승인)하세요.<br>
관리자 사이드바 하단의 **Installation**을 열면 `/admin/console/install`에서 설치 명령을 복사할 수 있습니다.

<a id="공개-메모-조회-자동화"></a>

## 공개 메모 조회 자동화

예약 작업에서 `bin/website`를 사용하면 HTML을 분석하지 않고 공개 메모를 읽을 수 있습니다.<br>
인증 없이 조회할 때는 웹사이트의 비로그인 방문자와 같은 공개 범위를 적용합니다.

```sh
export WEBSITE_URL=http://localhost:8080   # 기본값 https://yunseong.dev

bin/website memo list
bin/website memo list --updated-after 2026-08-15T10:00:00 --page 0 --limit 100
bin/website memo read 42
```

`memo list`는 API가 반환한 JSON을 그대로 출력합니다.

```json
{
  "items": [
    {"id": 42, "name": "/notes/example", "updatedAt": "2026-08-15T10:30:00"}
  ],
  "page": 0,
  "limit": 100,
  "hasNext": false
}
```

`--updated-after`는 지정한 시각보다 나중에 수정한 메모만 반환합니다(`updatedAt > value`). 시간대 오프셋이 없는 ISO 날짜와 시각을 서버의 현지 시각으로 해석합니다.<br>
페이지 번호는 0부터 시작하며 `limit`은 1~100입니다.<br>
수정 시각과 메모 ID 순으로 오름차순 정렬합니다.

조회 중 데이터가 바뀌면 페이지별 결과가 달라질 수 있습니다.<br>
마지막으로 확인한 시각보다 조금 앞서 다시 조회하고 메모 ID로 중복을 제거하세요.

`memo read`는 마지막 줄바꿈까지 저장된 Markdown 원문을 그대로 표준 출력에 씁니다.<br>
비공개 메모, 삭제된 메모, 존재하지 않는 ID는 모두 HTTP 404를 반환하며 CLI는 0이 아닌 종료 코드를 반환합니다.

공개 API 경로는 다음과 같습니다.

```text
GET /api/public/memos?updatedAfter=<yyyy-MM-ddTHH:mm:ss>&page=0&limit=100
GET /api/public/memos/<id>/content
```

목록 API는 메타데이터만 반환합니다. 본문 API의 응답 형식은 `text/markdown; charset=UTF-8`입니다.

## CLI로 메모 초안 관리하기

### 메모 탐색과 초안 조회

```sh
bin/website memo tree                 # 전체 공개 목록
bin/website memo tree notes           # 하위 항목 전체
bin/website memo list --category notes --limit 20  # 바로 아래 항목만

export DRAFT_TOKEN=...
bin/website memo tree notes           # 연결된 초안 포함
bin/website memo read 42 --draft      # 공개 메모 42의 초안
bin/website memo read notes/new-post --draft  # 초안만 있는 경로
```

`DRAFT_TOKEN`을 설정하면 `tree`와 `list`에 초안도 표시됩니다.<br>
토큰이 없으면 공개 메모만 표시됩니다. 토큰으로 다른 비공개 메모를 읽거나 글을 게시할 수는 없습니다.<br>
초안은 `private/draft` 대신 **게시할 경로**에 표시됩니다.

```text
/notes/
├── spring-guide [id=42] [draft]
└── new-post [draft only]
```

트리는 이름순으로 정렬합니다. 메모 ID를 `memo read`에 전달할 수 있습니다.<br>
하위 항목이 있는 메모는 카테고리 행에 ID와 초안 표시를 유지합니다.<br>
없는 경로나 비공개 경로를 조회하면 빈 트리가 나옵니다.<br>
경로 앞뒤의 슬래시는 생략할 수 있습니다.

카테고리 목록에는 바로 아래 항목만 표시합니다. 카테고리 자체의 메모와 더 깊은 하위 항목은 제외합니다.<br>
`--category`와 함께 `--page`, `--limit`, `--updated-after`를 사용할 수 있습니다.

초안이 포함된 목록의 JSON에는 `hasDraft`가 추가됩니다.<br>
초안만 있는 항목은 `id: null`이며 `name`은 게시할 경로입니다.<br>
`updatedAt`은 초안과 공개 글 중 최근 수정 시각입니다.<br>
`memo read <id>`는 항상 공개 본문을 읽습니다.<br>
`--draft`에는 토큰이 필요하며 초안이 없으면 404를 반환합니다.<br>
잘못된 토큰을 보내면 요청이 실패합니다.

공개 트리는 `GET /api/public/memos/tree?path=/notes`로 조회하며 UTF-8 텍스트를 반환합니다.<br>
다음 경로에는 `X-Draft-Token` 헤더가 필요합니다.

- `GET /api/agent/drafts/tree?path=/notes`
- `GET /api/agent/drafts/memos?category=/notes`
- `GET /api/agent/drafts/content?memoId=42` 또는 `?target=/notes/new-post`

### 초안 제출과 승인

서버에 `DRAFT_TOKEN`을 설정하고 CLI를 실행할 환경에도 같은 값을 지정하세요.<br>
토큰이 없으면 초안에 접근할 수 없습니다. 토큰으로 초안을 제출하거나 읽고, 제목을 바꾸고, 이미지를 올릴 수 있습니다.<br>
게시하려면 관리자 콘솔에 로그인해야 합니다.

```sh
export DRAFT_TOKEN=...
bin/website memo draft notes/my-post article.md
cat article.md | bin/website memo draft notes/my-post -
```

응답에는 비공개 초안 ID와 이름, 콘솔 검토 주소가 포함됩니다.<br>
초안 ID는 콘솔 검토용입니다. `memo read ... --draft`에는 게시할 경로나 공개 메모 ID를 사용하세요.<br>
경로 앞의 슬래시는 생략할 수 있습니다.<br>
PowerShell에서 Git Bash를 호출할 때는 경로 자동 변환을 피하려면 슬래시를 빼세요.

서버는 본문을 `/private/draft/notes/my-post`에 그대로 저장합니다.<br>
같은 경로로 다시 제출하면 대기 중인 초안을 교체합니다.<br>
대상은 공개 메모 경로여야 하며 본문은 공백을 포함해 최대 100,000자입니다.

**관리자 콘솔 → 메모 초안**에서 줄별 변경 내용을 검토하고 **승인하고 반영**을 누르세요.<br>
`PUT /admin/console/drafts/{id}/approval` 요청이 `/notes/my-post`를 생성하거나 교체합니다.<br>
기존 메모 ID와 링크는 유지합니다. 게시와 대기 초안 삭제는 한 트랜잭션에서 처리합니다.

검토 후 대상 글이나 초안이 바뀌면 409를 반환합니다.<br>
검토 화면을 새로 고친 뒤 다시 승인하세요. 승인된 초안은 대기 목록에서 사라집니다.<br>
문서가 매우 크면 메모리 사용량을 제한하기 위해 전체 삭제와 추가로 표시합니다.

`POST /api/agent/drafts`에 `target`과 `content`를 폼 데이터로 보내고 `X-Draft-Token` 헤더를 지정합니다.<br>
조회 명령과 마찬가지로 `WEBSITE_URL`로 서버를 지정하며 기본값은 `https://yunseong.dev`입니다.

### CLI 초안 제목 변경과 이미지 업로드

```sh
bin/website memo draft-rename notes/old framework/spring/new
bin/website memo draft-upload ./image.png
```



두 명령 모두 `DRAFT_TOKEN`이 필요합니다. `draft-rename`은 초안의 제목 경로만
변경하고 ID와 본문(본문의 `#` 제목 포함)을 유지합니다. 경로는 공개 대상 경로로
지정하며 `/private/draft`를 붙이지 않습니다. 공개 글은 변경하지 않습니다.
대상 경로에 공개 글 또는 다른 초안이 있으면 HTTP 409, 원본 초안이 없으면
404를 반환합니다. 같은 경로로 변경하면 기존 초안을 그대로 반환합니다.
변경 전 검토 화면의 승인은 충돌로 거부되므로 다시 검토해야 합니다.

`draft-upload`는 PNG, JPEG, GIF, WebP 확장자의 파일을 multipart로 전송하고
`url`과 `markdown`이 담긴 JSON을 출력합니다. 서버에서 실제 이미지 읽기 가능 여부를
검증하며, 지원 여부는 서버의 이미지 디코더에도 따릅니다. 기존 관리자 업로드와
동일한 S3 저장소와 리사이즈 정책(최대 변 길이 512px)을 사용합니다.
이미지 URL은 공개 URL이며 초안 승인 여부와 별개입니다. 이 명령은 초안 본문을
자동으로 수정하지 않습니다. 반환된 URL을 본문에 넣고 `memo draft`로 제출하세요.
같은 파일을 다시 업로드하면 새 객체가 생성됩니다.

API는 `POST /api/agent/drafts/rename` (`source`, `target` 폼 필드)과
`POST /api/agent/drafts/images` (`file` multipart 필드)이며 `X-Draft-Token`을
요구합니다. 이미지 외 파일과 빈 파일은 거부합니다. 토큰에는 공개 승인이나
일반 비공개 문서 수정 권한이 없습니다. 새 CLI 명령은 대응하는 서버 버전 배포 후
사용할 수 있습니다.

<a id="에이전트-브리핑"></a>

## 에이전트 브리핑

외부 에이전트가 생성하고 예약 발행한 브리핑을 사이트에 저장하고 `/briefing`에서 날짜별로 보여 줍니다.<br>
이 저장소에는 등록 API와 조회 화면, CLI가 있습니다.

브리핑은 `/private/briefing/<kind>/<yyyy-MM-dd>` 경로의 메모입니다.<br>
`news`, `jobs`처럼 원하는 종류를 경로에 넣어 처음 발행하면 별도 등록 없이 새 종류가 생깁니다.<br>
같은 종류와 날짜로 다시 발행하면 기존 내용을 교체하므로 cron 작업을 재시도해도 중복되지 않습니다.

원본 메모는 비공개여서 블로그 목록, 카테고리 트리, 검색, 사이트맵에 나타나지 않습니다.<br>
**브리핑을 보여 주는 `/briefing` 페이지는 공개됩니다.**

### 인증 설정

```sh
BRIEFING_TOKEN=<a long random string>
```

에이전트는 `X-Briefing-Token` 헤더로 토큰을 보냅니다.<br>
이 토큰으로 `/admin/**`에 접근할 수 없습니다. 토큰을 교체할 때는 `BRIEFING_TOKEN` 값만 바꾸면 됩니다.<br>
서버에 토큰을 설정하지 않으면 등록 API는 모든 요청에 401을 반환합니다.

서버의 토큰 설정 여부가 외부에 드러나지 않도록 토큰이 없거나 잘못된 경우 모두 `401 Missing or invalid X-Briefing-Token`을 반환합니다.<br>
예상치 못한 401이 발생하면 서버 시작 로그에서 `BRIEFING_TOKEN` 누락 경고를 확인하고 클라이언트의 `BRIEFING_URL`이 올바른 서버를 가리키는지 확인하세요.

### 브리핑 발행

`bin/briefing`은 내부에서 `curl`을 실행합니다.<br>
API가 일반 텍스트를 주고받으므로 Markdown 본문을 그대로 전송할 수 있습니다.<br>
본문의 첫 번째 `#` 제목이 브리핑 제목입니다.

```sh
export BRIEFING_TOKEN=...
export BRIEFING_URL=http://localhost:8080   # 기본값 https://yunseong.dev

printf '# 오늘의 뉴스\n\n본문\n' | bin/briefing publish news
bin/briefing publish jobs 2026-08-12 < body.md   # 날짜 지정, 기본값은 오늘
bin/briefing last news                           # 해당 종류의 최신 브리핑
bin/briefing show news 2026-08-12                # 지정한 날짜의 브리핑
bin/briefing kinds                               # 최근 발행한 종류
```

스크립트 없이 `curl`로 직접 요청할 수도 있습니다.

```sh
curl -X POST "$BRIEFING_URL/api/agent/briefings/news" \
  -H "X-Briefing-Token: $BRIEFING_TOKEN" \
  -H 'Content-Type: text/plain; charset=utf-8' \
  --data-binary @body.md

curl "$BRIEFING_URL/api/agent/briefings/news/2026-08-12" \
  -H "X-Briefing-Token: $BRIEFING_TOKEN"
```

<a id="관리자-로그인-유지와-프로젝트-콘솔"></a>

## 관리자 로그인 유지와 프로젝트 콘솔

`/admin`에서 로그인하거나 로그인 페이지에 직접 접속해 로그인하면 `/admin/console`로 이동합니다.<br>
비공개 페이지에서 로그인 요청을 받았다면 원래 페이지로 돌아갑니다.<br>
`/login`에서 로그인 유지를 선택하면 브라우저 세션과 Spring Security가 데이터베이스에 저장한 로그인 유지 토큰으로 30일간 로그인 상태를 유지합니다.<br>
별도의 JWT 발급과 갱신 절차는 없습니다.

로그아웃하면 다른 기기를 포함해 해당 사용자의 저장된 로그인 유지 토큰을 모두 폐기합니다.<br>
다른 기기에서 이미 열린 세션은 유지됩니다.<br>
쿠키에는 `HttpOnly`와 `SameSite=Lax`를 적용하며 HTTPS 요청에는 `Secure`도 적용합니다.<br>
운영 환경에서는 HTTPS 전달 설정을 유지하세요.

`APPLICATION_PW`를 바꿀 때는 `DELETE FROM persistent_logins`도 실행해 기존 로그인 유지 토큰을 폐기하세요.<br>
비밀번호 변경만으로는 토큰이 폐기되지 않습니다. 새 버전을 실행하기 전에 Flyway 마이그레이션 V6를 적용하세요.

### 프로젝트 보고서

관리자 메뉴에서 프로젝트, 사이트 운영, 대화 기록, 콘텐츠 관리로 이동할 수 있습니다.<br>
기존 통계는 `/admin/console/traffic`으로 옮겼습니다.<br>
`tab` 매개변수가 있는 이전 콘솔 주소에서도 통계를 표시합니다.<br>
프로젝트 보고서는 관리자만 볼 수 있으며, 등록된 프로젝트만 표시합니다.<br>
저장소를 자동으로 탐색하지 않습니다.

에이전트는 CLI로 최신 보고서와 위젯 구성을 전송합니다.

```sh
# BRIEFING_TOKEN은 서버 설정과 같아야 합니다. 개인 환경변수로 관리하세요.
WEBSITE_URL=https://yunseong.dev bin/website project report personal-website docs/examples/project-report.json
# 표준 입력도 지원합니다.
cat docs/examples/project-report.json | bin/website project report personal-website -
```

### 보고서 형식과 전송 권한

HTTP 요청 경로는 `PUT /api/agent/projects/{project-id}`이며 `Content-Type:
application/json`과 `X-Briefing-Token` 헤더가 필요합니다. 저장하면 204와
`Location` 헤더로 비공개 프로젝트 주소를 반환합니다. 기존 `BRIEFING_TOKEN`은
브리핑과 프로젝트 보고서 작성 권한을 모두 가집니다. 관리자 페이지 로그인
권한은 없습니다. 에이전트 호스트가 침해되면 해당 토큰을 교체하세요.

[보고서 예시](docs/examples/project-report.json)의 형식을 사용하세요.

- 프로젝트 식별자: 소문자, 숫자, 하이픈으로 1~64자. 첫 글자는 소문자 또는 숫자.
- 필수 필드: `name` 100자, `agent` 100자, `summary` 2000자, `status`,
  `staleAfterMinutes` 5~10080, `widgets` 0~12개. 배열 순서대로 위젯을 표시합니다.
- `status`: `RUNNING`, `BLOCKED`, `COMPLETED`, `IDLE`.
- `METRIC`: `title`, `value`. `TABLE`: `title`, `columns`, `rows`.
  `LINE`: `title`, `points`. 각 데이터 항목에는 `label`과 숫자 `value`가 필요합니다.
- 제목, 지표 값, 열 이름, 데이터 레이블은 각각 100자 이하입니다. 표는 1~8열,
  최대 100행이며 각 셀은 비어 있지 않은 500자 이하 문자열입니다. 그래프는
  1~100개 데이터 항목이며 유한한 숫자와 최대 절댓값 1e12를 허용합니다.
- 보고서 전체 크기는 64 KiB 이하입니다.

같은 식별자로 전송하면 이전 보고서를 교체하므로 프로젝트별 보고 담당 에이전트를
하나로 정하세요. 서버 수신 시각을 한국 표준시로 표시하며 `staleAfterMinutes`가
지나면 에이전트가 보고한 상태와 별도로 갱신 지연을 표시합니다. 그래프 이력은
에이전트가 보고서에 포함합니다. 보고서 보관, 임의 HTML/JavaScript 실행,
에이전트 주기적 조회, 지시 전달 기능은 이번 범위에 포함하지 않습니다.

### 프로젝트 보고 스킬 설치

`bin/website skills install`은 `website-project-report` 스킬을 현재 작업
디렉터리의 `.agents/skills`에 설치합니다. 다른 위치를 지정하려면 경로를
인자로 전달하세요. 예를 들어 `bin/website skills install .claude/skills`는
`.claude/skills/website-project-report`에 설치합니다. 설치한 뒤에는 해당
스킬의 `SKILL.md` 지침에 따라 `scripts/website`를 호출할 수 있습니다.
다른 프로젝트에서는 설치된 `scripts/website`의 절대 경로로 실행하세요.
기존 설치 경로가 있으면 다시 설치하지 않으며, 기존 파일을 덮어쓰지 않습니다.
설치 명령은 네트워크 요청을 하지 않고 전역 설정도 변경하지 않습니다.
설치 단계에는 인증 토큰이 필요하지 않으며 `.env`나 인증 정보도 복사하지 않습니다.

다른 프로젝트에 처음 설치할 때에는 그 프로젝트에서 원본 명령의 절대 경로로
실행하세요.

```sh
cd /path/to/your-project
/path/to/personal-website/bin/website skills install
```

설치한 뒤 에이전트에게 `website-project-report` 스킬을 사용해 프로젝트 상태를
보고하도록 요청할 수 있습니다. 전송할 때에는 `BRIEFING_TOKEN`이 필요합니다.

## 테스트 전략

| 검증 범위 | 테스트 코드 |
| --- | --- |
| 승인 전 비공개 유지, 재제출 후 이전 승인 거부, 기존 글 ID 보존 | [MemoDraftServiceTest](src/test/java/dev/yunseong/website/blog/service/MemoDraftServiceTest.java) |
| 메모와 디렉터리의 공개 범위 | [ContentVisibilityAspectTest](src/test/java/dev/yunseong/website/blog/aspect/ContentVisibilityAspectTest.java) |
| 브리핑 등록과 조회 | [BriefingIntegrationTest](src/test/java/dev/yunseong/website/briefing/BriefingIntegrationTest.java) |

```sh
./gradlew test
```

테스트는 메모리에서 동작하는 H2를 사용하므로 별도 인프라가 필요 없습니다.<br>
빌드 의존성을 내려받으려면 로컬 실행 1단계의 GitHub Packages 인증 정보가 필요합니다.
