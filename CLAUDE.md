# Confessions — notes for Claude Code

This repository is a personal notebook published with GitHub Pages. Every Markdown file under `notes/` becomes a page. Pushing to `main` triggers `.github/workflows/deploy.yml`, which stamps addresses (`tools/stamp.mjs`), builds (`tools/build.mjs`) and deploys.

## Layout

| Folder | Section | Address prefix |
| --- | --- | --- |
| `notes/guides/` | Guides (reading orders that link the notes by theme) | `G-` |
| `notes/books/` | Books | `B-` |
| `notes/media/podcasts/` | Podcasts & Videos → Podcasts | `P-` |
| `notes/media/videos/` | Podcasts & Videos → Videos | `P-` |
| `notes/lectures/` | Lectures | `L-` |
| `notes/misc/` | Miscellany | `M-` |
| `notes/images/` | Images used by notes (`![[name.png]]` finds them by file name) | |

Sections are defined in `config.json` (strict JSON). `templates/` holds Obsidian templates and is not published.

Browsing is set in `config.json` too. `browse.shelves` puts topic tags under headings (God and Christ, Scripture, …) for the topic list on large sections and the Tags page; `browse.fields` are broad tags (theology, philosophy…) that aren't offered as topics; `browse.secondary` tags (scripture) don't decide where a note is filed when a section is sorted by topic; `browse.labels` gives display names (`icons-saints` → Icons and saints). `editsCountFrom` (a date) sets when edits start counting: a note's "Updated" line shows its last commit only if that commit is on or after this date, otherwise the note's own `date`. A section with `"index": false` (Guides) is left off the index page but stays in the menu. A section's `arrange` picks its default order (`topic`, `author`, `newest`, `title`). When you add a new topic tag to the vocabulary below, add it to a shelf as well.

## Link previews

When `SITE_URL` is set (the workflow sets it), the build draws a 1200×630 preview card for each entry (`<ID>/card.png`, linked from the share page as `og:image`) with `tools/og.mjs`, using `@resvg/resvg-js` (`npm install`) and the STIX Two font in `tools/og-fonts/` (SIL Open Font Licence). Cards are cached in `.cards-cache/`; local builds without `SITE_URL` skip them, and `NO_CARDS=1` turns them off.

## Chess page

`#/chess` ("Chess" in the top bar, left of Random) is `assets/chess-app.js` (cache-busted by `chessapp: ...?v=N` in `assets/app.js`: bump N when it changes):
- **Play**: Stockfish from Beginner (~400) to Elite GM (2850), full strength, or a custom rating (1320-3190); time controls from bullet to classical or custom, with increments; premoves, auto-queen, takeback, hint, draw offer, resign/abort; the engine uses its clock like a player.
- **Analysis**: a move tree with variations, comments and !/?/!! annotations (right-click a move); 1-5 engine lines, depth/selective depth/speed, arrows, threat mode, clickable lines; evaluation bar; Lichess endgame tablebase (7 pieces or fewer); an opening explorer (Masters / Lichess 2200+) that needs the visitor to connect a Lichess account (OAuth PKCE, client id `confessions-notebook`, token kept in localStorage).
- **Review**: every main-line move classified (book, great, best, excellent, good, inaccuracy, mistake, miss, blunder), accuracy, evaluation graph, jump to the next mistake. **Editor**: set up any position. PGN/FEN import (with variations) and export, typed moves, keyboard shortcuts, six board themes, three piece sets.
- Engines: Stockfish 19 lite (`assets/vendor/stockfish/`, 1.8 MB) or the full NNUE build, whose loader is local and whose 100 MB network streams from unpkg. GPLv3: keep `Copying.txt` and the credit line. Pieces: `assets/vendor/pieces/` (cburnett, merida; GPLv2+). Openings: `assets/vendor/openings.json` (lichess chess-openings, CC0).
- State is kept in the browser: localStorage `cp-chess2` (game, tree, review) and `cp-chess2-prefs`.

