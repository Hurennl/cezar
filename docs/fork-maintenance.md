# Fork maintenance: `gitlab/main`

This fork (`Hurennl/cezar`) carries one patch on top of upstream `open-mercato/cezar`: GitLab
support through the `ForgeDriver` seam. Nothing else belongs on it.

| Branch | What it is |
| --- | --- |
| `main` | An untouched copy of upstream `main`. Never commit to it. |
| `gitlab/main` | Upstream `main` plus the GitLab patch. Servers are built from tags on this branch. |

Remotes: `origin` = `Hurennl/cezar`, `upstream` = `open-mercato/cezar`, `roszek` = `roszekF/cezar`
(where the GitLab patch came from: `refs/pull/3/head` and `feat/forge-provider-adapters`).

Never push to `upstream` or `roszek`, never force-push `gitlab/main`, and never post issues,
comments or pull requests upstream from this work.

## Taking a new upstream

```bash
git fetch upstream
git switch gitlab/main
git merge --no-ff upstream/main        # merge, never rebase: the branch is shared
# resolve conflicts (see below), then run the gate
git push origin gitlab/main
```

Rule for every conflict: the GitHub path keeps every behaviour upstream `main` has, and GitLab
goes through `ForgeDriver` (`packages/cezar/src/server/forge/types.ts`). When a conflict cannot be
resolved without changing GitHub behaviour, or without adding something beyond the GitLab patch,
stop and ask the owner.

### Where conflicts come from

The GitLab patch moved the GitHub code from `server/github.ts` into `server/forge/github.ts` and
put shared pieces in `server/forge/cli.ts`, `draft-pr.ts` and `limits.ts`. Upstream keeps editing
the same functions, so these files conflict on most merges:

| File | How to resolve |
| --- | --- |
| `packages/cezar/src/server/forge/github.ts` | Take upstream's function bodies (`runGh`, `mergePR`, cache eviction). Keep the patch's imports from `./cli.ts`, `./draft-pr.ts`, `./limits.ts` and its `Forge*` type aliases. Afterwards read `git diff upstream/main -- <file>`: every remaining difference must be one of those. |
| `packages/cezar/src/server/forge/draft-pr.ts` | The publish prelude shared by both drivers. A change upstream makes to `createDraftPr`'s push/divergence logic must be ported here by hand (2026-12: `updateExisting`). |
| `packages/cezar/src/server/forge/index.ts` | `resolveForge` must pass the GitHub driver every argument upstream's call sites pass. |
| `packages/cezar/src/server/server.ts` | Keep upstream's route bodies; the patch only swaps direct `gh` calls for `resolveForge(...)` and words the GitLab degradation text. |
| `packages/cezar/src/workflows/run.ts` | Same: upstream body, PR creation routed through the driver. Check the `resolveForge` import survived. |
| `packages/cezar/src/core/backend-detect.ts` | The `glab` probe sits beside the `gh` probe; follow whatever caching upstream gives `gh`. |
| `packages/cezar/src/core/agent-env.ts`, `runs/store.ts`, `runs/task-refs.ts`, `server-install/steps.ts` | Both sides add entries; keep both. |
| `packages/web/src/**` | Upstream layout wins. The patch's part is `ForgeRepoBase` (`{ base, kind }`) instead of a repo URL string, and links built by `forgeReferenceUrl` / labelled by `forgePrNoun` and `forgeLabel`. New upstream code that takes a repo URL needs `.base`. |
| `AGENTS.md`, `BACKWARD_COMPATIBILITY.md`, `docs/reference.md` | Upstream text plus the GitLab lines. |

Two upstream guards catch a bad merge early:

- `process-launch.test.ts` fails when any file spawns a process outside
  `core/process-launch.ts`. `forge/cli.ts` must import `execFile` from there.
- `contract-parity*.test.ts` fails when a route and its schema drift.

A file upstream deleted stays deleted, even when the patch had edited it
(2026-12: `components/project-groups.tsx`).

### Merge log

| Date | Upstream | Notes |
| --- | --- | --- |
| 2026-12-17 | `bc5936ed` (383 commits) | 33 conflicted files. Beyond conflict resolution: `forge/cli.ts` routed through the process boundary, the `glab` probe joined upstream's probe cache, `updateExisting` ported into the shared publish prelude, and upstream's new web call sites adapted to `ForgeRepoBase`. |

## The gate

Run on the merged tree, in this order, and compare failures against the same commands on a clean
`upstream/main` worktree. A test that fails on both is upstream's; a test that fails only on
`gitlab/main` blocks the merge. Never skip or weaken a test to pass.

```bash
git worktree add ../cezar-baseline upstream/main   # baseline; remove it afterwards
npm ci
npm run typecheck
npm test
npm run test:unit
npm run build
npm run test:package
```

Run one tree at a time. The suite spawns thousands of short-lived processes, and two runs on
one machine push git-heavy tests past their 5-second limit.

