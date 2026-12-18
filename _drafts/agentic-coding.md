---
layout: single
title: "Fix the gate, not the prompt"
---

> We burn a lot of tokens, but we don't see a lot of output.

That is what managers -- or whoever is paying the Copilot bills -- tell me about agentic coding.

Many developers tell me something else though. They create more pull requests. They move more issues from the backlog to
done. They feel more productive than ever.

How can this be? Can both be right?

Agents have made us much faster at writing code. But writing code has never[^codeneck] been the bottleneck.

*This post is based on a webinar I did together with Kvadrat. If you want me to come to your company and talk about this
topic, [send me an email](mailto:erik@requestforcoffee.dev).*

## Where did 76 days go?

Fly over central Gothenburg at four in the afternoon and look down at the E45. The cars are standing still. I'm not a
traffic flow architect or city planner, so I'll refrain from giving my advise on how to fix the congestion
problems[^traffic]... My point is: Nobody needs convincing that there *is* a problem.

Software development doesn't come with that view. Our work is invisible, so we have to draw the map ourselves.

My favourite way of doing that is *Value Stream Mapping* (VSM). It sounds super boring, but it's not! When it comes to
understanding _flow_ in your software development process: it's the best tool there is and for most organisations it's
an incredible eye opener.

```text
Write down every step a request goes through, from someone asking for it until it runs in production.
For each step:
  note how long you actively work on it
  and how long it waits
  and how often you have to redo a step.
```

Simple enough.

<!-- Insert VSM image from slides. -->

In the fictional example above, there are seven steps and 14 days of work. Some people think that's slow. Others wish
they were that fast.

But from request to deployment, it took 76 days.

For the other 62 days, the issue was waiting. I'll say that again: _The issue was waiting._ Not the people! The people
were busy with something else. The *issue* was waiting: for someone to prioritise it, for a colleague to have time to
review it, or for other issues to be done and bundled for a release.

It gets worse (and more interesting). Note the _% Complete and Accurate_ in the image, telling us how often the work
makes it through each step without being sent back, and multiply the percentages. That's the likelihood of an issue
making it all the way through on the first try.

In the example: **11%**. How does that compare to your organisation?

## Let's buy some licences!

Now we give our developers a coding agent. Many developers will become significantly more productive, with respect to
writing the code that solves a specific Jira issue. Five times faster (in my example VSM)!

<!-- Insert updated VSM image. -->

If nothing else changes, this is what happens to the lead time:

| Development | Lead time | Improvement |
| --- | --- | --- |
| 5 days | 76 days | |
| 1 day | 72 days | 5% |
| 0 days | 71 days | 7% |

Even if the agent wrote the code *instantly*, the customer would wait 71 days.

And that's the best case scenario. If you look at the image above you'll notice that something else changes alongside
the development time: _Review time_ goes up. Developers now create a lot more pull requests, but many organisations
refrain from using agentic coding tools for reviewing and testing their code[^ai-review], so the human
reviewers simply cannot keep up. Naturally,when pull requests arrive faster than we can review them, the queue grows.
The four days we saved on development are soon spent waiting for review instead.

I have seen queues get so long that they need managing. People sit in meetings to decide which change should go in
where. The agents were supposed to make us more productive, and we got more work.

> We spent money to create a bottleneck.

_The webinar attendees seemed to agree. When we asked them where their process gets stuck, pull request reviews and
testing stood out. I have written before that [Kubernetes exposes your DevOps
debt](/2025/12/16/devops-debt-and-kubernetes.html). So do agents._

## Gates. It was always the gates.

A _gate_ is anything that can stop a change on its way to production. In most organisations: Code review is a gate.
Various test suites are gates. A _Change Advisory Board_ (CAB) is a gate.

Every gate has a *capacity*: how much it can handle, and a *catch rate*: what proportion of problems in your changes it
finds. If your capacity is not high enough, you get a queue. If your catch rate is low, bugs and bad decisions reach the
end user and you have incidents.

How high the catch rate has to be depends on your business. When I board a plane I want quality to be absolute, and I
don't care if reaching that level of quality made you delay your release by a quarter. However, if you're building a
TikTok competitor, the odd crash might be a fair price for getting to the market first.

Whatever your level is, a good gate is:

1. **Fast.** Preferably, it's all software. As soon as a gate needs a human, or hardware, it's likely to become your
   bottleneck.
1. **Deterministic.** Same change, same answer. Every time. Sending a prompt to Claude is not a gate, at least not
   today. If people can't trust a red light they start ignoring it, and then you might as well remove it.
1. **Meaningful.** It tests something you care about. I care about behaviour: what do I put in, and what do I get back
   out? I don't care about implementation details.
1. **Runnable by the agent.** Five years ago I would have said "by the developer", and that still holds. CI capacity is
   limited, but my laptop ought to be perfectly capable of running the same tests. Your CI system is not a debugging
   tool!

## Autonomy follows confidence

How much we let the agents do depends on how much we trust what comes out the other end. I think of it as levels:

1. **The agent suggests, you write.** This was ChatGPT in a browser tab. Half the time, the code I got back didn't even
   compile. It was a good rubber duck, though.
1. **The agent writes, you review.** A colleague told me he has become a full-time reviewer. He reviews what his agent
   wrote, and when he needs a break from that, he reviews what his colleagues' agents wrote.
1. **The agent writes, the gates verify, you review intent.** Is this the right change? Is the product moving in the
   right direction? The implementation details are left to the gates.

Level two is where I believe many organisations end up. It's where the ever growing queues live and where developers
start complaining they don't get to do the fun part of their jobs (programming) and spend all their time reviewing and
being meat proxies.

What takes you to level three is better gates. Once you trust them, it shouldn't matter if the code is written by a
senior developer, an intern, or an agent. If someone has decided that we want the change, and it passes the gates, it
should be production ready.

> There's nothing new under the sun here[^ai-review]! Since the introduction of pipelines and continuous
> integration, we have had the opportunity to _build quality into the process_ using gates. The agentic coding tools
> have emphasised the problem that's been there all along.

## Three questions for tomorrow morning

I always end my talks with three questions. Find the person who knows the most about your delivery flow and ask them:

1. **How long does it take us to get a one-line change safely into production?** Mary Poppendieck asked a version of
   this long before agents came around. Are you happy with the number? Do you know why it isn't lower? If not, do a
   value stream mapping.
1. **If an agent opened a pull request right now, what would it take for us to merge it without reading every line?**
   Your answer is a to-do list for your gates.
1. **When the agent gets it wrong, do we fix the prompt or the gate?**

Lastly, always fix the gate. A better prompt helps the next person who uses that prompt. A better gate catches the
mistake no matter who makes it.

If you would like some help drawing the map, I run value stream mapping workshops. [Let me
know!](mailto:erik@requestforcoffee.dev)

> If you want bang for your tokens, spend them on your gates.

<!-- META -->

[^traffic]: More people should work from home and when they cannot: bike. That's the solution. Commute by bike
             and only use motor driven vehicles out of necessity, not convenience.

[^codeneck]: I'm sure you can come up with situations where coding _was_ actually a real bottleneck and
              implementation took weeks; but I strongly believe that such cases are rare and far between.

[^ai-review]: Maybe your demand on quality is so high, and your reviewers are so superior to agentic
               counterparts, that this is the only feasible way of doing review. I don't know. I just know that in most
               organisations I have seen, reviewing was a bottleneck _before_ Copilot, ChatGPT and Claude, and it's even
               worse now.
