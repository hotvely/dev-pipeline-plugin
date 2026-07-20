# dev-pipeline (개발 중)

*다른 언어로 보기: [English](README.md) | 한국어*

요청 분석 → (규모에 따라) 설계 보고서 승인 → 팀 기반 코드 수정 → 검증 → 최종 보고까지
이어지는 개발 파이프라인을 하나의 플러그인으로 제어합니다. 특정 회사/프로젝트에 종속되지 않는
범용 플러그인으로 설계되어 있습니다.

> 아직 실전 검증이 진행 중인 프로젝트입니다. 이슈/제안은 언제든 환영합니다.

## 구성

| 경로 | 역할 |
|---|---|
| `skills/dev-pipeline` | 전체 오케스트레이션 — 요청 분류, 설계 보고서/승인 루프, 완료 보고 |
| `skills/team-pipeline` | Agent Teams 기반 실행 엔진 — 브랜치 안전 확인, 팀 관리, 코드 수정, 검증 |
| `skills/code-review` | 프로젝트 설정 기반 체크리스트 + git blame + confidence 스코어링 |
| `skills/db-inspect` | DB 엔진 자동 감지 + MCP/CLI 우선순위 접속, 읽기 전용 강제 |
| `commands/dev-pipeline-setup` | 프로젝트별 최초 설정 (스택, DB 엔진, MCP 확인, 체크리스트 모듈 on/off) |
| `.mcp.json` | PostgreSQL MCP 템플릿 (`${PROJECT_DB_URL}` 플레이스홀더, 자격증명 없음) |

---

## 1. 설치 방법

### 지금 (로컬 소스 상태)

머신 전체(모든 프로젝트)에서 쓰려면 **user 스코프**(기본값, `-s` 옵션 생략)로 설치합니다.

```bash
claude plugin marketplace add "/path/to/dev-pipeline-plugin"
claude plugin install dev-pipeline@dev-pipeline-marketplace
```

확인:
```bash
claude plugin list
claude plugin details dev-pipeline
```

### GitHub에 올린 뒤

저장소를 GitHub에 올린 뒤엔, 다른 사람은 아래 두 줄이면 끝입니다.

```bash
claude plugin marketplace add https://github.com/hotvely/dev-pipeline-plugin.git
claude plugin install dev-pipeline
```

#### 왜 항상 이 두 줄이 같이 필요한가요?

- **1번째 줄**: "이 GitHub 주소를 마켓플레이스로 등록해줘"라는 뜻입니다. 이 순간 실제로 저 GitHub
  저장소에 접속해서 어떤 플러그인이 있는지 읽어와, **내 컴퓨터에만** 그 정보를 저장합니다.
- **2번째 줄**: 방금 내 컴퓨터에 저장된 그 정보를 보고 `dev-pipeline`이라는 이름의 플러그인을
  실제로 내려받아 설치합니다.

`claude plugin install dev-pipeline`만 딱 떼서 실행하면, **1번째 줄을 먼저 실행한 적 없는
컴퓨터에서는 무조건 실패**합니다 (Claude Code가 전 세계 GitHub을 뒤져서 이름만으로 찾아주는
기능은 없습니다). 그래서 두 줄을 순서대로, 항상 같이 실행해야 합니다.

> `npx skills add`는 `skills/`만 인식하고 `commands/`·`.mcp.json`은 설치가 안 되므로 쓰지 않습니다.
> 반드시 Claude Code 자체 플러그인 마켓플레이스로 배포합니다.

---

## 2. 프로젝트별 설정 방법

설치는 1회, 프로젝트별 설정은 **그 프로젝트를 처음 쓸 때 한 번씩** 필요합니다.

1. 대상 프로젝트 디렉토리(예: `E:\project\my-project`)에서 Claude Code 세션을 열고 `/dev-pipeline-setup` 실행
   - 스택(Java/JSP/MyBatis 여부), DB 엔진 종류, 체크리스트 모듈 on/off를 물어봄
   - DB 엔진에 맞는 MCP가 이미 있는지 확인하고, 없으면 후보만 안내(자동 설치 안 함)
   - 결과를 그 프로젝트의 `.claude/dev-pipeline.config.json`에 저장 (커밋해도 안전 — 자격증명 없음)
2. **PostgreSQL + MCP로 붙이고 싶다면**, 그 프로젝트의 `.claude/settings.local.json`에 실제 접속
   문자열을 등록합니다 (`settings.local.json`은 기본적으로 git에 커밋되지 않음 — 여기에만 자격증명):
   ```json
   {
     "env": {
       "PROJECT_DB_URL": "postgresql://user:password@host:5432/dbname"
     }
   }
   ```
   MySQL/MSSQL/Oracle 프로젝트는 이 단계가 필요 없습니다 — `db-inspect`가 그 프로젝트의 설정 파일
   (properties/yml/.env 등, 프로젝트마다 다름)에서 직접 읽거나 CLI(mysql/sqlcmd/sqlplus)로
   자동 폴백하고, 그마저 못 찾으면 사용자에게 직접 물어봅니다.
