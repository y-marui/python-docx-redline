---
description: File-level dependency map of docx-redline: for each module under src/docx_redline, what it imports, exports, and who uses it, plus the PowerPoint comment modules. Read it to find what depends on a file, and update it when it is missing or stale.
read_when: locating which files import or call a module, or after exploring or changing the code
---

# File Map

## File Dependency Map

```
src/docx_redline/
  __init__.py
    - exports: __version__

  errors.py
    - exports: RedlineError
    - used by: text_ops, cli

  ooxml.py
    - imports: (stdlib, lxml)
    - exports: W_NS, NSMAP, w(), qn(), xml_bytes(), utc_timestamp(),
      IdAllocator, next_change_id() (accepts one root or several, e.g. all
      editable_text_parts() roots, so ids stay unique across every part),
      enable_tracking(), set_text(), make_run(), make_tracked_wrapper(),
      make_change(), apply_bold(), RprSignature, rpr_signature()
    - used by: package, text_ops, comments, cleanup, inspect, validate, cli

  package.py
    - imports: ooxml
    - exports: DocxPackage (incl. editable_text_parts(): body + headers/
      footers/footnotes/endnotes, excluding comments.xml)
    - used by: comments, inspect, validate, cli

  text_ops.py
    - imports: errors, ooxml
    - exports: Parts (part-name -> root pairs), find_paragraph(),
      replace_text(), apply_replace_batch(), replace_paragraph_text(),
      insert_paragraph_after(), visible_text()
    - find_paragraph()/replace_text()/apply_replace_batch() accept either a
      single document root or a Parts sequence, searching/editing across
      every part given (see package.editable_text_parts())
    - used by: cli

  comments.py
    - imports: ooxml, package
    - exports: Comment, list_comments(), add_comment(), strip_comments(),
      remove_orphaned_comments()
    - remove_orphaned_comments() drops word/comments.xml entries for ids
      cleanup.accept_revisions() reports as accepted away whole, once
      confirmed unanchored across every part actually processed (called
      from cli's accept-revisions command, not from cleanup.py itself, to
      keep cleanup.py part-agnostic)
    - used by: validate, cli

  cleanup.py
    - imports: errors, ooxml
    - exports: AcceptedRevisions, strip_format_revisions(), accept_revisions()
    - accept_revisions() relocates each comment anchor kind
      (commentRangeStart/commentRangeEnd/commentReference) that would
      otherwise vanish out of an accepted w:del/w:moveFrom, per anchor kind
      rather than per comment id, so a kind already surviving elsewhere
      (e.g. duplicated across a w:moveFrom/w:moveTo pair) is dropped instead
      of duplicated; an id with nothing surviving anywhere is left to be
      removed as a whole and reported via AcceptedRevisions.removed_comment_ids
      for the caller to also orphan-check against comments.xml; raises
      RedlineError (naming the comment id) if a commentReference can't be
      safely relocated (shares a run with other content)
    - used by: cli

  inspect.py
    - imports: ooxml, package
    - exports: ParagraphInfo (incl. part field), inspect_document()
      (single part), inspect_package() (every editable text part,
      globally renumbered)
    - used by: cli

  validate.py
    - imports: comments, ooxml, package
    - exports: CheckResult, ValidationReport, check_zip_integrity(),
      check_tracking_enabled(), check_has_changes(),
      check_no_formatting_insertions(), check_max_deletion_length(),
      check_comments_consistent(), check_paragraph_count(),
      check_protect_numbers(), check_run_properties_preserved(),
      check_contains(), check_not_contains()
    - used by: cli

  word_verify.py
    - imports: errors, ooxml, package (stdlib: subprocess, hashlib, platform,
      shutil)
    - exports: WordVerifyResult, audit_declared_fonts(), verify_word()
    - macOS-only Word automation (via `osascript`) for layout/pagination
      verification, plus a static font-declaration audit (styles.xml +
      document.xml) that needs neither macOS nor Word. All subprocess calls
      go through an injectable `runner` so command construction and error
      handling are unit-testable without Word/macOS - see
      tests/unit/test_word_verify.py
    - used by: cli

  cli.py
    - imports: comments, validate, cleanup, errors, inspect, ooxml,
      package, text_ops, word_verify, typer
    - exports: app, main()
    - entry point: `docx-redline` (pyproject.toml [project.scripts])
```

## PowerPoint comment support

- `src/docx_redline/pptx.py`: PresentationML namespaces, relationship resolution,
  slide order, supported text/picture objects, and exact UTF-16 range selection.
- `src/docx_redline/pptx_comments.py`: modern author/comment parts, explicit
  slide extension relationships, text/object/slide anchors, strict batch input, and
  classic/modern comment listing. Depends on `pptx`, `package`, and `ooxml`.
- `src/docx_redline/pptx_validate.py`: modern anchor integrity and source-content
  preservation checks. Depends on `pptx` and `package`.
- `src/docx_redline/pptx_cli.py`: `pptx-redline` entry point; inspect, add-comment,
  add-comments-batch, list-comments, validate. Saves to new outputs and checks
  the serialized file before reporting success.
- `tests/unit/test_pptx.py`, `tests/integration/test_pptx_cli.py`: synthetic
  fixtures cover exact selection, Unicode, nonsequential slide file names,
  existing content, safe failure, and CLI round trips.

The existing `DocxPackage` ZIP mechanics are reused without invoking its
Word-specific discovery methods. Word commands and module paths stay intact.

## Documentation files

- `README.md` / `README-jp.md`: overview, setup, command table
- `docs/cli-reference.md`: per-command options and examples (split out of README.md)
