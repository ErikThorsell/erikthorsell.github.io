---
title: "You deploy the attack yourself"
classes: wide
---

## 7. Supply chain: pinned is not the same as reviewed

- Pin images by digest and enforce it at admission, so what runs is exactly what was reviewed.
- Automate updates, with a soak period before automerge. Know the failure mode: a soak can silently *starve*
  fast-releasing dependencies, so alert when updates stop arriving, not only when they fail.
- Scan running images for CVEs, and know what the scanner can't see: runtimes compiled from source into an image
  (common in official language images) are invisible to package-based scanners. Follow advisories for what you expose.
- Protect the default branch. If CD applies `main`, then whoever can push to `main` runs your cluster. That
  includes your update bot: scope its token, keep it off the apps that hold cluster-wide rights, and never let it
  update itself unreviewed.
- Pin CI actions to commit SHAs and give every workflow an explicit, minimal `permissions:` block.