On macOS, enable the terminal under System Settings → Privacy & Security → Developer Tools and
restart it. Without that, Gatekeeper scans every freshly written fake `gh`/`glab` script and the
suite times out throughout (measured: 40 new scripts took 27 s before, 1 s after).

## GitLab behaviours the driver depends on

Keep a test for each. They are what breaks when `glab` or GitLab changes.

- `glab api` reports HTTP 404 on stderr; do not rely on the exit code alone.
- `glab api --paginate` emits one JSON array per page, not one array. The driver pages
  explicitly (`?per_page=&page=`) instead.
- `state=closed` on merge requests excludes merged ones.
- On GitLab 19.x issues live at `/-/work_items/N`; `/-/issues/N` still resolves.
- GitLab does not bump `updated_at` on every label change.
- Collapsed and generated-file diffs come back empty and must be marked truncated.

Known gaps, by design: no merge button on GitLab, no GitLab-event automations, no sub-path
GitLab instances, and the comment/update workflow nodes refuse on GitLab. Review threads and
review drafts are GitHub-only.

## Live verification

Before tagging, check against the real instance. The owner signs `glab` in themselves
(`glab auth login --hostname <host>`); a token never goes into a conversation or a file.

1. `glab auth status` shows the host; the cockpit's health shows GitLab as available.
2. Issues and merge requests list, open, search and paginate, in a root project and in a subgroup project.
3. A task publishes a draft merge request; publishing again updates the same one.
4. Reference chips link to `/-/work_items/N` and `/-/merge_requests/N` and show the right state.
5. A merge request's Changes tab shows the diff; a generated file is marked truncated.
6. A missing merge request answers 404, not an empty page.
7. The merge button says merging is not supported.
8. A GitHub project on the same cockpit still lists, publishes and merges.

## Tagging and building

Tags are `factory-<upstream version>-gitlab.<n>`, for example `factory-0.22.0-gitlab.1`, on
`gitlab/main`. Create one only after the gate and live verification, with the owner's agreement.
Never use a bare `v*` tag: upstream's release workflows trigger on those.

The package keeps upstream's name and version (`@open-mercato/cezar`), so the tag is the only
record of which fork build a server runs.

## Installing on a server

Build from the tag on the server, then run the installer from that checkout:

```bash
git clone <fork url> cezar && cd cezar
git checkout factory-0.22.0-gitlab.1
npm ci && npm run build
node packages/cezar/dist/index.js server-install --platform ubuntu-vps \
  --external-proxy --domain <host> --repo <project dir>
```

The installer pins the systemd unit to the code it was launched from, by absolute path
(`serviceExecStart` in `server-install/platforms/ubuntu-vps.ts`). So:

- **Never launch `server-install` through `npx`.** The unit then becomes
  `npx --yes cezar-cli`, which is upstream's published package, refetched on restart.
- Check after install: `systemctl show <unit> -p ExecStart` must point into the checkout.

Upgrade:

```bash
git fetch && git checkout <new tag>
npm ci && npm run build
node packages/cezar/dist/index.js server-deploy --platform ubuntu-vps --domain <host>
```

A tarball works too (`npm pack` in `packages/cezar` after a build, then
`npm install -g ./open-mercato-cezar-<version>.tgz` on the server and `cezar server-install …`).
It still downloads runtime dependencies from the npm registry at install time.

## Keeping a server on the fork

A checkout or `npm -g` install cannot update itself: the cockpit's update route refuses both
(`capability()` in `self-update/service.ts`). What is left:

| Path | Risk | What to do |
| --- | --- | --- |
| `cezar update`, `cezar install`, `cezar link --use` in a shell | Installs upstream's npm package into `~/.cezar/versions` | Do not run them on the server. They have no off-switch. |
| Installer launched through `npx` | Unit runs upstream | See above. |
| Version lookup at boot (`registry.npmjs.org`) | None to the code. The cockpit may advertise an upstream version as newer. | No off-switch. Ignore the chip. |
| Open Mercato skills update | Changes skill files, not cezar | `CEZ_SKILLS_AUTO_UPDATE=0` |
| Agent CLI version check | Read-only | `CEZ_AGENT_VERSION_CHECK=0` |
| Star count | Read-only | `CEZ_NO_BANNER=1` |
| Telemetry | Off until someone consents | `CEZ_TELEMETRY=0` |

Hosted-mode facts the rollout relies on, checked on this branch:

- The unit sets `CEZ_REMOTE=1`; a non-loopback bind is hosted too.
- `bypassPermissions` is refused when hosted, when cezar runs as root, and when
  `.ai/cezar/config.json` is tracked by git.
- A Claude Code step runs with an allowed-tools list and denies the rest without asking. The
  default is Read, Edit, Write, Grep, Glob and unrestricted Bash; a workflow step can set its own.
- The browser terminal is off unless `CEZ_TERMINAL=1`.
- With `--external-proxy` cezar has no login of its own. The proxy must authenticate.
- The proxy must forward the original `Host`, port included. Otherwise every mutating request
  gets `403 forbidden: cross-origin request rejected`; `X-Forwarded-Host` is not read.
