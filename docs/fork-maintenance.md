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
| 2026-12-17 | `bc5936ed` (383 commits) | 33 conflicted files. Beyond conflict resolution: `forge/cli.ts` routed through the process boundary, the `glab` probe joined upstream's probe cache, `updateExisting` ported into the shared publish prelude, and upstream's new web call sites adapted to `ForgeRepoBase`. Four cockpit tests then failed only on the merged tree: three expected upstream's old UI (a `Now` nav item, the refresh button's `aria-label`, two tests the merge left in the wrong `describe`), and the manager's merge card needed the project's forge noun because upstream dropped the approval sheet that carried it. |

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

`npm test` takes about 37 minutes on an 8-core Linux machine: the vitest config caps the run at
two workers, and upstream's CI splits the same suite over up to eight runners. The other five
commands take a few minutes together.

### Known failures on clean upstream

Measured on 2026-12-18 at `bc5936ed`, Linux, Node 24. Everything else passed, on both trees.

| Test file | Failing | How |
| --- | --- | --- |
| `packages/cezar/src/workflows/leftover-processes.test.ts` | 10 of 19, all under `recover() reaps processes left by the previous cezar process` | Timeouts at the 5 s limit (one at 20 s), plus one unhandled `ENOENT` rejection from the same file |
| `packages/web/src/routes/new-view/goal/goal-checklist-sidebar-item.test.tsx` | 1 of 13, `keeps one non-overlapping title per row at desktop and phone sizes` | Assertion, in 10 ms (headless Chromium layout) |

`worktree-lifecycle.test.ts`, which the GitLab pull request authors reported failing on upstream,
passed here.

On macOS, enable the terminal under System Settings → Privacy & Security → Developer Tools and
restart it. Without that, Gatekeeper scans every freshly written fake `gh`/`glab` script and the
suite times out throughout (measured: 40 new scripts took 27 s before, 1 s after).

## GitLab behaviours the driver depends on

Keep a test for each. They are what breaks when `glab` or GitLab changes.

- `glab api` reports HTTP 404 on stderr. Measured on 2026-12-18 with glab 1.140.0 against
  GitLab 19.6.4: exit code 1, `glab: 404 Project Not Found (HTTP 404)` on stderr, the JSON body
  on stdout. That is what the driver's tests model; another team's report of exit code 0 did
  not reproduce.
- `glab api --paginate` emits one JSON array per page, not one array. The driver pages
  explicitly (`?per_page=&page=`) instead.
- `state=closed` on merge requests excludes merged ones.
- On GitLab 19.x issues live at `/-/work_items/N`; `/-/issues/N` still resolves.
- GitLab does not bump `updated_at` on every label change.
- Collapsed and generated-file diffs come back empty and must be marked truncated.

Known gaps, by design: no GitLab-event automations, no sub-path GitLab instances, and the
comment/update workflow nodes refuse on GitLab. Review threads and review drafts are GitHub-only.

A merge request cannot be merged from the cockpit. The GitLab driver has no `mergePR` and no
`prMergeState`, so the forge tab shows no merge box, `POST …/github/prs/:n/merge` answers 409
"Merging from cezar is not supported for GitLab merge requests", and a manager's merge approval
answers 409 "GitHub merge is unavailable." Merge in GitLab, or let an agent run `glab mr merge`.

Smaller gaps found in the 2026-12 merge, not fixed (each would be a change beyond the patch):

- The manager's merge card says "Merge request" in its facts, but its header and warning text
  still say "pull request", and its refusal on GitLab is worded for GitHub.
- Upstream's `add-project-menu.tsx`, `first-run.tsx` and `project-switcher.tsx` say
  "Clone from GitHub…".
- `buildCheckEnv` drops credential-shaped names, so `GITLAB_TOKEN` does not reach workflow check
  commands. `glab`'s own config-file sign-in still works.

## What GitHub has and GitLab lacks

Found by reading the code on `e8f04f8e6`, 2026-12-18. A survey, not an audit: only the rows
marked "seen live" were exercised. Every row is a change beyond the patch.