3. 이 프로젝트만의 추가 규칙(alias 컨벤션 등)이 있다면 `dev-pipeline.config.json`이 아니라
   프로젝트의 `CLAUDE.md`에 적어두면 `code-review`가 자동으로 참고합니다.

---

## 3. 사용 방법

### 트리거 문구

| 이렇게 말하면 | 실행되는 것 |
|---|---|
| "OO 기능 구현해줘", "이 버그 고쳐줘", "OO 수정해줘" | `dev-pipeline` (요청 분류부터 시작) |
| "코드 리뷰해줘", "커밋 전 확인해줘" | `code-review` 단독 |
| "파이프라인 시작해", "팀으로 작업해줘" | `team-pipeline` 단독 (dev-pipeline 없이 바로 팀 구성) |
| 원인 파악, 코드 파악, 데이터 확인 등 (변경 의도 단어 없음) | 파이프라인 안 타고 그냥 바로 답함 |

`db-inspect`는 별도로 부르는 게 아니라 위 스킬들이 DB 확인이 필요할 때 내부적으로 사용합니다.

### 전체 흐름 (dev-pipeline 진입 시)

```
요청 접수
  │
  ▼
요청 분류 ── 조사성 요청 ──▶ 바로 답하고 종료 (팀 안 만듦)
  │
  ├─ 경량 (균일한 변경, 핵심로직/DB스키마 아님, 파일 수 무관) ──▶ "진행할까요?" 만 확인
  │
  └─ 본격 (비균일한 변경, 또는 핵심로직/DB스키마 해당) ──▶ 설계 보고서 작성
                                                  │
                                            승인 루프 (반려 3회↑면 요구사항 재확인)
                                                  │
                                                  ▼
                        ┌──────────────────────────────────────┐
                        │   team-pipeline (공통 실행 단계)        │
                        │  브랜치 보호 확인 → 팀 구성/재사용        │
                        │  → code-fixer → 리드 확인               │
                        │  → verifier(빌드/테스트 + code-review)  │
                        │  → 문제 있으면 사용자 승인 후에만 재작업   │
                        └──────────────────────────────────────┘
                                                  │
                                                  ▼
                        완료 보고 (필수 요약 + 본격 경로는 상세 내용)
```

### 언어 처리

별도 언어 설정 없이, **사용자가 쓰는 언어로 자동 응답**합니다 — 한국어로 물어보면 한국어로,
영어로 물어보면 영어로 답합니다. 트리거 키워드(예: "수정해줘"/"fix this")도 언어 무관하게
인식합니다.

### 안전장치 요약

- **브랜치 보호**: `main`/`master`/`dev`/`develop`에서는 코드 수정 자체를 막고 새 브랜치 생성을 안내
- **DB 읽기전용**: PostgreSQL MCP는 엔진 레벨(`BEGIN TRANSACTION READ ONLY`)에서 쓰기 차단, 다른 경로는 SELECT 전용 계정 필수
- **자동 설치 금지**: DB 클라이언트, `frontend-design` 같은 외부 스킬, MCP 서버 모두 감지 후 안내만 하고 절대 자동 설치하지 않음
- **승인 없는 자동 진행 금지**: 검증 중 문제 발견 시 항상 사용자 확인 후에만 재작업, 설계 반려 3회 누적 시 자동 재작성 중단
- **완료 후 항상 요약 보고**: 경량/본격 경로 관계없이 무엇을 바꿨는지 간단한 요약은 반드시 전달

---

## 설계 원칙

- **공용 vs 프로젝트 전용 분리**: 이 플러그인은 범용 체크리스트/엔진만 가지고, 프로젝트 고유
  컨벤션(alias 규칙 등)은 각 프로젝트의 `CLAUDE.md`에서 읽어와 반영한다.
- **서드파티 MCP는 강제하지 않음**: MySQL/MSSQL용 MCP는 Anthropic 공식이 없어서, 플러그인에
  특정 벤더를 미리 넣지 않고 `/dev-pipeline-setup`에서 감지·안내만 한다. 설치 여부는 프로젝트가 결정.
- **팀 토큰 비용은 구조적으로 확인 불가**: 이 harness에서는 이름을 가진 팀원의 토큰 사용량이
  본인에게도, 리드에게도 노출되지 않는다. `team-pipeline`은 자기 실행의 정확한 토큰/비용 수치를
  낼 수 없으니, 비용 판단·전달은 소요시간과 작업 규모 기준으로 한다. 실측 A/B 테스트로 확인됨.
