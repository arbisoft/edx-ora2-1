LitmusTest ORA2 Documentation
=============================

Developer documentation for the LitmusTest fork of edX ORA2. For an overview
of the fork and how to install and test it, start with the top-level
`README <../README.rst>`_.

Architecture
------------

The backend-to-frontend picture of the code-execution feature:

* `Code Execution Subsystem <code_executor.rst>`_ — the sandboxed,
  multi-language grader: interfaces, executor discovery, resource limits,
  question attachments, and how to add a new language.
* `Grading Model <grading_model.rst>`_ — design vs test-case problems, where
  test cases come from, scoring, and output comparison.
* `Request Flow (XBlock Handlers) <request_flow.rst>`_ — how a Run/Submit from
  the browser reaches the sandbox and back, including the Celery tasks.
* `Frontend (Code Editor) <frontend.rst>`_ — the CodeMirror editor, language
  selection, starter/stub code, and the run/submit lifecycle in the browser.

Dependencies and integration
-----------------------------

* `Dependencies & Integration <dependencies.rst>`_ — the external packages this
  fork expects at runtime (notably ``litmustest_djangoapps`` and the Open edX
  platform) and how the XBlock plugs into them.

Contributing
------------

* `Contributor Guide <../CONTRIBUTING.rst>`_ — branch naming, commit/PR
  conventions, and how to run the checks before opening a pull request.

Architecture decisions
-----------------------

Design decisions are recorded as ADRs under `decisions/ <decisions/>`_:

* `0001 — Show input file read code in the editor
  <decisions/0001-show-input-file-read-code.rst>`_
