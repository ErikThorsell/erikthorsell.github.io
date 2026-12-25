---
title: "Exposing a Kubernetes cluster to the Internet"
classes: wide
series: one-person-kubernetes
---

_This post is part of a series on [securing Kubernetes when IT is one person]({% post_url
2026-12-23-securing-kubernetes-when-it-is-one-person %})._

The moment you open a port to the Internet, someone will come knocking. Most connections come from bots. They don't know
who you are and they don't care. They scan everything, and if whatever answers looks like something they know how to
break, they will try. That's the _external drive-by_ from my first post.

I host fewer than five publicly exposed services in my cluster, and over the past 30 days I have received over 34 000
connections from almost 5 000 IP addresses. More than half of them just connected and never asked for anything. A bit
more than a quarter came from people actually _using_ my services, or opening something I've shared. The remaining 12%
were looking for _something_: bots guessing subdomains or trying paths such as `/.git/config`, and a few who asked for
one of my _internal_ services _by name_.

| What or who[^analysis]                                 | Share of connections |
|--------------------------------------------------------|---------------------:|
| Connected, but never asked for anything[^unclassified] |                59.4% |
| Authenticated users[^authenticated]                    |                23.5% |
| Unauthenticated visitors                               |                 5.2% |
| Scanners and bots                                      |                 8.3% |
| Targeted probes[^targeted]                             |                 3.6% |
{: style="width: fit-content; max-width: 100%; margin-left: auto; margin-right: auto"}

Is this a lot? Is this bad? Well, it's the Internet, so it's unavoidable, and I'd rather know who's poking at my stuff
than be ignorant about it. What I _can_ control is what they find, so let's discuss how we determine that.

## Do you need to expose it at all?