| Area | On GitHub | On GitLab |
| --- | --- | --- |
| Merging | Merge box; manager merge with approval or automatically | Refused with a clear message (seen live) |
| New commits since the merge box was read | `commitsSince` | Absent |
| Review comments | Inline review threads load; a review can be published | `available: false`, with a reason written for `gh` (seen live) |
| Workflow steps that write to the forge | Comment on a pull request, update one, comment on an issue | Each fails the step (`gitlabUnsupported` in `workflows/run.ts`) |
| Event automations | Tasks started by issue and pull request events, `pr-head` checkouts | GitHub only by design (`githubAutomationsBlocker`, spec Q4) |
| Dashboard's recently created items | `recentCreated` | Absent |
| Creating a project | From a template; publishing a local repository to GitHub | GitHub only |
| Sign-in from the cockpit | The `gh` device flow | None; `glab auth login` in a terminal |
| Token fallback | `GITHUB_TOKEN` when `gh` is not signed in | None by design |
| Closing the issue | Not checked | The draft merge request names its issue but does not close it (seen live) |

Not checked on a GitLab project: the pull request review workflow, whose prompts tell the agent
to use `gh pr view`, and `cez impact evidence`.

Archived-task deletion is safe on GitLab but never tidies. `hasOpenPr` asks `gh`, which cannot
answer in a GitLab checkout, so a task that opened a merge request keeps its local branch for
good ("pull request state unknown"), merged or not. A task without one loses its local branch
only when every commit is pushed or merged. Remote branches are never touched.

The Open Mercato skills do not use cezar's merge. They name tracker operations, and their
GitLab descriptor (`trackers/gitlab.md` in `open-mercato/skills`, read at `7af17b8`) implements
**merge-pr** itself through `glab api`. Read, not run here.

## What the patch changes for GitHub projects

GitHub must behave as on stock cezar. These differences come with the patch itself and are the
complete list found by reading `git diff upstream/main` for the GitHub driver and for every
upstream test the fork modifies:

- A failed `gh` call reports the line `gh` printed, where stock cezar sometimes showed Node's
  "Command failed: gh …" line. The issue and pull request list also reports `gh`'s own error
  when the repository lookup fails.
- Opening an issue or pull request number that is not in the open list now asks the forge for
  it and shows "Loading", "Could not load" or "GitHub did not return issue #N". Stock cezar
  showed "Search for N above" without a request.
- With no forge remote, the tools note says "No GitHub or GitLab remote detected".
- A `gitlab.com` remote, or a host `glab` knows, is a GitLab project. On stock cezar it had no
  forge.
- `automations/store.test.ts` differs from upstream in the test only (a clock fix carried by the
  GitLab branch). The code under test is upstream's.

## Live verification

Before tagging, check against the real instance. The owner signs `glab` in themselves
(`glab auth login --hostname <host>`); a token never goes into a conversation or a file.

### Result for the 2026-12 merge

Run on 2026-12-18 from a workstation, build `4be39349`, glab 1.140.0 (snap), GitLab 19.6.4-ee,
with a group access token (Developer, scopes `api` and `write_repository`) limited to
`huren.nl/factory-sandbox`. Projects: `cezar-test-main` and `cezar-test`, both two groups deep.

| Item | Result | Notes |
| --- | --- | --- |
| Project recognised, health reports `gitlab` | Passed | Only with `GITLAB_HOST` set, see the snap section. `forge.available` appears a few seconds after boot. |
| Issues and merge requests list, in a subgroup | Passed | Search by text and by number too. |
| Issue and merge request threads load | Passed | Comments and a label event. Not tested past 100 notes. |
| Pipeline status | Passed | Pending shows pending; skipped and cancelled show no glyph. A cancelled pipeline reads pending for up to 60 s (cache). Passing and failing were not tested: the sandbox has no runner. |
| Links | Passed | `/-/work_items/N` and `/-/merge_requests/N`, equal to GitLab's own `web_url`. Comment links use `/-/issues/N#note_…`, which also resolves. |
| Task from an issue opens a draft merge request | Passed on the second run | The task ran and linked issue 3; publishing pushed `cez/3784f72d` and opened draft merge request 2 on `main`, and a second publish updated it. The first run failed at `git push` on a bad stored token (below). The description names the issue but does not close it. |
| Clone from the cockpit, fetch, push | Passed with the official `glab`, **failed** with the snap | With a snap `glab` the clone fails before it reaches GitLab; with the release binary it works (below). Fetch and push work with either. |
| Expired token shows a readable reason | Passed, with remarks | Simulated with an invalid `GITLAB_TOKEN`. Every route answers `glab: 401 Unauthorized (HTTP 401)` in its payload. Health still says `glab authenticated`, because it reads the config only, and nothing says "run `glab auth login`". |
| GitHub project behaves as on stock cezar | Passed, read-only | List, thread, checks, statuses, diff, search, review comments and a missing PR on the fork's own checkout. Publishing and merging were not exercised. |
| Merge is refused on GitLab | Passed | Merge state answers "Merging from cezar is not supported for GitLab merge requests". |
| Review comments degrade | Passed, with a remark | Answers `available: false`, but the reason is `gh`'s "none of the git remotes … point to a known GitHub host". |

