# Selmio SOC runbook

Selmio has two delivery surfaces. The GitHub Pages app keeps budgets in the browser and supports manual entry, CSV import, JSON backups, and fictional practice workspaces. The local app can additionally connect to Plaid Transactions through a separate Node service. Record which distribution and commit a report concerns before assigning it. The [organization SOC guide](https://github.com/nimeshbuilds/.github/blob/main/bot/soc.md) defines team roles. Follow the [private reporting policy](../SECURITY.md) for sensitive cases. If private reporting is unavailable, ask the maintainer privately for a secure route.

## What to protect

| Boundary | Evidence and security expectation |
| --- | --- |
| Import or practice session to personal workspace | CSV statements and JSON backups can contain financial history. Browser storage and exported files are unencrypted. Verify schema checks, integer amounts, dates, record references, and practice isolation when parsing or persistence changes. [Backup validator](../lib/workspace-store.ts) · [CSV importer](../lib/csv.ts) · [Practice isolation tests](../lib/practice-workspace.test.ts) |
| Local browser to bank connection | Same-origin app routes proxy to a fixed loopback connector. The proxy checks local origin, content type, and request size. The Node process authenticates the proxy and binds items to a signed browser session. Durable access tokens belong in the private host store. [Proxy](../app/api/plaid/_proxy.ts) · [Connector implementation](../lib/plaid-server.ts) · [Plaid operations guide](../docs/PLAID.md) |
| Sync result to budgeting decisions | A partial sync must preserve the last valid cursor and snapshot. Pending data can mislead a user if presented as a complete budget. Trace the sync outcome through normalization into the forecast. [Normalization](../lib/plaid-normalize.ts) · [Financial engine](../lib/finance.ts) |
| Source to public site | The Pages workflow builds a static browser bundle and deploys on pushes to main. Review changes to its inputs and uploaded artifact for accidental inclusion of server modules, private files, or credentials. [Static build configuration](../vite.pages.config.ts) · [Pages workflow](../.github/workflows/pages.yml) |

## Triage and containment

The intake bot records the commit or deployment run, surface, action, data class, and evidence source. Collect a sanitized error code or fixture name. Exclude raw statements, screenshots of live budgets, access tokens, cookies, and connector store files. Route import integrity and practice isolation to the application reviewer, connector authorization and sync to the integration reviewer, and unexpected public bundle contents to the release maintainer.

Escalate credible cross-session visibility, a credential in a public artifact, or personal data transferred to an unexpected destination immediately. Missing transactions after an interrupted sync warrant checking the returned status and last completed snapshot before declaring data loss. An HTTP 202 on initial exchange can mean the item was saved while the first sync failed. Record that distinction in the handoff.

For a suspect Pages build, ask the release maintainer to pause promotion, retain the run and artifact identifiers, and redeploy a reviewed revision. For a suspected Plaid exposure, coordinate with the credential owner to stop use and revoke the affected access. Deleting local files cannot revoke a bank connection. Preserve the information needed for the owner to retry a failed disconnect. Browser copies require separate handling under the [documented lifecycle](../docs/PLAID.md).

## Verification and closure

Use Node 22.13+ and `npm ci` in a clean checkout. Run `npm test`, `npm run typecheck`, and `npm run lint`. Connector tests use a mock transport and temporary files. For connector fixes, include the [session isolation and cursor tests](../lib/plaid-server.test.ts). For data integrity, run the [backup](../lib/workspace-store.test.ts) and [finance](../lib/finance.test.ts) cases using fictional inputs. Build the affected distribution with `npm run build:pages` or `npm run build`. Attach the fix commit, synthetic regression result, and deployment confirmation for any affected public build. Follow [contribution guidance](../CONTRIBUTING.md) when a financial calculation changes.
