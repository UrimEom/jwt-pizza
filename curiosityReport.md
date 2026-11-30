# Curiosity Report: Can Failed Tests Still Allow Deployment?

## Introduction

While working on JWT Pizza, I used GitHub Actions to run tests, build
the frontend, and deploy it to AWS. I became curious about what would
happen if a test failed during this process. Would GitHub automatically
stop all deployment jobs, or would the result depend on how I configured
the workflow?

My initial assumption was that a failed test would prevent deployment.
However, I wanted to understand whether that protection applied to every
job in the workflow or only to jobs that depended on the test.

To investigate, I researched GitHub Actions job dependencies and status
conditions. I also created a workflow that simulated passing and failing
tests and compared the behavior of three simulated deployment jobs.

## Background: Workflows, Jobs, and Steps

A GitHub Actions **workflow** is an automated process defined in a YAML
file. A workflow contains one or more **jobs**, and each job contains
a sequence of **steps**.

For example, a workflow might have one job that tests an application and
another job that deploys it. Each job can contain steps such as checking
out the repository, installing dependencies, or running commands.

Jobs do not automatically wait for one another. The `needs` keyword
creates a dependency between jobs. By default, a job with a dependency
waits for the required job to succeed before running. If the required
job fails or is skipped, the dependent job is normally skipped.

Steps within a job run in order. By default, when a step fails, later
ordinary steps in that job are skipped. GitHub Actions also provides
status check functions such as `always()`, which can change when a job
or step runs.

## Question and Hypothesis

**Research question:**

> Does a failing test automatically prevent deployment in GitHub
> Actions, or does the outcome depend on job dependencies and
> conditions?

**Initial hypothesis:**

I expected a deployment job using `needs: test` to be skipped when the
test job failed. I also expected an independent job to be able to run
because it did not depend on the test. I predicted that adding
`always()` to a dependent job would allow that job to run after a
failed test.

## Experiment Setup

I created a separate workflow in my JWT Pizza frontend repository:

[View the experiment workflow](.github/workflows/curiosity-failure-handling.yml)

The workflow uses a GitHub-hosted runner labeled `ubuntu-latest` and is
started manually using `workflow_dispatch`. It accepts an input called
`test_result` with two options: `fail` and `pass`.

To control the result, the test step checks the input:

- When the input is `fail`, the step intentionally exits with code `1`.
- When the input is `pass`, the step completes successfully.

The workflow contains four jobs:

1. **Controlled test:** Produces the selected result and includes a
   later step that prints a message.
2. **Simulated deploy - independent:** Has no dependency on the test.
3. **Simulated deploy - needs test:** Depends on the test using
   `needs: test`.
4. **Simulated deploy - always:** Depends on the test using
   `needs: test` and uses `if: always()`.

The simulated deployment jobs only print messages using `echo`. They do
not upload files or deploy to AWS.

## Reproduction Steps

To reproduce the experiment:

1. Open the linked workflow file in the JWT Pizza repository.
2. Make sure the workflow exists on the repository's default branch.
3. Open the repository's **Actions** tab.
4. Select **Curiosity - Failure Handling**.
5. Click **Run workflow**.
6. Select the branch containing the workflow and choose `fail` for
   `test_result`.
7. Start the workflow and wait for the jobs to finish.
8. Inspect the job statuses and open **Controlled test** to inspect its
   steps.
9. Repeat the workflow with `pass` selected.
10. Compare the job and step statuses from the two runs.

The workflow runs are available from the repository's
[Actions page](../../actions/workflows/curiosity-failure-handling.yml).

## Results

| Job or step | Failing test run | Passing test run |
|---|---|---|
| Controlled test job | Failed | Succeeded |
| Later step in the controlled test job | Skipped | Succeeded |
| Independent simulated deployment | Succeeded | Succeeded |
| Simulated deployment with `needs: test` | Skipped | Succeeded |
| Simulated deployment with `needs: test` and `always()` | Succeeded | Succeeded |
| Overall workflow | Failed | Succeeded |

### Experiment 1: Failing Test

For the first run, I selected `fail`. The controlled test printed:

