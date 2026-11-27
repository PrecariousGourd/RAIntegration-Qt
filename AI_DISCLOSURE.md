# AI assistance and verification disclosure

This document applies to the Linux prototype changes based on upstream
RAIntegration commit `09eb62c47ebe25109e4190aee27ffe2f6a2f6512`. It does not describe
the authorship of the original upstream project or its dependencies.

## Degree of assistance

OpenAI ChatGPT/Codex AI agents performed substantial implementation work on the
Linux portability changes, CMake build, Qt snapshot editor, regression tests,
and supporting documentation. Agents also inspected source, proposed designs,
reviewed one another's changes, and executed build and test commands in a Linux
execution environment. The repository owner requested the work and authorized
publication of this experimental fork for public review.

This is more than spelling correction, completion of isolated lines, or
boilerplate generation. The changes must not be presented as independently
human-written code.

## What has been checked

[LINUX_VALIDATION.md](LINUX_VALIDATION.md) records the actual agent-run build and
test configurations, results, identified defects, and limitations. Those checks
include native GCC builds, focused regression tests, complete static-library
linkage, sanitizer checks with leak detection unavailable, and a Qt offscreen
widget test and screenshot inspection.

The tests and much of their implementation were developed with the same AI
assistance as the code. Passing them establishes their observed results, not
complete correctness. Review by another AI agent is not independent human review.

The added GitHub Actions workflow makes a subset of these checks reproducible
on a hosted runner. Its presence alone does not establish that it has run or
passed. Check the workflow results for the exact commit under review.

## What has not been established

- Independent human code review or a human-operated end-to-end gameplay test.
- Upstream approval, endorsement, or agreement with the proposed architecture.
- Windows compatibility or passage of the original Visual Studio test suite.
- Full RAIntegration behavior, a live PCSX2 connection, or any verified meaning
  for the synthetic example's SSX candidate addresses.
- Complete correctness, absence of memory leaks, or production readiness.

## How to review this work

Reviewers should evaluate the diff, requirements, and reproductions, including
whether the tests can fail for a meaningful defect. Reports should distinguish
observed behavior from proposed explanations. New claims of human review or
testing should identify the revision, scope, and checks actually performed.

Any future upstream submission should follow the target project's contribution
and AI policies, retain an accurate disclosure, and identify a person prepared
to answer review questions and support the proposed change. Publishing this
prototype does not transfer its review or maintenance responsibility to upstream.
