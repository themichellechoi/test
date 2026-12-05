# AGENTS.md — 공용 작업 규칙 (Claude Code · Codex 공통)

이 폴더는 Obsidian 볼트이자 하나의 프로젝트 저장소다. **Claude Code와 Codex가 같은 파일을 번갈아 / 동시에 다룬다.**
이 문서가 두 에이전트의 단일 기준(single source of truth)이다. Codex는 이 파일을, Claude Code는 `CLAUDE.md`를 통해 이 파일을 읽는다.

## 0. 에이전트 이름
- Claude Code → `@claude`
- Codex → `@codex`
- 사람(Michelle) → `@michelle` — 최종 결정권자

## 1. 세션 시작 시 (반드시 순서대로)
1. 이 파일을 읽는다.
2. `00_Agent-Hub/HANDOFF.md`의 **맨 위 항목**을 읽는다 (직전 에이전트가 남긴 상태).
3. `00_Agent-Hub/TASKS.md`에서 내 작업 / 할 일을 확인한다.
4. git을 쓰고 있다면 `git status`, `git log --oneline -5`로 상대가 바꾼 내용을 확인한다.

## 2. 작업 점유(claim) 규칙 — 충돌 방지 핵심
- 작업을 시작하기 **전에** `TASKS.md`에서 해당 작업을 `🔄 진행중`으로 바꾸고 담당자(`@claude`/`@codex`)와 **수정할 파일/폴더**를 적는다.
- 다른 에이전트가 `🔄 진행중`으로 점유한 파일은 **수정하지 않는다.** 꼭 필요하면 `HANDOFF.md`에 요청을 남기고 멈춘다.
- 한 번에 하나의 작업만 점유한다. 끝나면 `✅ 완료` 또는 `👀 리뷰대기`로 바꾼다.
- `TASKS.md`, `HANDOFF.md`, `LOG.md`는 공용 파일이다. 내용을 지우거나 통째로 다시 쓰지 말고 **해당 줄만 수정하거나 추가**한다.

## 3. 세션 종료 시 (반드시)
1. `TASKS.md` 상태 갱신.
2. `HANDOFF.md` **맨 위에** 새 항목 추가 (템플릿은 파일 안에 있음): 한 일 / 바꾼 파일 / 남은 일 / 상대에게 요청.
3. `LOG.md` 맨 아래에 한 줄 추가: `- YYYY-MM-DD HH:MM @agent — 요약`
4. 중요한 설계 결정을 내렸으면 `DECISIONS.md`에 기록.

## 4. 역할 분담 (기본값 — @michelle이 바꿀 수 있음)
| 영역 | 기본 담당 | 상대의 역할 |
|---|---|---|
| 기획 · 설계 · 문서(`docs/`) | @claude | 리뷰 |
| 구현 · 테스트(`src/`) | @codex | 리뷰 |
| 버그 수정 · 리팩터 | 먼저 점유한 쪽 | 리뷰 |

- **교차 리뷰:** 한쪽이 만든 결과물은 다른 쪽이 리뷰한다. 리뷰 의견은 `HANDOFF.md`에 `[리뷰]` 항목으로 남기고, 직접 고치기보다 제안을 우선한다(사소한 오타 제외).
- 의견이 갈리면 각자 근거를 `DECISIONS.md`에 적고 `@michelle`에게 결정을 넘긴다.

## 5. 폴더 구조
```
SharedProject/
├─ AGENTS.md            # 이 문서 (공용 규칙)
├─ CLAUDE.md            # Claude Code 진입점 → AGENTS.md 불러옴
├─ README.md            # 사람용 사용법
├─ 00_Agent-Hub/        # 에이전트 협업 허브
│  ├─ TASKS.md          # 작업 보드 (점유/상태)
│  ├─ HANDOFF.md        # 인수인계 (최신이 맨 위)
│  ├─ DECISIONS.md      # 설계 결정 기록
│  └─ LOG.md            # 작업 로그 (append-only)
├─ docs/                # 기획 · 스펙 · 노트
└─ src/                 # 코드
```

## 6. 금지 / 주의
- `.obsidian/` 폴더는 절대 수정하지 않는다 (사람의 Obsidian 설정).
- 파일 삭제 · 대량 이름 변경 · 폴더 구조 변경은 `@michelle` 확인 후에만.
- 비밀값(API 키, 토큰, 비밀번호)을 파일에 쓰지 않는다. `.env`에 두고 `.gitignore`로 제외.
- 상대 에이전트의 작업 결과를 이유 없이 되돌리지 않는다.

## 7. git 규칙 (git 사용 시)
- 커밋 메시지 앞에 작성자 표시: `[claude] ...` / `[codex] ...`
- 작은 단위로 자주 커밋. 상대가 `🔄 진행중`인 파일은 커밋에 포함하지 않는다.
- 작업 전 `git status`로 커밋 안 된 상대 변경이 있는지 확인하고, 있으면 건드리지 않는다.

## 8. 문서 작성 규칙 (Obsidian 호환)
- 마크다운. 문서 간 연결은 `[[파일명]]` 위키링크 사용 가능.
- 새 문서는 상단에 frontmatter:
  ```
  ---
  created: YYYY-MM-DD
  author: claude | codex | michelle
  status: draft | review | final
  ---
  ```
- 기본 언어는 한국어. 코드 · 식별자 · 커밋 메시지 본문은 영어도 가능.

## 9. 프로젝트 개요
<!-- @michelle: 프로젝트 목표, 기술 스택, 실행/테스트 방법을 여기에 적어 주세요. 두 에이전트 모두 이 섹션을 기준으로 삼습니다. -->
- 목표: (미정)
- 기술 스택: (미정)
- 실행 방법: (미정)
- 테스트 방법: (미정)
