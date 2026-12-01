# Chapter 5: LLMs and Agent Systems

This chapter explains the characteristics of LLMs more than the principles behind them. When I talk with people who are new to AI agents, they sometimes say that the AI just takes care of things by itself. But what makes an AI take care of things by itself usually sits outside the LLM. You need to understand this for agentic coding and, beyond that, for building AI-based systems.

## LLM

An LLM is a "machine" that predicts and outputs what comes next. Take this example. After the sentence "What is the capital of South Korea?", which is more likely to come next: "It's Busan." or "It's Seoul."? The latter. In the vast amount of text the LLM saw during training, "Seoul" came after this question far more often. This is how an LLM takes in knowledge from all kinds of text and predicts, by probability, what will come next. In practice it doesn't predict a whole sentence at once; it predicts one piece a little smaller than a word, appends it, predicts the next piece, and repeats.

![An LLM predicting what comes next. It gives a probability to each thing that could follow the input "What is the capital of South Korea?" and picks one. The probabilities are illustrative.](../img/en/llm-next-word.png)

There is something to learn from this. An LLM doesn't pick what is true; it picks what is plausible. Most of the time what is plausible is true, but not always. This is why an LLM sometimes states something wrong with confidence.

One more thing to watch out for is that an LLM is probabilistic. The same input can give different outputs. Sometimes it answers "Seoul" and sometimes "It's Seoul." Code, by contrast, is deterministic. The same input always gives the same output. So when you build an AI-based system, you give code the jobs that must work exactly the same every time and the low-level decisions, and you give the LLM the jobs that need high-level judgment.

And there are things an LLM can't do alone.

- An LLM only outputs text; it can't act. Editing a file or sending an email is not something an LLM can do directly.
- An LLM doesn't remember. Once a call is over, nothing of the conversation you just had stays in the LLM.
- An LLM doesn't know what happened after it was trained.

What fills these gaps from outside the LLM is the harness.

## Harness

The term doesn't seem to be fully settled yet, but I define the harness as everything around the LLM that is not the LLM. This is often put as [agent = model + harness](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness).

The simplest harness is the "system prompt." A system prompt is a fixed set of instructions that always goes in before the input. For example, it might say "Always answer in Korean." The user didn't type it, but it is added to the LLM's input, so it is part of the harness.

A "[skill](https://agentskills.io/)" is part of the harness too. Put simply, a skill is a set of instructions written in advance. A skill consists of a file holding the instructions and, if needed, files such as scripts to use with it. Normally the agent knows only each skill's name and one-line description; when the input matches a skill's description, it then reads that skill's full instructions. Unlike the system prompt, which is always included, a skill is added only when needed.

![How a skill enters the LLM's input. Normally only the skill's name and description are in the input. When the input to the module matches the skill's description, the agent reads the instructions file and adds the full instructions to the input.](../img/en/skill-loading.png)

Code can be part of the harness too, not just prompts. For example, [Hermes Agent](https://github.com/NousResearch/hermes-agent) has [a feature](https://hermes-agent.nousresearch.com/docs/user-guide/features/goals) where, once the user sets a goal, a separate LLM judges at the end of every turn whether the goal has been met, and if not, feeds the agent a prompt telling it to continue. [OpenClaw](https://github.com/openclaw/openclaw) has code that wakes the agent at set times to check its to-do list. In both cases the LLM doesn't start working again by itself; code outside the LLM calls the LLM again.

## Agent systems

An agent system is an LLM with a harness attached. More specifically, it is a system that actively carries out a given task by using tools. OpenClaw and Hermes Agent, mentioned above, are typical examples.

What does it mean to use tools? I said above that an LLM only outputs text and can't act. In an agent system, the LLM outputs, as text, a request to use a tool, such as "read this file." The harness's code then reads that text, actually runs the tool, and puts the result back into the LLM's input. The LLM looks at the result and decides what to do next. This repeats until the task is done. Reading files, running code, and searching the web all happen this way.

![The loop of an agent using tools. The LLM asks for a tool in text, and the harness's code runs the tool and puts the result back into the LLM's input. This repeats until the task is done.](../img/en/agent-loop.png)

It is easy to think agent systems are something special, but in the end you can see one as an LLM with things attached: code that runs tools, a storage system that supports long-term memory, code that keeps it from stopping, and so on. From Chapter 2's point of view, an agent system is also a system made of modules, and the LLM is one of those modules, the one whose output is probabilistic.

Agentic coding means coding with such an agent system. So the result of agentic coding depends not only on the LLM but also on how the harness is put together. The same LLM with a different harness gives different results.

Well-known coding tools include [Claude Code](https://github.com/anthropics/claude-code) and [Codex](https://github.com/openai/codex). Tools like these are sometimes called coding harnesses, but I think they are in effect agent systems, because they start from a single simple prompt and then actively look for problems and try to solve them, reading files and running code by themselves.

When an agent seems to have taken care of something by itself, it is worth thinking about which part of the harness did that work. Chapter 4 said that agentic coding is the work of aligning the mental models of the engineer and the agent. Knowing what the tool you use is made of and what it does for you is the starting point for understanding the agent's mental model, and it also helps a great deal in improving the way you develop.
