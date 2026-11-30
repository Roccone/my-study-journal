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

**Colour palette (text):** brick red, ochre, sage green, dusty blue, warm orange/terracotta. Based on the app's tab colours, but darker so they read well on the paper background (contrast ≥ 4.5:1 on `#fbf8f1`). Final hex values chosen in the mockup.

**Highlight colour:** soft pastel yellow, like a Stabilo Boss *Pastel* (milky, not neon). Starting point `#f8eba0`, final value in the mockup. It must look clearly different from the ochre text colour.

**Toolbar:** sits above the card (outside it), visible only while writing or editing. Also shown when writing a new note/question. Order: B · I · U | • list · 1. list | 🔗 | A ▾ | 🖍.

### Later (not now)

- Indented / nested lists (Tab inside a list)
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
  | colour | `{red}text{/}`, also `{ochre}`, `{green}`, `{blue}`, `{orange}` |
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

0. **Mockup:** static HTML/screenshots of the toolbar, the 5 colours, the highlight colour, the floating highlight button, and the colour menu. René approves the look and the final hex values, and answers the open questions below.
1. **Format + rendering:** markers ↔ HTML parser, cards/preview/History show formatting, search and exports strip markers. Tested with old notes and hand-written sample notes. Nothing changes in the UI yet.
2. **Toolbar in note/question editors** (new + edit): B/I/U, lists, `* ` and `1. ` shortcuts, link (button + paste on selection), colours, keyboard shortcuts, new Enter/save/Esc behaviour, updated hints.
3. **Highlight:** toolbar button + floating button on saved cards + "Remove highlight".
4. **Answers:** question answers and exercise answers (Code off) move from `<textarea>` to the same editor; Code toggle rules.

## 6. Risks and open questions

**Risks**
- Cursor jumping or lost text if the editor is re-rendered while typing.
- `execCommand` output varies (and is deprecated, but still supported everywhere): mitigated by normalising in `serialize()`.
- Habit change: Enter no longer saves. Hints must make this clear.
- Click-outside saving can create half-written cards (accepted: delete later).
- Unsaved text is lost if the browser closes (draft autosave is on the "later" list).
- Double-click word selection vs. edit mode on saved cards: the floating highlight button reacts only to drag-selection.
- Selections crossing images or links when highlighting/colouring: only the text parts get the format.

**Open questions (answer in phase 0)**
1. Does highlighting a saved card count as an edit (shows "edited")? Proposal: no.
2. Turning "</> Code" on for an answer that has formatting: drop the formatting (with a confirm)? Proposal: yes.
3. Move the image button into the toolbar? Proposal: yes, at the end.
4. Exact hex values for the 5 colours and the highlight (in the mockup).
