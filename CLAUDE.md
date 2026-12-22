# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A Python command that serves a local web page with a git repo's branch graph and draws rebased or squashed commits as linked to their originals.
`README.md` explains the options, the features and how copies are found.

## Commands

```bash
uv run git-graph-server [path] --no-open               # serve a repo (default: current folder)
uv run python -m unittest discover tests               # all tests
uv run python -m unittest discover tests -k test_graph # tests by name
uv build                                               # wheel and sdist into dist/
```

- There is no linter. `python -m unittest tests.test_server` fails because that file imports `test_rebase` directly; use `discover` with `-k`.
- To try your edits on another repo, use `uv run --project` (README, "Develop"); `uvx --from` keeps an old build.
- CI runs the tests on Linux, macOS and Windows with Python 3.10 to 3.13, so keep the code valid for 3.10. The package has no dependencies.

## Releases

A push to `main` only runs CI. A `v*` tag tests, builds, publishes to PyPI and creates a GitHub release. The tag must match `version` in `pyproject.toml`, and
`CHANGELOG.md` needs an entry. Tag only when the user asks.

## Architecture

**Three files.** `cli.py` has the options and the HTTP server, `git.py` runs `git` and `gh` and parses their output, and `static/index.html` is the whole page: styles, markup and one
script, with no build step. The server only reads the repo and listens on 127.0.0.1.

**Loading.** The page draws the graph from `/api/graph`, then fetches `/api/prs`. A failure there is returned as an `error` field with status 200, because the graph must work
without `gh`. Commit details, diffs and PR text are fetched on demand.

**Links between copies** are made in two places. `rebase_links()` in `git.py` matches commits by content or by author, date and subject. `applyPRs()` in the page then confirms those links with PR data
and adds the ones only GitHub knows. `commits()` and `patch_ids()` must list the same commits: same order and limit.

**Drawing.** `hiddenSet()` picks the commits to hide, `simplify()` reconnects what remains, `layout()` assigns lanes and `render()` draws.

**A new view setting** must be added to `KNOWN`, `syncURL()` and `applyURLView()` or `applyURLData()`. A URL with any known key is taken as the full view, and a missing key means the default.

**Input checks.** Commit ids must match `SHA_RE` before they reach git, and only a number reaches `gh`. Keep this for new routes: it stops a value from being read as an option.

**Tests.** `test_page.py` only checks that the script parses, needs Node (skipped without it) and expects exactly one plain `<script>` tag. Nothing tests the page's
behaviour, so check changes in a browser. `test_github.py` uses canned `gh` output; the other tests create temporary repos.
