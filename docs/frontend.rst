Frontend (Code Editor)
======================

This document covers the learner-facing code editor added by the fork. The
logic is in ``openassessment/xblock/static/js/src/lms/oa_response.js``; the AJAX
layer is ``openassessment/xblock/static/js/src/oa_server.js``.

.. note::

   The ``*.js`` files under ``static/js/src`` are the sources. The browser
   loads the built bundles ``openassessment-lms.min.js`` and
   ``openassessment-studio.min.js``, which are regenerated with
   ``make javascript``. Edit the sources, not the bundles.

The editor
----------

The response view wraps the answer ``<textarea>`` in a `CodeMirror
<https://codemirror.net/>`_ instance (``window.CodeMirror.fromTextArea``) to
provide syntax highlighting and a code-friendly input. Prism is used for
read-only syntax highlighting elsewhere.

Language selection
------------------

The learner chooses a runtime from the ``#submission__answer__executor_id``
``<select>``. Each ``<option>`` carries:

* ``value`` — the executor id (e.g. ``python:3.12``), sent to the backend as
  ``executor_id``;
* ``data-executor-language`` — the bare language (e.g. ``python``), used by the
  UI to pick the editor mode.

Helpers: ``getExecutorID()`` reads the selected value; ``getLanguage()`` reads
the ``data-executor-language`` of the selected option.

On change (``langChange``), ``updateEditorMode(language)`` maps the language to
a CodeMirror mode:

.. list-table::
   :header-rows: 1
   :widths: 30 40

   * - Language
     - CodeMirror mode
   * - python / python-ml
     - ``{name: "python", version: 3}``
   * - java
     - ``text/x-java``
   * - cpp
     - ``text/x-c++src``
   * - dotnet
     - ``text/x-csharp``
   * - kotlin
     - ``text/x-kotlin``
   * - php
     - ``text/x-php``
   * - swift
     - ``text/x-swift``
   * - go
     - ``text/x-go``
   * - javascript / reactjs
     - ``text/javascript``
   * - text
     - ``text/plain``

The available executors are populated from the backend
(``get_code_grader_context``), which exposes either the server-shell or the
epicbox set depending on the block's ``executor`` option. Per-question and
per-assessment language restrictions (``allowed_languages``) further filter the
list (see ``job_sample_grader/utils.py``).

Starter / stub code and "show file read code"
----------------------------------------------

The answer ``<textarea>`` carries two data attributes rendered by the backend:

* ``stub`` — a JSON map of ``language → starter code`` specific to the question;
* ``show_file_read_code`` — the boolean authoring flag (see
  `ADR 0001 <decisions/0001-show-input-file-read-code.rst>`_; the XBlock field
  is ``show_file_read_code``).

When the flag is ``True`` and the editor is still empty or still holds a
default/stub snippet, switching language replaces the contents with
``stub[language]`` if present, otherwise a built-in default snippet for that
language (``defaultCodes``). This seeds the editor with sample file-reading code
so learners are not starting from a blank buffer. The React default is a JSX
component; the ``text`` option gets a plain-text prompt (no execution).

Run / submit lifecycle (browser side)
--------------------------------------

The editor mirrors the two backend actions (see
`request_flow.rst <request_flow.rst>`_):

#. **Run** — ``oa_server.saveSubmission`` POSTs to ``save_submission`` with the
   code and ``executor_id``. If no language is selected, the UI shows
   "Please select a language from the list" and stops.
#. **Poll** — ``pollCodeExecutionStatus`` calls
   ``oa_server.fetchCodeExecutionResults`` (``fetch_code_execution_results``)
   on a timer, rendering public/private results, and stops once
   ``execution_state`` is no longer ``running``.
#. **Submit** — ``oa_server.submit`` POSTs to the ``submit`` handler for the
   final answer.
#. **Autosave** — a timer periodically calls ``auto_save_submission``;
   ``update_editor_context`` persists the selected executor.

Relevant ``oa_server.js`` endpoints: ``save_submission``,
``fetch_code_execution_results``, ``submit``, ``auto_save_submission``,
``update_editor_context``.
