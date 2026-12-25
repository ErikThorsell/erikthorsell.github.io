---
title: "Securing Kubernetes when IT is one person"
classes: wide
series: one-person-kubernetes
---

There is no SOC. No one runs a SIEM. There is no dedicated storage team and you cannot afford fancy off-the-shelf
solutions for managing backups (or any fancy stuff, really). Maybe you manage the firewall, routing, DNS and IAM; maybe
you have to convince someone else that you know what you're doing. In this post I want to talk about how _I_ secure
Kubernetes, when "the IT Department" is just me.

I have worked with Kubernetes in some capacity since 2020, first as a user _of_ clusters but soon as someone who builds
them; most recently as part of a team, building a _Kubernetes as a Service_-service on on-premise hardware. Similarly to
how I have gotten quite a few questions about [whether LLMs are any good]({% post_url 2026-12-18-are-llms-good %}) since
my webinar on Agentic Coding, I have also received a fair share of questions about Kubernetes.

My intention is to write a handful of posts on various topics, all concerning: _How to deploy and maintain your
Kubernetes cluster(s) in ways that minimise the risk of something going catastrophically wrong._ Hopefully you can find
some nuggets that will help you.

## What are the threats?

Before we start talking about "how to protect ourselves", we need to have a common understanding of "what we're
protecting ourselves _from_". There are primarily five threats that I'm concerned with when I configure a cluster:

1. **External drive-by:** If your cluster is exposed to the Internet there's always the risk that you'll be the victim
   of a drive-by attack. You are not a specific target, but some actor scans the Internet, sees a fingerprint or
   response that they know is associated with some vulnerability, and more or less automatically attacks your workload.

2. **External targeted:** If your business (or your person) is of particular interest, someone might target your cluster
   in particular. The difference from a drive-by attack is mostly that an actor who specifically wants to get into your
   cluster is more persistent and might spend quite a lot of time and resources reaching their goal.

3. **Internal mistake:** There's always the risk that someone will make a mistake. Someone might use the wrong `context`
   and turn their innocent `kubectl delete` into a production-degrading nightmare. Or someone runs a command they don't
   quite understand, or gives their coding agent a bit too much freedom. In cases like these, no particular workload is
   targeted, but the cluster as a whole is at risk.

4. **Internal nefarious:** Someone who already has valid access and wants to do harm: a disgruntled colleague, or an
   outsider using a colleague's stolen credentials. This is likely the most difficult threat to fend off, but there are
   still design choices we can make to minimise the damage such an actor can do.

5. **Supply chain:** You run a lot of code that you didn't write. If an image, a Helm chart or a CI action you depend on
   is compromised, you will deploy the attack yourself, using your own perfectly legitimate pipeline.

Hardening your cluster against these threats comes down to a handful of simple rules. I'll go through them in
separate posts, but if you want the TL;DR it's this:

> Keep backups that an attacker cannot overwrite, don't expose your workloads any more than is absolutely necessary,
> keep your deployments updated, lock down in-cluster communication as much as possible, and make sure you notice when
> something is off.

## The posts in this series

I'll add more posts as I write them:

{% assign series_posts = site.posts | where: "series", page.series | reverse -%}
{% for post in series_posts -%}
{% unless post.url == page.url -%}
1. [{{ post.title }}]({{ post.url }})
{% endunless -%}
{% endfor %}
