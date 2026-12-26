# Measurement and CI checks

This reference describes how measurement and CI checks are structured in the
REA checkout, and how to read them during an audit.

## Structure

- **Workflow triggers**: Actions that start CI, such as push, pull_request,
  and scheduled runs. Changed-path selection filters which jobs run.
- **Job dependencies**: Jobs may depend on others; a failing dependency
  can skip downstream jobs.
- **Reusable actions**: Shared actions referenced by multiple workflows.
- **Package scripts**: NPM scripts that define what each command runs.
- **Test discovery**: How tests are found (glob patterns, config files).
- **Artifact producers**: Build steps that produce artifacts used later.
- **Report gates**: Checks that fail if a required report is missing.

## Reading timing and failure artifacts

- Check the CI logs for the actual command that ran, not just the step name.
- Compare the executed revision with the workflow revision to detect drift.
- Look for tests that are skipped due to missing prerequisites.
- Identify jobs that pass without running meaningful assertions.

## Interpreting measurements

- Distinguish setup/build time from test execution time.
- Separate coverage instrumentation from test time.
- Note dependency waits and runner scheduling separately.
- State which costs remain unmeasured.

## Common pitfalls

- A green CI run does not prove the behavior the test claims to cover.
- A passing retry does not establish a root cause or a fix.
- Fixtures do not establish real provider behavior.
- A failure on main may be pre-existing; check the executed revision.