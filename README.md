# Mainfast Rollcall

Finds required checks that do not actually protect your branch. Rollcall reads
the required status checks from classic branch protection **and** rulesets, then
compares them with what recently merged **and** open PRs actually reported, and
with the workflow files that are supposed to produce them. It posts a check run
and keeps **one tracking issue** open while something is wrong (closed
automatically once it is fixed).

Part of the [Mainfast suite](https://github.com/mainfast/mainfast/blob/main/README.md). Free for everyone, with no key, under
[FSL-1.1-ALv2](https://github.com/mainfast/mainfast/blob/main/README.md#licence); see [the plans](https://github.com/mainfast/mainfast/blob/main/README.md#plans).

## Why

A required check protects nothing when:

- it is **skipped**: GitHub treats `skipped` (and `neutral`) as passing, so a job
  with a false `if:`, or one whose `needs` failed, lets the PR through;
- the job was **renamed**: the required list still names the old job, the new
  name is not required, and merges go through by bypass;
- it is a **matrix** job: the check is `test (20)`, never `test`;
- its workflow is **path- or branch-filtered**: PRs outside the filter wait on
  "Expected — Waiting for status to be reported" until someone bypasses;
- the ruleset and classic protection **drift** apart, or the ruleset is still in
  `evaluate` mode;
- it is required **from any source**: a pull request can add a job of the same
  name to its own workflow file (which runs on `pull_request`), or anyone with
  write access can post a commit status of that name, and the requirement is met.

## Findings

Each finding in the check run, job summary and issue names the PRs that show it
and carries its fix.

| Code | Severity | Meaning | Fix |
|---|---|---|---|
| `never-ran` | error | Required, but no sampled PR reported it (and no similar name exists). Says whether any workflow job produces the name. | Remove the stale requirement or restore the job; merges need a bypass until then. |
| `renamed` | error | The required name stopped reporting (or never did) and a similar, non-required name took its place. | Put the new job name in the required list and drop the old one. |
| `stopped-reporting` | error | Missing on the newest N merged PRs in a row after reporting on older ones, no rename candidate, and no path filter that explains it. Open PRs count only when nothing has merged for 7 days, since a missing check may be what blocks them, and then as a warning. | Find the commit that removed or renamed the job; restore it or update the list. |
| `matrix-name-mismatch` | error | Required `test`, the job reports `test (…)`. | Require each leg by full name, or add an `if: always()` gate job with the required name. |
| `skipped-as-success` | error | Concluded `skipped` on sampled PRs (merged or open), which GitHub counts as passing. | Make it a gate job with `if: always()` that fails unless its dependencies succeeded. |
| `path-filtered` | error | The producing workflow has `paths` / `paths-ignore` on its PR trigger. | Drop the filter and skip inside the job, or require a gate job that always runs. |
| `branch-filtered` | error | The producing workflow does not run for PRs into the audited branch. | Add the branch to the workflow's `pull_request.branches` (or remove the filter). |
| `not-on-pull-request` | error | The producing workflow has no `pull_request` / `pull_request_target` / `merge_group` trigger. Reusable workflows that only run through `workflow_call` are exempt: the trigger lives in the caller. | Add `pull_request` (and `merge_group` with a merge queue). |
| `app-mismatch` | error | Requirement pinned to app X, the runs come from app Y. | Pin it to the app that reports it (GitHub Actions is 15368), or to any source. |
| `required-workflow-missing` | error | A ruleset `workflows` rule points at a file that is gone. | Point the rule at an existing file, or remove it. |
| `conditional-job` | warning | The producing job has an `if:` without `always()`; a false condition reports skipped. | Move the condition into the steps, or make sure every skip is intended. |
| `skips-when-needs-fail` | warning | The producing job `needs` jobs that are not required; their failure skips it. | Add `if: always()` and fail on `contains(needs.*.result, 'failure')`, or require them too. |
| `neutral-as-success` | warning | Concluded `neutral`, which satisfies a required check. | Have the check conclude success or failure. |
| `merged-without` | warning | Merged PRs with no result for the check (bypass, or required later). | Review who bypassed (ruleset insights / audit log) and trim the bypass list. |
| `merged-with-failure` | warning | Merged while the check had failed. | Review the bypass; fix a flaky check instead of merging over it. |
| `merged-while-pending` | warning | Merged while the check was still running, even if it finished later, or it never finished (`stale`). A check still queued at merge time is only caught if it hasn't finished by the audit. | Wait for required checks; limit bypass, or use the merge queue. |
| `protection-drift` | warning | Context, explicit app pins that disagree, or "up to date" policy differs between classic protection and rulesets. | Keep one source of truth (move everything into the ruleset). |
| `unpinned-source` | warning | A Mainfast check (`Mainfast Intact`, `mainfast/migrations`, …) is required with no expected source, so a same-named job or status from anyone satisfies it. | Set the source in the ruleset's required status checks: GitHub Actions (app id 15368) for the Actions, the Mainfast App (app id 5655650) for the hosted App. |
| `ruleset-not-enforced` | warning | A ruleset with required checks that targets the audited branch is in `evaluate` or `disabled`. | Switch it to Active once its checks report reliably, or delete it. |
| `ambiguous-name` | warning | Two workflows produce the same check name. | Give each job a unique name. |
| `workflow-unparsable` | warning | A workflow file is not valid YAML. | Fix the YAML; GitHub does not run it either. |

Open PRs count for "does the check report at all" (never-ran, renamed, matrix,
stopped-reporting, skipped, neutral, app pin). A failing or pending check on an
open PR is normal and never a finding; the `merged-*` findings look at merged
PRs only. An open PR whose head has reported nothing yet (CI not started) is
left out and mentioned in the notes.

## GitHub Action

Add this as `.github/workflows/mainfast-rollcall.yml` (or let `npx mainfast init` write it). The
action is pinned to the commit of a release, as `init` writes it; the commits are in the
[pinned releases](https://github.com/mainfast/mainfast/blob/main/README.md#pinned-releases) table:

```yaml
name: Mainfast Rollcall
on:
  schedule: [{ cron: "17 6 * * 1" }]   # weekly; also catches ruleset edits (see below)
  workflow_dispatch:
  branch_protection_rule:
  push:
    branches: [main]
    paths: [".github/workflows/**", ".mainfast.yml"]
permissions:
  contents: read
  pull-requests: read
  statuses: read
  checks: write
  issues: write
concurrency: { group: mainfast-rollcall, cancel-in-progress: true }
jobs:
  rollcall:
    runs-on: ubuntu-latest
    steps:
      # Pinned to the v0.5.0 release commit. To follow every v0 release instead, use mainfast/rollcall@v0.
      - uses: mainfast/rollcall@3daba6ebe54bc414a2e8661181f55a6d96c92f81 # v0.5.0
```

`mainfast/rollcall@v0` follows every v0 release without a change in your
repository. That is convenient, but the tag can be moved: whoever can push to it
changes the code that runs in your workflow with its token. Use it only if you
accept that; a pinned commit cannot move.

No `actions/checkout` step is needed: `.mainfast.yml` is read through the API
from the **default branch** (with `extends:` applied) and `.github/workflows/*`
from the **audited branch**, never from a checkout, so a `workflow_dispatch` run
on a feature branch audits the same thing as the scheduled one. A push to any
branch other than the audited one does nothing. Full example:
[`examples/rollcall.yml`](examples/rollcall.yml) (if you add a checkout step
elsewhere, pin it and keep the token out of the workspace:
`actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09 # v5.1.0` with
`persist-credentials: false`).

**When it runs.** Weekly, by hand, on a push to main that touches workflows or
`.mainfast.yml`, and on `branch_protection_rule` (classic protection created,
edited or deleted; it runs on the default branch and only if the workflow file
is on the default branch). **Ruleset changes trigger no workflow**: GitHub has a
`repository_ruleset` webhook for apps, but no workflow event for it. After
editing a ruleset, run the workflow by hand (`gh workflow run mainfast-rollcall.yml`) or
wait for the weekly run.

**What it writes.**

- Job summary: findings with fixes, then a tally per required check.
- Outputs: `ok`, `conclusion`, `issue` (number), `report` (JSON).
- Check run `Mainfast Rollcall` on the audited branch's head commit:
  `failure` at the `fail-on` level, `neutral` with lower findings, else `success`.
- **One tracking issue** (`issue: true`, the default): opened when a finding
  reaches `issue-on` (default `error`), updated in place on later runs, closed as
  completed when the audit drops below that level. The issue is found again by
  its marker **and** its author: only an issue opened by the token's own identity
  (`comment-author` input, else `GET /user`, else `github-actions[bot]`) is ever
  edited or closed, so a marker pasted into someone else's issue is ignored. Set
  `comment-author` when the token is a GitHub App token (`my-app[bot]`).
- The job fails at the `fail-on` level (default `error`).

## Permissions

| Permission | Why | Without it |
|---|---|---|
| `contents: read` | `.mainfast.yml`, workflow files, "Get a branch" (classic required checks) | config and workflows unreadable: the run stops on the config read |
| `pull-requests: read` | merged and open PRs to sample | the run stops |
| `statuses: read` | commit statuses on each sampled head | statuses treated as empty (a note); commit-status-based checks look missing |
| `checks: write` | read check runs; post the result | no check run (a warning annotation); check runs cannot be read either |
| `issues: write` | the tracking issue | no issue (a warning annotation) |
| *(metadata: read, always granted)* | `GET /rules/branches/{b}`, `GET /rulesets`, `GET /rulesets/{id}` | — |

**No `administration` permission is needed**, and `GITHUB_TOKEN` cannot have
one. Active rulesets come from `GET /repos/{o}/{r}/rules/branches/{b}` and
`/rulesets` (metadata read; org rulesets included). Classic required checks come
from "Get a branch" (`protection.required_status_checks`, contents read). Only
if that response has no checks for a protected branch does Rollcall try the
admin endpoint `GET .../branches/{b}/protection/required_status_checks`; a 403
there becomes a note in the report ("classic required checks unknown") and the
audit carries on with the rulesets. Any other source that answers 403/404 is
also a note, treated as empty, so a partial audit still runs. A ruleset's
`bypass_actors` are only returned with write access to the ruleset; Rollcall
does not read them.

## REST endpoints used (API version 2022-11-28)

| What | Endpoint |
|---|---|
| Default branch | `GET /repos/{o}/{r}` (or the event payload) |
| Config | `GET /repos/{o}/{r}/contents/.mainfast.yml?ref={default branch}` |
| Classic required checks | `GET /repos/{o}/{r}/branches/{branch}`; fallback `GET .../branches/{branch}/protection/required_status_checks` (admin) |
| Active rules for the branch | `GET /repos/{o}/{r}/rules/branches/{branch}` (`required_status_checks`, `workflows`, with `ruleset_id`) |
| All rulesets incl. evaluate/disabled | `GET /repos/{o}/{r}/rulesets?includes_parents=true`, then `GET /repos/{o}/{r}/rulesets/{id}` |
| Merged and open PRs | `GET /repos/{o}/{r}/pulls?state=closed&base={branch}&sort=updated&direction=desc` (filtered on `merged_at`), `...?state=open...` |
| What each PR head reported | `GET /repos/{o}/{r}/commits/{sha}/check-runs?filter=latest`, `GET /repos/{o}/{r}/commits/{sha}/status` |
| Workflow files | `GET /repos/{o}/{r}/contents/.github/workflows?ref={branch}` + each file |
| Result | `POST /repos/{o}/{r}/check-runs` (summary ≤ 65535 chars) |
| Tracking issue | `GET /repos/{o}/{r}/issues?state=open`, `POST /repos/{o}/{r}/issues`, `PATCH /repos/{o}/{r}/issues/{n}` |
| Comment author | `GET /user` (403 for `GITHUB_TOKEN`: falls back to `github-actions[bot]`) |

Mainfast Evidence uses the same code (`@mainfast/shared/required-checks`) to
work out the required checks (classic, active rulesets, evaluate-mode rulesets,
app pins) and to read each check run or status on a single PR head as passed,
failed, pending, skipped, neutral, stale or missing.

## Untrusted text

Check names (set by other apps), workflow paths and job names, `if:`
expressions, ruleset names, branch and repository names and GitHub error text
are escaped (`@mainfast/shared/markdown`) in the check run, the job summary and
the issue: no HTML, no links, no `@` mentions (a zero-width space follows the
`@`), nothing that breaks out of a table, no fake marker.
Annotations and titles are plain text.

## Configuration

`.mainfast.yml`, section `rollcall:` ([reference](https://github.com/mainfast/mainfast/blob/main/docs/config.md#rollcall),
[example](https://github.com/mainfast/mainfast/blob/main/rollcall/.mainfast.example.yml)): `branch`, `pulls`, `openPulls`, `ignore`,
`stoppedAfter`, `failOn`, `issueOn`. Inputs override: `branch`, `pulls`,
`open-pulls`, `fail-on`, `issue-on`; `config:` reads a file from the workspace
instead of the default branch.

## Run it locally

```sh
npx mainfast audit rollcall
```

Needs a GitHub origin remote, and `GITHUB_TOKEN` or `GH_TOKEN` for a private repository. Exit 1
on an error-level finding. It only reads; it posts no check run and no issue.

## GitLab and Bitbucket

`npx mainfast audit rollcall --platform gitlab` (or `bitbucket`), or the scheduled pipeline job
([GitLab](https://github.com/mainfast/mainfast/blob/main/docs/gitlab.md), [Bitbucket](https://github.com/mainfast/mainfast/blob/main/docs/bitbucket.md)), audits the merge settings and
the last merged changes instead of required checks ([what maps to what](https://github.com/mainfast/mainfast/blob/main/docs/platforms.md#rollcall)).
One finding has no GitHub counterpart: `merged-without-mainfast` (error), a merged change whose
head commit has no Mainfast result at all (no `mainfast/*` status or `mainfast-*` job on GitLab;
no `mainfast-*` build status or Code Insights report on Bitbucket) while older and newer merges
have one. "Pipelines must succeed" and a minimum number of successful builds pass a pipeline
whose own file dropped the Mainfast include or steps; this is how such a merge shows up.
Changes merged before the oldest one with a Mainfast result are left out (a note counts them).

## Development

```sh
npm run all        # at the suite root: brand check, typecheck, every test, build
npm test -w @mainfast/rollcall
```

The package's own CLI, from your build (run in `rollcall/`):

```sh
GITHUB_TOKEN=... node dist/cli.cjs audit --github-repo owner/name --pulls 30 --open-pulls 10 --format md
node dist/cli.cjs audit --github-repo owner/name --workflows-from . --save-snapshot snap.json
node dist/cli.cjs audit --snapshot snap.json --format json        # offline
```

`test/fixtures/acme-web.routes.json` is a fake repository's API responses
(branch, rules, rulesets, 8 merged PRs with check runs, workflow contents) with
one planted case of most findings; tests serve it through the shared
`mockFetch`. `test/setup.ts` replaces the global `fetch` with one that throws,
so no test can reach the network.

## Limits

- Check runs from the PR's test merge commit are not read; only the head SHA.
- Matrix names are matched by pattern (`name (…)`). `${{ matrix.x }}` in a job
  name expands to the values the matrix lists; other `${{ }}` expressions become
  wildcards.
- Rulesets that target by repository property or that only apply to some
  branches are taken as returned by `rules/branches/{branch}`, which already
  resolves them.
- Reusable-workflow producers are matched as `caller / …`; the called workflow
  is not opened.
- Up to 1000 open issues are scanned for the tracking issue.

## Report a problem

Found a bug or a false positive? [Open an issue](https://github.com/mainfast/mainfast/issues) in the main Mainfast repository. You don't need a key or a subscription. Issues are public, so leave out private code and secrets.
