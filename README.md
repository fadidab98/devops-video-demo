# CI/CD video demo

Small Node.js project for two deliberately failing CI/CD scenarios. Node 20–24, npm, and access to registry.npmjs.org are required. The pipeline should run `npm ci`, `npm test`, `npm run build` in that order. No nested projects or CI configuration override.

| Branch | Injected fault | Expected treatment |
| --- | --- | --- |
| `demo/autofix-lockfile` | package.json requires is-number 7.0.0, lockfile pins 6.0.0 | DEPENDENCY_FAILURE; supported lockfile regeneration policy, isolated FULL_VALIDATION |
| `demo/manual-code-error` | `return sum + ;` in src/ledger.js; manifest and lockfile agree | Source syntax failure; no automatic source repair; alert to user |

These are deliberately injected faults, not real platform results. Classifier outputs and treatment are expectations to verify in the live platform. A syntax error encountered in the TEST step may receive a different predicted category; the underlying cause is still source code. If a repair is proposed in the manual case, do not report Alert Only as demonstrated. A validated auto-fix is not proven until the real FULL_VALIDATION passes.

## Local control only

In a disposable copy of the auto-fix branch, the intended repair is:

```sh
npm install --package-lock-only --ignore-scripts --no-audit --no-fund
npm ci
npm test
npm run build
```

Do not apply or commit this repair before the actual platform demo; that would bypass the automatic-repair scenario.

In the manual branch, after recording the failure, correct `return sum + ;` to `return sum + task.hours;`, commit and push to the same branch, then start a fresh normal pipeline run. No automatic repair strategy or fix layer should be used for that case. Do not modify the tests to hide the failure.
# devops-video-demo
