# msa5-kujimoa-docs

## 팀 공용 스킬

이 저장소를 Claude Code 또는 Codex에서 열고 요청을 입력한다.

| 작업 | Claude Code | Codex |
| --- | --- | --- |
| 리뷰 파일로 질문과 답변 주고받기 | `/review-qa` | `$review-qa` |
| 변경 사항 커밋 | `/git-commit` | `$git-commit` |
| 현재 작업 브랜치에서 PR 생성 | `/git-pr` | `$git-pr` |

## 리뷰 파일로 질의응답하기

“이 작업에서 결정할 사항을 리뷰 파일로 정리해 줘”라고 요청한다. 첫 파일은 작업 중인 저장소의 `reviews/{git.name}/review-001.md`에 생성된다. `{git.name}`은 `git config --get user.name`으로 확인한 이름이다.

각 질문의 **답변** 아래에 내용을 적고 채팅에 파일 경로와 함께 “답변했어”라고 알린다. 답변을 반영한 결과와 확인 내역은 같은 파일 맨 아래에 기록된다. 리뷰 파일도 해당 작업과 함께 커밋해 Git으로 팀에 공유한다.

다른 저장소에서도 쓰려면 사용하는 도구의 스킬 폴더를 같은 상대 경로에 복사한다. 각 스킬에 절차와 양식이 모두 들어 있다. [Claude Code](.claude/skills/review-qa/SKILL.md) · [Codex](.agents/skills/review-qa/SKILL.md)

## Git 작업

커밋만 요청하면 로컬에 커밋한다. PR 생성 요청에는 작업 브랜치의 원격 push가 포함된다. PR 대상은 요청에 지정한 브랜치를 우선하고, 별도 지정이 없으면 원격 통합 브랜치 또는 기본 브랜치를 확인한다.
