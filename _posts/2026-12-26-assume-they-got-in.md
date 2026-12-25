---
title: "Assume they got in: limiting the blast radius in Kubernetes"
classes: wide
series: one-person-kubernetes
---

_This post is part of a series on [securing Kubernetes when IT is one person]({% post_url
2026-12-23-securing-kubernetes-when-it-is-one-person %})._

As I alluded to in the first post in this series, there are several threats that we Kubernetes administrators (and
one-person IT departments) must try to fend off. One of them is that someone finds a vulnerability in one of your
services before you've had time to patch it, or before anyone even knows it exists. In this post we will look into what
an actor can do with an initial foothold in your cluster. Depending on how you have configured your cluster, they have
either reached the end of the road, or taken their first step into the rest of your cluster and your entire network.

Different variants of Kubernetes do things differently, but unless you (or your cloud service provider) have changed the
defaults, every pod can talk to every other pod and to your nodes, and to whatever your nodes can reach: usually the
rest of your network, and the entire Internet. Nothing stops a container from running as root, and most pods have
credentials for the Kubernetes API mounted, whether they need them or not. I believe this is foolishness. Any platform
ought to default to _least privilege_, and require you to explicitly ask for more.

Whenever I deploy a new service in a cluster I strive to answer five questions:

1. What's in the image?
2. What is the pod allowed to do?
3. What does the pod already have?
4. What can the pod reach?
5. Would I notice?

The point is to understand what is accessible to an actor, where it is possible to traverse from an initial foothold,
and what means I have in place to identify that something has gone wrong -- so that I can evict the unwelcome guest. In
this post I'll share my methodology and hopefully give you some new tools to do the same.

## What's in the image?

A typical image is built on top of a Linux distribution, such as `ubuntu:noble`. It comes with a shell, a package
manager, and perhaps `curl`: all of which are very useful to someone who just broke in, and none of which your
application is likely to need. These images are nice for development, building and debugging, but not for running your
application.

A _distroless_ image contains your application, its runtime dependencies, and not much else. [Google][distroless] and
[Chainguard][chainguard] both publish such base images. For the things I build myself, this is an easy choice. As I
mentioned in [a previous post about LLMs]({% post_url 2026-12-18-are-llms-good %}), one of my public services is a
static website. The image used for that service is just a hardened nginx binary and a folder of files. There's nothing
in that image that is not strictly needed.

The downside is that you can't `kubectl exec` your way into a container that doesn't have a shell. When I need to look
around I use [`kubectl debug`][debug] instead, which attaches a temporary container, with all the tools I want, to the
running pod.

Don't mistake few binaries for a secure environment in itself, though. An attacker who can run code inside a Python
application has all of Python at their disposal.

## What is the pod allowed to do?

Most of what I run is built by someone else, and then I don't get to choose which image to use or what's in it. I do,
however, get to choose how it runs, and this is worth doing for _every_ application, no matter how small the image is:

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

The application runs as a regular user, cannot gain more privileges than it started with, and cannot modify its own
files. Most applications want to write _something_ somewhere, hence the `emptyDir` on `/tmp`. Start here and only grant
more privileges if necessary (and you trust the application).

### When the application disagrees

Some applications refuse to run like this. One of my services insists on starting as root, so `runAsNonRoot` is off the
table. That's not a reason to give up on the rest! It still has a read-only root filesystem, and I dropped all
capabilities and added back only the ones it turned out to need.

> NOTE: Make sure the restrictions work in all phases of the application's lifecycle. An upgrade might need more
> privileges, and a built-in backup might write to other places than the application does during normal operation.

Be extra suspicious of anything that asks for `privileged: true`, since that more or less grants the pod access to the
entire node. It's often a workaround for something smaller. I have seen plenty of applications running as privileged
just because they needed the GPU. With a [device plugin][device-plugin], they can get access to the GPU and nothing
else.

### Make it difficult to screw up (again)

