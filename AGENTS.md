# AgentMail (umail)

Setup, deploy and update steps are in [README.md](README.md). Stages, previews and cleanup are in [docs/operations.md](docs/operations.md). Decisions and their plans are in [adrs/](adrs/).

## Deploy

Max's stages deploy from the repo root of a worktree through `pnpm deploy:stage` (`alchemy deploy`); there is no CI deploy. Dry-run first (`--dry-run --no-input`) and read the plan:

```sh
env -u CLOUDFLARE_API_TOKEN pnpm deploy:stage --stage prod --profile mschwarzmueller --no-input --yes
```

- Settings come from the project's agentmanager vaults through `agents run` ([ADR 0012](adrs/0012-secrets-from-agentmanager.md)): `deploy:stage` takes `prod` for the `prod` stage and `dev` for every other (`tools/deploy.sh`); `pnpm umail` takes `prod`. Other Alchemy commands name their vault: `agents run [--env prod] -- pnpm exec alchemy plan|destroy|logs --stage <stage> --profile mschwarzmueller`. `agents secrets list [--env prod]` names the variables; never print a value. Never add a `.env` file: Alchemy still loads one beside the command and fills in what the vault lacks.
- `UMAIL_STACK` selects the installation; absent defaults to the exact existing `uMail`. Keep `UMAIL_STACK=uMail` explicit in its vaults. A second installation has a distinct name, one vault env named for it (such as `academind`) and a `deploy:<name>` script of its own, added with its first deploy. A valid typo plans a new installation; check the stack name and unexpected creates in the dry-run. The folder does not select cloud state. See [named installations](docs/operations.md#named-installations).
- `UMAIL_MAIL_DOMAINS` declares receiving/sending domains separately from the console hostname. New installs use runtime literal rules, never a catch-all or zone-wide enable. Child onboarding requires the existing shared routing flag/DKIM foundation; preserve external apex mail. Existing prod keeps `UMAIL_LEGACY_CATCH_ALL=true` through verified backfill; cutover is a separate dry-run/explicit command ([ADR 0011](adrs/0011-recipient-routing.md), [operations](docs/operations.md#existing-installation-cutover)). Prod and Academind deployment still require Max's go.
- The `mschwarzmueller` profile stores its target account itself (`values.accountId` in `~/.alchemy/profiles/mschwarzmueller/cloudflare.json`, Max's `18e364…`); the vaults set no `CLOUDFLARE_ACCOUNT_ID`. `default` has no Cloudflare provider, and other profiles target another account: a state-store prompt means the wrong profile.
- State lives in umail's own Cloudflare store, `umail-state` (`stateStore` in `alchemy.run.ts`), in the `mschwarzmueller` profile's account, never the account's default `alchemy-state-store` ([agent-setup ADR 0053](https://github.com/academind/agent-setup/blob/main/adrs/0053-a-state-store-per-repo.md)). Every `Cloudflare.state(` uses that constant.
- `--yes` also upgrades an outdated state store in place, one-way: older Alchemy then stops on every command that opens that state. `alchemy dev` and `alchemy state bootstrap` do the same without asking. A `--dry-run --no-input` without `--yes` stops at an outdated store and changes nothing; `--dry-run --yes` moves it.
- `App/AUTH_OPERATOR_ID` plans as "update" on every deploy (`AuthProvision` runs each time). That is harmless.
- Cloudflare allows one worker consumer per queue, and Alchemy creates the new consumer before deleting the old one. Before a deploy that moves a queue consumer to another worker, detach the old one (`DELETE accounts/{id}/queues/{qid}/consumers/{cid}`), then deploy.
- For Cloudflare API calls, use the profile's OAuth token (`values.access` in `~/.alchemy/profiles/mschwarzmueller/cloudflare.json`) and a browser-like User-Agent: Cloudflare answers Python's default urllib one with 403.
- A full reset ([Stages and removal](docs/operations.md#stages-and-removal)): dry-run both destroy and deploy, and delete the retained D1 and R2 by exact id through the API. Afterwards run `pnpm umail login` again and re-authorize the umail MCP client (`/mcp` in Claude Code).

## Checks

The gate before landing is `pnpm gate` ([ADR 0007](adrs/0007-adaptive-gate.md)). It runs the fast checks whole: `oxfmt --check .`, lint, types and the Node tests (`vitest run`, about 20 s, including the client build and CLI process tests). Of the slow suites it runs only the specs the change against `main` reaches (merge base plus uncommitted and untracked files), through Vitest's `--changed`. `pnpm gate --list` prints that selection without running anything. `pnpm test` runs every suite: run it now and then when you judge it worth it, such as after a broad change, not routinely. When it keeps timing out, run the suites one at a time (`pnpm test:worker`, `pnpm -C apps/server test:worker`, `pnpm -C apps/server test:browser`).

A slow spec runs when it or a file it imports changed. A suite runs whole when a change hits one of its `forceRerunTriggers`, the paths it reaches at runtime. Every suite has its own config and the shared triggers in `tests/rerun-triggers.ts` (the root, server and contract `package.json` and `tsconfig.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `patches/**`, `packages/api-contract/src/**` and the helper itself), plus:

| Suite (config)                                                                      | Specs                                            | Also runs whole for                                                                                        |
| ----------------------------------------------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| root worker, workerd, App worker bundle (`vitest.worker.config.ts`)                 | `tests/runtime-startup.worker.spec.ts`           | `alchemy.run.ts`, `apps/server/src/**`, `tests/{stack-fixture,worker-bundle,recipient-routing-service}.ts` |
| server worker, workerd, Durable Object host (`apps/server/vitest.worker.config.ts`) | `apps/server/test/**/*.worker.spec.ts`           | `apps/server/src/**` except `api/` and `web/`, `apps/server/test/account/worker-host.ts`                   |
| browser, Chromium (`apps/server/vitest.browser.config.ts`)                          | `web-pages`, `html-semantics` `.browser.spec.ts` | `apps/server/src/**`, `test/web/web-pages-browser-*.ts`, `test/api/` helpers                               |

When a suite starts to reach a file at runtime that its specs don't import (a new host import, fixture plugin or bundled asset outside these paths), add the file to that config's `rerunTriggers(...)` and to this table.

Tests follow [awesome-tests](https://github.com/academind/agent-setup/blob/main/skills/awesome-tests/SKILL.md) (`~/.agents/skills/awesome-tests`). In umail:

- Every Vitest suite runs at most 4 workers (`maxWorkers: 4`; the browser suite runs one file at a time).
- When a suite fails, the gate reruns each failing test alone once (`tools/rerun-alone.ts`), appends each that passes alone to the flake ledger [`flakes.md`](flakes.md) and stays red.
- `tests/skips.test.ts` fails on a skip that isn't a `skipIf` marked `// flaky: task-<n> until <yyyy-mm-dd>` or that runs past 14 days.
- `pnpm install` brings Playwright's browsers: `@playwright/browser-chromium` in the root `package.json` downloads them from its install script ([agent-setup ADR 0027](https://github.com/academind/agent-setup/blob/main/adrs/0027-projects-install-pinned-browsers-with-their-dependencies.md)), so the gate and the tests install none. A bump moves every Playwright line together: that package and the `playwright` pins in the root and `apps/server` `package.json`. `apps/server/test/playwright-browser.test.ts` fails when the browser package and the server's runner part. A browser wiped under a current `node_modules` comes back with `pnpm rebuild @playwright/browser-chromium`.
- No gate test reaches a live service: the Node tests evaluate the stack with an HTTP client that fails on any request, and the slow suites run on Miniflare and in-memory fixtures. Live checks stay manual ([Live checks on a preview](#live-checks-on-a-preview)).

## Server code runs in Node

`alchemy deploy` and the root worker tests evaluate `alchemy.run.ts`, `apps/server/src/app.ts` and all their imports in Node through Alchemy's Oxc loader, not the Worker bundler.

- No `?raw` imports (`ERR_UNKNOWN_FILE_EXTENSION`; the console stylesheet is `web/styles.ts` for this reason) and no `</script>` inside a tagged template.
- After adding non-TS imports or unusual syntax to server code, check: `node --import ./node_modules/alchemy/bin/register-oxc.js -e 'import("./alchemy.run.ts")'`.
- oxfmt formats `html` tagged templates as HTML, so assert on page markup whitespace-tolerantly.

## Formatting

`pnpm fmt` formats the whole repo, Markdown included; the gate fails on any unformatted file.

## Live checks on a preview

- Previews cannot send: every outbound job ends `rejected` with `E_SENDER_DOMAIN_NOT_AVAILABLE`. Approval emails never arrive, so approval-link pages exist only in the browser-spec fixtures.
- Inbound mail: send from prod AgentMail through the `umail` MCP tools to `probe@pr-<n>-mail.<UMAIL_DOMAIN>`; it goes out without approval.
- A failed forward: `forwarding set` to the preview's own `inbox@…`, which stays unverified. This creates an account-wide Cloudflare destination address; delete it afterwards with `DELETE accounts/{id}/email/routing/addresses/{id}` and `CF_EMAIL_ROUTING_TOKEN` from `agents run --` (retry on 429).
- CLI login against a preview: set `UMAIL_URL` to the preview (it wins over the `prod` vault's) and `XDG_STATE_HOME` to a scratch dir so Max's credentials stay untouched.
- MCP token: dynamic registration accepts only an https redirect (`https://example.com/callback`). Authorize in the signed-in agent-browser and read the code from the URL.
- Raw Workers Logs: `POST accounts/{id}/workers/observability/telemetry/query` with the profile token. `alchemy logs` flattens structured fields.

## UI changes

Review every UI change yourself in a browser before you report it. Never hand the visual check to Max: a UI change that only Max has looked at is unfinished.

- Deploy a preview stage `pr-<n>` (the PR number) with `pnpm deploy:stage --stage pr-<n>` and the flags you use for `prod` ([Deploy](#deploy)).
- Open `https://pr-<n>.<UMAIL_DOMAIN>/login` with agent-browser. Sign in with `UMAIL_OPERATOR_EMAIL` and `UMAIL_OPERATOR_PASSWORD`, passed as variables (`agents run -- sh -c 'agent-browser fill <selector> "$UMAIL_OPERATOR_PASSWORD"'`); never print their values.
- Review every page the change touches in light and dark mode (`agent-browser set media dark|light`), at desktop width and at 320px (`agent-browser set viewport 320 800`).
- Report what you saw, with screenshots.
- Retire its mailboxes and verify owned rules are gone before destroying the preview. Named child DELETE removes its registration/DNS; shared zone settings and DKIM remain. Verify cleanup and report leftovers ([Stages and removal](docs/operations.md#stages-and-removal)).
- Never run `alchemy dev` against Max's `dev` stage without asking him first.

## Landing

- Check: pnpm gate
