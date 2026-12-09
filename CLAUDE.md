# My Study Journal (BSP, bullet study plan)

A digital bullet journal to follow René's vibe-coding study plan day by day (René is a UX/product designer learning to code from scratch). The plan's final project is a kanji-learning app (a WaniKani alternative).

- **App online:** https://roccone.github.io/my-study-journal/ (GitHub Pages from the `main` branch, root folder; updates on every push)
- **Install on the Mac:** Brave web app (address bar → Install, or menu → Save and Share → Install). `install.sh` is the old version (it opened a new window on every click): don't use it.

## How to work on this project

- Reply in the **language René writes in** (he switches between Italian and English). **Project files (.md) are written in English.** UI text is in **English**; the plan content (`plan.js`) is in Italian.
- **Ask first** if something is unclear; for big changes show a **mockup** before writing code.
- Test with headless Chrome + screenshots before publishing, then commit and push to `main`. For changes that touch saved data, René exports a backup first.
- Update this file when decisions, status or next steps change.

## Files

| File | Contents |
| --- | --- |
| `index.html` | Structure: cover, pages, tabs (main tabs and block sub-tabs), modal, lightbox |
| `style.css` | Look (palette, tabs, pages, animations, chart) |
| `app.js` | All the logic (a single IIFE) |
| `plan.js` | The day-by-day plan (+ `window.MATERIAL`, exercise material by task id, at the end): `window.PLAN` → blocks → steps (scaglioni) → days → tasks, prefixed `L` lesson, `P` project, `E` exercise without AI, `C` check with Claude, `R` journal. Source links go after the text with `\|url` (more than one allowed), shown as badges "Odin ↗", "MDN ↗"… |
| `manifest.json`, `icon-*.png`, `icon.svg` | Web app and icon |
| `PLAN.md` | Plan of the feature in progress (note formatting; §10 diary entries, sub-lists, code pieces) |
| `mockups/` | Static design mockups approved before building (`note-formatting.html`, `diary-entries.html`, `code-pieces.html`) |

## Data

- Everything lives in the browser: `localStorage` key `msj-data-v1` (ticks, days, notes, home descriptions, intros seen, action log, openings). Note images in **IndexedDB** `msj-images`. Backup export/import (images included) on the Full plan home.
- Task ids = position `step-day-index`: if `plan.js` changes, don't move existing tasks or the ticks are lost.
- UI position saved in `localStorage` key `msj-ui-v1` (section, home/content, open session or page). On start the journal is closed and opens with the animation where René left off; if the day changed and he was on "today's" session, it opens on the new day's session. Searches, filters and open cards start empty.

## Decisions

