---
title: "The way around your cluster"
classes: wide
series: one-person-kubernetes
---

## 10. Your SaaS accounts are your perimeter

- A targeted attacker will look for the account that skips all of the above: the Git host, the password manager
  that feeds your secrets, the IdP, the DNS registrar (DNS control means valid certificates for your domain), the
  VPN's identity provider, cloud tunnels that bypass the firewall entirely.
- Phishing-resistant MFA (passkeys / security keys) on those first. TOTP is better than nothing, and it can be phished.
- Inventory outbound-established tunnels: they are inbound exposure that your firewall never sees. Treat anything
  they publish as public, including "static" paths that skip authentication.
- Certificate Transparency publishes every hostname you get a certificate for. Obscure hostnames are not a control.

## 11. Developer laptops

- The likeliest ransomware path is a laptop with write access to shared storage, not the cluster.
- No standing write grants to irreplaceable data; grant them for the task, then remove them.
- Short-lived cluster credentials, tied to SSO; nobody keeps a cluster-admin kubeconfig on disk.
