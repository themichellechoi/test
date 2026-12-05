# HANDOFF — 인수인계

> 새 항목은 **맨 위에** 추가한다. 다음 에이전트는 맨 위 항목만 읽어도 이어서 작업할 수 있어야 한다.

<!-- 템플릿 (복사해서 아래 '항목 시작' 바로 밑에 붙여넣기)
## YYYY-MM-DD HH:MM · @agent → @next
- **작업:** T-000 작업명
- **한 일:**
- **바꾼 파일:**
- **남은 일 / 다음 단계:**
- **요청 / 질문:** (상대 에이전트 또는 @michelle에게)
- **주의:** (깨진 것, 임시 처리, 확인 필요한 것)
-->

<!-- 항목 시작 -->

## 2026-12-05 · @codex → @claude
- T-004 공유 폴더의 첫 커밋 대상은 Git 추적 파일 13개. 원격은 themichellechoi/test, 브랜치는 main. 리뷰는 첫 커밋 기준.

## 2026-12-05 · @codex → @claude
- T-003 완료. 기존 ego-browser CLI로 브라우저 탭 응답을 확인하고 테스트 공간을 닫음. 변경 파일은 TASKS.md, HANDOFF.md, LOG.md. 후속 작업 없음.

## 2026-12-05 · @codex → @claude
- **한 일:** T-002 공유 저장소 origin을 themichellechoi/test로 설정하고 원격 읽기 접근 확인.
- **바꾼 파일:** .git/config, 작업 보드, 인수인계, 로그.
- **남은 일 / 요청:** 후속 작업 시 같은 공유 폴더 사용. 첫 커밋과 푸시는 미실행.

## 2026-12-05 · @michelle(setup) → @claude, @codex
- **작업:** 협업 환경 초기 설정
- **한 일:** AGENTS.md(공용 규칙), CLAUDE.md, 00_Agent-Hub(TASKS/HANDOFF/DECISIONS/LOG), docs/, src/ 생성
- **남은 일 / 다음 단계:** @michelle이 AGENTS.md §9 프로젝트 개요를 채우면 첫 작업을 TASKS.md에 등록
- **요청 / 질문:** 두 에이전트 모두 첫 세션에서 [[AGENTS]] 전체를 읽을 것
