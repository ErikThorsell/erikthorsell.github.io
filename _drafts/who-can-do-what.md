---
title: "Who can do what in your cluster"
classes: wide
series: one-person-kubernetes
---

<!-- Left over from assume-they-got-in.md -->

## Notice the foothold

- Cluster audit logs catch everything that goes through the API: exec, port-forward, Secret reads, RBAC changes.
  Keep them, ship them off-cluster, and alert on the few events that matter.
- An RCE in a web app never touches the API. The cheapest signal: alert on **denied egress from internet-facing
  pods**. With tight allowlists, a shell calling home is a policy drop.
- Baseline first. Legitimate drops exist (update checks, telemetry), and they need to be explained one by one
  before the alert means anything.
- Kernel-level runtime sensors are great where you can run them; don't let their absence stop you from doing the
  above.

## Who holds the keys to the cluster

- Split CD tooling into projects so a leaf app cannot create cluster-scoped resources or leave its own namespace.
- No standing cluster-admin for humans. Who holds it, and how is it obtained?
- A signing key in your IdP that maps to cluster-admin makes the IdP a cluster-admin. Check what your OIDC groups
  are bound to.

## AI agents get their own sandbox

- Coding agents with cluster access are a new kind of user: fast, tireless, and acting on text they read.
- One disposable namespace per session; deleted when the session ends.
- Profiles per task (no access / read-only / slightly more), granted by RBAC, never by a prompt.
- Secrets are never readable outside the session's namespace; the agent asks the API (`kubectl auth can-i`) before
  trying, and every refused exec or Secret read notifies a human.
- Work leaves only as a branch in a separate repository that a human reviews and lands. The agent can't push to the
  repository CD deploys from.
- The same restrictions apply to the agent's network: egress to the internet, not to the LAN or other namespaces.
