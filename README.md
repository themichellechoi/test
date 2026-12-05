# SharedProject

Claude Code와 Codex가 함께 작업하는 Obsidian 볼트입니다.

## 실행하기
터미널에서 이 폴더로 이동한 뒤 각각 실행합니다.
```bash
cd ~/SharedProject   # 실제 경로로
claude               # Claude Code — CLAUDE.md → AGENTS.md 자동 로드
codex                # Codex — AGENTS.md 자동 로드
```

## 일하는 흐름
1. `00_Agent-Hub/TASKS.md`에 작업을 등록하고 담당(@claude / @codex)을 정합니다.
2. 에이전트에게 "TASKS의 T-00X 해줘"라고 지시합니다.
3. 끝나면 에이전트가 `HANDOFF.md` 맨 위에 인수인계를 남깁니다.
4. 다른 에이전트에게 "HANDOFF 보고 이어서 해줘" 또는 "T-00X 리뷰해줘"라고 넘깁니다.

## 첫 지시 예시
- Claude Code: `AGENTS.md 읽고 docs/에 T-002 기획서 초안 써줘. 끝나면 HANDOFF 남겨줘.`
- Codex: `HANDOFF 맨 위 항목 읽고 docs/ 기획서대로 src/에 구현해줘.`

## 규칙 바꾸기
공용 규칙은 `AGENTS.md` 하나만 고치면 두 에이전트에 모두 반영됩니다.
