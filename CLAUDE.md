# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

LitmusTest fork of edX's **Open Response Assessment (ORA2)** XBlock
(`arbisoft/edx-ora2-1`). On top of upstream ORA it adds a **sandboxed,
multi-language code-execution environment** so ORA problems can accept and
auto-grade code submissions.

Package: `ora2` (see `setup.py`). Python XBlock + Backbone/CodeMirror frontend.

## Commands

```
make install        # python + js deps, then build js/css
make test           # quality + test-python + test-js
make quality        # jshint, eslint, pep8, pylint
make test-python    # coverage run manage.py test openassessment
make test-js        # Karma/Jasmine (runs render-templates first)
make javascript     # rebuild openassessment-*.min.js from js/src
make sass           # rebuild CSS
```

Running a single Python test: `coverage run manage.py test openassessment.xblock.test.<module>`.

## Architecture (code-execution feature)

- `openassessment/xblock/code_executor/` — the sandbox subsystem.
  - `interface.py` — abstract `CodeExecutor`.
  - `executors/mixins.py` — `ScriptedLanguageExecutorMixin` (interpreted),
    `CompiledLanguageExecutorMixin` (compile + run). `server_shell_mixin.py` for
    the non-epicbox "server shell" mode.
  - `config.py` — discovers executors by **reflection** over `CodeExecutor`
    subclasses; `factory.py` builds the id→config map and applies limits.
  - `constants.py` — `DEFAULT_LIMITS` + per-executor `LIMITS`.
  - Most executors run code in Docker via **epicbox**.
- `openassessment/xblock/job_sample_grader/code_grader.py` — `CodeGraderMixin`:
  grading, test cases (DB via `litmustest_djangoapps` → file fallback),
  question-attachment download + on-disk cache.
- `openassessment/xblock/submission_mixin.py` — XBlock handlers
  (`save_submission`, `fetch_code_execution_results`, `submit`, ...).
- `openassessment/xblock/tasks.py` — Celery tasks (async execution, cache
  cleanup).
- Frontend: `static/js/src/lms/oa_response.js` (CodeMirror editor, language
  dropdown, stub seeding, run/poll loop), `static/js/src/oa_server.js` (AJAX).

Full docs: `docs/index.rst` (code_executor, grading_model, request_flow,
frontend, dependencies).

## Key facts and gotchas

- **Edit JS sources, not bundles.** Change files under `static/js/src/`, then
  run `make javascript` to rebuild `openassessment-lms.min.js` /
  `openassessment-studio.min.js`. Commit source and bundle together — stale
  bundles have caused real bugs here.
- **Code execution is LMS-only** (needs `StudentModule`); handlers refuse under
  the CMS/Studio variant. It is **asynchronous** (Celery) and the browser polls
  `fetch_code_execution_results`.
- **Docker required** for epicbox executors; images are `litmustest/*`, built
  outside this repo.
- **`litmustest_djangoapps` is a hard runtime dependency** but is NOT in
  `requirements/`; it is provided by the host platform. So are
  `lms.djangoapps.courseware`, `edx_proctoring`, `submissions`. See
  `docs/dependencies.rst`.
- **Problem types:** "design problems" run once and are always correct;
  everything else is graded against test cases (`utils.is_design_problem`).
- Adding a language: subclass under `code_executor/executors/`, import it so
  reflection finds it, optionally add a `LIMITS` entry. See
  `docs/code_executor.rst`.

## Conventions

- Branches: `<author>/<ticket>` (e.g. `abubakar/lt-1812`); PRs target
  `litmustest.develop`.
- Commits: `feat:` / `fix:` / `bugfix:` / `refactor:` / `revert:` prefixes.
- See `CONTRIBUTING.rst`.
