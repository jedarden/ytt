# ytt Operator Runbook — single-replica upgrade & rollback

How to take `ytt` from *new code merged* to *validated in production* on
`ardenone-cluster`, and how to get back when it goes wrong.  The deployment is
a **single replica with `strategy: Recreate`** — every swap is a brief,
deliberate outage, and this runbook explains what happens in that window, what
state survives it, and what must never be done directly with `kubectl`.

Related docs:

| Doc | Covers |
|---|---|
| [DEPLOY-CHECKLIST.md](DEPLOY-CHECKLIST.md) | Release SOP (VERSION bump → CI image → pin tag) + human-gated steps |
| [CACHE-RUNBOOK.md](CACHE-RUNBOOK.md) | Cache PVC: backup/restore, disk exhaustion & ENOSPC recovery, scratch cleanup |
| [TRANSCRIPT-DELETION-RUNBOOK.md](TRANSCRIPT-DELETION-RUNBOOK.md) | Deleting one video's cached transcripts: scoping, blast radius, verification, what is unrecoverable |
| [AUTH-ROTATION-RUNBOOK.md](AUTH-ROTATION-RUNBOOK.md) | Rotating the OAuth client secret, the signing key, and the allowlist: restart sequencing, old/new token behavior, rollback |
| [README.md](README.md) | The `deploy/` ↔ `declarative-config` mirror and how to refresh it |
| [docs/notes/single-replica.md](../docs/notes/single-replica.md) | Why `replicas: 1` is a correctness constraint, not a sizing choice |
| [docs/usage/deploy-ardenone.md](../docs/usage/deploy-ardenone.md) | Architecture, routing, secrets, observability |
| [docs/notes/canary-first-fetch.md](../docs/notes/canary-first-fetch.md) | Canary evidence and what the `ytt_canary_*` signals mean |

## Source of truth and the one legitimate write path

The applied manifests live in **`jedarden/declarative-config`**
(`k8s/ardenone-cluster/ytt/`), synced by ArgoCD Application
`ytt-ns-ardenone-cluster` with `selfHeal` on.  The only sanctioned change is:

```
edit declarative-config → commit → push → ArgoCD syncs
```

If a sync lags, force it from the ArgoCD UI — that *applies the repo state*,
it does not bypass GitOps.  Everything `kubectl` can do to these objects is
either read-only or forbidden (§7).

## 1. Upgrade path (GitOps)

### 1.1 Build the image

> **CI moved off iad-ci (2026-12-07).** iad-ci is retired (unschedulable since 2026-11-30, hard stop 2026-12-08 17:00 CT); nothing should depend on it. CI runs on Argo Workflows on **ardenone-cluster, namespace `ci`**: shared templates vendored under `declarative-config/k8s/ardenone-cluster/ci/` (upstream `argo-ci-templates`), triggers in `declarative-config/k8s/ardenone-cluster/argo-events/ci-generic-sensor.yml`, Forgejo push webhook to `https://webhooks-ardenone-cluster.ardenone.com/ci-push`; read-only status: `kubectl --server=http://traefik-ardenone-cluster:8001 -n ci get workflows`. Porting recipe: `declarative-config/docs/spot-exit/ci-skeleton.md`. ytt's `ytt-build` (test gate, Docker Hub + GHCR publish, anonymous-pull check) is **NEEDS-PORT on ardenone-cluster** (`declarative-config/docs/spot-exit/ci-move-list.md` row 20), tracked by `declarat-33d4f455`; until it lands, a release has no automated build. iad-ci names below describe the retired path, kept as the behaviour the port must preserve.

Covered by [DEPLOY-CHECKLIST.md](DEPLOY-CHECKLIST.md) §1–§3, condensed:

1. Bump all six version-bearing files — `VERSION`, `pyproject.toml`,
   `uv.lock` (regen with `uv lock`), `ytt/__init__.py`, `README.md`
   (quick-start image), `docs/usage/self-hosting.md` (compose image) — plus
   a `CHANGELOG.md` section and compare links, in one commit in
   `jedarden/ytt`; tag it `v<version>` (annotated) and push the commit and
   the tag to Forgejo.  `scripts/definition-of-done.sh` fails the gate when
   any of these drift apart (added after 0.2.20 shipped with five of the six
   still at 0.2.19 and no tag — bead `ytt-d18f0ab1`).
