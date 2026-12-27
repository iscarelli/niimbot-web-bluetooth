# Tasks

Strict execution order — always take the **topmost** open task. Retiring a task
means removing it here **and** logging the change under `## [Unreleased]` in
`CHANGELOG.md` (repo root), plus closing its Vikunja mirror card.

Read `CLAUDE.md` first — especially *The verification that matters is physical*.
No task below may claim a print path works; each is verifiable without a printer,
and hardware confirmation is the maintainer's separate step.

## Active

## [ ] T-045  Always run the latest Node 26 in CI and release
Vikunja: 4725
Why:     `node-version: 26` accepts the runner's cached build — on 2026-12-14 both workflows ran 26.13.1; 26.15.0 (2026-12-07) is a security release and 26.15.1 is current.
Files:   .github/workflows/ci.yml, .github/workflows/release.yml, CHANGELOG.md, docs/TASKS.md
Do:      In BOTH workflows, in the `actions/setup-node` step's `with:` block, add `check-latest: true` right after `node-version: 26`, with a one-line English comment saying why (without it the runner's cached, possibly outdated 26.x is used). Change nothing else: no action SHA, npm pin or `registry-url` change, no version bump. Add a `### Internal` entry for T-045 under `## [Unreleased]` in CHANGELOG.md (format of the T-042 entry; not shipped to npm). Remove this task from docs/TASKS.md.
Verify:  `grep -A3 "node-version: 26" .github/workflows/*.yml` shows `check-latest: true` in both files, and `git diff` touches only the four files above. After the push (planner): the CI run is green and its log prints `node: v26.15.1` or newer. release.yml itself only runs at the next release.