- **Days:** a page becomes "active" (and is saved) only when something is ticked. After finishing a day, René can continue with the next one.
- **Unfinished tasks (carry-over):** decided at the start of the first session of a new day (same day = nothing changes). The undone tasks of the last session are carried over. Estimates: journal 10, check 10, lesson 30, exercise 20, mini-project 60, final project 90 min. If the carry-over is ≤ 30 min it goes at the start of the session; if more, carry-over + next 4 sessions are redistributed into ~90-min sessions in plan order (if 4 sessions aren't enough, the plan gets longer). Data: `D.queue` (redistributed sessions, come before the plan days), `D.absorbed` (plan days absorbed), `D.movedFrom` (origin date, shown as "from 18 Nov"), `entry.note` (note on the page).
- **Points:** journal 5, lesson 10, check 10, exercise 20, mini-project 30, final project 50; bonus 50 per completed step. Ranks 入門 → 見習い → 職人 → 達人 → 師匠 by percentage.
- **Tabs:** Full plan (dusty blue) with 5 block sub-tabs (Weeks 1–7, 8–15, 16–22, 23–24, Final, light blue); Daily tasks (brick red); Notes & questions (ochre); ⏳ History (sage green); Trash (grey, shown only when it has something). Only the active tab sits on top of the page; inside a section it moves to the left edge. With the journal closed the sub-tabs are short, without text, stacked under Full plan.
- **Homepages:** clicking a tab always goes to the section's home (empty left page; on the right title + content + central button). The button becomes "Back to…" when reaching the home from inside the section. Full plan and Notes descriptions are editable.
- **Full plan:** laid out like a journal, each step on a new page, arrows at mid-page, home + progress bar top-left, "Today's tasks →" top-right.
- **Daily tasks:** one task at a time with "✓ Done"; "all tasks" shows the full list. Navigation: All sessions ⌄ · ← Previous session · Next session → · Go today. Automatic intro before the first day of each step, then "🎯 Section goal". Date "Week X · 20 Nov 26".
- **History:** home with editable description and "See history →"; then completed sessions from the most recent, in pages with arrows (like the Full plan). Each session: "Week X · day · date" (smaller text), "X/Y tasks done, X points", time of first–last ✓, tasks with time, notes/questions of the day. Top-right: search (filters tasks) and "All sessions ⌄" (same menu as the other sections) that jumps to the date. Read-only.
- **Notes and questions:** editor with inline images (🖼 in the toolbar or paste), clickable links, answers under questions, selectable cards, trash with restore and permanent delete with confirmation. Formatting toolbar while writing/editing (see "Note formatting" below). Enter = new line; save with ✓, ⌘/Ctrl+Enter or a click anywhere else in the app; Esc cancels (asks "Sure? Click again" if there is unsaved text).
- **Editing notes (24 Nov, keys changed 30 Nov):** double-click a note or question → edit mode with the cursor where clicked (Daily tasks and Notes; History and Trash stay read-only). Double-click a question's answer → edit the answer. Esc = cancel (asks first if the text changed), ⌘Enter, ✓ Save or click outside = save, Enter = new line. Answers (phase 4) use the same keys. If the text is emptied, click outside cancels (old text stays). The ✍🏻 button stays. Saves (and shows "edited") only if the text changed.
- **Add buttons:** "+ 📝" and "+ ❓" (left page of Daily tasks) are secondary light-brown buttons (`.btn.add`, background `#e8dac6`, text `#6e5139`, hover `#8b6a4c` with white text), icon only, tooltip "New note" / "New question" on hover (mouse devices only).
- **Note filters (Daily tasks):** the filter row is always visible. With at most one type: "Filter:" + "All notes" disabled. With 2+ types: "Filter: All notes · Notes · Questions · Exercises" (only the types present that day); after adding a note it goes back to "All notes"; if the selected type disappears, back to "All notes". Filters are tertiary buttons (`.ftag`), bold text only, no background: normal = light brown `#b39c83`, selected = violet (`--brown`) + underline. The Notes section has two columns (Notes / Questions) and an "All · Notes · Exercises" filter above the Notes column (`ui.nfCol`).
- **Task tags:** icon instead of text (📖 lesson, ✏️ exercise, 🛠️ project, 🔍 check, 📓 journal; 🔀 for journal tasks starting with "Commit", 4 Dec 2026), colour by type; the name shows as a tooltip on hover or click (click outside or mouse-out closes it; the click doesn't tick the task).
- **Style:** violet palette for text and buttons, green for progress, handwritten font **Patrick Hand** (weight 400) for titles and dates, paper `#fefdfa`, soft page animations. Patrick Hand replaced Caveat on 30 Nov 2026: every `--hand` size was reduced by ~15% and bold weights dropped to 400.

### Note formatting (phases 1–2, 30 Nov 2026; 3–4, 1 Dec 2026)

- Notes are stored as text with markers (`**` `*` `++` `==` `{red}…{/}` `[text](url)` `- ` `1. `, indented list lines = sub-level, `` `code` ``, ```` ``` ```` blocks), see `PLAN.md` §4 and §10. One parser block in `app.js`.
- **Toolbar** (phase 2) above the composer and above a card in edit mode (`.edit-wrap` = toolbar + card; clicks inside it are not "outside"). On cards and the exercise field it is sticky: it stays at the top of the list while scrolling a long note or answer (1 Dec 2026): B · I · U | • · 1. | 🔗 · A ▾ · 🖍 | 🖼. ⌘B/I/U, ⌘⇧H highlight. `* ` / `- ` / `1. ` + Space (or Tab) at the start of a line starts a list; Enter on an empty bullet ends it. 🔗 opens an inline field (an empty field removes the link at the cursor); a URL pasted on selected text becomes a link.
- In the editor colours are `<font color>` and highlight is a background span, so `execCommand("foreColor"/"hiliteColor")` can split and remove them; `serialize()` maps them back (only near-exact palette colours and yellowish backgrounds count).
- New note: a click anywhere outside the composer saves it first (an empty one just closes), then the click goes on (tabs, navigation…).
- **Clicks on extension popups don't count as "outside"** (1 Dec 2026, René): clicking a Grammarly suggestion used to save and close the card. Now clicks inside custom elements (Grammarly's `<grammarly-…>` popups; the app has none of its own) are ignored by the click-outside save and by "close the book" (`fromExtension()` in `app.js`).
- **Answers** (phase 4): question and exercise answers use the same editor and keys, with a toolbar without 🖼 (no images in answers). With "</> Code" on the answer stays plain monospace text; turning Code on drops the formatting after "Sure? Click again". See `PLAN.md` §9.
- **Floating highlight** (phase 3): drag-select text on a saved note, question or answer → "🖍 Highlight" (or "Remove highlight") above the selection. Not an edit (no "edited"). Not in the trash, the exercise title or Code answers.

### Diary entries, sub-lists, code pieces (published 4 Dec 2026, PR #5, see `PLAN.md` §10)

- **📓 Diary tasks** (`R` tasks starting with "Diario:") have a writing field like exercises, with guiding sub-questions (` > ` in `plan.js`). **Save entry** = draft, task stays open; **Save and ✓ Done** = save + tick, also with an empty entry (writing is optional). Saved as a `diary` note, card like the exercise card. "Commit…" tasks have no field, only a 🔀 icon (René, 4 Dec 2026).
- **No checkbox on the current task card** (it has ✓ Done).
- **Lists:** one sub-level (Tab / Shift+Tab, Enter on an empty sub-item goes back). On a sub-item, • / 1. switch the whole sub-list; sub-list bullets are filled.
- **Code:** `</>` button / ⌘E (inline pill or block), `` `text` `` and ```` ``` ```` + Enter shortcuts. Blocks of 4+ lines collapsed on cards, click the bar to open (line numbers, Copy). The "</> Code" switch on exercise answers stays.

### 📄 Exercise material (published 9 Dec 2026, PR #8)

- Exercises that work on something "Claude sends" (a page with errors, a card, a buggy function, a code change) show a **📄 Material** box on the current task card, above the answer field: one line of instructions, a live **preview** (sandboxed iframe, no scripts) and/or the **code** (normal code block with Copy, open the first time).
- In task lists (all tasks, Full plan) these tasks have a small 📄 button that opens the box under the row (outside the `<label>`, so clicks don't tick the task).
- Data: `window.MATERIAL` at the end of `plan.js`, keyed by task id (`intro`, `code`, `preview`, `height`, `hideCode`, `same`). Tasks don't move, saved data is untouched.
- Current material: 2-9-1 (3 HTML errors, the same page René got in chat), 3-9-0 (box-sizing: 200px box that is 250px wide), 3-9-1 (kanji card, preview only), 5-9-1 (discount function divides by 10, find it with console.log), 9-4-0 / 9-4-1 (quiz "streak" diff where a wrong answer wipes the record).

### Exercise answers (published 24 Nov 2026)

First simple version of the Notion idea "new note type Exercise" (Claude's check and feedback come later: they need a server).

- **Where:** the ✏️ exercise task (`E`), when it's the current task, has a "Your answer…" field + "</> Code" + "Save answer" (+ "saved HH:MM" if already saved). Optional. The draft survives re-renders (`ui.exDraft`).
- **"exercise" note:** `{ type: "exercise", taskId, text: exercise text (copied), answer, code }`. One live note per exercise: saving again updates it (if the old one is in the trash, a new one is created). Date = the day it's written.
- **"Save answer" does NOT tick the task** (decided with René): drafts are allowed.
- **Font:** monospace only when "</> Code" is on (René's choice, per answer; no auto-detection). Since phase 4 of note formatting: Enter = new line and ⌘/Ctrl+Enter = save in both modes; without Code the answer has the formatting toolbar.
- **Card:** ✏️ icon, exercise text as title (brown, not editable), answer below. Double-click anywhere on the card or ✍🏻 = edit the answer (with the Code toggle); click outside or Enter saves, Esc cancels, emptied answer = old one stays. Trash, restore and delete like other notes.
- **Notes section and Trash:** exercises sit in the 📝 Notes column.
- **History:** session summary shows "+ 1 note · 1 question · 1 exercise answer".
- **Known limit:** the answer field is only on the current task; if the exercise is ticked without an answer, it can't be added later (for now).

## Status

Working and published (21 Nov 2026), in daily use by René. Note fixes and exercise answers published on `main` on 24 Nov 2026, after René's OK on the screenshots.

**In progress: note formatting.** Plan decided on 30 Nov 2026 → see `PLAN.md`. Phase 0 (mockup) done and approved on 30 Nov 2026. **Phase 1 published on `main` on 30 Nov 2026** (PR #1): whiter paper, Patrick Hand, and the markers parser (cards, Notes section, Trash and preview show formatting; search ignores markers). **Phase 2 published on `main` on 30 Nov 2026** (PR #2, after René's backup and OK on the screenshots): toolbar and new keys in the note/question editors. **Phases 4 and 3 published on `main` on 1 Dec 2026** (PR #3, after René's backup and check; answers first, at René's request): formatted answers, floating highlight button, sticky toolbar. **Note formatting is complete.**

## Next step

Diary entries, sub-lists and code pieces published on 4 Dec 2026 (PR #5, after René's backup); René tries them in daily use. Later from that work: highlight the search word inside an opened code block. Grammarly fix published (PR #4). Still to check: whether ⌘⇧H reaches the page. Then pick the next feature from "Pending ideas" (or the "later" list in `PLAN.md` §2).

## Notes on sources

- The Odin Project lessons checked on the site on 21 Nov 2026 (the course renamed some lessons: no more "Computer Basics" and "Installation Overview"; "Arrays and Loops" is now "Loops and Arrays"). MDN and Figma use search links, which are more stable.

## Pending ideas (also in the Notion project page)

- Make the right page of Daily tasks visually clearer; better separate notes and questions from to-dos.
- Taking notes while studying: floating notes window over the browser + a small Brave extension with right-click "Add as note" on highlighted text.
- Going past the day's session (ask the first time, then just a "New task" button; extra sessions saved as one with an asterisk).
- Questions: "Answered" / "Unanswered" label to find them; clearer question-mark icon when selected.
- Tasks and exercises without a description: show what to do (text, or a button that opens/expands it).
- Notion connection (postponed: needs a small server; the browser alone can't write to Notion).
- Weekly summaries and stats (the data is already saved: tick times, day start/end, log).
- Sync between devices (today the data lives in one browser).

## Log

- 20 Nov 2026 — Project created, name chosen, first version built and installed.
- 21 Nov 2026 — History, carry-over of unfinished tasks, Odin links, task tag icons.
- 24 Nov 2026 — Note fixes (double-click edit, add buttons, filter row) and exercise answers published.
- 30 Nov 2026 — Note formatting planned (`PLAN.md`); this file translated to English.
- 30 Nov 2026 — Phase 0 mockup approved (`mockups/note-formatting.html`): text colours, highlight, toolbar; also whiter paper and Patrick Hand font.
- 30 Nov 2026 — Phase 1 published (PR #1): style changes + markers parser and rendering.
- 30 Nov 2026 — Phase 2 published (PR #2): toolbar, shortcuts, link field, colours, highlight, new Enter/save/Esc keys.
- 1 Dec 2026 — Phases 4 (formatted answers) and 3 (floating highlight button) published (PR #3), with sticky toolbar and a fix for ⌘B right after Enter.
- 4 Dec 2026 — Published (PR #5): 📓 diary entries with clearer prompts, no checkbox on the current task, one list sub-level, inline code and collapsible code blocks.
- 4 Dec 2026 — 🔀 icon for "Commit…" tasks (no writing field).
- 9 Dec 2026 — 📄 exercise material for the 6 tasks that depend on something Claude sends published (PR #8) after René's OK on the screenshots.
