---
description: Detailed per-command reference for the docx-redline CLI (replace, replace-batch, accept-revisions, authorship, validate, export-pdf) with options and examples, split out of README.md.
read_when: looking up the options, behavior, or JSON input format of a specific docx-redline subcommand
---

# CLI Command Reference

Detailed reference for the main `docx-redline` subcommands. The command
overview table is in [README.md](../README.md#commands).

## `replace`: exactly one match by default

```sh
docx-redline replace draft.docx "old phrasing" "new phrasing" --out draft-fix1.docx --author "Review Agent"
```

If more than one match exists, the command errors out instead of guessing —
this is the safety net against silently editing the wrong occurrence. Pass
`--occurrence N` to pick one by index, or `--all` to replace every match.
`--paragraph-contains TEXT` scopes the search to matching paragraphs.

## `replace-batch`: apply a sequence of edits in one pass

```json
[
  { "old": "some phrase", "new": "a better phrase" },
  { "old": "another phrase", "new": "its replacement" }
]
```

```sh
docx-redline replace-batch draft.docx --pairs pairs.json --out draft-fix1.docx --author "Review Agent"
```

Each entry may also set `all` / `occurrence` / `bold` / `paragraph_contains`,
matching the same-named `replace` options.

## `accept-revisions`: create a review copy with existing revisions accepted

```sh
docx-redline accept-revisions draft.docx --out draft-accepted.docx
```

The input remains unchanged. The command accepts existing insertions, deletions,
moves, and property revisions in WordprocessingML parts such as the document
body, headers, footers, and notes. It retains comments and unrelated package
parts, then reports the accepted-change and empty-paragraph counts.

## Authorship

<!-- Kept in sync with README-jp.md; see LANGUAGE_POLICY.md. -->

Every command that creates tracked revisions or comments requires `--author`.
Pass the actual name of the person or code agent performing the review; the
tool does not invent a generic reviewer identity.

## `validate`: pre-delivery safety checks

```sh
docx-redline validate draft-fix1.docx --original draft.docx --max-deletion-length 60
```

- zip integrity
- Track Changes enabled
- changes actually present (`--no-require-changes` to skip)
- no notable formatting (bold, italic, underline, strike, subscript/superscript, character style) on inserted text
- comment anchors all present and matched
- when `--original` is given: paragraph count unchanged, numbers/units (via `--number-pattern`) preserved, and formatting on untouched text unchanged
- `--contains` / `--not-contains` (repeatable) assert specific fragments survived or were removed

Any failing check exits with status 1.

## `export-pdf`: convert a `.docx` to PDF via Microsoft Word (macOS only)

```sh
docx-redline export-pdf draft.docx
docx-redline export-pdf draft.docx --output review/draft.pdf
```

Opens the input read-only through Microsoft Word automation and exports it
as a PDF; the input `.docx` is never modified. Without `--output`, the PDF
is written next to the input with its extension replaced by `.pdf`. Refuses
to overwrite an existing output file.
