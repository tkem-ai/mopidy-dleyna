# Code Review — Mopidy-dLeyna 3.0.1

**Date:** 2026-12-25
**Reviewed:** `develop` at `a573205` ("Prepare v3.0.1.", not yet tagged) plus this
review commit; `__version__` 3.0.1.

**CI status:** All default `tox` environments pass locally on CPython 3.13.12 (`py`:
51 passed, also on 3.14.4) with Mopidy 4.0.5; not run locally on 3.15 and not run
against a real dLeyna server. GitHub Actions is green on 3.13, 3.14 and 3.15 for
`a573205`; not run yet for this review commit. `tox -e pyright` fails with 58 errors
(Code #4). **Coverage:** 59 % with branches; `translator.py` and `playback.py` are at
100 %, `library.py` at 92 %, but `backend.py` (0 %), `client.py` (27 %) and `util.py`
(60 %) are barely exercised, since `dbus` is stubbed in tests.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Low | `library.py` `get_images` | A URI without a media server (e.g. `dleyna:foo`) raises `TypeError`, since `parts.authority` is `None` and the grouping loop (lines 99–102) is outside any `try`; images for all other URIs in the call are lost, too. Probed with a mock client. |
| 2 | Low | `playback.py` `translate_uri` | `obj["URLs"][0]` is evaluated outside the `try`, so an object with a missing or empty `URLs` property raises `KeyError` or `IndexError` instead of returning `None`. Probed with a mock client; whether real servers send this is unverified. |
| 3 | Low | `client.py` `__main__` | `python -m mopidy_dleyna.client` cannot work on Python 3: it imports the static `gobject` module of PyGObject 2 (line 268) instead of `gi.repository.GLib`. The failing import was checked on its own, not the whole script, since `dbus-python` is not installed in the test environment. |
| 4 | Low | whole package, `tests/` | pyright `standard` reports 58 errors: Mopidy 4's typed models (`Uri`, `ReleaseDate`, `DurationMs`, `tuple` artists and search results) reject plain values, `self.backend.client` is unknown on `backend.Backend`, `root_directory.uri` is optional, and `dbus` cannot be resolved in the tox environment. Blocks adding `pyright` to the envlist. |

## Tests — Gaps

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | `dLeynaBackend` (session bus detection, start and stop), `dLeynaClient` (`SortCaps` filtering, `Servers` signals; only `urimapper` is tested) and `util.Future.fromdbus()` have no tests. |
| 2 | Low | `iterate()` ending a listing on an error after the first page (line 52) is untested; `tests/test_errors.py` covers errors on the first page only. |
| 3 | Low | The error paths in Code #1 and #2 are untested. |
| 4 | Info | Two `DeprecationWarning`s come from `mopidy.types` at import time, not from this package. |