## PDF library

**Hidden for now:** the Library link and page only appear when `config.json` has `"library": true`. The code stays in place.

`library/<Channel>/<file>.pdf` becomes the site's Library (`#/library`): each folder is a channel, shown Are.na-style as square blocks, and each PDF opens in a page-by-page reader (pdf.js) with Download and Open-in-new-tab buttons. Nested folders make channels named `A / B`; PDFs directly in `library/` go to "Unsorted". Names starting with `.` or `_` are kept off the site.

- A file named `Author - Title (Year).pdf` gets its author, title and year from the name. Otherwise, or to add more, use `library/library.json`: `{"channels": {"Channel": {"description": "…"}}, "files": {"Channel/file.pdf": {"title": "…", "author": "…", "year": 1948, "description": "…", "note": "B-0003"}}}` (`note` adds a "My notes on it" link).
- An image with the PDF's name (`.jpg`, `.png`, `.webp`) is used as its cover; otherwise the first page is drawn.
- Publish with `node tools/publish-library.mjs` (pulls, refuses files over GitHub's 100 MB limit, builds, commits `library/`, pushes).
- Everything in `library/` is public. Only add PDFs the owner has the right to share.

## Note format

YAML front matter, then Markdown. Fields by section (all optional except that a title is strongly preferred):

- every note: `id`, `title`, `date` (YYYY-MM-DD), `tags` (list), `summary`, `aliases`, `url`, `draft`, `type`, `series` (a name; notes with the same series get previous/next links and a page at `#/series/<name>`), `part` (its place in the series; otherwise ordered by date)
- books: `author`, `year`, `publisher`
- podcasts: `show`, `episode`, `host`, `guest`, `year`
- videos: `creator`, `channel`, `event`, `year`
- lectures: `course`, `lecture` (number), `lecturer`, `institution`
- miscellany: `source`

`type:` (`book`, `podcast`, `video`, `lecture`, `misc`) overrides the folder when deciding the section.

Links: `[[Note title]]`, `[[B-0003]]`, `[[Title|shown text]]`, `[[Title#Heading]]`. Maths with `$…$` / `$$…$$`. Callouts: `> [!definition] Title`, `[!theorem]`, `[!proof]`, `[!note]`, etc.; `[!solution]` and `[!answer]` work like `[!proof]` (unnumbered). Put `-` after the type (`> [!proof]- Title`) to fold the callout shut, `+` to make it foldable but open.

Maths macros (MathJax 4, STIX Two font): `\R \N \Z \Q \C`, `\dd x` (upright d), `\dv{f}{x}` / `\dv[2]{f}{x}`, `\pdv{f}{x}`, `\abs{x}`, `\norm{v}`, `\set{…}`, `\floor{x}`, `\ceil{x}`, `\vb{F}` (bold vector), `\vu{r}` (unit vector), `\qty{9.8}{m/s^2}`, `9.8\unit{m/s^2}`, `\evalat{F(x)}{0}^1`. Number an equation with `\tag{1}` or `\begin{equation}…\end{equation}`, add `\label{eq:name}`, and refer to it with `$\eqref{eq:name}$` (hover previews it, click scrolls to it). Double-clicking a formula copies its LaTeX. Wide equations scroll sideways on phones, so don't break them by hand.

## Tags

Write tags as `tags: [domain, scripture?, topic, topic]`, in that order, lower-case, hyphenated. Tag what a note is *about*, not what it mentions in passing.

- Domain (at least one): `theology`, `philosophy` (both only when a note really is both, e.g. a Plato note with an Orthodox section). Other fields: `mathematics`, `physics`, `chess`, `music`, `art`, `history`, `note-taking`, `programming`, `research`.
- `scripture` only when the note is built on biblical passages (verse notes, verse collections, exegesis).
- Theology topics: `trinity`, `christology`, `theosis` (essence-energies, uncreated light, deification), `salvation` (atonement, recapitulation, faith and works, resurrection), `the-fall`, `typology`, `prophecy`, `covenant` (the covenants themselves), `theophany`, `mary`, `sacraments`, `liturgy` (worship, heavenly liturgy), `icons-saints` (icons, relics, intercession), `prayer`, `tradition` (Holy Tradition, oral and written), `ecclesiology` (the Church: authority, succession, government, unity), `canon` (formation of the Bible, LXX, deuterocanon), `councils` (the ecumenical councils, their canons and the heresies they answered), `patristics` (notes built on the Fathers' writings), `church-history`, `papacy`, `reformation`, `ecumenism`, `catholicism` (Roman Catholic doctrine and documents), `thomism`, `neoplatonism`, `islam`.
- Philosophy topics: `epistemology` (knowledge, justification, belief, scepticism; not every argument that mentions knowing), `logic`, `fallacies`, `metaphysics`, `ethics`, `mind`, `time`, `philosophy-of-science`, `apologetics` (TAG, presuppositions, worldview arguments), and a thinker's name when the note is about that thinker (`plato`, `aristotle`, `nietzsche`, `leibniz`, `kant`); `aesthetics` (beauty, taste, the nature and value of art).
- Chess topics: `tactics` (pins, forks, discoveries, traps), `endgames`, `checkmate-patterns`.
- Music topics: `composers` (a note about a composer's life, thought or works), `musical-form` (sonata form, fugue, blues form, how pieces are built), `opera`, `jazz`.
- Art topics: `art-history` (methods of art history, iconography, artists and works).
- History topics: `china` (Chinese history from the Neolithic to the present).
- Guides carry `guide` plus their topic's tag. There are five broad guides (God and Christ, Scripture, Salvation and Worship, The Church and Its History, Philosophy and Apologetics); add notes to them rather than starting a new guide for a narrow topic. A guide's title starts with "Guide: "; its body is `## Part` headings, each with an intro line and `### Sub-part` headings, each with a one-line description and a numbered list of `N. [[Note title]] — the note's summary`. When adding a note to a guide, add one such line at the end of the right sub-part and number on.

## Writing notes (house style)

Write notes in the owner's own style, the one their image-transcribed theology notes were written in (e.g. the original *2 Peter 1:3-4: Theosis*, *TAG*, *Action Is Not Proper to the Person*):

- Open with a short paragraph (one to three sentences) that states the claim or what the note covers, in plain prose with the **key terms bolded**. Don't end it with a stock lead-in such as "Here's why:" or "Here's how it works:", and vary the wording of repeated framing lines (screenshot and copyright notes, abbreviation keys) from note to note.
- Then numbered sections as `### 1. Title Case Heading`, each explained in full sentences. Inside a section, use bullets for examples or reasons, or a numbered list of `1. **Label**: explanation in full sentences.`
- Quote the verse or the claim being discussed in full, in quotation marks, before explaining it; label explanations `- **Significance:** …` where that fits.
- Bold key words and phrases inside the prose, not whole paragraphs.
- Close with `### Conclusion`: one paragraph restating what the note has shown.
- End with `## Related` (a bulleted list of `[[links]]`).
- When adding to an older note whose sections are `## 1.` headings, match that note's headings.
- Never invent quotations, page numbers or attributions; cite the chapter when unsure of the page.

## Rules

- Never invent an `id`. Leave it out and run `node tools/stamp.mjs` (or let the workflow do it). Never change an existing `id`, and never reuse one.
- Never invent metadata. Fill `author`, `show`, `course`, etc. only from what the note itself states (or the user tells you). If unsure, leave the field out.
- Don't rewrite the body of a user's note unless asked. Adding front matter is fine.
- Don't edit `assets/app.js`, `assets/style.css` or the workflow unless the user asks for a site change.
- Keep `config.json` valid JSON; run `node tools/build.mjs` after touching it.

## Importing existing notes (the usual request)

1. `node tools/import.mjs <folder> --dry-run` and show the user the plan (where each file would go; `[guessed]` means no section hint was found).
2. For each `[guessed]` file, read it. If it's clearly notes on a book, podcast, video or lecture, add `type:` to that file's front matter in the source folder (or ask the user if it's ambiguous). Add clearly stated metadata (author, show, course…) at the same time.
3. `node tools/import.mjs <folder>` to copy the files in. It never overwrites; clashing names get `-2`.
4. `node tools/stamp.mjs` to give every imported note its address and date.
5. `node tools/check.mjs` to list links that point to notes that don't exist; report them rather than deleting them (they may be intentional). It also lists front matter that won't parse, duplicate addresses or titles, notes with identical text and embedded images that are missing: fix the front matter, report the rest.
6. `node tools/build.mjs` must succeed. Optionally preview with `node tools/serve.mjs` (http://localhost:8000).
7. Commit with a message like `Import 42 notes from Obsidian vault` and `git push`. The site updates about a minute later.

## Other handy commands

- `node tools/new.mjs book "Title"` (also `podcast`, `video`, `lecture`, `misc`) creates a note with the right fields.
- `node tools/new.mjs misc "Title" --outline comparison` starts the body from `templates/Outline - Comparison.md` (`study`, `comparison`, `book`, `lecture`, `none`; books and lectures default to their own outline, everything else to `study`). The outlines follow the house style below.
- `node tools/rename.mjs "Old Title" "New Title" [--dry] [--keep-file]` retitles a note: sets `title:`, keeps the old title as an alias, rewrites every `[[Old Title…]]` link in all notes and `git mv`s the file. It does not commit. Use it instead of editing a title by hand.
- `node tools/table.mjs "Title"` aligns the tables in a note (`--all`, `--check`); `--new "Col" "Col" --rows "Row" …` prints a skeleton; `--csv file` converts a CSV/TSV.
- `node tools/intake.mjs "book.pdf" [--name x] [--first-page N] [--chapters "1,35,58"] [--ocr] [--pages a-b]` prepares a book for a note: `.intake/<name>/book.txt` (each page headed `=== p. N ===` with the printed page number), `parts/` (one readable file per chapter, split at 60k characters), `reading-notes.md` (a checklist to tick as parts are read in full) and `index.json`. Scans go through Windows OCR (`tools/ocr.ps1`). `node tools/intake.mjs find <name> "phrase"` gives the printed page of a quotation: use it for every page citation. `.intake/` is git-ignored.
- `node tools/stamp.mjs --check` shows which notes still need an address.
- `node tools/build.mjs` also writes `_site/<ID>/index.html` (a shareable address with a link preview that forwards to `#/<ID>`) and `_site/feed.xml`; set `SITE_URL` for absolute addresses (the workflow does).
- Chess boards: write a fenced ```chess block in a note and the site turns it into an interactive, animated board (assets/chess-viewer.js, loaded by app.js; flip, 3D view, autoplay, keyboard ←/→). Format: optional header lines `fen:` (default start position; placement alone is fine), `flip: true`, `start: 0|end|N` (ply shown first, default end), `caption:`, `solo: true` (one side keeps moving, for puzzle boards) and `trail: true` (number the squares visited); then PGN-style moves with `{comments}`, where `[%cal Ge2e4,Rd1d8]` draws arrows and `[%csl Ye4,Re8]` marks squares (G green, R red, B blue, Y yellow). `node tools/check.mjs` replays every block and reports illegal moves. Never invent game scores: copy them from a reliable source and cite it.
- Graphs: write a fenced ```plot block and the site draws an interactive graph (assets/plot-viewer.js; hover read-out, drag to pan, zoom buttons, sliders with ▶ to animate). One item per line, most followed by `| label | style`: `x: -2, 4` / `y: …` (ranges; y is fitted if left out), `xstep: pi/2` (π labels), `equal: true`, `xlabel:` / `ylabel:`, `caption:`, `slider: a = 1, 0..3` (optional step after another comma; `| loop` wraps), `f(x) = x^2` (defined and drawn; a function of any other variable is only defined), `y = …`, `x = …` (vertical line), `curve: (cos(t), sin(t)), t = 0..2pi`, `point: (a, f(a))` (`| open` for a hole), `vector: (x0, y0), (dx, dy)`, `text: (x, y) | words`, `area: f(x), 0..2` or `area: f(x), g(x), a..b` (legend shows the value), `riemann: f(x), 0..2, n, left|right|mid|trap` (legend shows the sum), `hband: lo, hi` / `vband: lo, hi`. Styles: red blue green orange purple grey, dashed dotted thick, hidden. Expressions allow implicit multiplication (`2a(x - a)`), the usual functions, and `f'(x)` for derivatives of a defined function. Labels and captions take `$maths$`. `node tools/check.mjs` reports blocks that don't parse.
- Music: write a fenced ```abc block in ABC notation and the site engraves it as a score that plays, with each note lighting up as it sounds (assets/music-viewer.js with abcjs in assets/vendor/; play/pause, restart, loop, progress bar, tempo). Optional lines before the music: `caption:` (takes `$maths$`), `instrument:` (piano, harpsichord, organ, strings, violin, cello, choir, flute, oboe, clarinet, bassoon, horn, trumpet, trombone, tuba, sax, guitar, bass, vibraphone) and `chords: off` (don't play chord symbols). Then ABC: `M:` metre, `L:` default note length, `Q:` tempo, `K:` key (required), then the notes (`X:1` is added if missing). `node tools/check.mjs` parses every block and flags bars whose length doesn't fit the metre (first and last bars may be short). Never invent quotations from real pieces: transcribe them from a score or a reliable source, and say when an example is your own.

## How the site is put together

- **A note's own page.** The build writes `_site/<ID>/index.html` with the note already rendered in it (`tools/prerender.mjs` runs `assets/app.js` in jsdom, so the HTML is exactly what the browser draws). The page shows at once, reads without scripts and is indexed by search engines; `sitemap.xml` lists them. Needs `npm install` (jsdom, marked, js-yaml, dompurify); without the packages the build writes small forwarding pages instead and says so. `NO_PRERENDER=1` skips it.
- **Addresses.** A note is `<site>/<ID>/`; every other view is `<site>/#/…` (`#/s/books`, `#/tags`, `#/search?q=`). Old `#/<ID>` links are corrected in the address bar when they open. In `assets/app.js`, `ROOT` is the site's folder, a `<base>` keeps relative addresses right on both kinds of page, `navigate(hash)` moves without a reload, and `route()` reads the current address with `parseHash()`. Write in-site links as `#/…`; the click handler does the rest. `node tools/serve.mjs` answers `/<ID>/` too; `node tools/serve.mjs --built` (preview name `confessions-built`, port 8001) serves `_site/` as GitHub Pages would.
- **Search** (`search()` in `assets/app.js`): every word must appear; results are ranked by where (title, headings, tags and source, summary, text), how often and how rare the word is, with a bonus when the words meet in one section. Each result carries its best passages and opens the note at that heading with the words marked. `#/search?q=` is the full page; the `/` box shows the best twelve. Filters: `"phrase"`, `-word`, `tag:`, `in:`, `author:`, `title:`, `before:`, `after:`.
- `tools/entities.mjs` (`parseSource`) reads a note's `source:` line; `tools/sumatra.mjs` uses it for citations. The People and Works pages it once fed were removed at the owner's request (November 2026); do not bring them back unasked.
- **One set of checks.** `assets/checks-core.js` (`CommonplaceChecks.check` / `applyFix`) is used by the Writer page and by `tools/obsidian.mjs` for the Obsidian plugin. Add a check or a fix there and both get it. `assets/tidy-core.js` is shared the same way for deletions.
- **The Writer's editor** (`assets/writer.js`): the text box is styled as you type by a painted layer underneath it (`paint()`; only colour and weight change, so the two stay in step); the Table button edits the table under the cursor as a grid; on the Edit tab, *Changes* shows a line-by-line comparison with the note as it was opened. Unpublished edits to an existing note are kept in localStorage (`cp-edit:<path>`, with the file as it was opened) and offered again when the note is reopened, unless the note changed on GitHub meanwhile. The preview scrolls to the section the cursor is in (`followPreview`); on screens under 980px a Write / Preview switch shows one side at a time. `[[Title#` suggests that note's headings. Photos over about 900 KB are scaled to 2000 px and saved as WebP before upload (`shrinkImage`).
- **Hover previews** (`showPopover` in `assets/app.js`) work on links in the text and in the lists under a note (`PREVIEWABLE`); a `[[Title#Heading]]` link previews just that section (`sectionHTML`).

## Deleting notes

Deleting a note cleans up after itself, wherever it is deleted. The rules are in `assets/tidy-core.js` (`CommonplaceTidy.unlink`), shared by the browser and Node: a list item that is only a link to the deleted note (Related lists, guide entries) is removed and numbered lists are renumbered; an emptied `## Related` heading goes; a link inside a sentence becomes plain text; front matter and code are untouched. Addresses are never reused or renumbered.

- On the site: the owner's browser (one where the Writer is connected) shows **Edit · Delete** beside "Cite this note" on every note, and the Writer's Edit list has a Delete button per row. Both open `deleteFlow()` in `assets/writer.js`, which previews what will change and makes one commit: the note removed, the notes that pointed at it cleaned, optionally the pictures only it used.
- In Obsidian or by hand: `node tools/tidy.mjs` (run by the plugin's publish and by `npm run publish`) cleans up after notes deleted since the last commit.
- On github.com or anywhere else: the deploy runs `node tools/tidy.mjs --since <previous commit>` and commits the result with the stamped addresses.

When deleting a note for the owner, delete the file and run `node tools/tidy.mjs`; do not hand-edit the Related lists.

## Obsidian plugin

`.obsidian/plugins/publish-confessions/` (plain `main.js`, no build step) gives the owner a Publish button in Obsidian. It only shells out to `node tools/obsidian.mjs <inspect|publish|publish-all|fix|status> …`, which prints progress lines and a final `RESULT {json}` line. `publish` pulls, stamps addresses (without git dates, so it is fast), adds the ticked related notes both ways, commits `notes/` as "Add/Update note: Title" and pushes; it does not build the site locally (GitHub does). Checks live in `inspect()` in that file: add new ones there, as `{ text, line, fix? }`, problems (block publishing) or warnings. Obsidian Git stays installed for pull-on-start, but its timed auto-commit is off (`autoSaveInterval: 0`) so half-written notes are not committed behind the owner's back.

The plugin also quotes from the book open in SumatraPDF, through `tools/sumatra.mjs` (`obsidian.mjs quote|highlights|goto <note>`): it finds the open PDF from the window title and SumatraPDF's settings file, takes the book in with `tools/intake.mjs` on first use (`.intake/<name>/`), finds the copied passage there to get the printed page, and takes the author's surname from the note's `source:` line. `tools/highlights.py` (PyMuPDF) reads saved highlights. `SUMATRA_DRY=1` makes `goto` resolve the page without moving the owner's SumatraPDF window; use it when testing.

## Publishing a new note (the usual routine)

1. `node tools/suggest.mjs "Note Title"` ranks existing notes by shared tags and uncommon words, marks which already link, and prints a ready `npm run link` line. Use it to choose the `## Related` list and the backlinks.
2. `node tools/publish-note.mjs "Note Title" "Related A" "Related B" … --trailer "Co-Authored-By: …"` pulls, stamps, adds backlinks, checks the note has a contents box (two or more `### N.` sections), a Conclusion, a Related list, summary, tags and (for Miscellany) a source, builds, runs check.mjs, then commits only `notes/` as "Add note: Title; backlink related notes" and pushes. `--dry` stops before committing.