I will inadvertently forget to add all of the above to some deployment. Just as when I [expose a service]({% post_url
2026-12-25-exposing-a-cluster-to-the-internet %}#make-it-difficult-to-screw-up), I don't want a single mistake to be
enough, so I have the cluster remind me. Kubernetes has a built-in feature called [Pod Security Admission][psa], which
rejects pods that ask for too much. You choose a level per namespace, using a label:

```yaml
metadata:
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

`restricted` requires nearly everything in the example above (but not the read-only filesystem, so you need to remember
that one yourself). My cluster defaults to `baseline`, which stops the most dangerous settings, and I use `restricted`
wherever the application can handle it.

There is also a third level, `privileged`, which allows everything. Since it only takes a label to get it, I use a
[`ValidatingAdmissionPolicy`][vap] to reject any namespace with that label, _unless_ it's also on an allow list.

_It must be easy to do the right thing, and difficult to screw up._

## What does the pod already have?

This is the question I think most people forget. An attacker doesn't have to _break out_ of anything to use what the
application already has access to:

### The Kubernetes API

By default, every pod gets a token for its service account. Most applications never talk to the Kubernetes API, so don't
give them one:

```yaml
spec:
  automountServiceAccountToken: false
```

### Secrets

Whatever the application can read, the attacker can read. Give it only the secrets it uses, and make sure that each of
them can do as little as possible. An API key that can only send email is a nuisance to lose. An API key to your entire
account is a catastrophe.

### The database

If all your applications share a database server, and all of them log in as the administrator, then breaking into one of
them means breaking into all of them. Use a separate user for each application, or do what I do and give each
application a database of its own, in its own namespace.

I believe the shared database pattern is most prevalent in cloud environments or when you work in an organisation where
you can "apply for" a database. You request a _managed database server_ and then reuse it across multiple applications,
either because it's inconvenient to ask for new servers or because it's convenient to ... use the same
`ConnectionString` everywhere.

### Files

Mount only the directories the application needs, and mount them read-only if it never writes to them. There's no
getting around that the attacker gets _this_ application's data. The point is that they shouldn't get everyone else's
too.

I used to have one NFS share exported for my entire TrueNAS machine and made it possible for any user to read or write
it. Super convenient to never have to think about permissions but an accident waiting to happen. Now I create dedicated
shares for every use case.

## What can the pod reach?

_If you only do one thing after reading this post, do this one._

An attacker usually wants to download more tools, send your data somewhere, or move on to something more interesting.
All of that requires the network.

I start by denying all communication, both ingress and egress, for every namespace,[^kube-system] apart from a few
basics, such as DNS and the kubelet's health checks. After that, every application gets a policy of its own, which says
who may talk to it and who it may talk to. Here's what that looks like for a public application with a database, using
Cilium:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: app
  namespace: app
spec:
  endpointSelector:
    matchLabels:
      app: app
  ingress:
    # Only the Gateway may talk to the application
    - fromEntities:
        - ingress
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
  egress:
    # The application may talk to its database...
    - toEndpoints:
        - matchLabels:
            app: app-postgres
      toPorts:
        - ports:
            - port: "5432"
              protocol: TCP
    # ...look up names (Cilium must see the lookups for toFQDNs to work)...
    - toEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s:k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: ANY
          rules:
            dns:
              - matchPattern: "*"
    # ...and fetch its updates. That's it.
    - toFQDNs:
        - matchName: "updates.example.com"
      toPorts:
        - ports:
            - port: "443"
              protocol: TCP
```

Analogously, the database has a policy too, which only accepts connections from the application and from the backup job.
Note that the application and the database live in the same namespace. Isolating namespaces from each other is a good
start, but it does nothing for the traffic _within_ them.

The built-in Kubernetes [`NetworkPolicy`][netpol] gets you most of the way, but it cannot allow traffic to an external
service based on its name, only its address.

### Gotcha: "The Internet" includes your LAN

Some applications have a legitimate reason to talk to _the Internet_, such as something that downloads files from
wherever you tell it to. The obvious solution is to allow `0.0.0.0/0`, but that is _every_ address, not only the
Internet, but also your router, your NAS, and your colleague's printer.

If you want to allow egress to _the Internet_ but still restrict access to _your LAN_, you need to do something like
this:

```yaml
egress:
  - toCIDRSet:
      - cidr: 0.0.0.0/0
        except:
          - 10.0.0.0/8
          - 172.16.0.0/12
          - 192.168.0.0/16
```

I will forget this too, at some point, so I have yet another cluster-wide policy which denies all traffic to my LAN. In
Cilium a deny always beats an allow, so it doesn't matter if I'm sloppy in the policy of a single application. Similarly
to how I handle `privileged` namespaces, the few namespaces that do need access to something on my LAN are exempted from
the cluster-wide policy, but their own policies still only allow the specific address and port they need.

### Easy to miss

- **Your nodes.** By default, Cilium doesn't treat your nodes as regular IP addresses, so a rule that denies
  `192.168.0.0/16` (or whichever [RFC 1918](https://www.rfc-editor.org/info/rfc1918/) IP address range you use) does
  [not apply to them][cidr-nodes], even if that's where they live. Test what your pods can reach on them, and write
  separate rules for them if needed.
- **DNS.** A pod that can look up any name can also leak data, by asking for `<your-data>.malicious.eve`. The example
  above allows every lookup. If an application handles something sensitive, list the names it may look up instead.

### Don't turn it on all at once

If you feel inspired at this point: great! But if you go ahead and deny everything in an existing cluster you _will_
break things. Cilium has an audit mode, which logs what would have been denied without actually denying it. You can
enable it for [the entire cluster][audit-mode] or for [a single pod][audit-mode-pod]. The former turns off _all_
enforcement while it's on, so I'd only use it when you introduce policies for the first time. Use Hubble to see which
connections are affected, and let it run long enough to include your backups, certificate renewals, and whatever else
only happens once in a while.

If you're doing everything from scratch, go ahead and turn everything on (or off, I guess, we're _denying_
communication). By the principle of least privilege, your services will probably not work, but by the time you get them
to work you should be reasonably confident that what you have enabled is the bare minimum required.

## Would I notice?

Here's the nice thing about knowing exactly what your applications are supposed to talk to: everything else is
suspicious. When a public service tries to connect to something it's not allowed to, I get an alert. Hubble logs every
connection that Cilium denies, and the alert fires when one of them comes from a public service. Before I turned it on I
went through a week's worth of denied connections, to filter out the ones I could explain.

When the alert fires, the connection has already been denied, so it's not a panic but it is cause for concern.

* Did I miss something in my audit phase?
* Did the latest upgrade of the application introduce a change which requires new egress policies? (Am I comfortable
  with those?)
* Is something running in my pod that ought not to be there?!

It's not perfect. Someone who never tries to connect to anything won't trigger it, and neither will someone who only
uses connections that I allow. But it's cheap, and it doesn't require a SOC.

### Evicting the guest

_Disclaimer: I have yet to discover a rogue actor in any of my environments. I believe this is thanks to my due
diligence and very locked-down environments, but it may also be because my adversaries are just smarter than I am...
Regardless, this section is hypothetical, as it has never been tried in combat._

If an alert reaches me and I conclude that someone is executing code in my pod which is not meant to run there, it's
tempting to delete the pod and move on. **Do not reflexively do this.** By deleting the pod you're only getting rid of
the attacker temporarily: Kubernetes starts a new pod, with the exact same vulnerability, and the actor can get in
again. (Unless you also take your cluster offline, which might be reasonable given what just happened...) However, if
you delete the pod you're also likely to delete the traces of what they did. I'd do it in this order instead:

1. **Cut it off.** Apply a policy that denies all traffic to and from the pod. The application goes down, but the pod is
   still there for you to look at.
2. **Save the evidence.** Copy the logs, and anything else you want to look at, to somewhere outside the
   cluster.[^observability]
3. **Rotate every secret the pod could read.** Assume that all of them have been stolen. This is when you'll be happy
   that you only gave it the ones it needed.
4. **Redeploy.** Start from a clean image, with the vulnerability patched. If there is no patch yet, keep the service
   offline. If the attacker could write to the application's data, restore that from a [backup]({% post_url
   2026-12-23-backups-that-survive-ransomware %}) made before they got in.

