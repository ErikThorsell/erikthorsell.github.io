---
title: "You deploy the attack yourself: supply chain attacks and Kubernetes"
classes: wide
series: one-person-kubernetes
---

_This post is part of a series on [securing Kubernetes when IT is one person]({% post_url
2026-12-23-securing-kubernetes-when-it-is-one-person %})._

In my previous posts I've written about being mindful about [which doors you open to the Internet]({% post_url
2026-12-25-exposing-a-cluster-to-the-internet %}) and understanding [what happens when someone gets through one of
them]({% post_url 2026-12-26-assume-they-got-in %}), but there's one way into your cluster which bypasses all of your
~~`Gateways`~~ doors. `kubectl apply` or `helm install`, executed by you or a pipeline with sufficient privileges, puts
code straight into your cluster. Every alteration is associated with some kind of risk, but neglecting to update your
deployments is probably even worse. What if a previously good and trustworthy maintainer gets hacked and their images
get republished with backdoors or malicious code? Or if a Helm template gets altered with some bad code?

These are the kinds of threats that I find the most difficult to reason about, because the best advice for keeping your
services secure (_keep everything updated!_) is also precisely how a supply chain attack reaches you. This post is about
how I try to balance the two.

## Tags in general and `latest` in particular

Have you ever had a deployment like so?

```yaml
image: some-app:latest
```

All of a sudden `some-app` stops working and it turns out the image which is now `latest` changed in a way that is not
compatible with the rest of your deployment. An interface change towards a database or another service? A breaking
change which was announced in advance, but which you missed? I think most professionals would agree that using `latest`
in production is bad form.

> So let's use a more specific tag!

