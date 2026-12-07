# Deploying ytt on ardenone-cluster (co-hosted with ibkr-mcp)

This document covers the specific deployment of ytt on `ardenone-cluster`
alongside the existing `ibkr-mcp` service on `mcp.ardenone.com`.

For a generic self-hosted deployment (no ardenone specifics), see
[self-hosting.md](self-hosting.md).

## Architecture

```
Cloudflare edge
  └─ Shared Cloudflare Tunnel (062c8e8a-…)
       └─ Traefik (ardenone-cluster)
            ├─ Host(mcp.ardenone.com) + PathPrefix(/ibkr)  → ibkr-mcp (ns ibkr-mcp)
            ├─ Host(mcp.ardenone.com) + PathPrefix(/ytt)   → ytt (ns ytt)
            └─ Host(mcp.ardenone.com)
               + PathPrefix(/.well-known/oauth-protected-resource/ytt)  [priority 1000]
               + PathPrefix(/.well-known/oauth-authorization-server/ytt) [priority 1000]
                   → ytt (ns ytt)  ← additive, ibkr's route unchanged
```

**ytt is purely additive** — it adds new IngressRoute rules and never edits
ibkr's manifests.  ibkr's existing routes continue to function unchanged.

## GitOps path

> **CI moved off iad-ci (2026-12-07).** iad-ci is retired (unschedulable since 2026-11-30, hard stop 2026-12-08 17:00 CT); nothing should depend on it. CI runs on Argo Workflows on **ardenone-cluster, namespace `ci`**: shared templates vendored under `declarative-config/k8s/ardenone-cluster/ci/` (upstream `argo-ci-templates`), triggers in `declarative-config/k8s/ardenone-cluster/argo-events/ci-generic-sensor.yml`, Forgejo push webhook to `https://webhooks-ardenone-cluster.ardenone.com/ci-push`; read-only status: `kubectl --server=http://traefik-ardenone-cluster:8001 -n ci get workflows`. Porting recipe: `declarative-config/docs/spot-exit/ci-skeleton.md`. ytt's `ytt-build` (test gate, Docker Hub + GHCR publish, anonymous-pull check) is **NEEDS-PORT on ardenone-cluster** (`declarative-config/docs/spot-exit/ci-move-list.md` row 20), tracked by `declarat-33d4f455`; until it lands, a release has no automated build. iad-ci names below describe the retired path, kept as the behaviour the port must preserve.

All changes go through `jedarden/declarative-config` → ArgoCD.  Never
`kubectl apply` directly (ArgoCD `selfHeal` reverts live edits).

```
jedarden/declarative-config
  k8s/ardenone-cluster/ytt/       ← produced by this repo's deploy/ directory
    namespace.yaml
    deployment.yaml
    service.yaml
    pvc.yaml                       (2Gi, longhorn)
    external-secret.yaml           (ESO/OpenBao: ardenone-cluster/ytt/*)
    ingressroute.yaml              (additive; ibkr untouched)
    middlewares.yaml               (ytt-sse, ytt-cors)
    certificate.yaml               (ardenone-ca-issuer → mcp-ardenone-com-tls in ns ytt)
    networkpolicy.yaml             (DNS port-53 always; whisper-openai; broad HTTPS)
    servicemonitor.yaml            (server + canary; Prometheus scrape)
    prometheusrule.yaml            (5 alerts; promtool check rules passes)
    canary-deployment.yaml         (yt-dlp probe; metrics :8081)
    test-deployment.yaml           (sleep infinity; kubectl exec integration tests)
```

## ArgoCD application

The ApplicationSet auto-discovers `k8s/ardenone-cluster/ytt/` and creates
`ytt-ns-ardenone-cluster` (ns `ytt`, `CreateNamespace=true`).

```bash
# Check app status (read-only ArgoCD proxy):
curl -sk https://argocd-ro-ardenone-manager-ts.ardenone.com:8444/api/v1/applications \
  | python3 -m json.tool | grep -A5 '"name":"ytt'
```

## Secrets (OpenBao/ESO)

Paths in OpenBao under `ardenone-cluster/ytt/*`:

| Path | Value |
|------|-------|
| `ardenone-cluster/ytt/oauth-client-secret` | Random 32-byte hex; FastMCP AS token signing key |
| `ardenone-cluster/ytt/oauth-client-id` | `claudeai` (static client name) |
| `ardenone-cluster/ytt/allowed-subjects` | Comma-separated `sub` values (initially empty) |
| `ardenone-cluster/ytt/proxy-url` | Optional Webshare URL (may be empty) |

The `ExternalSecret` creates a K8s Secret named `ytt-secrets` in ns `ytt`.

## .well-known routing (do-no-harm guarantee)

