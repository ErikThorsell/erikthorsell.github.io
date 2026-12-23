---
title: "Assume they got in"
classes: wide
---

## 4. Egress is where footholds become breaches

- Default-deny egress per namespace; each app gets an allowlist of what it actually calls.
- A cluster-wide deny of your private network ranges (RFC1918) that **no app is exempted from**. Apps that need a
  LAN host get a specific allow; never punch an exception into the shared deny. Explain why: exceptions accumulate,
  and nobody reviews the deny itself.
- Traps worth knowing (each one is a real gap that looked closed):
  - CIDR rules may not match nodes: some CNIs treat node IPs as identities, not addresses, so "deny 10.0.0.0/8"
    still lets a pod reach every port on every node. Restrict node egress by port explicitly.
  - An allowlist by DNS name still lets data out *through* DNS. Pin which names a pod may resolve, not just
    which ones it may connect to.
  - "The internet" usually includes your LAN. `world` or `0.0.0.0/0` allows must subtract private ranges.
- Deny rules usually have no audit mode: before enforcing, watch dropped flows for a full cycle of cron jobs and
  backups.

## 5. Notice the foothold

- Cluster audit logs catch everything that goes through the API: exec, port-forward, Secret reads, RBAC changes.
  Keep them, ship them off-cluster, and alert on the few events that matter.
- An RCE in a web app never touches the API. The cheapest signal: alert on **denied egress from internet-facing
  pods**. With tight allowlists, a shell calling home is a policy drop.
- Baseline first. Legitimate drops exist (update checks, telemetry), and they need to be explained one by one
  before the alert means anything.
- Kernel-level runtime sensors are great where you can run them; don't let their absence stop you from doing the
  above.

## 6. Contain blast radius inside the cluster

- No pod gets a service account token it doesn't use.
- Pod Security `restricted` by default; every namespace declares its level, and exceptions are written down.
- Privileged containers are usually a workaround (often for a device), not a requirement. Find the real fix.
- Split CD tooling into projects so a leaf app cannot create cluster-scoped resources or leave its own namespace.
- No standing cluster-admin for humans. Who holds it, and how is it obtained?
- A signing key in your IdP that maps to cluster-admin makes the IdP a cluster-admin. Check what your OIDC groups
  are bound to.

## 8. AI agents get their own sandbox

- Coding agents with cluster access are a new kind of user: fast, tireless, and acting on text they read.
- One disposable namespace per session; deleted when the session ends.
- Profiles per task (no access / read-only / slightly more), granted by RBAC, never by a prompt.
- Secrets are never readable outside the session's namespace; the agent asks the API (`kubectl auth can-i`) before
  trying, and every refused exec or Secret read notifies a human.
- Work leaves only as a branch in a separate repository that a human reviews and lands. The agent can't push to the
  repository CD deploys from.
- The same restrictions apply to the agent's network: egress to the internet, not to the LAN or other namespaces.
