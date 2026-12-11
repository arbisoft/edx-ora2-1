Code Execution Subsystem
========================

This document describes the sandboxed code-execution subsystem that the
LitmusTest fork adds on top of edX ORA2. It lets an ORA problem accept source
code from a learner, run it against test cases (or run it as-is for "design"
problems), and grade the result.

The code lives in ``openassessment/xblock/code_executor`` and is driven from
``openassessment/xblock/job_sample_grader/code_grader.py``.

Overview
--------

A submission is executed in three conceptual steps:

#. The grader (``CodeGraderMixin``) receives a submission together with an
   ``executor_id`` (for example ``python:3.12``) and the test cases / question
   attachments for the problem.
#. ``CodeExecutorFactory`` looks up the executor configuration for that id,
   applies the appropriate resource limits, and constructs the matching
   executor instance.
#. The executor runs the code inside a sandbox and returns a normalized result
   dict (``exit_code``, ``stdout``, ``stderr``, ``duration``, ``timeout``,
   ``oom_killed``).

Most executors sandbox code with `epicbox <https://github.com/StepicOrg/epicbox>`_,
which runs each submission in a short-lived, network-restricted, read-only
Docker container as an unprivileged ``sandbox`` user.

Key modules
-----------

``interface.py``
    Defines the abstract ``CodeExecutor`` base class. Every executor must
    inherit from it (directly or via a mixin) so that it is discovered
    automatically. It declares ``get_config()``, ``run_input(input)`` and
    ``run_input_from_file(name)``, and the ``create_id(language, version)``
    helper that builds the canonical ``"<language>:<version>"`` id.

``executors/mixins.py``
    Two reusable mixins that remove most per-language boilerplate:

    * ``ScriptedLanguageExecutorMixin`` — for interpreted languages. It writes
      the source to a file and runs the interpreter against it. Uses a single
      epicbox profile.
    * ``CompiledLanguageExecutorMixin`` — for compiled languages. It first runs
      a ``*-compile`` profile (raising ``CodeCompilationError`` on failure),
      then runs the produced executable with a separate read-only ``*-run``
      profile.

    Both use ``epicbox.working_directory()`` as a context manager, so executors
    must be used inside a ``with`` block (otherwise
    ``WorkingDirectoryNotInitializedException`` is raised).

``executors/server_shell_mixin.py``
    Variant used by the "server shell" executors, whose ids are prefixed with
    ``server_shell-`` (see ``CodeExecutorOption`` in
    ``openassessment/xblock/enums.py``). These run on the server shell rather
    than in epicbox and are surfaced separately from the epicbox executors.

``config.py``
    Discovers executors by reflection: ``get_all_code_executor_configs()``
    walks every subclass of ``CodeExecutor``, collects its ``get_config()``
    dict, and enforces that every executor has a unique, non-null ``id``.
    ``get_all_epicbox_profiles()`` flattens the epicbox profiles from all
    configs.

``factory.py``
    Calls ``epicbox.configure(...)`` with every discovered profile at import
    time and builds ``CODE_EXECUTOR_CONFIG_ID_MAP`` (id → config).
    ``CodeExecutorFactory.get_code_executor(...)`` resolves an id to an executor
    instance, selecting per-language limits from ``constants.LIMITS`` (falling
    back to ``DEFAULT_LIMITS``) unless explicit limits are passed.

``constants.py``
    ``DEFAULT_LIMITS`` and the per-executor ``LIMITS`` map (CPU time, real time,
    memory, process count).

``exceptions.py``
    ``CodeCompilationError`` and ``WorkingDirectoryNotInitializedException``.

Supported executors
--------------------

Epicbox (sandboxed Docker) executors. Limits are CPU seconds / real-time
seconds / memory MB:

