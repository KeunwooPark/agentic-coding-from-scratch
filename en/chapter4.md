# Chapter 4: Coding and Agentic Coding

Now that AI agents write code for us, many people seem confused about what a software engineer's role is. I'm not much different, but in this chapter I briefly set down where my thinking has got to so far. Some people say developers will disappear. If "developer" means "software engineer," I think developers will be needed at least as much as they are now. I've written about this in [a blog post](https://kwpark.io/blog/possibilities-and-impossibilities-of-ai/). But agentic coding, which uses AI agents, is clearly very different from coding as it was before. What has stayed the same, and what has changed?

This chapter defines coding and agentic coding from the author's subjective point of view, and talks about why agentic coding is hard.

## Coding

First, what was coding to begin with? In principle, coding is the work of "expressing an algorithm in code." An algorithm is a procedure and method for getting something done. Deciding which modules to split a system into, and what each module does and how, as in Chapters 2 and 3, is also algorithm design in a broad sense. In principle, you design the whole algorithm before you code, and then express it again in a programming language. But deciding every algorithm in advance is inefficient, so in practice the smallest algorithms are worked out as you code. What matters here is designing the algorithm, not turning it into code.

## Agentic coding

Agentic coding means handing over to an AI agent part of the work of designing the algorithm and all of the work of turning it into code. Put simply, you describe the algorithm in natural language or images, and the AI implements it in code.

But that is the surface definition. What an engineer doing agentic coding actually does is these two things:

1. Design the high-level algorithm.
2. Check that the AI's code matches the design.

![Who does each task in coding and in agentic coding. In coding, the engineer designs and writes the code, and a colleague checks it at code review. In agentic coding, the AI writes the code, and the engineer does the design and the checking. Gray is what the engineer does directly; white is what the AI or a colleague does.](../img/en/coding-vs-agentic.png)

The first task is familiar, because engineers have always done it. But the second task has changed a lot. In the past, you only had to check someone else's code when a team reviewed each other's work, as in code review. So it could be called a core task of a development *team*, but hardly a core task of development itself. In agentic coding, however, even an engineer working alone has to do the second task, so it has become a core task. And it is because of this second task that agentic coding is hard.

## Is agentic coding really hard?

Some people will disagree with my claim that agentic coding is hard. So let me first say what I mean by hard. Of the two tasks above, the first is something we did in coding too, and it really has become much easier than before. The AI suggests better technical options and fills in all the small design decisions.

The problem is the second task. It was hard to begin with, and AI has made it much harder. Understanding someone else's code has always been really difficult. And in agentic coding the amount of code the AI writes is so vast that it takes far too much time to judge whether it matches my original design. By the way, matching the design means not only that the features work, but also that security and exceptional cases have all been taken into account. You might ask whether it isn't enough to look at an abstract level, but deciding that level is the hard part. In other words, we can't yet even answer how far down we need to understand the code the AI wrote.

Before going deeper, let's talk about why you need to understand what the agent produces at all. If you build something from nothing and stop at the first version, you don't have to understand the AI's output. You leave every decision to the AI, and in that situation nothing is hard. But this only works for programs you build once and are done with. If you want to keep adding features, or change the details to match your intent, you have to understand the AI's output to give the agent precise instructions. As we saw in Chapter 3, a system that only gets features piled on without anyone understanding its structure becomes complicated.

## Why is agentic coding hard?

I said above that agentic coding being hard means that the agent's output is hard to understand. So why is the agent's output hard to understand? There are three reasons. The first two are unavoidable causes that come from agentic coding as a way of working, and the last one comes from human limits.

### Mental models

