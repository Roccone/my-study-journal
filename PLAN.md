# PLAN — Note formatting

Feature plan for My Study Journal. Decided with René on 30 Nov 2026. Read `CLAUDE.md` first for how the app works.

## 1. Goal and scope

**Goal:** let René format what he writes while studying (notes, questions, answers) and highlight key points, like in a paper journal.

**In scope:** notes, questions, answers to questions, exercise answers (only when "</> Code" is off). Both while writing a new item and while editing a saved one.

**Out of scope:** plan tasks (`plan.js`), History and Trash (read-only: they *show* formatting but can't change it), the homepage descriptions.

## 2. MVP and "later" list

### MVP

| Feature | How |
| --- | --- |
| **Bold**, *italic*, underline | Toolbar buttons + ⌘B / ⌘I / ⌘U |
| Bullet list | Toolbar button, or type `* ` / `- ` + Space (or Tab) at the start of a line |
| Numbered list | Toolbar button, or type `1. ` + Space at the start of a line |
| Link | Toolbar 🔗 button opens a small inline field for the URL (no browser `prompt()`); **or** select text and paste a URL → the text becomes a link. Plain URLs stay clickable as today |
| Text colour | Toolbar "A" button → 5 swatches + "Default" (removes colour). Palette below |
| Highlight | Toolbar 🖍 button (+ ⌘⇧H) while editing; **and** on saved cards: select text → a small floating "🖍 Highlight" button appears above the selection → click = highlighted and saved. Selecting highlighted text shows "Remove highlight" |

**Colour palette (text)** — final, approved in the phase 0 mockup (30 Nov 2026). Based on the app's tab colours, darkened only as much as needed to stay readable on the page (`#fefdfa`) and on white cards:

| Colour | Marker | Hex | Contrast on page / white card |
| --- | --- | --- | --- |
| Brick red | `{red}` | `#c94448` | 4.7 / 4.8 |
| Ochre (golden) | `{ochre}` | `#987804` | 4.1 / 4.2 |
| Sage green | `{green}` | `#507e41` | 4.7 / 4.8 |
| Dusty blue | `{blue}` | `#4275af` | 4.7 / 4.8 |
| Wisteria (glicine) | `{purple}` | `#9559b8` | 4.7 / 4.8 |

- Ochre is deliberately a bit under 4.5:1: René wanted it lighter and more golden. Fine for coloured words and short passages.
- Wisteria replaces the terracotta of the first plan. It is lighter and pinker than the app's UI violet (`#6d5a96`), so coloured text doesn't look like app text.
- An earlier, darker round was rejected: the colours looked too much alike.

**Highlight colour:** `#f8eba0`, soft pastel yellow like a Stabilo Boss *Pastel* (milky, not neon). Clearly different from ochre text.

**Toolbar:** sits above the card (outside it), visible only while writing or editing. Also shown when writing a new note/question. White bar, rounded, small shadow; active formats show in violet (`--brown-soft` background). Order: B · I · U | • list · 1. list | 🔗 · A ▾ · 🖍 | 🖼. The 🖼 image button moves from the header row into the toolbar (header keeps only Cancel / ✓ Done). The line under "A" shows the colour at the cursor; the line under 🖍 shows the highlight colour. Colour menu = 5 round swatches + "Default"; link field = small inline field under the toolbar (Enter adds, Esc closes).

**Floating highlight button** (saved cards): dark violet pill (`--violet-dark`) with a small arrow, centred above the drag-selection: "🖍 Highlight", or "Remove highlight" when the selection is already highlighted.

**Mockup:** `mockups/note-formatting.html` (open it in the browser; sections ① and ④ are live).

### App-wide style changes (decided in phase 0)

- **Page colour:** paper `--paper` goes from `#fbf8f1` to a whiter `#fefdfa` (all pages, cover back, modals). Check that `--paper-2`, the dot grid and white cards still look right next to it.
- **Handwriting font:** Patrick Hand (Google Fonts, one weight only) replaces Caveat for `--hand` (titles, dates, cover hint, empty states). Its letters look bigger than Caveat's at the same size: reduce the sizes (about 15–20%) and use weight 400 instead of 700.
- Body font stays **Nunito**.

### Later (not now)

- ~~Indented / nested lists (Tab inside a list)~~ done: one sub-level, see §10
- Keep formatting when pasting from a web page (MVP keeps stripping it, except URL-on-selection → link)
- Auto-save drafts (unsaved text survives closing the browser; a new note could reopen the last unsaved text)
- Headings, strikethrough, checkbox lists
- Other highlight colours
- Formatting in plan tasks and homepage descriptions
- Bigger answer field for exercises (also in Notion "Da migliorare"; can be folded into phase 4 if small)

## 3. Decisions on behaviour

- **Enter = new line** (or new bullet inside a list) in every editor. Enter on an empty bullet ends the list. This replaces today's "Enter saves, Shift+Enter new line".
- **Saving:** "Save" button, ⌘/Ctrl+Enter, or **clicking anywhere else in the app** (tabs and navigation included: save first, then move). An empty new note just closes. A wrong card can be deleted later (trash).
- **Esc:** cancels. If there is text, it asks first, using the existing "Sure? Click again" pattern.
- **Editing a saved card** keeps today's rules (Esc cancels, click outside saves, emptied text = old text stays), now with Enter = new line.
- **Hints under the editors** must be updated to the new keys.
- **Highlight on saved cards** works in Daily tasks and the Notes section, on drag-selection. Double-click still opens edit mode, as today.
- **Exercise answers:** formatting only when "</> Code" is off. In Code mode the field stays plain monospace text.
- **Paste:** plain text, as today. Images pasted still become inline images.

## 4. Technical choices

- **No library** (no Tiptap): the app has no build step, and images are already custom markers. We extend the existing `contenteditable` editor and the text format.
- **Storage = text with markers**, so old notes, search and backups keep working:

  | Format | Marker |
  | --- | --- |
  | bold | `**text**` |
  | italic | `*text*` |
  | underline | `++text++` |
  | highlight | `==text==` |
  | colour | `{red}text{/}`, also `{ochre}`, `{green}`, `{blue}`, `{purple}` |
  | link | `[text](https://…)` |
  | bullet / numbered | line starting with `- ` / `1. ` |
  | image | `[[img:id]]` (unchanged) |

  Marker characters typed by René as normal text are escaped with `\` on save, so they don't turn into formatting.
- **Editing:** `document.execCommand` (already used in the app; it gives undo/redo for free) for bold/italic/underline/lists, own small wrappers for colour and highlight. `serialize()` turns the editor's HTML back into markers and **normalises** whatever the browser produced (`<b>`/`<strong>`, `<font>`/`<span style>`, nearest palette colour…).
- **One parser, three places:** `toEditorHtml()` (markers → editor), `richText()` / `linkify()` (markers → cards, preview modal, History), `plain()` (markers stripped → search, exports). Keep them together in one "formatting" block in `app.js`.
- **Safety:** always escape HTML before applying markers; links only `http(s):` and `mailto:` (backup import could contain anything).
- **Never re-render an editor while René is typing** (cursor jumps). Toolbar actions change the editor in place.
- Data: no new storage keys. Old notes = no markers = look the same. An older app version would show raw markers, which is acceptable.
- Test in Brave (Chromium) via headless Chrome + screenshots, as usual.

## 5. Phases

One chat per phase (phases 0 and 1 can share one). Before publishing any phase: René exports a backup, then screenshots → René's OK → push to `main` → update `CLAUDE.md`.

0. ✅ **Mockup** (done 30 Nov 2026): toolbar, colours, highlight, floating highlight button, colour menu and link field approved; open questions answered (see §6). Also decided: whiter page and Patrick Hand font (see "App-wide style changes").
1. ✅ **Style + format + rendering** (published 30 Nov 2026, PR #1; see "Phase 1 notes" below): first the app-wide style changes (page colour, Patrick Hand), checked on every section with screenshots. Then: markers ↔ HTML parser, cards/preview/History show formatting, search and exports strip markers. Tested with old notes and hand-written sample notes. No new editing features yet (no toolbar).
2. ✅ **Toolbar in note/question editors** (published 30 Nov 2026, PR #2, see "Phase 2 notes"; new + edit): B/I/U, lists, `* ` and `1. ` shortcuts, link (button + paste on selection), colours, keyboard shortcuts, new Enter/save/Esc behaviour, updated hints.
3. ✅ **Highlight** (published 1 Dec 2026, PR #3, together with phase 4; see "Phases 3–4 notes"): ~~toolbar button + ⌘⇧H~~ (done in phase 2) + floating button on saved cards + "Remove highlight".
4. ✅ **Answers** (published 1 Dec 2026, PR #3, before phase 3 at René's request; see "Phases 3–4 notes"): question answers and exercise answers (Code off) move from `<textarea>` to the same editor; Code toggle rules.

## 6. Risks and open questions

**Risks**
- Cursor jumping or lost text if the editor is re-rendered while typing.
- `execCommand` output varies (and is deprecated, but still supported everywhere): mitigated by normalising in `serialize()`.
- Habit change: Enter no longer saves. Hints must make this clear.
- Click-outside saving can create half-written cards (accepted: delete later).
- Unsaved text is lost if the browser closes (draft autosave is on the "later" list).
- Double-click word selection vs. edit mode on saved cards: the floating highlight button reacts only to drag-selection.
- Selections crossing images or links when highlighting/colouring: only the text parts get the format.

**Open questions — answered in phase 0 (30 Nov 2026)**
1. Highlighting a saved card does **not** count as an edit (no "edited" label).
2. Turning "</> Code" on for an answer that has formatting **drops the formatting**, after the "Sure? Click again" confirm.
3. The 🖼 image button **moves into the toolbar**, at the end.
4. Hex values: see the palette table in §2.

## 7. Phase 1 notes (published 30 Nov 2026)

- **Code:** one "note formatting" block in `app.js`: `inlineHtml()` (one line → HTML, markers matched in pairs with a stack, so unclosed or crossing markers just stay visible as text), `fmtHtml(t, edit)` (lines, lists, images; `edit` = editor version with `<br>`), `plain()` (search text), `serialize()` (editor HTML → markers, also reads `<strong>`, `<font color>`, `style="…"` and maps colours to the nearest palette colour), `canon()` (text after a round trip through the editor).
- **Answers** (question answers, exercise answers) still use the old `linkify()`: they become formatted in phase 4.
- **Old notes:** a single `*` is italic only at word edges, so `a*b*c` and `2*3*4` stay as written. Downside (for phase 2): italic on *part* of a word can't be stored. `5 * 3 * 2` (with spaces) also stays as written.
- **Escaping:** when a note is saved, `\` `*` `[` `{`, doubled `+`/`=`, and `- ` / `1. ` at the start of a line get a `\`. Saving an unchanged old note is still "not edited" (`saveEditing()` compares with `canon()`).
- **Lists:** empty lines right before/after a list are dropped (the list margin makes the space). Lines starting with `- `, `* ` or `1. ` in old notes now show as lists.
- **Tests:** 45 parser checks (round trips, escapes, links, safety: `javascript:` links stay text, HTML is escaped) + headless Chrome screenshots of Notes, editing, search, Full plan.

## 8. Phase 2 notes (published 30 Nov 2026)

- **Code:** a "toolbar and keys" block in `app.js` right after the parser: `fmtBar(target)` (markup, `target` = `composer` or `edit`), `fmtExec()` (restores the saved selection, then `execCommand` with `styleWithCSS` off), `toggleHl()`, `setColor()`, link field (`openLinkPop`, `addLink`), `listShortcut()`, `editorKey()` (all keys of the note editors), `cancelComposer()` / `cancelEditing()` with `askSure()`, `saveComposer(outside)`. Styles at the end of `style.css`.
- **Editor HTML:** `fmtHtml(t, true)` now writes colours as `<font color="#…">` and highlight as `<span style="background-color:#f8eba0">` (cards still use `.fc-*` classes and `<mark>`). This lets Chrome's own `foreColor` / `hiliteColor` split, replace and remove them; "Default" = `foreColor` with the ink colour, which `serialize()` ignores.
- **serialize() changes:** a colour counts only if it is (almost) exactly a palette colour (no more "nearest" for ink, the question violet or colours Chrome copies when lines are joined); a background counts as highlight only if it is yellowish (not the editor's near-white).
- **Enter:** outside lists `insertLineBreak` (Chrome writes a `\n` in the pre-wrap editor; `serialize()` keeps it); inside lists the browser's own Enter (new bullet, empty bullet ends the list).
- **Click outside:** the existing capture-phase `mousedown` handler now also saves the composer; dragging a scrollbar doesn't count. The edit card and its toolbar live in `.edit-wrap`.
- **Not changed:** answers (question answers, `#cAns`, exercise answers) keep their old keys until phase 4. Floating highlight button = phase 3.
- **Tests:** headless Chrome driven over CDP with real key presses: lists by `- `/`*`+Tab/`1. `, Enter on empty bullet, ⌘B, ⌘⇧H toggle, colours (red → part blue → Default), link field, URL paste on selection, ⌘Enter, Esc "Sure?", click outside / on a tab saves, empty composer closes, old notes saved unchanged stay "not edited", Notes section editing. Not testable headless: Grammarly, and whether Brave lets the page take ⌘⇧H.

## 9. Phases 3–4 notes (published 1 Dec 2026, PR #3)

**Phase 4 — answers**
- **Where:** the answer under a question (composer `#cAns` and card), the exercise answer on the ✏️ task card (`#exAns`) and on the exercise card. All are `.editor ans-ed` (contenteditable) built by `ansField()`; with "</> Code" on they stay a monospace `<textarea>`.
- **Toolbar:** same `fmtBar()`, without 🖼 (`noImg`): answers take no images (a pasted image shows "Images can't go in answers"). On cards the toolbar sits inside `.ans`, right above the answer field; on the task card above `#exAns` (only with Code off). The composer keeps one toolbar for question + answer: it works on the last focused field (`ui.lastEd`, `fmtEd()`), and 🖼 is greyed while the answer has the focus.
- **Toolbar ↔ editor:** `wrapOf(ed)` finds an editor's toolbar, `fmtEd(w)` a toolbar's editor (needed now that two toolbars can be on screen: exercise field + note composer). `isNoteEditor()` = any `.editor`.
- **Keys (all answers, Code on or off):** Enter = new line, ⌘Enter / Save answer / click outside = save, Esc = cancel (asks "Sure? Click again" if changed, `cancelAnswering()`). The old "Enter saves" is gone everywhere.
- **Storage:** answers with Code off are text with markers (like notes); Code answers stay raw text (`ansHtml()` = `linkify()` for them, `fmtHtml()` otherwise; `ansPlain()` for search). Old answers are read as markers, like old notes in phase 1.
- **Code toggle (`codeSwitch()`):** the field is redrawn. On → formatting dropped by `markersToRaw()` (list lines keep `- ` / `1. `), after "Sure? Click again" on the Code button if there was any formatting. Off → `rawToMarkers()` escapes every marker character, so `2*3*4` stays as written.
- **Saving:** `saveAnswering(button)`; unchanged answers (`ansSame()`, via `canon()`) don't get "edited". An emptied question answer is removed only with the Save answer button; click outside keeps the old one. Exercises always keep the old answer if emptied.

**Phase 3 — floating highlight button**
- One `.float-hl` button (fixed position, added to `<body>`), shown on mouseup after a drag-selection (`detail > 1` = double-click, ignored) inside one text zone of a live card: note/question text and non-code answers (`HL_ZONES`). Not in the trash, not on the exercise title, not on Code answers.
- "Remove highlight" when every selected text piece is already inside a `<mark>`; it unwraps the whole marks touched.
- The change is made on the card's own HTML (`<mark>` around each selected text piece, neighbours merged), then `serialize()` → saved in `n.text` or `n.answer`. **Safety check first:** if the card doesn't serialize back to exactly `canon()` of the saved text, nothing changes ("Couldn't highlight here: double-click to edit instead").
- Doesn't touch `updatedAt` (no "edited"), logs `highlight`. A drag that selects text doesn't select the card.
- Known limit: `==` can't open/close next to a space, so the space between two differently formatted pieces (e.g. after a bold word) stays unhighlighted: small gaps.

**Sticky toolbar** (René, 1 Dec 2026): on a card being edited, an answer and the exercise field, `.fmt-wrap` is `position: sticky; top: 4px`, so it stays visible at the top of the list while scrolling a long text. It sticks only while its card/answer is on screen. The composer didn't need it (its editor scrolls inside, under the toolbar).

**Fix to phase 2:** ⌘B/I/U and ⌘⇧H now use the live cursor (`fmtExec(…, here = true)`). Before, they restored the last remembered selection, which with fast typing could still be before a just-typed Enter, so the bold text landed on the line above.

**Tests** (1 Dec 2026, in the app's built-in browser with real key and mouse events where they matter; headless Chrome over CDP was not available this time): rendering of old/new answers (bold, list, code), answer edit with ⌘B, `*`+Space list, ⌘Enter, Esc "Sure?", unchanged save not "edited", Code on with formatting ("Sure?" → plain text, saved `code: true`), Code off on `2*3*4` (stays literal), composer question + answer with ⌘B and 🖼 greyed, exercise field on the task card (toolbar, Code off, bold), floating highlight by mouse drag (shows, saves `==…==`, no "edited") and "Remove highlight", highlight across bold + link + list, no button on exercise title / Code answer / trash, search inside formatted answers, trash card and delete preview. Not tested: Grammarly, real Brave.

## 10. Diary entries, sub-lists and code pieces (published 4 Dec 2026, PR #5)

Mockups approved by René on 4 Dec 2026: `mockups/diary-entries.html`, `mockups/code-pieces.html`.

**Diary entries (📓)**
- A diary task is an `R` task whose text starts with `Diario:` (`isDiary()`). Other `R` tasks (commit and push…) are unchanged. In `plan.js` the 9 diary prompts were reworded; guiding sub-questions follow the question after ` > ` (parsed into `TASK[id].prompts`). Task ids didn't change.
- On the current task card: sub-questions, toolbar (no 🖼), editor `#exAns` (same field as exercises, draft kept in `ui.exDraft`), **Save entry** (`#exSave`, draft: the task stays open) and **Save and ✓ Done** (`#dySaveDone`, saves if there is text, then ticks; with an empty entry it just ticks: writing is optional, René's choice). ⌘Enter = save, ⌘⇧Enter = save and tick. No "✓ Done" button and no "</> Code" on diary tasks.
- Note `{ type: "diary", taskId, text: question (without "Diario:", capitalised), answer }`, one per task, same card and behaviour as exercise cards (`exerciseCardHtml()`): 📓 icon, blue-grey left edge, handwritten title. "Diary" filter in Daily tasks and in the Notes column of the Notes section; History says "+ 1 diary entry".
- 🔀 icon for "Commit…" tasks (`isCommit()` in `pill()`): done 4 Dec 2026. They stay plain tasks with "✓ Done", no writing field (René).

**No checkbox on the current task card** (René): it already has ✓ Done. The rows of done tasks and "all tasks" keep their checkboxes.

**Lists: one sub-level**
- Stored as list lines indented by spaces (serialize writes 3): `1. a` / `   1. b`. `fmtHtml()` nests a sub-list inside the item above; an indented line with no list above is a normal item.
- Editor: Tab in a list item = sub-level (only one level, only if there is an item above), Shift+Tab or Enter on an empty sub-item = back. `serialize()` reads both nesting forms (list inside `<li>`, and Chrome's `indent`, list right inside the list).
- Fix (4 Dec 2026, René): on a sub-item the • / 1. buttons are handled by `listCmd()` (other type = the whole sub-list switches, same type = back to the main level), because Chrome's own command nested a numbered list inside a bullet ("• 1."). The toolbar lights only the list the cursor is directly in. An item holding only a list is saved without an empty bullet. Sub-list bullets are filled (disc), not circles.

**Code pieces**
- Stored like Markdown: `` `inline` `` and lines between two ```` ``` ```` lines (a block). Inside code nothing is a marker; `serialize()` escapes a typed backtick in normal text (`` \` ``).
- Toolbar `</>` (⌘E), `toggleCode()`: text selected on one line → inline code; nothing selected or more lines → block; inside code → back to normal text. Typing `` `text` `` makes inline code; ```` ``` ```` + Enter at the start of a line makes a block. In a block: Enter = new line, Tab = 2 spaces, Enter on an empty last line leaves it. No blocks inside lists. Other formatting is off inside code; the floating highlight ignores code.
- Cards: inline code is a small pill. Blocks with 4+ lines start **collapsed** (bar "▶ </> code · N lines" + two faded lines); a click on the bar opens/closes it (not an edit, doesn't select the card), open shows line numbers and **Copy**. Open blocks are remembered for the session (`ui.cbOpen`, by code text). A Notes search that matches inside a block opens it. Blocks of up to 3 lines are always open, no bar. Light colours (`hiCode()`): comments, strings, JS/SQL keywords, HTML tags.
- The "</> Code" switch on exercise answers stays as it is (René).

**Tests** (4 Dec 2026, app's built-in browser, real keys where it matters, test data only): diary field, Save entry (draft, task open), Save and ✓ Done, edit by double-click with no "edited", Diary filters and History count; `-`+Space list, Tab / Enter-on-empty sub-items, his nested numbered example; `` ` `` shortcut, toolbar inline code, ```` ``` ```` + Enter block, Tab and leaving the block, save as markers, collapse/expand, Copy shown when open, search opening a block, floating highlight on a card with code, old text `2*3*4` and an escaped backtick. Not tested: real Brave, Grammarly inside code.
