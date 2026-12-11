# docx-redline

> **This is the reference (English) version.**
> The canonical (Japanese) version is [README-jp.md](README-jp.md).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/y-marui/python-docx-redline/actions/workflows/ci.yml/badge.svg)](https://github.com/y-marui/python-docx-redline/actions/workflows/ci.yml)
[![Charter Check](https://github.com/y-marui/python-docx-redline/actions/workflows/dev-charter-check.yml/badge.svg)](https://github.com/y-marui/python-docx-redline/actions/workflows/dev-charter-check.yml)
[![GitHub Sponsors](https://img.shields.io/github/sponsors/y-marui?style=social)](https://github.com/sponsors/y-marui)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-donate-yellow.svg)](https://www.buymeacoffee.com/y.marui)

A command-line tool for editing Word (`.docx`) documents as safe, minimal
tracked changes (Track Changes) — without writing a one-off script each time.

This replaces a pattern of hand-rolled, throwaway Python scripts that poked at
raw OOXML with `lxml` during every proofreading pass. Every edit here:

- never touches the input file (writes to a separate `--out` path)
- lands as a real Word revision (`w:ins` / `w:del`) that a reviewer can accept
  or reject in Word normally
- splits cleanly across run boundaries without corrupting surrounding
  formatting, fields, or bookmarks
- refuses to guess: if the target text isn't uniquely identified, it errors
  out instead of silently editing the wrong spot

## Setup

```sh
git clone https://github.com/y-marui/python-docx-redline.git
cd python-docx-redline
make install
```

Once built, install it as a standalone command from any other project with
`uv tool install --from git+https://github.com/y-marui/python-docx-redline docx-redline`.

Run `docx-redline --install-completion` to enable shell completion for your
current shell. Use `docx-redline --show-completion` to see the completion
script itself.

## Commands

| Command | Purpose |
|---|---|
| `inspect` | Dump each paragraph's style, page/section breaks, ins/del counts, and revision-aware text |
| `list-comments` | List existing Word comments (id, author, date, text) |
| `replace` | Replace text as a minimal tracked change (del+ins) |
| `replace-batch` | Apply a sequential list of replacements from a JSON file (replaces the old throwaway scripts) |
| `replace-paragraph` | Replace an entire paragraph's text as a tracked change |
| `insert-paragraph` | Insert a new paragraph, tracked as an insertion, after an anchor paragraph |
| `add-comment` | Anchor a Word comment to a paragraph (creates `comments.xml` plumbing as needed) |
| `strip-comments` | Remove every comment and its anchors |
| `strip-format-revisions` | Remove formatting-only revisions (`w:pPrChange`) that clutter the diff |
| `accept-revisions` | Write a separate copy with all existing revisions accepted |
| `enable-tracking` | Turn on Track Changes |
| `validate` | Pre-delivery safety checks (see below) |
| `verify-word` | Verify layout/pagination via Microsoft Word (macOS only) and audit fonts |
| `export-pdf` | Convert a `.docx` to PDF via Microsoft Word (macOS only) |

### Command details

Options, behavior, and examples for `replace`, `replace-batch`,
`accept-revisions`, authorship, `validate`, and `export-pdf` are in
[docs/cli-reference.md](docs/cli-reference.md). In short: edits never touch the
input file, `replace` requires exactly one match by default, and `validate`
exits with status 1 on any failing check.

## Usage

```sh
make all    # lint + type + test
```

| Command | Description |
|---|---|
| `make install` | `uv sync` |
| `make lint` | `ruff check .` |
| `make type` | `mypy src` |
| `make test` | `pytest` |
| `make all` | lint + type + test |

## Known limitations (v1)

- Editing targets `word/document.xml` (the body) only; header/footer body
  text isn't a `replace` target (though `strip-comments` does clean up
  comments in headers/footers too)
- Table paragraphs are valid `replace` targets, but table structure itself
  (adding/removing rows or columns) isn't handled
- Replacements can't safely cross math objects (OMML), content controls, or
  fields — the command errors out rather than risk corrupting them

## License

MIT License — see [LICENSE](LICENSE)

## PowerPoint: `pptx-redline`

The same installation includes `pptx-redline`, which adds modern comments to
**exact text ranges** without changing slide text. This is separate from Word
Track Changes. It reuses the existing ZIP package writer and `lxml`; no new
runtime dependencies are required.

```sh
pptx-redline inspect draft.pptx
pptx-redline add-comment draft.pptx --slide 1 --match 'Autum' --text 'Use Autumn.' --author 'Reviewer' --out review.pptx
pptx-redline add-comments-batch draft.pptx --comments comments.json --author 'Reviewer' --out review.pptx
pptx-redline list-comments review.pptx
pptx-redline validate review.pptx --original draft.pptx
```

Batch input:

```json
[
  {"slide": 1, "match": "Autum", "text": "Use Autumn."},
  {"slide": 5, "object_id": "9", "text": "Please add the purpose of this study."}
]
```

- Normally `text` and `match` are required. Narrow a target with `slide` (1-based),
  `shape_id` (string), or `occurrence` (1-based after filtering).
- For an empty text box or picture, pass its `object_id` from `inspect` together
  with `slide`. Ordinary pictures and top-level text shapes are supported.
- Missing or ambiguous matches fail. Matching is case- and whitespace-sensitive.
  In JSON, use `\r` for paragraph boundaries and `\u000b` for soft line breaks.
- Whole-slide feedback requires explicit `slide_level: true` and `slide`, with
  no text selectors. No silent fallback to fixed coordinates is performed.
- Output must be a new file. Failed batches leave no output. Post-save validation
  compares source slide order, content, notes, media, and existing comments.
- Text anchors support ordinary top-level slide text shapes, including split
  runs, Japanese, surrogate pairs, breaks, and shapes PowerPoint moves into
  `mc:AlternateContent` (e.g. one holding an inserted equation). An
  equation's own symbols are not matchable text - each one becomes an opaque
  placeholder - but plain text sharing its shape still is. Grouped shapes,
  tables, SmartArt, image text, and speaker notes are not text-range targets.
  Feedback about text inside an image can be anchored to the picture with
  `object_id`. `inspect` emits JSON for supported text and objects.
- Anchors store slide ID, shape ID, and UTF-16 start/length, not a guessed
  coordinate. Existing slide and shape creation IDs are also included and
  checked to avoid unresolved anchors. The command does not rewrite wording or layout.
- A PowerPoint version supporting modern comments is required. Structural checks
  do not guarantee the visible highlight in PowerPoint; older versions and other
  viewers may behave differently. Existing unsupported modern anchor types also
  cause additions to stop safely.

Format references:
[Microsoft comment specification](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-pptx/161bc2c9-98fc-46b7-852b-ba7ee77e2e54),
[text-range monikers](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-odrawxml/e719d016-58bb-4656-a3e5-533cd2d50519).

---
*This document has a Japanese canonical version [README-jp.md](README-jp.md). Update both in the same commit when editing.*