## Is it worth the trouble?

It does come at a price. One of my applications can update its own plugins, but some of them are downloaded from GitHub,
which I don't allow. The first time it happened there was no error message. The update just hung until it gave up. Now I
have to open up for GitHub, update, and close it again.

I think that's a price worth paying. Installing new code in a public service _should_ be a conscious decision, and
"download some code from GitHub and run it" is precisely what an attacker would like to do too.

## Conclusion

You can't guarantee that no one ever gets in, but you can decide how much it's worth to them. If you want somewhere to
start: pick your public services, turn off the service account token, and write down what each of them needs to talk to.
Then deny the rest.

All of this assumes that the attacker comes in through the front door. In the next post, I'll talk about what happens
when you deploy the attack yourself.

<!-- REFERENCES -->
[distroless]: https://github.com/GoogleContainerTools/distroless
[chainguard]: https://images.chainguard.dev/
[debug]: https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container
[device-plugin]: https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/
[psa]: https://kubernetes.io/docs/concepts/security/pod-security-admission/
[vap]: https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/
[netpol]: https://kubernetes.io/docs/concepts/services-networking/network-policies/
[cidr-nodes]: https://docs.cilium.io/en/stable/security/policy/layer3/#selecting-pods-or-nodes-with-cidr-ipblock
[audit-mode]: https://docs.cilium.io/en/stable/security/policy-creation/#enable-policy-audit-mode-entire-daemon
[audit-mode-pod]: https://docs.cilium.io/en/stable/security/policy-creation/#enable-policy-audit-mode-specific-endpoint

<!-- FEET NOTES -->
[^kube-system]: Every namespace except `kube-system`, that is. It's where Cilium and the cluster's DNS live, and I'd
    rather not lock myself out of my own cluster.

[^observability]: I intend to write a post on how I do observability.