```text
Selected test result: fail
Intentional failure for the curiosity experiment
Error: Process completed with exit code 1.
```

The following step, **Check whether a later step runs**, was skipped.
The simulated deployment job with `needs: test` was also skipped.

However, the independent simulated deployment job succeeded, as did the
dependent job with `always()`. The overall workflow was marked as
failed.

![Failing run job statuses](curiosity-failed.png)

![Failing test and skipped later step](curiosity-failed-step.png)

### Experiment 2: Passing Test

For the second run, I selected `pass`. The controlled test succeeded,
and the following step also succeeded. All three simulated deployment
jobs succeeded, and the overall workflow was marked as successful.

![Passing run job statuses](curiosity-pass.png)

![Passing test and successful later step](curiosity-pass-step.png)

## Analysis

### Independent Jobs

The independent simulated deployment succeeded in both runs. It had no
`needs` dependency on the test job, so the test failure did not prevent
it from running.

This was an important distinction: an overall failed workflow can still
contain a successful deployment job. In a real pipeline, that job could
perform deployment if its steps were configured to do so.

### Job Dependencies with `needs`

The second deployment job used:

```yaml
needs: test
```

This job was skipped when the test job failed. When the test job
passed, the dependent job succeeded.

The result demonstrated that a job dependency can make a successful
test job a prerequisite for deployment.

### Overriding the Default Condition with `always()`

The third deployment job used:

```yaml
needs: test
if: ${{ always() }}
```

This job succeeded even when the test job failed. It waited for the
test job because of `needs`, but the `always()` condition allowed it to
run despite the test failure.

This condition can be useful for tasks such as collecting reports or
performing cleanup. However, a deployment job using it requires careful
review because the job may run after a failed prerequisite.

### Steps Within a Job

In the failing run, the step after the controlled test was skipped. In
the passing run, that step succeeded.

This showed the default behavior for ordinary subsequent steps within
the same job. An explicit condition can change that behavior.

## Connection to My JWT Pizza Pipeline

After the experiment, I inspected my actual JWT Pizza frontend workflow:

[View the JWT Pizza CI pipeline](.github/workflows/ci.yml)

The `build` job contains the **Run UI tests with coverage** step. Later
in the same job, the **Upload test reports** step uses:

```yaml
if: always()
```

This condition causes GitHub to attempt to upload the test reports even
after a failure. That can help with investigating why a test failed.

The deployment job contains:

```yaml
deploy:
  name: Deploy Frontend to AWS
  needs: build
```

Because `deploy` depends on `build`, the deployment job requires the
build job to succeed by default. If the UI test step fails, the build
job fails, and the deployment job is skipped.

The `release` job depends on both `build` and `deploy`:

```yaml
release:
  needs:
    - build
    - deploy
```

Therefore, the release job is also skipped when its required jobs do
not succeed.

This analysis is based on inspecting the real workflow and comparing it
with my experiment. I did not intentionally fail my real JWT Pizza test
suite or perform a real AWS deployment during this experiment.

## Limitations

The experiment used controlled shell exit codes instead of the actual
JWT Pizza test suite. The simulated deployment jobs only printed
messages.

Therefore, this experiment did not verify AWS credentials, S3 uploads,
CloudFront invalidations, or actual deployment behavior. It also did
not test every GitHub Actions condition, cancellation, or settings such
as `continue-on-error`.

## Conclusion

My experiment showed that a failed test does not automatically prevent
every job in a GitHub Actions workflow from running. The result depends
on how jobs and conditions are configured.

The simulated deployment with `needs: test` was skipped when the test
failed. The independent deployment and the deployment with `always()`
still succeeded. Within the test job, the ordinary step after the
failure was skipped.

Inspecting my JWT Pizza pipeline showed that its AWS deployment job
uses `needs: build`, connecting deployment to the job that runs the UI
tests. This investigation helped me understand why reviewing the
relationships between jobs is important when deciding whether a CI/CD
pipeline protects deployment from test failures.

## References

- GitHub Docs:
  [Workflow syntax: job dependencies](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idneeds)
- GitHub Docs:
  [Expressions: status check functions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions#status-check-functions)
- GitHub Docs:
  [Manually running a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
