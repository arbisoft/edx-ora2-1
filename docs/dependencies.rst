Dependencies and Integration
============================

This document lists the external packages the fork relies on at runtime beyond
the standard Open edX ORA dependencies, and how the XBlock integrates with
them. It matters most when standing up or debugging an environment, because
some of these imports are **not** declared in ``requirements/`` — they are
provided by the surrounding Open edX platform at deploy time.

litmustest_djangoapps (required)
--------------------------------

The code-grading features depend on a separate LitmusTest Django app,
``litmustest_djangoapps``. It is imported directly but is **not** listed in this
repository's ``requirements/*.txt`` / ``setup.py``; it must already be installed
and on the Python path in the environment that runs this XBlock (i.e. provided
by the host platform). If it is missing, the affected modules fail to import.

What is used, and where:

.. list-table::
   :header-rows: 1
   :widths: 48 52

   * - Import
     - Used by
   * - ``core.models.Question``
     - ``job_sample_grader/utils.py`` — problem metadata, ``sub_category``,
       ``stub``, ``allowed_languages``, attachments.
   * - ``core.models.AssessmentQuestionXblockMapping``
     - ``job_sample_grader/code_grader.py`` — maps a block usage key to its
       ``Question`` (source of DB test cases).
   * - ``core.models.ScheduledAssessment``
     - ``submission_mixin.py``, ``job_sample_grader/utils.py`` — timed-exam
       checks and per-assessment ``allowed_languages``.
   * - ``core.celery_tasks.add_rubric_score_in_reports.add_rubric_scores_in_reports``
     - ``staff_assessment_mixin.py`` — pushes rubric scores into LitmusTest
       reports.

Files that import it: ``staff_assessment_mixin.py``, ``submission_mixin.py``,
``job_sample_grader/utils.py``, ``job_sample_grader/code_grader.py``.

.. note::

   **TODO (repo-external):** record where ``litmustest_djangoapps`` lives (repo
   URL), which version/commit this fork targets, and how it is installed in each
   environment. These facts are not derivable from this repository.

Open edX platform (provided at runtime)
---------------------------------------

The XBlock also imports modules that only exist inside a running Open edX
(LMS/CMS) deployment, not from this repo's requirements:

* ``lms.djangoapps.courseware.models.StudentModule`` — per-student state used as
  scratch space for asynchronous code execution (``submission_mixin.py``).
* ``edx_proctoring.models.ProctoredExamStudentAttempt`` — timed/proctored exam
  status checks (``submission_mixin.py``).
* ``submissions`` API — the ORA submissions store.

Because of ``StudentModule``, code execution is **LMS-only**: the handlers
refuse to run under the CMS/Studio variant
(``SERVICE_VARIANT == 'cms'``). See `request_flow.rst <request_flow.rst>`_.

Docker (required for epicbox)
-----------------------------

The default (epicbox) executors run learner code in Docker containers, so the
host running the grader/worker needs a working Docker daemon and access to the
``litmustest/code-executor-*`` images. The images are built and published
outside this repository. See `code_executor.rst <code_executor.rst>`_.

.. note::

   **TODO (repo-external):** document where the executor Docker images are
   built/published and how a deployment makes them available to epicbox.

Celery (required for execution)
-------------------------------

Code execution and the attachment-cache cleanup run as Celery tasks
(``openassessment/xblock/tasks.py``). A worker with Docker access must be
running. The cache-cleanup task is periodic.

.. note::

   **TODO (repo-external):** document the Celery beat schedule used to run
   ``cleanup_question_attachments_cache`` in each environment.

Declared Python/JS dependencies
--------------------------------

Ordinary libraries are pinned in ``requirements/`` (Python) and ``package.json``
(JS). The code-execution subsystem additionally uses `epicbox
<https://github.com/StepicOrg/epicbox>`_ and ``requests``; the editor uses
CodeMirror and Prism on the frontend. Install everything with ``make install``.