Let's start with stating the obvious: The best way to ensure you stay secure on the Internet is to minimise your
exposure to zero. Don't make a service publicly available unless it has to be. If you're hosting something to be used
only by trusted parties (colleagues, family, friends, or systems you own), use a VPN such as
[Tailscale](https://tailscale.com/)[^tailscale] or [Netbird](https://netbird.io/) if you can. Or set up
[WireGuard](https://www.wireguard.com/) if you'd rather.

The only legitimate reason to put a service on _the Internet_ is if you want to make it available to someone to whom you
cannot feasibly pre-distribute access via a VPN. Naturally, if your business is developing and hosting a SaaS, _access
from arbitrary people_ is exactly what you want. Luckily, when hosting services in a Kubernetes cluster it is perfectly
doable to make a conscious decision _per service_ whether it should be publicly exposed or not.

## Know all your entry points

Since you're a one-person IT department, your Kubernetes cluster probably has a plethora of services in it. Some are
used internally (in your company, or by your family), some are only used by you (as admin), and finally we have those
pesky _public_ ones. Make sure you separate the different services accordingly.

My modus operandi to accomplish separation is to use a separate [Gateway][gateway-api], with its own load balancer
address, for each _tier_: `admin`, `internal` and `public`. In my _internal_ DNS, every service is an alias for the
Gateway it belongs to. Why separate addresses? Because most firewalls see `ip:port`, not which service you're asking
for.[^firewall] With one address per tier, it becomes possible to write firewall rules to enforce gateway
access.

I learned this the hard way. A monitoring tool needed to write data to a time series database, which shared its address
with my admin tools. When I allowed that connection in the firewall, I inadvertently gave the monitoring tool access to
nearly every admin interface in my cluster. The solution was to give the database a Gateway of its own.

### Make it difficult to screw up

Every service gets an `HTTPRoute`, which names the Gateway it should be attached to. The `internal` Gateway accepts
routes from any namespace, but the `public` Gateway is more selective. It only accepts routes from namespaces with the
correct label:

```yaml
# The namespace of a public service
metadata:
  labels:
    domain.tld/expose: public
---
# The service's HTTPRoute
spec:
  parentRefs:
    - name: public
      namespace: gateway
---
# The listener on the public Gateway
allowedRoutes:
  namespaces:
    from: Selector
    selector:
      matchLabels:
        domain.tld/expose: public
```

By using this pattern, it's not enough to mistype the `name: <gateway>` in the `HTTPRoute` to erroneously expose
something. You need to label the entire namespace, and since I also strictly run only one application per namespace the
risk of accidentally expose something becomes even smaller.

A pleasant by-product is that I can list everything that is allowed to be public with one command:

```sh
kubectl get namespaces -l domain.tld/expose=public
```

## Exposure to the public

For the few applications that should be public, I want there to be exactly one way in. My firewall forwards only the
default HTTPS port to one internal address, which belongs to the public Gateway. It is then up to
[Envoy](https://docs.cilium.io/en/latest/security/network/proxy/envoy/), which Cilium uses to implement the Gateway,
to determine whether the traffic is routed further into the cluster.

### Certificates

_Real friends don't let their friends host services which accept unencrypted connections._

If you use a service like [Let's Encrypt](https://letsencrypt.org/) you need to configure your challenge/response
tooling appropriately. The most common challenge (HTTP-01) requires Let's Encrypt to reach your server on port 80. With
that port closed at the firewall I have to use another challenge: **DNS-01**.

With DNS-01 you prove that you own a domain by creating a DNS record. [cert-manager][] can do this for you, but you need
to grant cert-manager privileges to modify your DNS records. Make sure the service you use to manage your DNS supports
fine-grained API access! If the only token you can get gives access to your entire account, it's time to look for a new
service provider.

#### To wildcard or not to wildcard

Another point of contention that I want to bring up concerns **wildcard certificates**. Every publicly trusted
certificate ends up in public [Certificate Transparency][ct] logs. If you request a certificate for
`super-secret-admin.domain.tld`, you have just told the world that it exists and any automation trawling the Internet
has now been made aware of your new service. DNS-01 also lets you request `*.domain.tld`, which reveals nothing. But(!)
when you use a wildcard certificate you lose granularity and specificity. If you for any reason need to revoke your
certificate you will affect every service in your cluster. And if someone steals the private key, they can impersonate
every one of your services, not just one.

At best, the usage of wildcard certificates should be considered _security through obscurity_. You should **NOT** rely
on this as a means of protecting or obscuring your services, buuut for a one-person IT department I believe using
wildcard certificates is a reasonable trade-off. Remember the visitors who asked for my internal services by name? I use
a wildcard certificate, and they knew the names anyway.

## Handling vulnerabilities

A vulnerability scanner will happily give you thousands of findings. (Mine currently reports about 14 000.) No
one-person IT department is going to read those, let alone fix them, so I needed a better question than: "What's its CVE
rating?", to determine which vulnerabilities to act on.

My one-person-IT-department approach to vulnerabilities and alerting is that I only get an _alert_ if (A) the service is
reachable from the Internet, and (B) the vulnerability is either critical or [known to be exploited][kev]. The rest ends
up on a dashboard, which I look at when I have the time.

Note that I get the alert _even if there is no fix available_. For instance, during [the recent PHP mayhem][php], I knew
that one of the services I run is built on PHP and that they would not be able to patch at the time of disclosure.
Hence, I simply opted to take the service offline until a patched image was made available. Making a conscious decision
to take something offline is significantly better than being offline because your service got compromised...

## Conclusion

You cannot stop people from knocking, but you can decide which doors exist and what's behind them. Expose as little as
possible, make it hard to expose something by accident, and know what you'll do when one of your public services turns
out to be vulnerable.

In the next post I'm going to talk about how I configure my clusters to minimise the blast radius in the case that
someone actually manages to compromise one of my services.


<!-- REFERENCES -->
[gateway-api]: https://gateway-api.sigs.k8s.io/
[cert-manager]: https://cert-manager.io/docs/configuration/acme/dns01/
[ct]: https://certificate.transparency.dev/
[kev]: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
[php]: https://cert.europa.eu/publications/security-advisories/2026-018/

<!-- FEET NOTES -->
[^analysis]: The classification stems from having an LLM analyse 30 days of data from my firewall and
    [Hubble](https://github.com/cilium/hubble). I don't have any reason to doubt the analysis, but take it for what it
    is.

[^authenticated]: I can see that a device uses one of my apps or has an open session, but not that its login was valid.

[^targeted]: Almost all of these connections came from three addresses at a large cloud provider. I don't know who is
    behind them, or whether they mean any harm.

[^unclassified]: More than half of these came from Cloudflare's network, and I haven't been able to figure
    out why. The rest are likely mostly scanners, but since they never sent a request I cannot tell for sure.

[^tailscale]: I use Tailscale for this (I've written about [why I replaced OpenVPN and WireGuard with
    it]({% post_url 2025-06-30-tailscale %})), but any VPN will do. My phone and laptop can reach what they need from
    anywhere, and there is nothing for a scanner to find.

[^firewall]: There are firewalls that can look at the hostname too, but it's the client that supplies it, so I wouldn't
    rely on it as a boundary.

