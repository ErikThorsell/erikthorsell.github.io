---
title: "Exposing a cluster to the Internet"
classes: wide
---

## Exposing your cluster to the Internet

## 2. Make the edge boring

- As few open ports as possible. Ideally one: 443, to one address.
- Certificates via DNS-01, so port 80 never needs to be open for ACME.
- HSTS everywhere, enforced by policy rather than remembered per route.
- What answers on that address should be a short, explicit list, and being on it should be a deliberate act.
- Patch what is exposed first. Being "one release behind" is a choice you make per app, not a default.

## 3. One load balancer per trust tier

- Separate LB addresses (or separate ingress gateways) for *public*, *internal* and *admin*, instead of one ingress
  for everything with hostname routing deciding the rest.
- Admit routes to each gateway by **namespace label**, so exposing an app means labelling its namespace. One visible
  switch, easy to review, easy to audit.
- Only the public address is reachable from the internet. Host-header tricks against it reach nothing internal:
  the route is not attached there.
- Admin UIs (dashboards, CD tooling, storage consoles) never share a gateway with anything a customer can reach,
  and every one of them sits behind SSO, including the ones that "have no data".

## 9. Segment the network around the cluster

- VLANs by trust, not by device type: servers, staff devices, guests, IoT/cameras, management.
- Management interfaces (BMCs, storage UIs, hypervisors) on their own segment. If they share a segment with the
  nodes, the firewall cannot filter that path.
- Devices that can't be patched go into a quarantine segment, not back onto the staff network.
- Remote access through a mesh VPN with per-group ACLs, and decide explicitly which groups may reach everything.
