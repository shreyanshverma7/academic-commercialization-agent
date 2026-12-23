## Problem
The sample reader, the privacy page, the "not found" page and the workbench have a button for the light or dark theme, and the landing page has none. A visitor who chose dark on `/samples` gets a dark landing page and can't change it back there. The landing and the workbench are one document, the workbench's button is in the hidden sidebar, and `theme.js` handled a single `#theme-toggle`. Fixes #1240.

## Change
- `theme.js` paints every button marked `data-theme-toggle`, and a press on one repaints them all. The existing buttons carry the mark on `index.html`, `samples.html`, `privacy.html` and `not_found.html`.
- `index.html` has the button in the landing's menu, between the language choice and **Sign in**, with the same icons and names as in `samples.html` (`#landing-theme-toggle`).
- Its name follows `#landing-lang`: that select already passes its change on to `#ui-lang`, which `theme.js` listens to.

Two things outside the issue's expected scope, both needed for the second button:
- `base.css` chose the moon or the sun by `#theme-toggle`. It now does so by `[data-theme-toggle]`, so the landing's button gets its icon the same way (the assertions in `tests/test_web_chrome.py` follow). `landing.css` needed no change: the menu already fits.
- The landing's capture of a finished assessment is one file per theme and followed only the system's theme. With a button on the same page it would have stayed light on a page just turned dark, so `showLanding` in `app.js` also watches `<html data-theme>`.

Alternative considered: copying the five icon rules into `landing.css` for `#landing-theme-toggle`, which keeps `base.css` untouched but leaves two sets of rules to keep in step.

Limitation: the smoke changes the language with Right and Left on the closed select, which Chromium does on Linux and Windows (where CI runs it), not on macOS.

## Validation
- `uv run pytest -q tests/test_web_chrome.py tests/test_chinese_interface.py tests/test_landing_page.py`: passed.
- `uv run --group e2e python -m e2e.keyboard_smoke`: passed, with the new landing journey in the light and the dark scheme. Enter on the button switches the theme, the sidebar's button and the capture change with it, the name turns Chinese with `#landing-lang`, the menu stays on one row with no sideways scroll at 390 and 320 px in both languages, and the choice holds after a reload, on `/samples` and in the workbench after signing in.
- `browser_smoke`, `language_smoke`, `account_smoke` and `source_locator_production_smoke`: passed.
- Full `uv run pytest -q`, Ruff and the Pylint set: passed, except `tests/test_saved_source_app.py::test_factory_import_is_inert_and_production_has_no_new_route`, which fails the same way on unchanged `main` under my local Python 3.13.
- Re-injection: with `main`'s `theme.js` put back, the new tests in `tests/test_chinese_interface.py` fail.

Before and after, 390 px:

| Light | Dark |
|---|---|
| ![390 px, light](https://raw.githubusercontent.com/shreyanshverma7/academic-commercialization-agent/dc3750a3533da3f31c482706d69fde4249a1c38f/landing-390-light.png) | ![390 px, dark](https://raw.githubusercontent.com/shreyanshverma7/academic-commercialization-agent/dc3750a3533da3f31c482706d69fde4249a1c38f/landing-390-dark.png) |

Before and after, 1440 px:

![1440 px, light](https://raw.githubusercontent.com/shreyanshverma7/academic-commercialization-agent/dc3750a3533da3f31c482706d69fde4249a1c38f/landing-1440-light.png)
![1440 px, dark](https://raw.githubusercontent.com/shreyanshverma7/academic-commercialization-agent/dc3750a3533da3f31c482706d69fde4249a1c38f/landing-1440-dark.png)

## Checklist
- [x] I ran the relevant checks before and after the change (see [CONTRIBUTING.md](https://github.com/shuxiachai/academic-commercialization-agent/blob/main/CONTRIBUTING.md#checks-before-and-after-a-change)).
- [x] No credentials or private files are included.
- [x] This PR is focused on one change.
- [x] The PR is one commit, and its message has no Co-Authored-By or tool-signature lines.
- [x] If it resolves an issue, the commit message ends with `Fixes #<issue number>`.
