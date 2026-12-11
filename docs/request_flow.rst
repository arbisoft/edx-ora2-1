Request Flow (XBlock Handlers)
==============================

This document traces a code submission from the browser to the sandbox and
back. The handlers live in ``openassessment/xblock/submission_mixin.py`` and
the asynchronous tasks in ``openassessment/xblock/tasks.py``. The browser side
is in ``openassessment/xblock/static/js/src/lms/oa_response.js`` (see
`frontend.rst <frontend.rst>`_).

Two distinct actions
--------------------

A learner can **Run** code (try it against the public test cases without
committing) and **Submit** code (final answer). Running is asynchronous;
submitting grades the sample cases synchronously and schedules the staff cases.

Running code (asynchronous)
---------------------------

#. The browser calls the ``save_submission`` JSON handler with the editor
   contents and the chosen ``executor_id``.
#. ``save_submission`` guards the request:

   * refuses to run in the CMS/Studio variant (``SERVICE_VARIANT == 'cms'``) —
     code execution is LMS-only, because it needs per-student
     ``StudentModule`` state as scratch space;
   * refuses if a run is already in progress
     (``is_code_execution_in_progress``), and revokes any stale task.

#. It saves the response, clears previous results, decides whether staff
   (private) cases should run (``show_private_test_case_results`` and not a
   design problem), and — on transaction commit — enqueues the Celery task
   ``run_and_save_test_cases_output``, storing its ``task_id`` on the block.
#. The task runs the grader (see `grading_model.rst <grading_model.rst>`_) and
   writes the result back into block state.
#. Meanwhile the browser polls the ``fetch_code_execution_results`` handler.
   It returns an ``execution_state`` of ``running``, ``success`` or
   ``failure`` plus ``output.public`` (sample) and ``output.private`` (staff).
   Private output is stripped unless staff-case display is enabled. The browser
   stops polling when the state is no longer ``running``.

``save_submission`` → ``run_and_save_test_cases_output`` (async) → block state
→ ``fetch_code_execution_results`` (polled).

Submitting code (final)
-----------------------

#. The browser calls the ``submit`` JSON handler.
#. ``submit`` performs ORA workflow validation (single submission, not in
   Studio preview, timed-exam checks via ``ScheduledAssessment`` /
   ``ProctoredExamStudentAttempt``) and then calls ``submit_code_response``.
#. ``submit_code_response`` grades the **sample** cases synchronously
   (``grade_response(..., add_staff_output=False)``), stores the result as
   ``sample_run`` inside the submission answer, and creates the ORA submission.
#. It then schedules ``run_and_save_staff_test_cases`` (async) to grade the
   private cases and attach them to the submission.

The persisted submission ``answer`` has roughly this shape::

    {
      "executor_id": "server_shell-python:3.5.2",
      "problem_name": "Sample Coding Question 1",
      "submission": "print('asd')",
      "sample_run": { ...per-run result, see grading_model.rst... }
    }

Handler reference
-----------------

.. list-table::
   :header-rows: 1
   :widths: 34 16 50

   * - Handler
     - Kind
     - Purpose
   * - ``save_submission``
     - json_handler
     - Save response and start an async run of the test cases.
   * - ``fetch_code_execution_results``
     - handler
     - Poll for run state and public/private output.
   * - ``submit``
     - json_handler
     - Final submission; grades sample cases, schedules staff.
   * - ``auto_save_submission``
     - json_handler
     - Periodic autosave of the editor contents.
   * - ``update_editor_context``
     - json_handler
     - Persist the selected executor/editor context.
   * - ``save_files_descriptions``
     - json_handler
     - Save descriptions for uploaded files.

Celery tasks
------------

==========================================  ===========================================================
Task (``openassessment/xblock/tasks.py``)   Purpose
==========================================  ===========================================================
``run_and_save_test_cases_output``          Run the learner's code against cases for a *Run* action.
``run_and_save_staff_test_cases``           Grade private/staff cases after a submission.
``cleanup_question_attachments_cache``      Periodic: expire and size-cap the attachment cache.
==========================================  ===========================================================

Because execution is asynchronous and LMS-only, a worker with access to the
Docker daemon (for epicbox) must be running, and the ``fetch`` endpoint is the
only supported way for the browser to learn a run's outcome.
