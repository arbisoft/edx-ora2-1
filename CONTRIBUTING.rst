Contributing to LitmusTest ORA2
===============================

This guide describes how changes are made in **this fork**
(``arbisoft/edx-ora2-1``). It reflects the conventions actually used in the
repository's history; adjust it if the team's process changes.

For what the project is and how to install/test it, see the
`README <README.rst>`_. For architecture, see `docs/index.rst <docs/index.rst>`_.

Branches
--------

* ``master`` — upstream-tracking / main line.
* ``litmustest.develop`` — the active integration branch for this fork; feature
  branches are merged here via pull request.

Create a feature branch named ``<author>/<ticket>``, matching the ticket id,
for example::

    abubakar/lt-1812
    mujtaba/LTK-116-dotnet-executor

Open the pull request against the integration branch (``litmustest.develop``)
unless told otherwise.

Commit messages
---------------

Use a short, imperative subject prefixed with the type of change. The types
used in this repo are:

* ``feat:`` — a new capability (e.g. a new language executor).
* ``fix:`` / ``bugfix:`` — a bug fix.
* ``refactor:`` — a change with no behavior change.
* ``revert:`` — reverting a previous change.

Example::

    feat: add ReactJS and Text language support

Reference the ticket (``LT-####`` / ``LTK-###``) in the subject or body where
relevant.

Before you open a pull request
------------------------------

Run the checks locally and make sure they pass::

    make quality      # jshint, eslint, pep8, pylint
    make test-python  # Django/Python unit tests
    make test-js      # Karma/Jasmine JS tests

Or everything at once with ``make test``. See the `Makefile <Makefile>`_ for the
full list of targets.

Working on the frontend
-----------------------

Edit the JavaScript **sources** under
``openassessment/xblock/static/js/src/`` — never the built bundles. After
changing JS, rebuild the minified bundles so they are committed in step with
the source::

    make javascript

Several bugs in this repo's history came from a bundle that was out of sync with
its source; keep them in step. Rebuild CSS from SASS with ``make sass``.

Adding a language executor
--------------------------

See `docs/code_executor.rst <docs/code_executor.rst>`_ ("Adding a new
executor"). In short: add a subclass under ``code_executor/executors/``, import
it so reflection finds it, and optionally add a tuned entry to ``LIMITS``.

Pull requests
-------------

* Keep a PR focused on one ticket / change.
* Include tests for new behavior where practical.
* Ensure ``make test`` passes and any rebuilt bundles are committed.
* Note any new runtime dependency or Docker image (see
  `docs/dependencies.rst <docs/dependencies.rst>`_).

Reporting security issues
-------------------------

Do not file security issues in public. Report them privately to the maintainers
of this fork.
