Grading Model
=============

This document describes how a code submission is graded once it reaches the
backend. The logic lives in
``openassessment/xblock/job_sample_grader/code_grader.py``
(``CodeGraderMixin``) and ``openassessment/xblock/job_sample_grader/utils.py``.

For how a request gets to the grader, see `request_flow.rst <request_flow.rst>`_.
For the sandbox that actually runs code, see `code_executor.rst <code_executor.rst>`_.

Problem types
-------------

There are two kinds of coding problem, and they are graded differently:

Test-case problems
    The learner's program is run once per test case. Its stdout is compared
    against the expected output and the case is marked correct or incorrect.

Design problems
    There are no pass/fail test cases. The program is run once (with empty
    input) and its output is captured and shown; the run is always recorded as
    "correct". Used for open-ended / design submissions.

A problem is treated as a design problem when its ``Question`` has
``sub_category == "design_problem"``, or (as a fallback) when its title ends
with ``"design problem"``. See ``utils.is_design_problem``.

Sample vs staff runs ("run types")
----------------------------------

Each problem can carry two sets of test cases, selected by ``run_type``:

* ``sample`` — public cases. Run synchronously when the learner submits, and
  their results are shown to the learner.
* ``staff`` — private cases. Run asynchronously after submission; results are
  only shown when ``show_private_test_case_results`` is enabled for the block
  (and never for design problems).

``CodeGraderMixin.grade(..., add_staff_cases=True)`` runs both; the entry point
``grade_response(data, problem_name, add_staff_output=...)`` returns either the
sample result alone or both.

Where test cases come from
--------------------------

Test cases are resolved in ``run_code()`` in this order:

#. **From the question model (preferred).** If an
   ``AssessmentQuestionXblockMapping`` row exists for the block's usage key, the
   linked ``Question.metadata`` JSON is read by ``read_test_cases_from_db()``.
   Each run type maps to a dict of cases keyed by case number::

       {
         "sample": {
           "1": {"input": "2\n3\n", "output": "5\n", "points": 1},
           "2": {"input": "...",    "output": "...",  "points": 2}
         },
         "staff": { ... }
       }

   ``points`` is optional and defaults to ``1``. Each case's input and expected
   output are written to temporary ``.in`` / ``.out`` files under
   ``/tmp/grader_data/`` for the executor to consume.

#. **From disk (fallback).** If there is no question mapping,
   ``read_test_cases_from_file()`` globs
   ``/grader_data/<problem_name>/<run_type>/<n>/{input.in,output.out}``.
   File-sourced cases do not support per-case ``points`` (always ``1``).

Running and scoring
-------------------

``run_code()`` builds the combined file list (test-case input files plus any
`question attachments <code_executor.rst>`_), constructs the executor via
``CodeExecutorFactory``, and then, inside the executor context manager, runs
each case:

* If ``is_code_input_from_file`` is set, input is passed as a file argument
  (``run_input_from_file``); otherwise it is piped to stdin (``run_input``).
* Epicbox executors receive paths relative to home; server-shell executors
  receive absolute paths. ``run_code`` adjusts the path per
  ``CodeExecutorOption``.

Output normalization (``_executor_output_to_response_format``) maps the raw
executor result to ``{output, error, exit_code}``:

* ``timeout`` → ``"Time limit exceeded."``
* ``oom_killed`` → ``"Memory limit exceeded."``
* non-empty ``stderr`` → truncated error text (last 150 lines, see
  ``utils.truncate_error_output``)
* otherwise decoded ``stdout``

Comparison (``compare_outputs``) is a line-by-line exact match after stripping
trailing whitespace on each side. For design problems it always reports
correct. Correct cases add their ``points`` to ``scored_points``; every case
adds to ``total_points``.

The per-run result object has this shape::

    {
      "run_type": "sample",
      "total_tests": 2,
      "correct": 1,
      "incorrect": 1,
      "scored_points": 1,
      "total_points": 2,
      "output": {                       # keyed by case number
        "1": {"test_input": "...", "actual_output": "...",
              "expected_output": "...", "correct": true, "points": 1}
      },
      "error": null
    }

Design-problem runs instead return ``{is_design_problem: true, run_type,
output, error, exit_code}``.

Limits and size guards
----------------------

* Each run uses the per-language limits from ``code_executor/constants.py``.
* A serialized result larger than ``SUBMISSION_MAX_SIZE`` (1 MB) is rejected
  with an "Output size exceeded" error instead of being returned.
* ``CodeCompilationError`` raised by a compiled executor is converted into an
  error response rather than propagating.

Quality-check runs
-------------------

``run_quality_check_code(code, input)`` runs an arbitrary Python snippet (the
first ``python`` epicbox executor) with an extended time budget (120 s CPU /
130 s real time). It is used for author/staff "quality check" tooling, separate
from learner grading.