The first reason is that the AI agent and the engineer have different "mental models," and it is very hard to bring these mental models into line. A [mental model](https://www.nngroup.com/articles/mental-models/) is the structure of thought that a thinking being builds in order to understand a system. Put simply, it is the way you understand a system. The problem is that neither humans nor AI agents state their mental models explicitly. When two parties talk about one system but hold different mental models of it, they are bound to misunderstand what the other is saying.

Go back to when the news summary report system was first being built. The engineer's mental model was that keywords are managed in a different file for each news topic. But without explaining this clearly to the agent, the engineer said, "Add a feature that saves keywords." The agent implements it with a mental model in which one file manages all the keywords. The result is a system different from what the engineer had in mind.

![Two mental models for the same request. The engineer thinks keywords are stored in a different file for each topic; the agent implements it so that one file stores all the keywords.](../img/en/mental-model.png)

This difference doesn't show right away, because the feature works fine. The problem comes later. When the engineer says, "Empty just the keyword file for the economy topic," the agent has no such file. The agent asks back, or, in a worse case, interprets the request in its own way and empties the one and only keyword file completely. The engineer can't understand why this happened, because in their head the files are still split by topic.

I think agentic coding is **the work of aligning the mental models of the engineer and the AI agent**. This may sound extreme, but I think that is all there is to it. If the AI agent and I had exactly the same mental model of the system, the AI agent would code exactly as I intend. The problem is that aligning mental models is very hard.

There are again several reasons why aligning mental models is hard. First, the engineer's own mental model is vague. Second, even a clear mental model is hard to explain precisely. Third, mental models change during development. This is a problem that won't be solved even if AI agents become superintelligent, because it is a problem of communication.

### The code is the source of truth

Picture a situation where you keep aligning mental models over time. What is the standard for judging whether a mental model matches the current system? The code. However much we want to get away from code, the root of the system is the code. So below a certain level, the discussion becomes a discussion at the level of code. A discussion at the level of code doesn't mean talking about the code line by line. It means talking in terms of domain knowledge that exists only in the code. And code-level domain knowledge is not expressed in everyday language. That is why what the AI agent says is hard to understand.

![Code as the reference for comparing two mental models. The engineer's mental model and the agent's mental model can't be compared with each other directly; they can only be compared through the code.](../img/en/code-reference.png)

Here is an example. At some point the news summary report system stops working. You ask the AI agent, and it says the structure of a news site has changed, so the existing parser that extracts the article body has to be modified. But it warns that the parser has no unit tests, so the whole system could break because of the other modules that depend on the parser. Could someone with no knowledge of software engineering understand what this means? And could it be explained to such a person in everyday language? It could. But to do so, you would have to explain at length what a parser is, what a unit test is, and what it means to depend on something.

Things like this happen all the time in agentic coding. Because the engineer doesn't write the code, once the agent starts talking in terms of variables and concepts that exist only in that code, instead of general knowledge, even a highly skilled engineer has trouble following. The following is one of the things Claude actually asked me to review.

> I left out `setSystemRole` and the second-factor rule for administrators.

But I have no idea what kind of function `setSystemRole` is. So this sentence makes no sense to me, and I can't review it in the first place. I have no choice but to tell the agent it's fine. This is how the mental models of the engineer and the agent drift further and further apart.

In a situation like this, you have to go back and forth with the AI to work out what the agent means, and ultimately to understand the agent's mental model. The problem is that there is far too much to go back and forth about.

### Attention

The engineer's attention becomes another bottleneck. The task that really takes thought was never expressing an algorithm in code but designing the algorithm. So although writing code takes a lot of time, its cognitive load is often not high. But now that code is generated in an instant, you end up doing the cognitively hard work of designing algorithms and reviewing results without a break. People can't keep up high-load tasks for long, because attention is limited. That is why people who do agentic coding often say they are more tired than before. In fact, there is [an analysis](https://cacm.acm.org/news/ai-coding-shifts-cognitive-load-and-hits-developer-productivity/) saying that as developers' work shifts from writing code to reviewing code made by AI, the point where cognitive load arises has shifted too, and there is [an engineer's account](https://dataengineeringcentral.substack.com/p/the-cognitive-overload-of-ai-development) of being mentally worn down by supervising the code that AI pours out.

![Cognitive load over time. In coding, stretches of writing code with low cognitive load sit between designs. In agentic coding, high-load design and review follow each other without a break. The short gaps between design and review are the time the AI spends generating code.](../img/en/cognitive-load.png)

## How to do agentic coding well

I look at a fair amount of material on AI myself, but I have never seen any that talks about how to do agentic coding well. There may be papers, but I still have more to study.

You might ask whether I haven't heard of things like harnesses and loops. A harness means setting up in advance the environment and rules an agent works in, and a loop means having the agent repeat work and checking by itself without human intervention. For the most part, these are not ways to do agentic coding well; they are ways to build software *without* doing agentic coding, because their goal is to reduce the human's part in designing and checking. But we all know that building and maintaining software with no human involvement at all is impossible. In that sense, we need to think about and study how to do agentic coding well.

That said, a harness can also help with agentic coding, because it can be made to lead the engineer and the agent to state their mental models. But I have not yet seen a convincing example.

The remaining chapters of this booklet explain how to solve this problem in part, using established concepts from software engineering. You can't read all the code. I also think it is unreasonable to study a programming language for the sake of agentic coding. Instead, tools like testing, version control, and CI/CD are ways to check that the AI's output matches the design without reading the code. But, to stress it once more, they are limited solutions. Before that, the next chapter looks at how LLMs, the foundation of agents, work.