.. list-table::
   :header-rows: 1
   :widths: 26 26 34 14

   * - Display name
     - Executor id
     - Docker image
     - Limits
   * - Python 3.12
     - ``python:3.12``
     - ``litmustest/code-executor-python:3.12``
     - 20 / 25 / 256
   * - Python 3.12 ML/Data
     - ``python-ml:3.12``
     - ``litmustest/code-executor-python-ml:3.12``
     - 60 / 65 / 1024
   * - Javascript (NodeJS 18.14.1)
     - ``javascript:nodejs-sqlite-18.14.1``
     - ``litmustest/code-executor-node-sqlite:18.14.1``
     - 20 / 25 / 384
   * - Java 19 (openjdk 19)
     - ``java:openjdk-19``
     - ``litmustest/code-executor-openjdk-sqlite:19-slim``
     - 35 / 40 / 768
   * - C++ 20 (g++ 9.3)
     - ``cpp:g++-9.3``
     - ``litmustest/code-executor-gpp-sqlite:9.3-focal-1``
     - 30 / 35 / 512
   * - Go 1.25.1
     - ``go:go-1.25.1``
     - ``litmustest/code-executor-golang:1.25.1-bookworm``
     - 30 / 35 / 512
   * - Kotlin 1.9.0
     - ``kotlin:1.9.0``
     - ``litmustest/code-executor-kotlin-sqlite:1.9.0``
     - 40 / 45 / 1024
   * - Dotnet 8.0
     - ``dotnet:8.0``
     - ``litmustest/code-executor-dotnet-sqlite:8.0``
     - 35 / 40 / 768
   * - Swift 6.0.3
     - ``swift:6.0.3-amazonlinux2``
     - ``litmustest/code-executor-swift-sqlite:6.0.3-amazonlinux2``
     - 35 / 40 / 768
   * - PHP 8.3.3
     - ``php:8.3.3``
     - ``stepik/epicbox-php:8.3.3``
     - 20 / 25 / 256
   * - React (ReactJS 19 + NodeJS 24 + tsx)
     - ``reactjs:reactjs-19-node-24``
     - ``litmustest/react-code-executor:node-24-slim``
     - 20 / 25 / 256
   * - Text Paragraph
     - ``text:alpine-3.21``
     - ``litmustest/text-executor-alpine:3.21``
     - 20 / 25 / 256

Any executor id not present in ``LIMITS`` falls back to ``DEFAULT_LIMITS``
(30 s CPU, 35 s real time, 512 MB, unlimited processes).

Server-shell executors (prefixed ``server_shell-``, run on the server shell
rather than epicbox): ``Python 3.5``, ``Java 8``, ``Javascript (NodeJS 12)``,
``C++ 17``.

.. note::

   The React executor expects a ``test-runner.jsx`` harness to be present in
   the grader data directory; it runs the learner's ``solution.jsx`` through
   ``tsx``. See ``executors/react_code_executor.py``.

Resource limits
---------------

Limits are expressed as a dict with ``cputime`` (seconds), ``realtime``
(seconds), ``memory`` (megabytes), and ``processes`` (``-1`` for unlimited).
Compiled languages and memory-hungry runtimes (Kotlin, Java, .NET, the ML
Python image) are given larger budgets. To override limits for a single run,
pass ``limits=`` to ``CodeExecutorFactory.get_code_executor(...)``.

Question attachments and caching
--------------------------------

Problems may ship attachment files that the execution environment needs
(datasets, fixtures, etc.). ``CodeGraderMixin`` downloads these per question
and caches them on disk to avoid repeated fetches:

* Cache directory: ``/tmp/question_attachments_cache`` (``CACHE_DIR``).
* Files expire after ``CACHE_EXPIRY_DAYS`` (default 1 day).
* Total cache size is capped at ``MAX_CACHE_SIZE_MB`` (default 500 MB);
  oldest files are evicted first.
* The Celery task ``cleanup_question_attachments_cache`` (in
  ``openassessment/xblock/tasks.py``) removes expired files and enforces the
  size cap on a schedule.

Adding a new executor
---------------------

#. Create a module under ``openassessment/xblock/code_executor/executors/``.
#. Define a class that inherits ``CodeExecutor`` plus the appropriate mixin
   (``ScriptedLanguageExecutorMixin`` or ``CompiledLanguageExecutorMixin``).
#. Set ``docker_image``, ``language``, ``version``, ``display_name``, and
   ``id = CodeExecutor.create_id(language, version)``. For compiled languages,
   also set the compile/run command templates.
#. Import the module so the class is loaded (reflection only finds classes that
   have been imported).
#. Optionally add a matching entry to ``LIMITS`` in ``constants.py`` keyed by
   the executor id; otherwise ``DEFAULT_LIMITS`` applies.

Because registration is purely by subclass reflection, duplicate or missing
ids are rejected at startup (``config.get_all_code_executor_configs``).