2. The push webhook fires `ytt-sensor` → `ytt-build` (iad-ci), pinned to the
   pushed commit: the `VERSION` bump is validated, the Dockerfile's test stage
   runs `pytest -m "not integration"` as a build gate, `ronaldraygun/ytt:<version>`
   is pushed to Docker Hub (the cluster's image), and the same image is copied
   to `ghcr.io/jedarden/ytt:<version>` (the public one).
3. Watch the workflow (`kubectl --server=http://traefik-ardenone-cluster:8001 -n ci get workflows`,
   the recipe in DEPLOY-CHECKLIST §2).  **Do not pin a tag
   that has not finished building** — the pin step is what makes the cluster
   pull it.

### 1.2 Swap the deployment

The image tag is pinned by hand (CI never auto-bumps the deployment):

```
declarative-config/k8s/ardenone-cluster/ytt/deployment.yml
- image: ronaldraygun/ytt:<old>
+ image: ronaldraygun/ytt:<new>
```

Commit + push.  ArgoCD syncs, and because the strategy is `Recreate` the
cluster performs the kill-then-start swap described in §2.

Anything that changes a manifest goes through this same door — env var
changes, allowlist entries, resource changes — not just image tags.  One env
var caveat: `YTT_CACHE_MAX_BYTES` must stay comfortably **below** the PVC
request (2Gi); startup validates the cap against `statvfs` on the mounted
filesystem, which reports less than the nominal request (ext4 reserved
blocks), and an over-large cap CrashLoopBackOffs the pod on boot.  The
deployment pins 1800Mi against the 2Gi `ytt-cache` PVC for exactly this
reason.

### 1.3 What the cluster does during the swap

Timeline for an image-tag bump (`Recreate`, no surge pod ever exists):

| Phase | What happens | Typical duration |
|---|---|---|
| Terminate | Old pod gets SIGTERM; uvicorn stops accepting and waits for in-flight requests, capped by the 30 s default grace period, then SIGKILL.  The singleton `flock` dies with the process (kernel-held; no cleanup, ever). | ≤ 30 s |
| Gap | **No ytt pod exists.**  This is the outage window's floor. | seconds |
| Schedule + pull | New pod scheduled; `imagePullPolicy: IfNotPresent` pulls the new tag through `docker-hub-registry`.  First pull of a fresh tag is the dominant, most variable cost. | tens of seconds — minutes |
| Boot | Observed live (pod `ytt-7956cff687-mswbh`, 2026-09-18): storage validation → `singleton_lock_acquired` → `Server startup` → egress probe (~0.14 s) → uvicorn listening < 0.2 s after the lock. | < 1 s of app boot |
| Ready | Readiness probe (`/ytt/health`, initialDelay 5 s, period 10 s) passes; endpoints flip over.  First 200 observed ~7 s after process start. | ~5–15 s |

Two properties worth internalizing:

- **The flock makes an overlap impossible, not just unlikely.**  If the
  strategy were ever `RollingUpdate` (default `maxSurge ≥ 1`), the new pod
  would boot *while the old one still holds the lock*, log
  `Single-replica invariant violated` with the recorded holder
  (pid/hostname/started_at/version), exit 1, and CrashLoopBackOff until the
  old pod exited — downtime by crash-loop instead of by design.
  `Recreate` is load-bearing; `tests/unit/test_single_replica.py` asserts it
  (and `replicas: 1`) on every Deployment under `deploy/k8s/` so an edit
  can't silently reintroduce rolling swaps.
- **A crash-looping pod never wedges the lock.**  The kernel releases the
  `flock` on every process death, so a bad image that dies at startup is
  always recoverable by rollback (§5) without touching the lockfile.  Never
  delete `/cache/.ytt-singleton.lock` — the file is a holder *record* for
  error messages; the lock is the `flock` itself, and the dotfile is
  invisible to the cache scan by design.

### 1.4 Client impact during the swap

Single replica = no HA, accepted for v1 (plan §"Single replica = no HA").
During the window, MCP calls fail to connect; the Claude connector retries.
A client mid-pagination can resume once the server is back (the cursor is
client-supplied; completed transcripts are re-served from cache — see the
caveat in §2.2).

## 2. State across an upgrade

| State | Where | Survives the swap? |
|---|---|---|
| Transcript cache files (`*.txt` + `.json` sidecars) | `ytt-cache` PVC (2Gi longhorn, `/cache`) | **Files yes** — the PVC is untouched by any upgrade or rollback |
| Cache in-memory inventory + LRU byte-counter | process | No — see the wiring gap below |
| OAuth client registrations + issued tokens (FastMCP OAuthProxy) | `ytt-oauth-state` PVC (256Mi, `/state` via `FASTMCP_HOME`) | **Yes** — connected clients do *not* re-login on upgrade.  This is the PVC's entire reason to exist |
| Whisper job registry (in-flight + completed ASR jobs) | process | **No** — every job is lost (§2.1) |
| Whisper scratch audio (partial downloads) | `emptyDir` (600Mi cap) | No — dies with the pod, by design |
| Rate-limit buckets, Whisper quotas, single-flight map | process | No — budgets reset to full; a retry mid-window re-fetches |

### 2.1 In-flight Whisper jobs are lost — say so to users

The ASR job registry is in-memory.  A pod swap destroys it:

- A transcription running at SIGTERM is killed (grace period caps it at 30 s,
  far below a long video's `YTT_WHISPER_TIMEOUT_SEC`), and its scratch audio
  vanishes with the pod.
- A client that afterwards polls `get_transcript_job` gets `not_found`.
  The tool's contract handles this: re-call `get_youtube_transcript`, which
  re-kicks the job from scratch (fresh audio download, fresh quota spend).

Operational consequence: **schedule upgrades for a quiet period**, and if an
ASR-heavy session is in flight (`YTT_MAX_PENDING_WHISPER_JOBS` queue deep,
`ytt_whisper_*` metrics active), let it drain before pinning the new tag.

### 2.2 Known gap: the cache is *preserved* but not *re-registered* after restart (as of 0.2.20)

Honest operator expectation-setting: the plan calls for `startup_scan()` to
rebuild the cache inventory from the PVC on boot, but as of 0.2.20 that wiring
is not on the boot path (no `cache_startup_scan` event in the observed startup
logs, and no call site in the package).  Practical effect of an upgrade:

- Transcripts cached *before* the swap sit on the PVC but are **not served**
  until the same `(video_id, lang)` is fetched again — the post-upgrade cache
  behaves cold.
- The LRU byte-counter only ever sees post-restart units, so pre-restart files
  are invisible to eviction and slowly accumulate toward the PVC cap across
  restarts (bounded by the 2Gi volume; harmless for a long while, not free).

This is a code fix, not an operational workaround — see bead
`ytt-4f1c45c2` in the ytt workspace.  Until it lands, "cache preserved" in the
table above means *files preserved*, not *warm*.  Backup, restore, and
disk-exhaustion procedures for this volume live in
[CACHE-RUNBOOK.md](CACHE-RUNBOOK.md).

## 3. Post-deploy validation (run in order)

All `kubectl` here is read-only through the credential-free proxy — allowed
— **with one exception: step 4**.  Exec-ing into the pod is the write-shaped
`create` on `pods/exec`, and the proxy's RBAC deliberately withholds it
(verified live 2026-09-25: `auth can-i get pods|pods/log -n ytt` → `yes`,
`auth can-i create pods/exec -n ytt` → `no`; an exec attempt through the
proxy fails with `unable to upgrade connection: Forbidden`).  Step 4 is
therefore an **operator** step; every other step runs through `$KS`.

```bash
KS="kubectl --server=http://traefik-ardenone-cluster:8001"
```

1. **Pod ready, one replica, right tag**
   ```bash
   $KS get deploy -n ytt                          # ytt AND ytt-canary, both 1/1
   $KS get pods -n ytt -o wide                    # new pod Running, age seconds
   $KS get deploy ytt -n ytt -o jsonpath='{.spec.template.spec.containers[0].image}'
   ```
2. **Health** — `curl -s https://mcp.ardenone.com/ytt/health` → `{"status": "ok"}`.
3. **OAuth metadata + ibkr do-no-harm gate** — DEPLOY-CHECKLIST §6 verbatim:
   ytt's `/.well-known/*` must show `resource`/`issuer` `…/ytt`, and ibkr's
   two metadata hashes must be byte-identical to pre-deploy.  Any ibkr hash
   change → revert the declarative-config commit and push.
4. **Canary acceptance gate, in the new server pod** — the release gate after
   any image or egress change.  **The gate execs into the pod, so it is an
   operator step** — the credential-free proxy cannot exec (§3 intro, §7):
   ```bash
   KC=<a kubeconfig with pods/exec on ns ytt>   # the read-only proxy cannot exec — §7
   kubectl --kubeconfig="$KC" exec -n ytt deploy/ytt -c ytt -- ytt canary --gate \
     | tee "canary-gate-$(date -u +%Y%m%dT%H%M%SZ).json"
   ```
   **Retain the evidence (the durability contract).**  The `tee` file on the
   operator's box is the durable copy — the artifact the gate wrote inside
   the pod (`report.evidence_file`, default `/tmp/ytt-canary-evidence/`) has
   pod-lifetime retention and dies with the pod at the next Recreate swap;
   it is a convenience duplicate, never the release record (contract:
   `docs/notes/canary-gate-evidence.md` §4).  Assert the capture before
   moving on — it must exist, be non-empty, and parse as a gate report:
   ```bash
   F=$(ls -t canary-gate-*.json 2>/dev/null | head -1)   # the copy tee just wrote
   if [ -n "$F" ] && [ -s "$F" ] && jq -e '.gate' "$F" >/dev/null; then
     echo "durable copy retained: $F — paste it into the release bead"
   else
     echo "NO RETAINED EVIDENCE — tee file missing, empty, or not a gate report; re-run the gate before proceeding"
   fi
   ```
   The gate runs `ytt canary --once` (direct) **and** `--via-proxy` when
   `YTT_PROXY_URL` is configured **and** the browser-primary probe when
   `YTT_BROWSER_WS_URL` is configured. Each leg's `egress.path` identifies
   the route it classified: `direct` is the server pod's native exit,
   `via_proxy` is the proxy exit, and `browser` is measured by Chromium in
   the `ytt-browser` pod. A browser pass requires both a working PO-token
   caption fetch and residential browser egress; the server's startup
   egress gauge does not classify the browser pod. The gate writes the
   combined JSON evidence (default
   `/tmp/ytt-canary-evidence/`), and exits 0 **only** on a full pass.
   Exit 1 = gate failed: the report's `remediation` field names the
   rollback/escalation path (§3.1 below) and the report's `probes` half
   carries the per-probe detail.  Like `ytt canary --once`, the gate does
   not touch the singleton
   lock — only `serve()` does — so it is safe alongside the live server; the
   same is true of `ytt selftest`.  (A stray `ytt serve` exec'd into the pod
   *will* exit 1 on the lock — that's the tripwire working.)

   **Read-only corroboration while the operator gate is pending** — an agent
   (or any operator without a `pods/exec` kubeconfig) collects this through
   `$KS` and hands the gate step over.  It corroborates the egress path but
   **never substitutes for the gate**: only the gate exercises the *new*
   image's fetch code end to end.
   ```bash
   # the server's startup classification (proxy exit when configured):
   $KS logs -n ytt deploy/ytt --timestamps | grep -m1 'Startup egress probe'
   #   → "is_residential": true for that classified route
   # the standing loop (same probe code, separately pinned image) kept
   # succeeding through the swap — continuity, not the new image:
   $KS logs -n ytt deploy/ytt-canary --timestamps | tail -5
   # and the server-side egress gauge on the public endpoint:
   curl -s https://mcp.ardenone.com/ytt/metrics | grep -E 'ytt_egress_is_residential'   # → 1.0
   ```
5. **Standing canary Deployment is healthy** — `ytt-canary` is a separate
   Deployment and does **not** restart when the server does; check its probe
   loop kept succeeding through the upgrade:
   ```bash
   $KS logs -n ytt deploy/ytt-canary --timestamps | tail -5   # "Canary probe succeeded"
   ```
   Metrics via the `ytt-canary` ServiceMonitor scrape (`:8081`):
   `ytt_canary_failures_total` steady at its pre-upgrade value and
   `time() - ytt_canary_last_success_timestamp_seconds` < 600.  The
   `YttCanaryFailed` alert fires only past 1800 s, so *no* alert ≠ *validated*;
   run step 4 regardless.
6. **Metrics + egress classification** — `curl -s
   https://mcp.ardenone.com/ytt/metrics | grep -E 'ytt_egress_is_residential'`
   must read `1.0`.  `YttEgressNotResidential` firing after an upgrade means
   the server's classified route (configured proxy exit, otherwise native)
   is unexpected — check the startup egress log. The browser pod's class is
   in the gate's `probes.browser.egress`, not this gauge.
7. **Optional, heavier** — in-cluster integration suite from a pod with a
   checkout: `ytt test --integration` (see `docs/usage/deploy-ardenone.md`).
   Needs residential egress; never chases these from a datacenter machine.

### 3.1 The canary acceptance gate — decision table

Step 4's gate (`ytt canary --gate`, bead `ytt-026fdbb4`) encodes this
section mechanically; the table below is the same logic in prose (mirrored by
`ytt.canary_gate.remediation_for`, the two are updated together).  It applies
to **any** release that touched the image or the egress configuration — a
new pinned tag, a `YTT_PROXY_URL` change, a proxy-provider swap.

**Rule: the release is not done until the gate exits 0.**  Green health
probe + unchanged OAuth metadata + no firing alerts do *not* prove the new
pod can reach YouTube; only the gate does.

On a failure: **re-run the gate once before acting** — single failures can
be transient (a YouTube-side blip, a proxy flap).  On a repeat failure, act
on the **first failing probe** (`report.failed_probe`) and its
`outcome` (`report.verdict`):

| First failing probe | `outcome` | Action |
|---|---|---|
| `via_proxy` (proxy configured) | `ip_blocked` | The fallback egress path is broken. If the release changed `YTT_PROXY_URL`/proxy handling → **roll back** (revert the declarative-config change, push; §5) and re-gate. Otherwise the proxy's residential IP is burned or quota exhausted → **escalate** to the proxy/egress owner with the evidence JSON; rollback will not help. Direct probe failing too = fetches down for users → treat as an incident. |
| `direct` (proxy configured, `via_proxy` passed) | `ip_blocked` | Native egress blocked, proxy healthy — the caption path degrades to its proxied fallback (bandwidth cost, still serving). Not a release defect; **rollback will not fix it**. **Escalate** to the egress owner with the evidence, and decide explicitly whether to keep or revert the tag. |
| `direct` (no proxy configured) | `ip_blocked` | If the release changed fetch code or bumped yt-dlp → **roll back** (§5) and re-gate on the previous tag. Otherwise the egress IP is burned → **escalate** to the egress owner with the evidence. |
| `browser` (browser path configured) | `ip_blocked` or another path-down outcome | The browser-primary caption path is down — every transcript fetch is silently falling back to yt-dlp. If the release changed `YTT_BROWSER_WS_URL`, the browser Deployment, or its NetworkPolicy → **roll back** (revert that manifest change in declarative-config, push; §5) and re-run the gate. Otherwise the browser server is unreachable or refusing connections — check the ytt-browser pod and its egress NetworkPolicy (the connect-refused shape of bead `ytt-1e4c448b`) → **escalate** to the maintainers with the evidence JSON. |
| `browser` | `empty_body` | The browser player's caption request came back with an empty body — the PO token was missing or rejected (the detected-as-automation class). If the release touched the browser launch options, the stealth settings, or fetch code → **roll back** (revert the tag pin in declarative-config; §5) and re-gate on the previous tag. Otherwise the browser Deployment's Chromium or its launch config drifted → **escalate** to the maintainers with the evidence JSON. |
| `browser` | `rate_limited` | The browser-primary caption path was rate-limited by YouTube — the browser pod's shared egress IP is burned or its quota is exhausted. **Rollback will not fix it**; **escalate** to the egress owner with the evidence JSON, and decide explicitly whether to keep or revert the tag (fetches still serve through the yt-dlp fallback, at reduced caption coverage). |
| `browser` | `egress_non_residential` | The ytt-browser pod's egress IP is classified as non-residential even though the canary caption fetched. The PO-token path can fail on other videos from this IP. Check the browser pod's node and outbound route; restore residential egress, then re-run the gate. **Escalate** to the egress owner with the evidence JSON. `YTT_PROXY_URL` does not carry browser traffic. |
| `browser` | `egress_unclassified` | The browser pod's egress could not be classified. Check its ipinfo reachability and the browser WebSocket path, then re-run the gate. **Escalate** to the egress owner with the evidence JSON if it persists; caption success alone does not prove residential browser egress. |
| any probe except `browser` | anything else (`empty_body`, `private`, `rate_limited`, …) | Not an egress verdict — on the known-good canary video this is most likely a yt-dlp/extractor regression shipped in the new image → **roll back** (§5) and re-gate. If the release changed no fetch code → **escalate** to the maintainers with the evidence (the fixed canary video list itself may need updating). |
| any probe | `gate_error` | The gate crashed before a verdict — a tooling failure, **not** a canary result. Fix the gate environment and re-run; escalate with the evidence only if it persists. |

**Retain the evidence either way.**  The `tee`d stdout copy on the
operator's box goes into the release bead — pass or fail; that capture, not
the in-pod artifact, is the durable copy (`report.evidence_file`'s default
destination has pod-lifetime retention and dies with the pod —
`docs/notes/canary-gate-evidence.md` §4).  A pass without retained evidence
is an unauditable release; a failure without evidence is an escalation
nobody can act on.
The report contains no secrets: probe error strings are credential-redacted
and the proxy URL never appears.

## 4. Refresh the in-repo mirror

`deploy/k8s/` mirrors the applied manifests and is enforced byte-for-byte by
`tests/unit/test_deploy_parity.py` wherever a `declarative-config` checkout
sits alongside (part of `scripts/definition-of-done.sh`).  After every
declarative-config change, refresh the mirror with the canonical commands in
[README.md](README.md) — in the same release commit, or the next one.

## 5. Rollback

Rollback is the same door as rollout, in reverse — a git revert, not a kubectl
command:

```bash
cd <declarative-config checkout>
git log --oneline -3 -- k8s/ardenone-cluster/ytt/deployment.yml   # find the tag-bump commit
git revert <commit>
git push
# ArgoCD syncs; Recreate swaps the pod back to the previous pinned tag.
```

- **Speed:** the previous tag is usually already in the node's image cache
  (`IfNotPresent`), so the rollback swap skips the pull phase of §1.3 and is
  typically the fastest swap you can do.  If the pod lands on a different
  node, expect one pull.
- **What rollback restores:** the previous server behavior.  Nothing else —
  and nothing is destroyed by it.  Both PVCs stay untouched (revert a
  Deployment image/env change only), so cache files and OAuth state carry
  across the round trip.
- **What it does not resurrect:** Whisper jobs lost in the forward direction
  stay lost (§2.1) — clients re-kick.  Rate-limit and quota budgets reset
  again on the rollback swap.
- **Bad image that crash-loops at boot:** every crash releases the flock
  (§1.3), so just revert promptly; each minute in crash-loop is the same
  outage as any other swap gap, repeated.  There is no lock cleanup step and
  none is ever needed.
- **Bad config change (env var, wrong tag typo):** same revert path.  A
  startup-validating mistake (e.g. `YTT_CACHE_MAX_BYTES` over the usable
  volume size) shows up as CrashLoopBackOff with the validation error in
  `kubectl logs` — read it before reverting; it names the exact violated
  constraint.

### 5.1 Paired ytt/ytt-browser rollback

The Playwright client is part of the `ytt` image, while the Playwright server
is a separate `ytt-browser` image.  A production rollback therefore restores
the **two deployment pins as one pair**:

```text
ytt image                         contains playwright==X.Y.Z
ytt-browser image                 .../playwright/python:vX.Y.Z-noble
ytt-browser startup install       playwright==X.Y.Z
```

The exact patch versions must agree, and the client/server versions must at
least share `major.minor` (the release guard in §8 requires the stronger exact
match).  Never roll back only the browser image or only the ytt image: that
can leave the WebSocket transport on an unsupported client/server pair.

#### Before ArgoCD sync

If `tests/unit/test_browser_release_contract.py` or the deploy-parity check
fails, **do not push or sync the new pair**.  The failure means the release is
not a valid unit; correct the client wheel, lockfile, browser image, startup
pin, and mirror together, then rerun the guards in §8.  Keep the last known
good pair in place while doing so.

#### After sync: transport or compatibility failure

If the pair has already synced and the browser leg of `ytt canary --gate`
fails (especially `reason=connect`, repeated transport errors, or a
client/server major.minor mismatch), retain the gate JSON and browser pod
logs, then:

1. Identify the applied versions before changing anything:

   ```bash
   $KS get deploy ytt -n ytt -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
   $KS get deploy ytt-browser -n ytt -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
   $KS get pods -n ytt -o wide
   ```

2. In `declarative-config`, create **one rollback commit** that restores both
   `k8s/ardenone-cluster/ytt/deployment.yml` and
   `k8s/ardenone-cluster/ytt/browser-deployment.yml` to the last known good
   pair.  If the release was a single, pair-only commit, `git revert` that
   commit.  If the two pins came from separate commits, prepare both reversions
   with `git revert --no-commit` and commit them together.  Do not push an
   intermediate state that restores only one leg.

3. Push the single rollback commit and let ArgoCD reconcile.  Confirm both
   deployments report the previous exact pins and that `ytt-browser` is Ready;
   do not use `kubectl rollout undo`, `apply`, or a live pod mutation.

4. Re-run the full `ytt canary --gate` from §3 step 4 against the restored
   ytt pod and retain new JSON evidence.  The browser probe must pass; green
   direct/yt-dlp probes do not prove that the restored WebSocket pair works.
   If the known-good pair still fails, stop repeated rollbacks and escalate as
   an incident with both gate reports and the browser logs.

If users need service while a browser transport failure is being rolled back,
temporarily set `YTT_FETCH_MODE: "ytdlp"` through the same GitOps path described
in §8.  Mark the service degraded: this disables the browser-primary probe and
is not evidence that the Playwright pair is healthy.  Restore `browser` mode
and pass the browser leg of the gate before declaring the paired release
recovered.

## 6. Alerts that can fire around an upgrade

| Alert | Fires during an upgrade? | Note |
|---|---|---|
| `YttCanaryFailed` | No | The canary is a separate Deployment that keeps probing through the server swap |
| `YttEgressNotResidential` | Only if the new pod genuinely egresses wrong | Startup probe result; investigate, don't wait it out |
| `YttWhisperDown` | No (rate window 10 min) | A single mid-swap Whisper failure won't trip it |
| `YttHomeIPBurned` | No | Cannot fire at all as of 0.2.20: `ytt_fetch_blocks_total` has no increment site in the release (see `docs/notes/canary-first-fetch.md`; pre-registration tracked as bead `ytt-f77d1be4`) |
| `YttCacheUndersized` | Only after the §2.2 wiring gap is fixed | Evictions post-restart are from a cold-counter baseline until then |
| `YttBrowserFetchFailing` | Possibly | Needs ≥ 3 browser fetches in 30 m with > 50 % `infra_error`/`timeout` for 10 m. A swap of the `ytt-browser` pod (not of ytt) can trip it — see §8 |

## 7. What must NOT be done directly with kubectl

`selfHeal` reverts live mutations — so a direct kubectl change doesn't stick,
fights the controller while it lasts, and leaves no manifest record.  These
are forbidden, not just discouraged:

| Forbidden | Why specifically |
|---|---|
| `apply` / `create` / `patch` / `edit` / `annotate` / `label` / `replace` / `delete` on the Deployment, Service, IngressRoute, etc. | Reverted by `selfHeal`; the sanctioned path is a declarative-config commit ("Source of truth", above) |
| `kubectl scale` (any direction) | Up is a correctness violation, not capacity: at `replicas ≥ 2` the second pod fails the flock and CrashLoopBackOffs *by design*, and every in-process structure (cache counter, single-flight, job registry, rate buckets) is per-process.  Down is a pointless outage.  Capacity tuning = env vars in the manifest (§1.2) |
| `kubectl rollout restart` | A live mutation with no manifest record.  To bounce the pod, make the manifest say so (any applied change triggers the swap) and let ArgoCD sync |
| `kubectl rollout undo` | Reverted by `selfHeal` the moment it syncs — a rollback that isn't one.  Rollback = `git revert` in declarative-config (§5) |
| `kubectl delete pod` | An unsanctioned restart: same downtime and same in-flight-job loss as a real swap (§2), with no git history explaining it.  Pod deletions are not "cleanup" — the ReplicaSet wants that pod |
| `kubectl delete pvc` (`ytt-cache`, `ytt-oauth-state`) | Destroys the transcript cache **and** every connected client's OAuth session (forced re-login everywhere).  There is no undo |

Always allowed (read-only): `get`, `describe`, and `logs` for diagnostics —
through the credential-free proxy
(`kubectl --server=http://traefik-ardenone-cluster:8001 …`) or any read-only
kubeconfig.  **`exec` is not in that set**: it is the write-shaped `create`
on `pods/exec`, the proxy's RBAC withholds it (verified live 2026-09-25 —
`auth can-i create pods/exec -n ytt` → `no`; an attempt fails with
`unable to upgrade connection: Forbidden`), so every in-pod command — the
canary gate and `--once` probes, `ytt selftest`, cache/OAuth-state surgery —
needs a kubeconfig that grants `pods/exec` on ns `ytt`.  That is an operator
credential; no such kubeconfig is provisioned on `codinghome`.  An agent
collects the read-only evidence (§3 step 4's corroboration commands) and
hands the exec step to an operator — same split as the cache, OAuth-state,
and deletion runbooks.  The proxy's RBAC cannot write, so a denied write
there is the boundary working, not an outage to route around.

## 8. The browser server (`ytt-browser`)

ytt's primary caption fetch drives a real browser, because YouTube's caption
endpoint serves a body only to a request carrying a PO token that its own
player minted (design and measurements: `docs/notes/browser-fetch.md`).  The
browser lives in its **own pod** (`ytt-browser`, `playwright launch-server
--config` with the stealth options fixed on the server, one shared Chromium, a
fresh context per fetch, recycled every 6 h) so a browser crash or OOM cannot restart ytt and drop
its in-flight jobs.

**What it looks like when healthy:** `ytt_browser_fetch_total{outcome="ok"}`
climbing with traffic; ~2 s from request to caption body for a cache miss;
`ytt-browser` Running with no restarts.

**What to look at, in order, when `YttBrowserFetchFailing` fires** (read-only,
no kubectl writes):

1. `kubectl --server=http://traefik-ardenone-cluster:8001 get pods -n ytt` —
   `ytt-browser` restarting or `OOMKilled`?  (`describe pod` shows the last
   state.)  Memory is sized for `YTT_BROWSER_MAX_CONCURRENCY` (3) × ~0.7 GiB.
2. The *reason* ytt logs for each fallback —
   `browser caption fetch failed (<reason>: …); falling back to yt-dlp`:

   | `reason` | Meaning | Response |
   |---|---|---|
   | `connect` | server unreachable (pod down, DNS, restarting) — **or a NetworkPolicy denying ytt → `ytt-browser:3001`** (an immediate failure, ~1–2 s, with a Running pod and a clean server log) | check step 1; if the pod is healthy, check the `ytt` policy's egress rules before anything else |
   | `timeout` / `navigate` / `no_request` | slow or stuck page, player never asked for the track | usually transient; persistent ⇒ YouTube changed the player — escalate |
   | `empty_body` | `200` + 0 bytes: **YouTube rejected the PO token** — the browser is being flagged as automation | the arms-race signal: escalate; check the stealth launch options (`ytt/browser_fetch.py::BROWSER_LAUNCH_OPTIONS`) and the Playwright/Chromium versions |
   | `playability_blocked` | bot wall on this egress (`LOGIN_REQUIRED … not a bot`) | egress problem, same as `YttHomeIPBurned` — see `docs/notes/proxy-egress.md` |
   | `rate_limited` | the player's own caption request got `429` | back off; persistent ⇒ escalate |

3. While degraded, captions are still served by the yt-dlp fallback — for the
   subset of videos it can fetch (it `429`s on many).  `video_error` outcomes
   (private, unavailable, live) are correct answers and never count.

**Rollback (no image change):** set `YTT_FETCH_MODE: "ytdlp"` in
`k8s/ardenone-cluster/ytt/deployment.yml` in declarative-config, push, let
ArgoCD sync.  ytt then behaves exactly as before the browser path existed.

For a bad browser image, a transport failure after a coordinated bump, or a
client/server compatibility failure, use the paired rollback in §5.1 so the
ytt and ytt-browser pins return to the same known-good release together.

### Coordinated Playwright bump

The browser client and server are one release unit.  The current pair is
`playwright==1.63.0` with
`mcr.microsoft.com/playwright/python:v1.63.0-noble`; the image tag is a full
patch tag, never `latest` or a floating major/minor tag.  Client and server
must share major.minor, and the startup wheel pin must match the full image
version.  A mismatch can make every browser fetch fail at connect (and leaves
the ytt client falling back to yt-dlp).

For a future `X.Y.Z` bump, do these steps as one coordinated release:

1. In ytt, update the exact `playwright==X.Y.Z` dependency, regenerate
   `uv.lock`, and update the current pair in `docs/notes/browser-fetch.md` and
   the self-hosting example.
2. In `declarative-config`, update the ytt-browser Deployment's image to
   `mcr.microsoft.com/playwright/python:vX.Y.Z-noble` and its startup line to
   `pip3 install --quiet playwright==X.Y.Z`.  Update any enabled browser
   retest manifest in the same change.  Do not use a floating tag.
3. Refresh the ytt `deploy/` mirror from that exact declarative-config commit
   using the commands in [`deploy/README.md`](README.md), then run:

   ```bash
   uv run pytest tests/unit/test_browser_release_contract.py -q
   uv run pytest tests/unit/test_deploy_parity.py -q
   ```

   The first command is the version-match/release drift guard: it derives the
   expected pair from the client wheel and checks the image, startup pin,
   `uv.lock`, docs, deploy mirror, and available applied manifests together.
   A version bump must not bypass or weaken that guard; change the guard in the
   same release only when the contract shape itself changes.
4. Commit and push the ytt release and declarative-config manifest change,
   let ArgoCD sync, and confirm the new ytt-browser pod has the exact image
   tag.  Before calling the rollout complete, run the post-deploy
   `ytt canary --gate` in §3 step 4 and retain its JSON evidence.  The gate's
   browser leg must pass; a green yt-dlp fallback alone is not sufficient.

If any version-match guard or browser canary check fails, stop the rollout and
reconcile the pair before retrying.  Roll back through the GitOps revert path
in §5, not with `kubectl rollout undo` or a live pod mutation.

**Never expose it.**  The server is unauthenticated and can browse from the
home IP.  No IngressRoute, no `tailscale.com/expose`, no external-dns
annotation.  `NetworkPolicy` **is enforced** on this cluster (k3s runs its
embedded kube-router controller on every node; it has no pods, so it is easy
to miss): the `ytt` policy selects the ytt pod and must allow egress to
`ytt-browser:3001` — when that rule was missing, prod's first real browser
fetch failed at connect (`reason=connect`, ~1.4 s) and fell back to yt-dlp,
while the acceptance pod (not selected by the policy) worked (bead
`ytt-1e4c448b`).  The browser pod's own *ingress* is restricted by
`browser-networkpolicy.yml` to `app=ytt` and `app=ytt-caption-retest` on
`:3001`, so a new client of the browser must be added to **both** policies.
`tests/unit/test_browser_network_policy.py` holds the wiring (URL ↔ Service ↔
server config ↔ egress rule ↔ ingress admission) so a gap fails the build
instead of production.
Startup needs PyPI reachable (the Playwright package is `pip install`ed at
container start).
