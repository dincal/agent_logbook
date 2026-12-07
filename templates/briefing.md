# Briefing pages

How `/brief` and `/debrief` show a plan and its result to the person who approves it. The text goes to the chat and to the issue or PR body; the page explains the change with pictures.

## What goes where

| Place | What it holds |
|---|---|
| Chat, when asking for approval or a merge | One sentence of summary, your own calls that change behavior or cost, the risks and 판단 필요, the number of acceptance criteria, the page link, then the question |
| Issue body (`/brief`) or PR body (`/debrief`) | The text briefing in markdown: summary, what changes, 주요 결정, risks, acceptance criteria, links. Other developers read it there, since they cannot open a private page |
| Plan doc | The full record that `/build` and `/debrief` read |
| The page | Pictures that let the approver grasp the change without reading the text: a deck of slides for a briefing, one long page for a debriefing |

## Design each page for its issue

There is no template for what a page shows. Read the change and pick the pictures that explain it best: a before-and-after of a flow, the work laid out on a timeline, a decision tree for a new rule, a state diagram, an ERD of the changed tables, the approved screen mockups, a small mock of a command's output. Two issues rarely need the same page.

- Write the words by `templates/writing.md` for its people reader: smooth sentences, common terms kept as they are, and a case shown by the situation that brings it about.
- Keep text short: a headline that states its point, labels and short captions. Paragraphs belong in the chat and the issue body.
- A static picture is the default. Use buttons, toggles or motion only when the content cannot be shown without them; a page full of controls or animation reads as decoration.
- Draw with HTML, CSS or inline SVG built from the page's own color tokens, or with mermaid where it fits. Show a model call with its model, effort and the gist of its prompt (what goes in, what it is asked, what comes back), as `templates/diagram-kit.md` says.
- Every briefing page has the conclusion and the request, what changes, the main logic flow, the decisions split into the user's and yours, the risks and 판단 필요, and the acceptance criteria. Add the database change when the schema changes and the mockups when screens change.
- Show your own calls that change behavior or cost as pictures as large as the user's decisions; gather only the trivial ones into a short list.
- When screens change, put the approved mockup in the page: show the saved artboards themselves, not only a link to the canvas.

## The briefing page is a deck of slides

The briefing page (`/brief`) is a stack of slides that the reader scrolls down through. Only the frame is fixed; what each slide shows is still designed for the issue.

- Each slide is a wide sheet, about 16:9 at full width (1280 by 720 pixels), stacked one under another with a gap. It may grow taller when its picture needs the room, and on a narrow screen it drops the ratio and fits its content.
- One message per slide: a headline sentence that states the point, then one picture that shows it. A slide with nothing to draw holds the headline and a short list; do not draw a picture only to fill it. A case on a risk or 판단 필요 slide is shown in its picture, with the example as a one-line caption.
- Number each slide (3 / 9). Add no buttons, arrows or keys to move between slides; scrolling is the way through.
- Keep the deck to about 12 slides. Twelve slides of 720 pixels fill about 9000; the rest is room for slides that grow taller. The Slack copy is one full-height image, and `scripts/snapshot.py` cuts it at 16000 pixels, so a deck past that loses its last slides (the acceptance criteria and 판단 필요).
- Order: the conclusion and the request first, then what changes, the main flow, the decisions, the risks and 판단 필요, and the acceptance criteria last. A topic that needs two slides gets two.

## The debriefing page stays one page

A debriefing page (`/debrief`) is one long page, not slides. It shows the result against the plan: what was built, what changed from the plan and why, the evidence per criterion, the review rounds and the tracks.

## Build and publish

- On Claude Code, follow the artifact-design guidance (load the `artifact-design` skill), write the page to `<main>/.logbook/briefs/<issue>-brief.html` or `<issue>-debrief.html`, and publish it as an Artifact without runtime capabilities. Where publishing is unavailable (`claude -p`, no claude.ai login, other harnesses), write the same file as a complete HTML document with a doctype and a UTF-8 charset, open it in the browser, and use its path as the link. The Artifact viewer draws mermaid by itself; a local file loads mermaid from a pinned CDN version, or draws its pictures without it.
- Look at the page once before publishing when the session offers a way, fix what the look shows, then publish.
- Write in the project's language by `templates/writing.md`.
- The issue's Slack thread gets the page as a PNG and a standalone HTML file, under a plain-language text for planners, as `templates/slack.md` and `templates/planner.md` say.
- A briefing page records what was approved. Republish it to the same URL only before approval; after approval, changes to the plan appear on the debriefing page under 계획과 달라진 점.
