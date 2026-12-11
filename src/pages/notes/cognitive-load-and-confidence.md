---
pubDate: Dec 11, 2026
title: "Cognitive load and confidence"
summary: What is an approval
tags: general
layout: ../../layouts/Blog.astro
---

This is an extension to [my previous post](https://emnudge.dev/notes/notes-on-llm-comprehensibility/) on code comprehensibility. 

I've been thinking a lot about PR review over the last few years and especially over the last few months. What we have today is subpar and it's surprising that no one has offered up the next evolution of this process. It's surprising until you realize how complicated it is.

It's not obvious what the goal of a PR review is. What are you signaling by approving it? How does this game change now that no one is directly writing the code they're submitting?

Lots of this will be my strongly held personal opinion on the matter. From my perspective, the metric we're trying to reach for is "confidence". An approval signifies confidence. 

### Confidence

This is confidence that the description acceptably matches the code, that the risk of the code change is acceptably low, and that the product change is acceptably aligned with the company's and customer's interests. There is always some tolerance for misalignment and risk, however low. 

If this is true, that a perfect version of a PR is one that gives the most confidence to the reviewer, then the signals we want to embed should serve that purpose.

You might think that an optimal presentation of the code is one that allows the reviewer to fully understand it, but that is not our target. Software engineers with long tenures in the field will readily admit they don't read every token within a diff. You skim. You know what to check for and what to not care about. 

This makes more sense when you view it as a piece within the machine. We moved on from waterfall to a development style that allows quick iteration. Embedded in our production process is the understanding that we will never know for sure what the right solution is until we build it and collect data.

Thusly, an optimal diff is one that makes a tradeoff between risk and data collection. It should be the most minimal change to validate an idea. It doesn't need to look a certain way, only to act a certain way. 

In the abstract, the question is: does this diff act acceptably?

We're building towards the user experience with the understanding that our ability to modify and improve the code is a layer within that. Code only needs to be as clean as the cleanliness has an effect on our velocity and the user's experience. 

### Cognitive Load

So how does cognitive load factor into this? 

Lots of developers have very specific opinions on what good code looks like. It's mostly in favor of what was stated in the previous paragraphs. Code should be easy to read so that it is easy to modify and acts acceptably. Code that is difficult to read is often hard to control. This is bad for our ability to change our product and for the user's experience of the product.

I don't think all developers share an exact sentiment on what "good code" looks like, but I think there are some well-shared structures that point at an objective measurement. 

In the previous article, I mentioned "[early returns](https://emnudge.dev/notes/notes-on-llm-comprehensibility/#on-relative-comprehensibility:~:text=Largely%2C%20people%20find%20declarative%20code%20easier%20to%20read%20than%20imperative%20code%20once%20they%20get%20used%20to%20reading%20declarative%20code.%20Most%20engineers%2C%20learning%20independently%2C%20seem%20to%20catch%20on%20to%20%E2%80%9Cearly%20returns%E2%80%9D%20as%20a%20useful%20way%20to%20reduce%20complexity%20and%20cyclomatic%20complexity%20as%20a%20burden%20worth%20attacking.)". Every developer seems to land on this one eventually. Returning early from a function seems to reduce strain on short-term memory by letting you focus on fewer conditions towards the end of the function. 

While my opinions on declarative programming are not absolutely shared, it seems to extend from this realization. 

A `.flatMap.filter.map` chain of declarations over a structure reads from left to right, allowing for lower strain on short-term memory. The imperative version of this same snippet would require maintaining a mental list of variables and their mutations, possibly through the entire length of the function.

Obviously, there are large aspects of this which are relative. I'm sure for someone who has never encountered a `.flatMap`, such a construct would be wildly confusing and less comprehensible than an imperative version of the same procedure. 

I'd wager that the upfront cost of learning the abstraction would pay dividends on the many future instances of now-readable code you can skim past.

Similar to this are signals outside of declarative programming, like linters and type systems. By verifying that certain states and risks are impossible (or highly improbable), you can avoid the cognitive load of considering them.

With our complex linting setup, I barely need to care about the many React and JavaScript footguns I would carefully analyze in a codebase without this setup. I'm able to narrow my focus to the kinds of risks that are still mechanically possible. 

Still, all this focus on cognitive load is taking us away from the goal, which was confidence.

### And back again

It's possible we'll soon reach some future where you have such extreme confidence in the average LLM that you'll not need to look at the code at all. I'll pretend we're still a distance from this world and that we shouldn't be treating an LLM as above the competency of a senior software engineer. Assume it can make mistakes. 

If our goal is confidence, then there are still many non-code signals that can raise our levels. 

A good CI with preview deployments can verify that a system works. An LLM running many QA agents can verify that there is no obvious problem you'd find from playing around. A generated video explanation (we use a before-after narrated video) can quickly catch you up on what the PR is actually meant to be doing. 

But then there are still some risks. Perhaps this code works in all the obvious ways, but it opens us up to risks in the non-obvious ways. It might set up the system for a race condition. You might be adding in effects to an otherwise pure function. You might have added a new cross-system dependency where one is not needed.

This brings us back to the diff. What about it can be improved in a way that raises confidence?

I mentioned that I don't like [code tours](https://emnudge.dev/notes/notes-on-llm-comprehensibility/#code-tours). A description of code is not entirely helpful. We've found value in running a GPT-Live instance so you can ask questions about code blocks. It's still a little slow for my taste, but it seems to be a much better direction.

Assuming you'd rather not speak and would prefer a text-based medium (perhaps with metadata added by an LLM), it might help to think about how a coworker would actually describe their changes to you.

They'll say phrases like "oh I just moved this code block, nothing changed" or "the actual complex part is ..." or "this was the best approach compared to the alternatives I considered."

Could we come up with a visual language of symbols and syntax to describe moved blocks? How about moved blocks where only one line changed? What about "scary indicators" for items deserving attention?

Code tours are distracting in all the wrong ways by forcing you to consider both an explanation and the code itself. In contrast, you could create a visual language that one could also skim. The information is there if you need it, but transparent if you ignore it.

### It's still confidence

I want to press again how this really isn't about cognitive load; it only incidentally overlaps with it. 

There are ways in which effort is important to learning. If you wanted to fully memorize and internalize a code block, you probably wouldn't want to make this process so easy. But our goal is confidence in the code unit. It's not about learning.

The real break here is that the "trust" (or confidence) in how another engineer behaves is gone. Senior engineers now ship code that looks awfully similar to that of more junior engineers. 

I still have engineers whom I fully trust and whose PRs I may as well simply rubber-stamp. But it's so easy for someone with no context on a codebase to contribute that a code unit is no longer evidence of understanding. You can't assume this person has behaved in a way commensurate with someone who has an understanding of the codebase. 

So now confidence must be transferred from being about a person to being about a system. It's to the point that legitimate companies are incorporating formal verification into their codebases. 

How else can I be confident?
