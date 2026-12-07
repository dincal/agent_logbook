# Writing guide

Everything logbook writes follows this guide: briefing and debriefing pages, plan documents, the project docs (`docs/system/` unless AGENTS.md's document table names another place), issue and PR text and comments, and commit messages.

## The reader

Everything people read is written for someone who works in software and knows the terms in common use, and who does not know this project, its history, or logbook. That covers the briefing and debriefing pages, issue and PR text and comments, chat messages (questions included), the brief and debrief blocks of the plan doc (the issue body, the approval message and the PR body come from them), commit messages, the changelog, the user manual and Slack posts. Text taken from the agent-read parts of the plan doc into the PR body is rewritten for this reader.

- Keep terms in common use as they are, untranslated and unexplained: UserAgent, 브랜치, PR, 머지, API, 캐시, 배포. When unsure whether a term is common, treat it as common.
- A rarer term (멱등성, 낙관적 락) stays a term too: explain it in a short parenthesis the first time it appears.
- Never replace a term with a word that means something else. When no plain word means exactly the same, keep the term: a browser's UserAgent is not its "연락처".
- Write the names of Claude Code and git features (hooks, Artifacts, plan mode, subagents, git worktrees) as they are. Explain the names that belong only to logbook (트랙, 묶음, 계획 문서, 독립 점검, 원래 checkout) or to the project the first time they appear, and keep shorthand invented along the way out.
- Plain words means sentences that read smoothly in one pass, not fewer terms: complete sentences, one point each, and cases shown by the situations that bring them about.

Text that mostly agents read keeps a more technical reader: the project docs (`docs/system/` unless AGENTS.md's document table names another place) and the plan doc outside its brief and debrief blocks (`## 상세` with the track graph and the decision log). There the reader is someone with a computer-science bachelor's degree who knows programming, data structures, databases and ERDs, HTTP and APIs, and git, so common computer-science terms need no explanation. Names that belong only to this project or to its tools, the agent tools included, are explained the first time they appear.

Slack posts are read by planners too, so they say what people can do and leave out how it is built, by `templates/planner.md`; their terms follow the rules above.

## Rules

1. Lead with the conclusion, then give the reason. The first sentence of a section says what the reader should take away.
2. Say one thing per sentence. Write complete sentences with their particles and endings. Do not stack nouns, and do not end Korean sentences in nouns or clipped endings (~함, ~임, ~필요).
3. Keep every term a term. Explain a name that belongs to this project or to logbook the first time it appears, in a short parenthesis. In text people read, give a rarer term the same parenthesis and leave common terms and tool names alone; in text agents mostly read, common computer-science terms need no explanation and tool names get the parenthesis once.
4. Keep shorthand invented along the way out of sentences, labels a tool or the work made up included: write "완료 조건 1", "묶음 1", "코드보다 뒤처진 문서" rather than `AC-1`, `W1`, or `stale` as `system-check`'s word for a doc behind the code. Terms of the trade are not shorthand: `glob`, `diff`, `CORS`, 머지 and 롤백 stay. A table may use a short label when its header explains it.
5. Keep commands, paths and identifiers exact and in code format, even in plain text, and let the sentence say in plain words what they do, so a developer still knows what is meant.
6. Use tables and lists to line items up, not to replace explanation. A bullet that states a fact is a full sentence.
7. Write Korean that reads like Korean, not like a literal translation from English. Avoid physical verbs for abstract things (무너지다, 드러나다, 착지하다), phrases that announce what comes next (살펴보겠습니다, 분명히 하자면), feelings supplied for the reader (놀랍게도, 안타깝게도), emphasis that overstates (이것이 핵심입니다), and frequent em dashes.
8. Show with a picture whatever a picture can show, by `templates/diagram-kit.md`. Markdown files hold no HTML, so they read well in any markdown viewer: draw with `mermaid`, tables and lists; the briefing pages and the handbook renderer add the HTML. Do not force an ERD or a flowchart: an ERD holds database tables only, and a flowchart shows logic that matters to the reader. Briefings and debriefings always include the main logic flow and any database schema change. The ERD in the project docs (`docs/system/data-model.md`) covers every table in the database.
9. Explain the important points of a flow in detail, above all every call to an LLM or another AI model. Its picture names the model and gives the gist of the prompt: what goes in, what the model is asked to do, and what comes back. The text adds the setting that picks the model, where the prompt lives, how the answer is checked, and what happens when the call fails or returns something unusable.
10. Write in the project's language, Korean unless AGENTS.md says otherwise. Briefings and debriefings address the person who approves, in a polite report tone (~합니다, ~하겠습니다).
11. Describe a case by the situation that brings it about, with a concrete example, rather than by its name. This holds for questions, risks, edge cases and 판단 필요: not "결제 중 이탈 시 주문 상태를 어떻게 할까요?" but "결제 창에서 카드 번호를 넣다가 창을 닫으면 주문이 \"결제 대기\"로 남습니다. 예를 들어 회원이 다른 카드를 찾으러 갔다가 돌아오지 않는 경우입니다. 이 주문을 어떻게 할까요?". The example may be imagined: a situation that is easy to picture is enough, marked with 예를 들어 when it did not happen.
12. Before publishing, read the text once as its reader. Rewrite any sentence you had to read twice, explain a project or logbook name left unexplained, and check that no term was swapped for a word that means something else. Do not add explanations to common terms.

## Examples

| Instead of | Write |
|---|---|
| AC-3 stale 0 확인 필요 | 완료 조건 3: 코드보다 뒤처진 문서가 없는지 `system-check.sh`로 확인합니다. |
| 비용 추정 토큰 함수 오류 시 재시도 | 비용을 추정하는 함수에서 오류가 나면 한 번 더 시도합니다. |
| sources glob 미매칭 시 warn | 문서 첫 줄의 `sources`에 적은 glob이 어떤 파일과도 맞지 않으면 경고합니다. |
| 플랜 모드에서 Artifact 게시 불가 | 플랜 모드에서는 Artifact를 게시할 수 없습니다. |
| 결국 핵심은 원문 대조다 | 원문과 대조하면 틀린 인용이 걸립니다. |
| 동시 수정 충돌 위험 | 두 사람이 같은 글을 거의 동시에 고치면, 나중에 저장한 사람의 내용만 남을 수 있습니다. |
| 변경을 합치면(PR 머지) 브랜치(작업을 따로 쌓아 두는 갈래)를 지웁니다. | PR을 머지하면 브랜치를 지웁니다. |
| 로그인할 때 브라우저 연락처를 저장합니다. | 로그인할 때 브라우저의 UserAgent를 저장합니다. |
| 결제 API는 멱등성을 지켜야 합니다. (덜 쓰는 용어를 풀지 않음) | 결제 API는 멱등성(같은 요청이 두 번 와도 결과가 한 번 보낸 것과 같은 성질)을 지켜야 합니다. |
| W1 merge 후 T3 착수 | 묶음 1(동시에 만들어 한 번에 머지하는 작업 단위)을 머지한 뒤 세 번째 트랙(나눠 맡긴 작업 하나)을 시작합니다. |
