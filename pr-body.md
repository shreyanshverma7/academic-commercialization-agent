## Problem

On the comparison at 640 px and under, the numbers are right-aligned but the headings "A" and "B" stayed on the left: at 390 px each heading stood 35 px from the end of the column its numbers keep to. "B − A" broke into two lines whenever every difference was narrower than the heading ("0", "+1"), which made the heading row 62 px high instead of 43. The words on Swap and Back to run A started 17 px from the left edge of buttons that each fill half the row.

## Change

- `web/static/css/result.css`, phone rules: the headings of A, B and "B − A" are right-aligned and kept on one line. The first column's heading stays on the left.
- `web/static/css/workbench.css`, phone rules: the comparison's two buttons centre their words, as the run's buttons do.
- `e2e/compare_smoke.py`: the phone view is walked at 390 and 320 px in English and Chinese. Each heading must end within 1 px of every number under it and be on one line, and each button's words must have the same space on both sides within 2 px.

With the fixture's "+12.5" the last column is wider than its heading and cannot break, so the journey also writes a fourth run that scores as A does and repeats the checks where every difference is "0". That is the view in which "B − A" broke.

## Validation

Before and after at 390 px:

![Before and after at 390 px, English](https://raw.githubusercontent.com/shreyanshverma7/academic-commercialization-agent/40f13df35add0ba90fdd4887f6d29d67dd15a1bc/before-after-390-en.png)

![Before and after at 390 px, Chinese](https://raw.githubusercontent.com/shreyanshverma7/academic-commercialization-agent/40f13df35add0ba90fdd4887f6d29d67dd15a1bc/before-after-390-zh.png)

- `uv run --group e2e python -m e2e.compare_smoke` passes.
- Re-injection: without the alignment, without `white-space: nowrap`, and without the centring, the smoke fails each time (the nowrap one only on the fourth run's view).
- 1440 px: every element inside the comparison pane has the same box before and after, in English and Chinese. Both rules are inside the existing `max-width: 640px` blocks.
- `uv run pytest -q -m "not experiment" -n auto`: 8217 passed, 2 skipped, 1 failed in parallel only (`tests/test_saved_source_receipt_app.py::test_same_origin_and_absent_origin_supported`); that file passes when run serially (167 passed). I did not run the `experiment` tests.
- `ruff check .` and the narrow `pylint` set pass.

### One thing the issue did not expect: English at 320 px

The issue's "nothing scrolls sideways" holds for the page at both widths, and for the table in every view except English at 320 px. There the table already scrolls inside its `.table-wrap` on `main`: the row names' longest words ("Manufacturing"), the numbers and the padding are wider than the wrapper.

| English, 320 px, table needs / wrapper has | `main` | this PR |
|---|---|---|
| fixture pair (+12.5) | 321 / 278 px | 321 / 278 px |
| every difference "0" | 290 / 278 px, heading on three lines | 313 / 278 px, heading on one line |

So keeping "B − A" on one line costs 23 px in that one view. The smoke holds the wrapper everywhere else and says why it leaves this view out. Making the table fit there needs either row names that break inside a word or tighter cell padding; I tried `overflow-wrap: anywhere` on the row names and it fits but reads badly ("Evidenc / e"). I left it out as beyond this issue, and can add it here or take it as a separate issue, whichever you prefer.

A side effect at 390 px in English: with the heading on one line the first column is a little narrower, so "Market accessibility" now takes two lines, as "Technology readiness" already did.

## Checklist
- [x] I ran the relevant checks before and after the change (see [CONTRIBUTING.md](https://github.com/shuxiachai/academic-commercialization-agent/blob/main/CONTRIBUTING.md#checks-before-and-after-a-change)).
- [x] No credentials or private files are included.
- [x] This PR is focused on one change.
- [x] The PR is one commit, and its message has no Co-Authored-By or tool-signature lines.
- [x] If it resolves an issue, the commit message ends with `Fixes #<issue number>`.
