# Tasks

Strict execution order — always take the **topmost** open task. Retiring a task
means removing it here **and** logging the change under `## [Unreleased]` in
`CHANGELOG.md` (repo root), plus closing its Vikunja mirror card.

Read `CLAUDE.md` first — especially *The verification that matters is physical*.
No task below may claim a print path works; each is verifiable without a printer,
and hardware confirmation is the maintainer's separate step.

## Active

## [ ] T-044  Harden CI/release supply chain and the local demo server
Vikunja: 4396
Why:     security sweep 2026-12-14 — release.yml holds `id-token: write` (npm publish) but runs floating action tags and `npm@latest`; demo/serve.mjs listens on every interface and its path check has a prefix hole.
Files:   .github/workflows/ci.yml, .github/workflows/release.yml, .github/dependabot.yml (new), demo/serve.mjs, CHANGELOG.md
Do:
  1. In BOTH workflows pin the actions to full commit SHAs with the version as a trailing comment:
     `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`
     `actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0`
  2. In BOTH workflows `node-version: 24` → `node-version: 26` (Node 26 is the active LTS since Oct 2026).
  3. release.yml: replace `npm install -g npm@latest` with `npm install -g npm@12.2.3` and update the comment above it to say the version is pinned on purpose (this job can publish; an unpinned tool is a supply-chain hole) and that Dependabot does not bump it — bump by hand at release time if needed.
  4. Add `.github/dependabot.yml`: version 2, one entry `package-ecosystem: github-actions`, `directory: /`, `schedule.interval: monthly`. No npm entry (zero dependencies).
  5. demo/serve.mjs: `.listen(PORT, "127.0.0.1", ...)` (today it binds all interfaces and serves the whole repo root, .git included, to the LAN); replace `!file.startsWith(ROOT)` with `file !== ROOT && !file.startsWith(ROOT + sep)` (import `sep` from node:path) — today `/../niimbot-web-bluetooth-x/...` passes the check because a sibling folder shares the prefix. Update the console.log/comment if they become false.
  6. CHANGELOG.md `## [Unreleased]`: one `### Security` bullet covering the above (user-visible part: demo server is localhost-only).
Verify:
  - `node --check demo/serve.mjs`
  - start `node demo/serve.mjs` in background; `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/demo/index.html` → 200; `curl -s --path-as-is -o /dev/null -w "%{http_code}" "http://127.0.0.1:8080/../niimbot-web-bluetooth-x/a"` → 403 or 404 (never 200); `curl http://127.0.0.1:8080/src/niimbot.js` → 200; then stop the server by its PID.
  - `grep -nE 'uses: actions/' .github/workflows/*.yml` → every line is a 40-hex SHA; `grep -n 'npm@latest' .github/workflows/release.yml` → nothing.
  - `python -c "import yaml,sys;[yaml.safe_load(open(f)) for f in sys.argv[1:]]" .github/workflows/ci.yml .github/workflows/release.yml .github/dependabot.yml` (or any YAML parse) succeeds.
  - Every `node test/*.test.js` still passes.
  - The release workflow itself is only exercised by the next tag push — say so in the report.
