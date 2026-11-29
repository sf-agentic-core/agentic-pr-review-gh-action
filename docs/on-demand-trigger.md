# On-Demand Reviews (`/review` comments and manual dispatch)

This document describes how to run the tribunal only when a human asks for it,
instead of on every push of every pull request.

The pattern below is the one running in production. Every rule in it comes from
an observed failure, not from preference.

---

## TL;DR — the workflow

Copy this file to `.github/workflows/agentic-pr-review.yml` in the consuming
repository.

```yaml
name: "Agentic PR Review Tribunal"

on:
  workflow_dispatch:
    inputs:
      pull-number:
        description: "Pull Request number to review"
        required: true
        type: string
  issue_comment:
    types: [created]

permissions:
  contents: read
  pull-requests: write
  issues: write

# A comment and a push on the same PR must never cancel each other: the
# cancelled run leaves a red check on the head SHA and makes mergeability
# unreadable. Only successive pushes cancel their own predecessors.
concurrency:
  group: agentic-review-${{ github.event_name }}-${{ github.event.pull_request.number || github.event.issue.number || github.event.inputs.pull-number }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  review:
    name: "Synthetic Review Tribunal"
    # Ordinary conversation on the PR must not start a run at all; only an
    # explicit /review from a human does.
    if: >
      github.event_name == 'workflow_dispatch' ||
      (github.event.issue.pull_request &&
       github.event.comment.user.type != 'Bot' &&
       contains(github.event.comment.body, '/review'))
    runs-on: ubuntu-latest

    steps:
      - name: Resolve Pull Request Context
        id: pr-context
        uses: actions/github-script@v7
        with:
          script: |
            let pullNumber = null;
            if (context.eventName === 'workflow_dispatch') {
              pullNumber = parseInt(context.payload.inputs['pull-number'], 10);
            } else if (context.payload.issue && context.payload.issue.pull_request) {
              pullNumber = context.payload.issue.number;
            }

            if (!pullNumber || isNaN(pullNumber)) {
              core.setFailed('Could not determine Pull Request number.');
              return;
            }

            const pr = await github.rest.pulls.get({
              owner: context.repo.owner,
              repo: context.repo.repo,
              pull_number: pullNumber,
            });

            core.setOutput('pull-number', String(pullNumber));
            core.setOutput('head-sha', pr.data.head.sha);
            core.setOutput('base-ref', pr.data.base.ref);

      - name: Checkout Repository at Head SHA
        uses: actions/checkout@v4
        with:
          ref: ${{ steps.pr-context.outputs.head-sha }}
          fetch-depth: 0

      - name: Run Synthetic Review Tribunal
        uses: sf-agentic-core/agentic-pr-review-gh-action@<full-commit-sha>
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          provider: 'anthropic'
          api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          model: 'claude-sonnet-4-6'
          check-overlap: true
          max-corrections: 3
          auto-merge: false
```

If the repository runs on self-hosted runners, change `runs-on: ubuntu-latest`
to the runner label of that repository (for example `runs-on: arc-runner-set`).

---

## Why the workflow contains the parts it contains

### `issue_comment` needs an explicit PR resolver

For `issue_comment` events GitHub does **not** populate `github.event.pull_request`.
The checkout action therefore has no ref to check out, and `actions/checkout@v4`
silently checks out the default branch.

The `Resolve Pull Request Context` step closes that gap: it reads the PR number
from the event, asks the API for the head SHA and the base branch, and the
checkout then pins the exact reviewed commit. Reviewing the default branch while
believing you are reviewing the PR is the single most expensive mistake in this
whole integration, because the tribunal would then judge code that is not the
candidate.

### `concurrency` must include the event name

A workflow keyed on the PR number alone gives `issue_comment` runs and
`pull_request` runs the **same** concurrency slot. With `cancel-in-progress: true`,
the newest run kills the oldest regardless of type.

This happened in production, on a head commit that had never been reviewed:

| Time | Event | Result |
| --- | --- | --- |
| 01:46:14 | `pull_request` push, tribunal queued (`runner_id: 0`) | queued |
| 01:46:20 | human comment on the PR, no `/review` in the body | joins the same group |
| 01:46:22 | the comment run cancels the queued tribunal run | `cancelled` on the head SHA |

The comment run then skipped itself (its `if` was false), but the damage was
already done: the head SHA carried a `cancelled` check.

Two rules follow:

1. **The group includes `github.event_name`** so a comment can only ever collide
   with another comment.
2. **`cancel-in-progress` is scoped to `pull_request`** so consecutive pushes
   still cancel their own predecessors — which is desirable, because the older
   push is no longer the head — while comments can never touch those runs.

### `cancelled` is not a verdict

GitHub renders a `cancelled` run identically to a failed one, and a required
status check in that state blocks the merge. A governance workflow must never
produce a state that means neither "approved" nor "rejected".

Two consequences:

- The `if` guard is evaluated **after** a run joins the concurrency group, so
  filtering comments only in `if` is not enough; the group key must separate them.
- Prefer not to register this workflow as a required status check. The tribunal's
  authority is the pull request **review state** (`APPROVE` /
  `REQUEST_CHANGES`), not the check run. Required checks belong to the
  deterministic gates: build, tests, policy, vulnerability scanning.

If the workflow *is* required, treat every `cancelled` run as an incident to
re-run, and keep the concurrency rule above.

### Ignore bot comments

`github.event.comment.user.type != 'Bot'` prevents the action's own review
comments, and any other automation, from requesting a review of itself.

### Pin the action to a commit SHA

`uses: owner/repo@branch` executes whatever that branch contains at the moment of
the run. The action receives `GITHUB_TOKEN` and the provider API key, so a
force-push or a compromised branch would run unreviewed code with those
credentials. Pin a full commit SHA, or a release tag once one exists:

```yaml
uses: sf-agentic-core/agentic-pr-review-gh-action@<40-character-sha>
```

Update the pin deliberately, in a pull request, when you want the newer engine.

---

## Failure modes and what they mean

| Symptom | Meaning | Action |
| --- | --- | --- |
| Check `cancelled` on the head SHA | A newer run in the same concurrency group replaced it | Re-run it; if it repeats, the group key is missing `github.event_name` |
| Run `skipped`, zero steps | The `if` guard rejected the event | Confirm the comment body contains `/review` and was written by a human |
| `Invariant Pre-flight failed: Modifications detected on prohibited or unauthorized surfaces` | The PR touches `.github/workflows/**`, lockfiles or `.env*` | Expected for agent PRs; set `check-surfaces: false` only when the workflow change itself is the subject of the review |
| `Correction budget exhausted (3/3)` | The same PR has already been reviewed the maximum number of times | Needs a human decision; the loop is deliberately frozen |
| `No api-key ... Skipping Synthetic Review Tribunal` | The secret is not configured | Add the provider secret; the run reports `APPROVED` with zero findings and reviews nothing |
| Action resolves to the default branch | `issue_comment` without the PR resolver | Add the `Resolve Pull Request Context` step |

---

## Related

- [`../README.md`](../README.md) — engine usage, inputs and outputs.
- [`../action.yml`](../action.yml) — authoritative input and output reference.