The IngressRoute adds two additive rules with `priority: 1000` for ytt's
OAuth metadata paths.  ibkr's broad `PathPrefix(/.well-known)` rule has no
explicit priority (Traefik auto-computes ~80 from string length).  With priority
1000, ytt's rules always win for `/ytt` suffixes; everything else falls through
to ibkr's rule unchanged.

**Verification after deploy:**

```bash
# ytt metadata — must say /ytt:
curl -s https://mcp.ardenone.com/.well-known/oauth-protected-resource/ytt | python3 -m json.tool
# Expected: "resource": "https://mcp.ardenone.com/ytt"

# ibkr metadata — must be byte-for-byte unchanged from pre-deploy baseline:
curl -s https://mcp.ardenone.com/.well-known/oauth-protected-resource/ibkr | sha256sum
# Compare with the baseline captured before deploy.
```

## Whisper service

ytt connects to `whisper-openai.whisper-stt.svc.cluster.local:8000`.
This is the shared `whisper-openai` Deployment in ns `whisper-stt` on
`ardenone-cluster` (pre-existing, run by whisper-openai for pbx-web).

The NetworkPolicy allows outbound TCP to port 8000 in ns `whisper-stt`.

## Observability

- Metrics: `/ytt/metrics` (ClusterIP, scraped by `ServiceMonitor/ytt`)
- Canary metrics: `:8081` (scraped by `ServiceMonitor/ytt-canary`)
- Alerts: `PrometheusRule/ytt` (5 rules; route via existing Alertmanager receiver)

Check metrics:

```bash
# In-cluster (from any pod):
curl http://ytt.ytt.svc:8080/ytt/metrics | grep ytt_
```

## CI/CD pipeline

1. Release commit to `jedarden/ytt` on Forgejo bumps `VERSION`
   (plus `pyproject.toml`, `ytt/__init__.py`, `CHANGELOG.md`).
2. Argo Events `ytt-sensor` fires on the push to `main`.
3. `ytt-build` WorkflowTemplate (iad-ci) validates the `VERSION` bump in the
   pushed commit, then kaniko-builds exactly that commit — the Dockerfile's
   test stage runs `pytest -m "not integration"` and a red suite aborts the
   build — pushes `ronaldraygun/ytt:<version>` to Docker Hub (what this
   Deployment pulls), copies the same image to `ghcr.io/jedarden/ytt:<version>`,
   smoke-tests it, and checks that it pulls anonymously.
4. The pinned tag in `declarative-config/k8s/ardenone-cluster/ytt/deployment.yml`
   is bumped by a manual commit (CI never auto-bumps); ArgoCD syncs the
   updated Deployment and the pod restarts with the new image.

The image is published to two registries.  This Deployment pulls
`ronaldraygun/ytt` from Docker Hub (a private namespace, via the
`docker-hub-registry` pull secret).  The public one — what the README quick
start and the self-hosting guide pin — is `ghcr.io/jedarden/ytt`, which is
pullable without auth only once its GHCR package is public: a one-time
operator flip with a one-line anonymous-pull check, in
`deploy/DEPLOY-CHECKLIST.md` §3 (a 401 there means the flip is pending).
The decision is recorded in `docs/plan/plan.md` ("Image publishing").

Watch builds (read-only): `kubectl --server=http://traefik-ardenone-cluster:8001 -n ci get workflows`

## Rollback

The full upgrade/rollback workflow — Recreate-strategy downtime, what state
survives a swap, post-deploy validation, and the kubectl do-not list — is
[deploy/RUNBOOK.md](../../deploy/RUNBOOK.md).  The short form:

```bash
cd ~/jedarden-declarative-config
git revert HEAD    # reverts the tag-bump commit
git push
# ArgoCD syncs; Deployment rolls back to previous image.
```

Never `kubectl rollout undo` (ArgoCD selfHeal reverts it immediately).

## Running integration tests in-cluster

`ytt test --integration` shells out to pytest, so it needs a checkout (the
published image ships without `tests/`) and residential egress — run it from
a pod in `ardenone-cluster` with the repo available, not from a datacenter
machine.

Exec-ing into the pod is an **operator** step: the credential-free read-only
proxy (`http://traefik-ardenone-cluster:8001`) forbids `pods/exec`, so it
cannot run this for you (verified live 2026-09-25 — an exec attempt through
the proxy fails with `unable to upgrade connection: Forbidden`; the boundary
is documented in
[deploy/RUNBOOK.md §7](../../deploy/RUNBOOK.md)).
Use a kubeconfig that grants `pods/exec` on ns `ytt` — the same pattern as
the canary gate, cache, OAuth-state, and transcript-deletion runbooks:

```bash
KC=<a kubeconfig with pods/exec on ns ytt>   # the read-only proxy cannot exec — RUNBOOK §7
kubectl --kubeconfig="$KC" exec -it -n ytt deploy/<pod-with-checkout> -- \
  env YTT_TEST_TOKEN=<bearer-token> ytt test --integration
```
