---
title: "Are LLMs good (enough)?"
classes: wide
---

There's a shiny new tool in the toolbox: Large Language Models, and over the past couple of weeks I have spent a lot of
time talking to people about whether LLMs are good or not. In these conversations I have noticed that people have very
different opinions on the metrics by which they evaluate LLMs.

> LLMs are good, because they can write code super fast and make me more productive.

> LLMs are bad, because they write code in a way that I don't like.

> LLMs are good, because they help me solve novel problems.

> LLMs are bad, because they use a ton of resources.

All of the above are relevant metrics, but in this post I want to talk about the two ways to evaluate LLMs that I think
are most relevant. Let's start with the first one:

## Are LLMs cost effective?

We pay `<LLM Company>` for tokens and in return we get access to a model which we can send prompts to. We can ask for
`X`, and the tool attempts to produce `X`. Whether the price is acceptable comes down to whether we like the solution.

From my discussions, it seems like we don't really agree on what it means "to like a solution". But from a _cost
effectiveness_ point of view, I think an LLM solution should be deemed _acceptable_ if it is at least as good as the
result produced by the worst developer at the company -- John. Most people I talk to disagree but I stand by this
statement. :shrug: At the time of posting this, no LLM comes even close to being as expensive as a developer's salary.
If the LLM can produce something that's on par with _any employee_ (who presumably has passed the threshold of what we
consider _good enough_ at the company) it must therefore be cost effective.

A lot of us have been on the receiving end of work from our company's John... but such complaints are not strictly about
whether LLMs are cost effective or not. Those complaints concern whether our company should raise the threshold for
who's skilled enough to be a developer.

It is worth noting that John can learn! Pair program with John. Teach him your ways. Eventually he might clear _your
bar_ for being _good enough_. (Or not.) A company can release an updated version of an LLM, but _you_ cannot really
teach it new things. There are ways, using skills, memories and `AGENTS.md`, but anyone who has tried these is also
familiar with having their agent apologise for forgetting to check all instructions in their repo... Sometimes they
work, sometimes they don't. LLMs can be very capricious, in a way that humans are not.

Will investing time in making John a better developer eventually lead to him being more cost effective than an LLM?

### An example