A token stored with a trailing space breaks git and nothing else. The first run failed on
this: `glab` sends the token in a header, where the space is ignored, so lists, threads and
pipelines worked, while git sends it as a password and GitLab answered
`HTTP Basic: Access denied` to every clone, fetch and push. GitLab's own records were healthy.
Check with `glab auth git-credential get`: the `password=` line must not end in a space. The
fix is to sign `glab` in again.

The test data in `cezar-test` was cleaned up afterwards; its merge requests 1 and 2 remain,
closed. `cezar-test-main` still has the branch `cez/3784f72d` with draft merge request 2.

### `glab` installed as a snap

Two things break, both measured:

1. **cezar does not see the GitLab host.** The snap keeps its configuration in
   `~/snap/glab/current/.config/glab-cli/config.yml`. `gitlab-hosts.ts` reads `GLAB_CONFIG_DIR`,
   then `$XDG_CONFIG_HOME/glab-cli`, then `~/.config/glab-cli`, so a self-managed host is
   unknown and health reports `forge: null`. Starting cezar with
   `GITLAB_HOST=gitlab.huren-dev.nl` is enough for everything that goes through the API:
   detection, lists, threads, pipelines, diffs, search. Do not set `GLAB_CONFIG_DIR` to the
   snap path as a fix without testing it: the snap's own `glab` may resolve it differently.
2. **Cloning from the cockpit fails.** The cockpit clones with `glab repo clone`. Inside the
   snap, git is the snap's own and `glab` is not on its `PATH`, so the credential helper
   `glab auth git-credential` fails with `glab: not found`. `GITLAB_HOST` does not help. The
   route answers HTTP 500 with the raw multi-line output.

Use a `glab` from the distribution package or the release binary on the factory server, not the
snap. Its configuration is where cezar looks and `glab` is on git's `PATH`, so neither problem
should occur.

Tested on 2026-12-18 with the official 1.140.0 release binary first on the cockpit's `PATH` and
`GLAB_CONFIG_DIR` pointing at the existing sign-in, without `GITLAB_HOST`: the project is
recognised, `cezar-test` clones from the cockpit, and the clone then fetches and accepts a push
(rehearsed with `--dry-run`). Not tested: a sign-in in the default `~/.config/glab-cli`, which
is what makes `GITLAB_HOST` unnecessary on a normal install.

Also seen: when a clone fails, the empty target folder under the projects folder is left behind.

1. `glab auth status` shows the host; the cockpit's health shows GitLab as available.
2. Issues and merge requests list, open, search and paginate, in a root project and in a subgroup project.
3. A task publishes a draft merge request; publishing again updates the same one.
4. Reference chips link to `/-/work_items/N` and `/-/merge_requests/N` and show the right state.
5. A merge request's Changes tab shows the diff; a generated file is marked truncated.
6. A missing merge request answers 404, not an empty page.
7. The merge button says merging is not supported.
8. A GitHub project on the same cockpit still lists, publishes and merges.
9. Pipeline status shows on merge requests; a canceled or skipped pipeline does not stay pending.
10. An issue thread and a merge request thread load in full.
11. A private project clones from the cockpit, then fetches and pushes.
12. With an expired token the cockpit shows a readable reason.
13. `glab api projects/<missing>`: note the exit code and where the error goes. The driver's
    test models exit code 1 with the error on stderr; another team reported exit code 0. Add a
    test for what the instance really does.
