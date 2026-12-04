# Writing guide

Everything logbook writes follows this guide: briefing and debriefing pages, plan documents, the project docs (`docs/system/` unless AGENTS.md's document table names another place), issue and PR text and comments, and commit messages.

## The reader

Everything people read is written for someone who knows the trade's terms but would rather not see them, and who does not know this project, its history, or the tools around it. That covers the briefing and debriefing pages, issue and PR text and comments, chat messages (questions included), the brief and debrief blocks of the plan doc (the issue body, the approval message and the PR body come from them), and commit messages.

- Use as few terms as you can. Say what a thing does in plain words; when a term is needed, explain it in a short parenthesis the first time it appears: "변경을 합치면 브랜치(작업을 따로 쌓아 두는 갈래)를 지웁니다".
- Explain the project's internal names and the agent tools (Claude Code, logbook, hooks, Artifacts, plan mode, git worktrees) the same way, and keep shorthand invented along the way out.
- The text should read smoothly for them in one pass, without looking anything up.

Text that mostly agents read keeps a more technical reader: the project docs (`docs/system/` unless AGENTS.md's document table names another place) and the plan doc outside its brief and debrief blocks (`## 상세` with the track graph and the decision log). There the reader is someone with a computer-science bachelor's degree who knows programming, data structures, databases and ERDs, HTTP and APIs, and git, so common computer-science terms need no explanation.

Slack posts go further still and drop developer words altogether, by `templates/planner.md`.

## Rules

1. Lead with the conclusion, then give the reason. The first sentence of a section says what the reader should take away.
2. Say one thing per sentence. Write complete sentences with their particles and endings. Do not stack nouns, and do not end Korean sentences in nouns or clipped endings (~함, ~임, ~필요).
3. Explain a term that belongs to this project or to its tools the first time it appears, in a short parenthesis. In text people read, do the same for trade terms you cannot avoid; in text agents mostly read, common computer-science terms need no explanation.
4. Keep internal shorthand out of sentences: write "완료 조건 1", "코드보다 뒤처진 문서", "경로 패턴" rather than `AC-1`, `stale`, `glob`. A table may use a short label when its header explains it.
5. Keep commands, paths and identifiers exact and in code format, even in plain text, and let the sentence say in plain words what they do, so a developer still knows what is meant.
6. Use tables and lists to line items up, not to replace explanation. A bullet that states a fact is a full sentence.
7. Prefer plain, everyday words to jargon and to literal translations from English. Avoid physical verbs for abstract things (무너지다, 드러나다, 착지하다), phrases that announce what comes next (살펴보겠습니다, 분명히 하자면), feelings supplied for the reader (놀랍게도, 안타깝게도), emphasis that overstates (이것이 핵심입니다), and frequent em dashes.
8. Show with a picture whatever a picture can show, by `templates/diagram-kit.md`. Markdown files hold no HTML, so they read well in any markdown viewer: draw with `mermaid`, tables and lists; the briefing pages and the handbook renderer add the HTML. Do not force an ERD or a flowchart: an ERD holds database tables only, and a flowchart shows logic that matters to the reader. Briefings and debriefings always include the main logic flow and any database schema change. The ERD in the project docs (`docs/system/data-model.md`) covers every table in the database.
9. Explain the important points of a flow in detail, above all every call to an LLM or another AI model. Its picture names the model and gives the gist of the prompt: what goes in, what the model is asked to do, and what comes back. The text adds the setting that picks the model, where the prompt lives, how the answer is checked, and what happens when the call fails or returns something unusable.
10. Write in the project's language, Korean unless AGENTS.md says otherwise. Briefings and debriefings address the person who approves, in a polite report tone (~합니다, ~하겠습니다).
11. Describe a case by the situation that brings it about, with a concrete example, rather than by its name. This holds for questions, risks, edge cases and 판단 필요: not "결제 중 이탈 시 주문 상태를 어떻게 할까요?" but "결제 창에서 카드 번호를 넣다가 창을 닫으면 주문이 \"결제 대기\"로 남습니다. 예를 들어 회원이 다른 카드를 찾으러 갔다가 돌아오지 않는 경우입니다. 이 주문을 어떻게 할까요?". The example may be imagined: a situation that is easy to picture is enough, marked with 예를 들어 when it did not happen.
12. Before publishing, read the text once as its reader. Rewrite any sentence you had to read twice and any term they would have to look up.

## Examples

| Hard to read | Reads smoothly |
|---|---|
| AC-3 stale 0 확인 필요 | 완료 조건 3: 코드보다 뒤처진 문서가 없는지 `system-check.sh`로 확인합니다. |
| 비용 추정 토큰 함수 오류 시 재시도 | 비용을 추정하는 함수에서 오류가 나면 한 번 더 시도합니다. |
| sources glob 미매칭 시 warn | 문서 첫 줄에 적은 경로 패턴이 어떤 파일과도 맞지 않으면 경고합니다. |
| 플랜 모드에서 Artifact 게시 불가 | 플랜 모드(코드를 고치기 전에 계획만 세우는 읽기 전용 모드)에서는 Artifact(claude.ai에 올리는 비공개 웹 페이지)를 게시할 수 없습니다. |
| 결국 핵심은 원문 대조다 | 원문과 대조하면 틀린 인용이 걸립니다. |
| 동시 수정 충돌 위험 | 두 사람이 같은 글을 거의 동시에 고치면, 나중에 저장한 사람의 내용만 남을 수 있습니다. |
| PR 머지 후 브랜치 삭제 | 변경을 합치면(PR 머지) 브랜치(작업을 따로 쌓아 두는 갈래)를 지웁니다. |