I believe most frontier models have reached a point where their output is acceptable. They are at least good enough that
I use them myself, for instance on my page: [Structured Workout Builder](https://swb.wirsenius.se).

The first paragraph in the `CLAUDE.md`:

```text
A web-based tool for building structured cycling workouts tied to real-world routes.
The user imports a GPX file, divides the route into segments on a map, attaches power
targets and riding instructions to each segment, and exports files that Garmin Edge
bike computers and watches can execute.
```

Simple enough and I got a working prototype within a couple of minutes.

> Was this _cost effective_?

I had opinions about the features and layout of the app, which the LLM easily fixed when instructed to. It probably took
30 minutes of prompting to get to the app in the shape you can see at the link above. This app in itself is not cost
effective at all, because I get no money for it nor would I even have attempted to build it myself... but if the bar
we're trying to clear is: Did the LLM produce an acceptable result faster than I would have been able to? The answer is
100% yes.

**But**, I had opinions about the non-functional requirements of the app. I told the LLM I wanted the app to run in
Kubernetes but no more than that. The LLM initially used a much larger container image than necessary and it did not
sufficiently lock down the ingress/egress of the namespace in which it wanted to deploy the application. It took some
very precise and deliberate prompting until I got the result I wanted.

The conundrum is that I'm not a skilled enough developer to evaluate whether the LLM wrote good TypeScript. I can only
look at the resulting web app and conclude that it does what I want it to do. According to the [Gell-Mann amnesia
effect](https://en.wikipedia.org/wiki/Michael_Crichton#%22Gell-Mann_amnesia_effect%22) someone with high TypeScript
knowledge but low ops skills would probably have discovered poorly written TypeScript but glanced over the deployment
related issues.

Despite the above, I stand by what I said: The first attempt by the LLM was _acceptable_. In most contexts where I have
worked, the original deployment would have passed through review.

## Is it enough to know _what_ the code does?

10 years of developer adjacent experience leads me to say that LLMs are cost effective for solving software development
related tasks. The frontier models released during 2026 are all capable of _producing code_ which is at least as good as
that of the least skilled employee at any of the companies I have worked at.

If this was the only metric by which to evaluate an LLM it would be foolish not to use them. But there is another side
to using LLMs which I believe is even more important to talk about:

> Do we have to be able to answer intricate questions about **how** and **why** in our codebase? Or is it enough that
we can answer **what**?

I don't believe every company, manager, or developer must answer this question the same way; but I do believe the answer
to the above question is _the question_ to ask before one lets LLMs write code. If John signs off on a PR which solves
everything described in a Jira issue but is unable to answer why the code looks the way it does, is it acceptable? Does
it matter if John's ignorance about the code comes from having copy/pasted a snippet from Stack Overflow or using an
LLM?

### LLMs vs Stack Overflow vs Legacy Code

> When I wrote \[the code\], only God and I knew the meaning; now God alone knows.

Code bases have been plagued with complex and difficult to understand code since the beginning of software development.
Maybe something was copied from a book, a blog post, or Stack Overflow, without fully understanding how the snippet
worked or whether there's a better way to achieve a similar result. (I have certainly done all of these.) Or something
was not reviewed _by the entire team_ to such an extent that everyone understood every aspect of the code. Or the code
is old and was written by someone who is no longer with the company and therefore no one who is currently tasked with
maintaining the code can answer how or why the code came to be.

Do LLMs change the playing field significantly? I don't know.

#### Code

Let's take a trivial example (because that's the level I'm comfortable with)...

I want to reverse a list in Python and I don't know how, so I ask my search engine: `how to reverse list python`. After
some scrolling I find three ways:

```python
xs = [1, 2, 3, 4]

# 1
xs = xs[::-1]

# 2
xs = list(reversed(xs))

# 3
xs.reverse()
```

I know enough Python to deduce that the first alternative has something to do with slicing, but apart from a slice being
"a part of something", I don't know the implication of that statement. The second alternative looks weird. Why do I need
to call `list()`? `xs` is already a list... The third alternative must do something _in place_, since the example I
found online does not re-assign the result.

I choose `xs = xs[::-1]` because it looks like Python and I have heard _pythonic_ is a thing.

Is my understanding of _how_ and _why_ good enough that I should be allowed to commit a change to the codebase? For a
trivial script, most certainly. For an ETL application with high performance and data integrity requirements, maybe not.

> But you can ask the LLM to explain!

someone might scream at their monitor. That is true, but in order to start asking the LLM the appropriate questions I
need to have a high enough level of competence myself. Of course, I can ask the LLM to explain all of its "choices", but
those explanations are only worth something if they ultimately reach all the way down to a level I actually understand
and am able to derive a conclusion from.

If we demand such a deep level of understanding for LLM generated code, surely we must do the same for Stack
Overflow-code? And before anything gets merged to a code base which multiple people have custody for, everyone in the
team must have the same _deep_ knowledge -- right?

#### Infrastructure

During a previous assignment I was handed a `.vbox` file containing an Arch Linux Virtual Machine used for building one
of the client's applications. The person who previously maintained the VM was no longer with the company and I was given
the task to move the build pipeline out of the VM and into the new build system that I was helping the client build.

It was a mess.

I have extensive experience with Arch and I have been working with build systems for a decade, yet it took me days to
even understand what the old build system did. There was 0 documentation and the only thing the remaining team knew was
to start the VM and put files in a specific folder.

No one could answer questions about how or why things were done the way they were.

Would an LLM have done a worse or better job setting up the VM and documenting it? I don't know, but I do know that
problems like this are not new as of the entrance of LLMs. What _is_ new is the volume. The client had one (1) rogue VM,
developed by one person, over a long period of time. Given access to the VirtualBox API/CLI, an LLM can deploy numerous
VMs of unknown complexity within a couple of hours.

## Some sort of conclusion

LLMs are marvellous tools and I believe they are currently cost effective. Case closed? Not quite.

I think the second question is really tough. If using LLMs results in us losing understanding of our code bases, will
the end result be worse? Or is it enough to consider the code produced by the LLM a black box? Don't look inside of it,
just inspect the result and if the result is acceptable be content. What if the day comes when the LLMs are no longer
available (too expensive, restricted due to geopolitics, ...), will our code bases be more difficult to understand than
the Arch Linux VM? Or will we be in a worse position than we are with the really, really old program, which runs the
core operation of our company, but John -- who built the program -- is no longer with the company and no one dares to
touch it?

