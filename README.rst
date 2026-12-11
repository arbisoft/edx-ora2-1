LitmusTest ORA2 (Open Response Assessment)
==========================================

This repository is the LitmusTest fork of edX's `Open Response Assessment
(ORA2) <https://github.com/openedx/edx-ora2>`_ XBlock. In addition to the
upstream ORA functionality (self / peer / staff assessment, rubrics, file
uploads, etc.), this fork adds a **sandboxed, multi-language code-execution
environment** so that ORA problems can accept and automatically grade source
code submissions.

Because it is a fork, most of the upstream ORA concepts and the general
developer workflow still apply. The sections below describe what is specific
to this fork; see `Upstream documentation`_ for the rest.

What this fork adds
-------------------

* A pluggable **code execution subsystem** (``openassessment/xblock/code_executor``)
  that runs learner-submitted code inside sandboxed Docker containers using
  `epicbox <https://github.com/StepicOrg/epicbox>`_.
* Support for many languages and runtimes out of the box — Python (incl. an
  ML/data variant), JavaScript/Node.js, Java, C++, Go, Kotlin, .NET, PHP,
  Swift, React (tsx), and a plain-text "Text Paragraph" executor.
* Per-language resource limits (CPU time, wall-clock time, memory, processes).
* **Question attachments** that are made available to the execution environment,
  with on-disk caching and a periodic cleanup task.
* A "show file read code" authoring option that seeds the editor with sample
  code for reading an input file in the selected language.

For an architecture overview of the execution subsystem, the full list of
supported languages, their limits, and how to add a new executor, see
`docs/code_executor.rst <docs/code_executor.rst>`_. Design notes live under
`docs/decisions/ <docs/decisions/>`_.

Installation
------------

A working Docker daemon is required for the code-execution subsystem; the
language images referenced in the executor configs must be available to the
host running the grader.

Install Python packages, Node packages, and build the static assets::

    make install

The individual steps are also available as ``make install-python``,
``make install-js``, and ``make install-test``. Static JS/CSS is (re)built with
``make javascript`` and ``make sass``.

Tests and quality checks
------------------------

Run the full suite (lint + Python + JS)::

    make test

Or the individual targets::

    make quality      # jshint, eslint, pep8, pylint
    make test-python  # Django/Python unit tests via coverage
    make test-js      # Karma/Jasmine JS tests

Acceptance and accessibility tests require a functioning sandbox::

    make test-acceptance
    make test-a11y

See the `Makefile <Makefile>`_ for the complete list of targets (translations,
requirement upgrades, etc.).

Upstream documentation
----------------------

This fork tracks edX ORA2. For general ORA concepts and authoring, the upstream
resources remain the best reference:

* Open edX ORA documentation: https://docs.openedx.org/
* Upstream repository: https://github.com/openedx/edx-ora2

License
-------

The code in this repository is licensed under version 3 of the AGPL unless
otherwise noted. Please see ``LICENSE`` for details.

Reporting Security Issues
-------------------------

Please do not report security issues in public. Report them privately to the
maintainers of this fork.
