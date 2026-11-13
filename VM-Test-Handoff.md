# omp-ctf — handoff for VM test agent

## Goal
Validate and fix the Oh My Pi plugin `omp-ctf` (repo `https://github.com/justjamm/omp-ctf`, branch `main`, latest commit) on a macOS or Linux VM. Everything except real Docker/browser behavior is verified; the Docker path and `scripts/setup.sh` have never run. Plan of record: wiki page `CTF-Plugin-Plan` (note: wiki still describes the old `/ctf start <url>` flow and the old "never install Docker" rule; the code implements the newer behavior below).

## Setup
```sh
git clone https://github.com/justjamm/omp-ctf && cd omp-ctf
./scripts/setup.sh                 # run in a normal shell, not inside the OMP TUI; may prompt for sudo
npm test && npm run typecheck      # expected: 39 pass, tsc clean
```
`scripts/setup.sh` (operator-chosen design): installs missing base tools, Docker (macOS: Homebrew + Colima + docker CLI + buildx, `colima start --cpu 4 --memory 8 --disk 60`; Linux: Docker's official apt/dnf repo `docker-ce containerd.io docker-buildx-plugin`, `systemctl enable --now docker`, adds user to `docker` group), Bun (official installer), OMP >=18.20.0 (macOS `brew install can1357/tap/omp`; Linux `bun install -g @oh-my-pi/pi-coding-agent@latest`), then `bun install --frozen-lockfile`, builds both images via `scripts/build-images.ts` (same tags as `src/docker.ts`), and `omp plugin link .`. Uses `sg docker` for the build if the group was just granted; after that, log out/in or `newgrp docker` before starting `omp`. Fixing setup.sh failures on the VM is in scope.
`/ctf` itself never installs anything: health check failures point to `scripts/setup.sh` (missing CLI) or say how to start the daemon / fix docker-group permission.

## Intended UX (implemented)
1. `/ctf [event]` (alias `/ctf start [event]`; no URL arg).
2. TUI picker: HEAD model (every run, never saved, no preselect; operator's "abliterated" coordinator). First run only: pick ≥1 standard WORKER models (head excluded), saved to `~/.omp/ctf/config.json`.
3. Docker health (CLI missing → instruct + stop; daemon down → instruct, create nothing). Network warning shown.
4. Builds images on first run, starts browser container, opens noVNC (`http://127.0.0.1:<random>/vnc.html?...token`) via `open`/`xdg-open` (or prints URL).
5. Operator navigates to the CTF site in the contained Chromium and signs in; TUI asks **"Have you signed into the challenge website?"** Yes/No. Yes → driver `observe` reads current page URL (adopts the newest operator tab if head tab isn't http(s)); non-http → re-ask. No/dismiss → stop containers, keep profile.
6. Head session starts in background with that URL; dispatches workers via `ctf_dispatch`.
Other: `/ctf status|stop|settings|settings auto-submit on|off|history|purge <event-id>|reset-config|help`.

## Architecture (files)
- `src/index.ts` — registers `/ctf`, completions, `session_shutdown` → stop (no purge). Uses `pi.pi` (SDK) and `pi.zod`.
- `src/commands.ts` — `CtfController`: start flow, `askSignedIn`, `SIGNED_IN_QUESTION`, settings, history import (select event→challenge→target→exact file→confirm→`importArtifact`), purge (label-scoped, confirm), reset-config.
- `src/runtime.ts` — `CtfRun` (implements `ToolHost`): `startInfrastructure`, `beginHead(url, name?)`, `dispatch`, `waitFor`, `stop` (idempotent: abort+dispose sessions, rm event containers, keep volumes), `Semaphore(maxWorkers)`, round-robin worker models, `classifyWorkerOutcome` (provider refusal stopDetails or text starting `REFUSED:`/"I can't help…" → `refused`, final; re-dispatch rejected). `#createSession` = `createAgentSession` with `SessionManager.inMemory`, `Settings.isolated(ISOLATED_SETTINGS)` (memory off, retry.modelFallback false, advisor/prewalk/autolearn/goal off), private `AgentRegistry`, `bindProcessState:false`, `cacheWarming:false`, empty skills/rules/contextFiles/promptTemplates/slashCommands/extensions, MCP/LSP/IRC off, `disableExtensionDiscovery`, `restrictToolNames`, `allowRestrictedCustomTools`, custom `systemPrompt`, cwd `~/.omp/ctf/empty`. After creation it asserts `getEnabledToolNames()` == allowlist and model == requested, else disposes and throws a version diagnostic.
- `src/tools.ts` — `ctf_browser` (ops navigate/observe/click/fill/press/back/forward/screenshot/download/listChallenges; pageId bound host-side: `head` or challenge id; download worker-only; flag-like `fill` rejected), `ctf_exec` (worker only; argv or in-container `bash -lc`; workspace-relative cwd), `ctf_submit_flag` (autoSubmit off → `ui.confirm` with event/challenge/flag; decline/no UI → not submitted), `ctf_ask_user` (no TUI → error), `ctf_dispatch` (head only; start/status/wait). Head allowlist: browser, submit, ask, dispatch. Worker: browser, exec, submit, ask.
- `src/docker.ts` — argv-only `Bun.spawn` runner, label-scoped resources (`omp-ctf.event/role/challenge`). Names: `omp-ctf-<event>-browser`, `-profile` volume, `omp-ctf-<event>-<cid>` container, `-<cid>-work` volume. Hardening: `--init --user 10001:10001 --cap-drop=ALL --security-opt=no-new-privileges --cpus=2 --memory=2g --pids-limit=512`. Browser: `-p 127.0.0.1::6080`, `--shm-size=1g`, `-e NOVNC_TOKEN`, profile at `/home/ctf/profile`; `loopbackPort` fails closed unless `127.0.0.1:N`. Challenge: only its volume at `/work`. `exec` wraps `timeout -k 5 N env CTF_EXEC=<marker>`; abort → `pkill -TERM -f marker`. `copyDownload` pipes `docker cp browser:/home/ctf/downloads/<f> -` → `docker cp - challenge:/work/downloads` (100 MiB cap). `listVolumeFiles`/`importArtifact` use `--rm --network=none` helper containers.
- `src/validate.ts` — URL (http/https only, no creds), argv/path traversal, host-path rejection, selector (no js= engines), caps (1 MiB text, 100 MiB download, nav 30s/120s, exec 120s/1800s).
- `src/config.ts` — config v1 `{version, workerModels, autoSubmit=false, maxWorkers=4 (1–8)}`, 0700 dir / 0600 files, malformed → error until `/ctf reset-config`; event manifests `~/.omp/ctf/events/<id>.json`.
- `docker/browser/` — `Dockerfile` (FROM `mcr.microsoft.com/playwright:v1.65.0-noble`, apt xvfb x11vnc novnc websockify procps, user ctf 10001, npm playwright 1.65.0), `entrypoint.sh` (Xvfb :99, x11vnc -localhost :5900, websockify TokenFile on 0.0.0.0:6080 with `/usr/share/novnc`, then `node driver.mjs serve`), `driver.mjs` (Unix socket `/tmp/ctf/driver.sock`; `call` mode reads JSON on stdin; closed op enum incl. `submit`; `launchPersistentContext(headless:false)`), `driver.d.mts` (test types).
- `docker/challenge/Dockerfile` — ubuntu:24.04 + CTF tools, user 10001, `/work`, `sleep infinity`; apt unusable at runtime (pip --user / venv / npm --prefix).
- Tests: `test/{boundary,docker,runtime,commands}.test.ts`, fakes in `test/fakes.ts` (FakeDockerCli, fakeUi, fakeSdk with `waitForPrompts`).

## Verified already
- 41 bun tests, tsc clean, `omp plugin doctor` healthy, real TUI: `/ctf status` and head/worker pickers render (worker picker excludes head).
- Real 18.20.0 SDK: restricted sessions admit exactly the allowlists on the requested models.
- Kali VM run: `/ctf` Docker health messages (missing CLI, docker-group permission) shown correctly; network warning, model separation in status and clean "stopped" after a failed start observed.

## Fixes from Kali VM testing (on `main`)
- `setup.sh`: Debian/Ubuntu derivatives without their own Docker suite (Kali `kali-rolling`) use the newest published suite (`trixie`/`bookworm`, `noble`/`jammy`), probed against download.docker.com; a broken `docker.list` from an earlier run is removed and re-created.
- Image build failures are summarized (final ERROR lines + DNS/network hint) instead of dumping the BuildKit log; `scripts/build-images.ts` exits 3 on registry name-resolution failure.
- VMware NAT DNS (`192.168.67.2`) broke dockerd's pure-Go resolver while host glibc resolution worked: `setup.sh` checks registry reachability, and on exit 3 with working `getent hosts` writes `/etc/systemd/system/docker.service.d/omp-ctf-dns.conf` (`GODEBUG=netdns=cgo`), restarts Docker and retries the build once. Not yet confirmed on the VM.

## UNVERIFIED — test these on the VM
1. Image builds: `docker build docker/browser` and `docker/challenge` (risk: package names, Playwright image user/paths, `npm install` inside image, websockify `--token-plugin TokenFile` syntax, `/usr/share/novnc` path, `vnc.html` path param `websockify?token=…`).
2. Browser container starts under `--user 10001 --cap-drop=ALL`: Xvfb socket, x11vnc, websockify, Chromium headed launch without sandbox, profile volume writable (named volume inherits `/home/ctf/profile` ownership).
3. noVNC reachable only on 127.0.0.1, token required (wrong token rejected), no CDP port.
4. `docker exec … node /opt/ctf-driver/driver.mjs call` round-trip (observe/navigate/screenshot/download) and head-tab adoption after manual sign-in in a new tab.
5. Download broker into the right challenge volume; two challenges isolated.
6. Concurrency ≤ maxWorkers with real sessions; ask_user and submit confirmations in TUI (decline → zero submissions, approve → one).
7. `/ctf stop` removes containers, keeps volumes; `/ctf purge <id>` removes only that event; history deny/approve import.
8. Worker refusal surfaced, no head retry; ordinary OMP model/tools still work after `/ctf`.
Use a controlled local CTF fixture site (e.g. CTFd in Docker reachable from containers), never a third-party target without authorization.

## Constraints to keep when fixing
No host Eval/browser/bash substitutes; don't weaken tool restrictions; argv-only Docker; no host mounts/socket in challenge containers; installs happen only in `scripts/setup.sh` (explicit operator run), never from `/ctf`; head never retries worker refusals; head model never persisted; auto-submit default off.
