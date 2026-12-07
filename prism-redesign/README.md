# PRISM frontend redesign — ฉบับอ่านสั้น

Branch: `ui/edition`, cut from `main` at `20b7d59`.
Commits: `be75619` (redesign) and `f1a505c` (static study-page fix).
Nothing is merged or deployed; `main` is untouched.

**Push blocked:** this sandbox's GitHub token is read-only. `git ls-remote` (read)
works, `git push` and `gh api .../git/blobs -X POST` both return 403
("Resource not accessible by integration"). Apply the patches below on a machine
with write access, or reconnect GitHub with a write-scoped token.

## Apply

```bash
git checkout -b ui/edition 20b7d59
git am 0001-*.patch 0002-*.patch
git push -u origin ui/edition
```

Both patches touch only `web/`.

## What changed

- Whole of `web/` rewritten as one editorial page: masthead, snapshot status
  strip, two-line headline, four budget buttons, three reading modes, search +
  filter disclosure, brief head with a budget meter, numbered story rail with
  per-story cost and running total, and an end cap.
- Each story says in words what the source supports (forecast / news report /
  measurement / several reports), with provenance, licence, citations and
  related stories inside one disclosure per story.
- Reading ticker while inside the edition: progress, next unread story, budget.
- Read state `prism.read.v2`, importing legacy `prism.read.v1`.
- Study pages rebuilt inside the same system; all test hooks kept. `study.html`
  now loads `static-config.js`, so packets resolve on a static host.
- Self-hosted Noto Sans/Serif Thai + Latin subsets (196 KB) replace
  Geist/Hedvig; `web/fonts/FONTS.txt` updated. `menu.js`, `dropdown.css` removed.

## Verified

- `python -m unittest`: 73 tests pass (after installing numpy, onnxruntime,
  tokenizers, which were missing in this sandbox).
- `export_static.py`: 27 events → 4/7/13/19 cards for 3/5/10/15 minutes.
- Static export under `default-src 'self'` CSP, real Chrome at 320/360/390/1440:
  no page errors, no failed same-origin requests, ARIA audit clean, no
  horizontal overflow, keyboard order and 2px focus rings, dark/light/English,
  reduced motion, failed feed keeps the last snapshot labelled as old,
  ticker/next/end-cap flow, study flow completes to "จบการทดลอง".

See `shots/` for the screenshots named in the hand-off.