Some image providers let you choose how specific you want your tags to be. At the time of writing,
[influxdb](https://hub.docker.com/_/influxdb) provides **56 tags**, with numerous variants to choose from, depending on
whether you want to follow the _major_, _minor_ or _patch_ track. Maybe you want `1.11-meta`, or `2`, or
`3.12.4-enterprise`?

### You cannot (really) trust the tag

Using `image: influxdb:2.10.3-alpine` looks very specific and locked down, but _a tag is nothing more than a name which
points to an image_, and whoever owns the registry can point the tag at something else. In March 2026, an attacker got
hold of credentials belonging to the people behind [Trivy][trivy], a very popular _vulnerability scanner_. They moved
almost every tag of its GitHub Action to point to code that steals credentials.[^trivy] If your workflow used one of
those tags, you didn't have to update anything to be affected. The version you already used had been replaced, and the
next pull fetched the malicious code.

Fortunately there is already a built-in way to remedy the issues with tags. You can refer to the image by its _digest_
as well, which is a checksum of the content:

```yaml
image: influxdb:2.10.3-alpine@sha256:cc97594eb3ee5543f1d3a7cd86f77cb3e9eac03247d4f1ef4d9a150a65bcaf38
```

Naturally, as you might have guessed if you have read my previous posts, I don't trust myself to remember to do this.
Hence, I have a `ValidatingAdmissionPolicy` which rejects every pod whose image lacks a digest. There are a few
exceptions, mostly for operators that insist on managing their own images, but those are written down in the policy.

The nice thing about having the cluster enforce this is that it doesn't matter how the pod got there. `kubectl apply`,
`helm install` or a pipeline: without a digest, it doesn't run.

### Helm charts are also someone else's code

A digest protects you from an image that changes, but a Helm chart contains more than images. It can just as well create
a `ClusterRole`, or a `Job` which runs before anything else, and `helm install` doesn't show you any of it by default.

I therefore never run `helm install` against my cluster. As I described in [my post about GitOps]({% post_url
2026-10-16-gitops %}#rendered-manifests-pattern), I render the charts with `helm template` and commit the result to Git.
When a chart is updated, I can see exactly what changes in my cluster, line by line.

## Staying up to date with Renovate

By pinning images by digest we ensure they don't move unless the manifest is altered. Proper lock-down. Nice! But the
natural consequence of this is that nothing gets fixed unless I alter the manifest... In my main cluster I have well
over a hundred unique images pinned. It would be infeasible for my one-person IT department to stay up to date with all
releases and rebuilds, so I use [Renovate][renovate]: a bot which looks for new versions and opens a pull request for
each of them.

Sounds great, right? But when Renovate opens a pull request which replaces one checksum with another, what exactly am I
supposed to review? It's quite common -- I have learned, since I started using Renovate -- for maintainers to have
recurring jobs which simply re-build their current tags. In their `Dockerfile` they start from a base image and use its
package manager to install dependencies and keep them up to date. Convenient! But it's difficult to diff two rebuilds to
understand what has changed.

It's also worth noting that Renovate doesn't know more about a new release than _that it's new_. It cannot tell by any
other means than the tag itself whether the new image concerns a vulnerability fix, a new feature, or a breaking change.
[Semantic Versioning](https://semver.org/#semantic-versioning-200) is good, but not everyone adheres to it.

### To merge or not to merge

Renovate can not only create pull requests; given enough privileges, it can also merge them. In clusters adhering to
[GitOps]({% post_url 2026-10-16-gitops %}), this means that a newly released image can go from _released_ to _deployed_
without me doing, or even knowing, anything about it. The question is: Is this a good idea? As always, _it depends_.

#### "The bot fixes what I miss"

On the one hand, there are periods when my one-person IT department is unable to look at PRs at all. Maybe I'm on
holiday? Sick? Or otherwise occupied? The actors we listed in [the initial post]({% post_url
2026-12-23-securing-kubernetes-when-it-is-one-person %}) don't care. If Renovate merges updates by itself,
vulnerabilities get fixed without me even knowing about it. That's worth a lot.

#### "The bot installs the attack"

On the other hand, a bot that automatically merges new releases as soon as they're available makes sure that I'm among
the first in the world to run a compromised version. Not as nice...

#### Let someone else go first

Different organisations have different risk appetites, but for my one-person IT department I use automatically merged
Renovate PRs based on the following two assessments:

**Compromised releases tend to be discovered quickly.** William Woodruff [looked at ten attacks][cooldowns] and found
that eight of them were discovered within a week, most of them within hours. The malicious Trivy release was available
for about three hours. If you wait a few days before you install something new, someone else will most likely have
discovered the problem for you. It doesn't always work: the [xz backdoor][xz] was out for about five weeks before anyone
noticed.

**_Most_ vulnerabilities are not exploited that quickly.** According to [VulnCheck][vulncheck], the median time from
when a vulnerability is published until it's _known_ to be exploited was 80 days during the first half of 2026. That's
down from 120 days in 2025, and I doubt that new tools in the hands of hackers will slow it down. However, in the
same report, almost a quarter of the exploited vulnerabilities were exploited on or before the day they were published.

I believe a three-day cooldown is acceptable in almost all cases. For the cases where vulnerabilities are exploited
before there's a patch (or even knowledge about the issue) available to the public, three days is an eternity. Then
again, a bot which runs twice a day wouldn't have saved you either. Those are the cases where you need to find out
_yourself_, and act.

### What I do

Given all of the above, here's the approach I use unless there are special requirements I need to adhere to: I let
Renovate merge _certain versions_ by itself, once they have been out for three days. Which versions depends on which app
we're talking about:

| What                                                           | Patch                  | Minor                  |
|----------------------------------------------------------------|------------------------|------------------------|
| Anything exposed to the Internet                               | Automatic after 3 days | I decide               |
| Fundamental applications (networking, storage, monitoring, etc) | I decide               | I decide               |
| Low consequence applications (no dependencies, few users)      | Automatic after 3 days | Automatic after 3 days |
| The rest                                                       | Automatic after 3 days | I decide               |
{: style="width: fit-content; max-width: 100%; margin-left: auto; margin-right: auto"}

I never auto merge major upgrades. Minor upgrades are only automatically merged for apps which are neither exposed nor
critical to the business. Patch upgrades are automated for everything, except for the fundamental applications which
aren't exposed to the Internet. And don't forget _re-builds_, when only the digest changes. I merge those by hand,
except for a handful of images, such as `python` and `postgres`, which are routinely rebuilt.

Why do I patch exposed applications automatically, even the fundamental ones? A login service is about as fundamental as
it gets, but if anyone on the Internet can reach it, I'd rather risk a broken update than a known vulnerability. The
fundamental applications which _aren't_ exposed can wait until I've had a look.

Sometimes three days is too long, though. If something I expose has a critical or exploited vulnerability, I want to
know _now_. I have an alert for that, and when it fires I either update by hand, without waiting, or take the service
offline until there is something to update to. I wrote more about this in [my post about exposure]({% post_url
2026-12-25-exposing-a-cluster-to-the-internet %}#handling-vulnerabilities).

## Whoever controls Git controls the cluster

If you, like me, are a [fan of GitOps]({% post_url 2026-10-16-gitops %}), whoever can push to `main` is a cluster
administrator, no matter what your Kubernetes RBAC rules say. That includes Renovate, whose job is to keep track of
updates, propose PRs, and merge the ones it's configured to merge. It needs write access to do that, so make sure that
its token doesn't give it access to anything else.

It also includes your CI. A GitHub Action is someone else's code, running with access to your repository and your
secrets. Pin actions to a commit, just like you pin images to a digest, and start your workflows with `permissions: {}`
so that each job has to ask for the access it needs.

## Silence is not a good sign

When automation breaks, it tends to do so quietly. A bot which has stopped working looks exactly like a week without any
new versions, so I have alerts for when updates get stuck and for when Renovate hasn't run at all. I learned this the
hard way: a weekly job, which looks for rebuilt images, failed for five weeks before I noticed. One of the updates I
missed contained a fix for a vulnerability that was being exploited.

A quiet vulnerability scanner isn't proof of anything either. Remember the [PHP mayhem][php]? The official PHP image
compiles PHP from source, so my scanner, which looks at installed packages, never saw it. I now also follow the security
advisories for the things I run in public.

## Conclusion

Open Source is great and it's neither feasible nor desirable to avoid running other people's code, but you can decide
when it changes and who gets to change it. Pin everything, let a bot do the boring updates, and let the rest of the
world try them for a few days first. Save your own attention for the things that everything else depends on, and for the
vulnerabilities that can't wait.

So far, all of my posts have been about the cluster itself. In the next one I'll talk about the ways to get to it which
don't go through the cluster at all.

<!-- REFERENCES -->
[trivy]: https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23
[renovate]: https://docs.renovatebot.com/
[cooldowns]: https://blog.yossarian.net/2025/11/21/We-should-all-be-using-dependency-cooldowns
[vulncheck]: https://www.vulncheck.com/blog/state-of-exploitation-1h-2026
[xz]: https://research.swtch.com/xz-timeline
[php]: https://cert.europa.eu/publications/security-advisories/2026-018/

<!-- FEET NOTES -->
[^trivy]: They also published a malicious version of Trivy itself. I use Trivy, and I still think it's a good tool. If
    this can happen to people who work with security for a living, it can happen to anyone.