14. Review threads and review comments on a merge request degrade with a reason, not an error.

## Tagging and building

Tags are `factory-<upstream version>-gitlab.<n>`, for example `factory-0.22.0-gitlab.1`, on
`gitlab/main`. Create one only after the gate and live verification, with the owner's agreement.
Never use a bare `v*` tag: upstream's release workflows trigger on those.

The package keeps upstream's name and version (`@open-mercato/cezar`), so the tag is the only
record of which fork build a server runs.

```bash
git switch gitlab/main && git pull --ff-only
git tag -a factory-0.22.0-gitlab.1 -m "upstream bc5936ed + GitLab patch"
git push origin factory-0.22.0-gitlab.1          # GitHub
git push factory factory-0.22.0-gitlab.1         # company GitLab mirror
```

`factory` is a second remote pointing at the mirror repository in the company GitLab
(`git remote add factory <url>`). Its location is not decided yet. Push the branch there too
(`git push factory gitlab/main`), so the server can clone from the mirror alone. Never move or
delete a pushed tag: a fix is a new tag with the next number.

## Rolling a release out

The commands live in the factory repository (handoff 2). The order is fixed:

1. Build the new tag in a fresh checkout beside the running one, so the old build stays intact.
2. Switch one user's cockpit to it and restart that one service. That user runs the live
   verification list above.
3. Switch the other users.
4. Rollback is the same step with the previous tag: check it out, `npm ci && npm run build`,
   restart. cezar migrates config files only, forward and additively, and never run state, so
   an older build should read what a newer one wrote. That is by design, not tested here: try
   the rollback once on the first user before relying on it.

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
  `npx --yes cezar-cli`, which is upstream's published package; `server-deploy` clears its npx
  cache so the next start fetches upstream's latest.
- Check after install: `systemctl --user show cezar.service -p ExecStart` (without `--user` for
  a system unit) must read `<node> <checkout>/packages/cezar/dist/index.js serve …`.
- Run it as the user who will own the cockpit, never as root. The unit is that user's own
  (`~/.config/systemd/user/cezar.service`, install state in `~/.cezar/server.json`), so each
  developer's cockpit is a separate install under their own account.
- The unit file is rewritten by the installer. Put extra environment in a drop-in instead
  (`systemctl --user edit cezar.service`), for example the switches in the table below.
- Moving or deleting the checkout breaks the unit, because the path is absolute. To change
  version, build the new tag in the same directory, or re-run `server-install --reconfigure
  autostart` from the new one.

Not run yet on a server: these commands were read from `index.ts` and
`server-install/platforms/ubuntu-vps.ts`. Check them on the first install.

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
| Update dialog in the cockpit (`POST /workspace/self-update/apply`, also "when idle") | None on a checkout or `npm -g` install: both refuse before anything is downloaded | Nothing to do. It would work on a managed install under `~/.cezar/versions`, so never create one. |
| `cezar update`, `cezar install`, `cezar link --use` in a shell | Installs upstream's npm package into `~/.cezar/versions` and puts a `cezar` launcher on `PATH` | Do not run them on the server. They have no off-switch. The service is unaffected, since its unit names the checkout by absolute path, but a `cezar` typed in a shell would then be upstream's. |
| Installer launched through `npx` | Unit runs upstream | See above. |
| `cezar server-deploy` | None on a checkout unit: it restarts the service and verifies the new process. It downloads nothing. | Run it from the checkout, after building the new tag. |
| `npm ci` during an upgrade | Installs the dependencies the tag's lockfile pins | Expected. It needs the npm registry. |
| Version lookup at boot (`registry.npmjs.org`) | None to the code. The log and the cockpit may advertise an upstream version as newer, with the hint `npx …@latest`. | No off-switch. Do not follow the hint. |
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
  (`--permission-mode dontAsk`; `CEZ_APPROVAL_GATE=1` changes it to `acceptEdits`.)
- The browser terminal is off unless `CEZ_TERMINAL=1`.
- With `--external-proxy` cezar has no login of its own. The proxy must authenticate.
- The proxy must forward the original `Host`, port included. Otherwise every mutating request
  gets `403 forbidden: cross-origin request rejected`; `X-Forwarded-Host` is not read.
