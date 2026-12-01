# Chapter 6: Debugging and Documentation

Debugging originally means finding and fixing bugs in code. But in agentic coding the shape of a bug has changed, and so the way to debug has changed too. This chapter redefines what a bug is in agentic coding and talks about documentation as a way to find one.

## What is a bug in agentic coding?

Debugging is the process of finding bugs in code and fixing them. In coding as it was, this mostly meant finding the errors in the code. But I define a bug in agentic coding as a gap between my intent and what the code actually does. Chapter 4 said that the code is the standard for comparing mental models. So debugging in agentic coding is the work of finding and correcting the gaps between my mental model and the code.

As AI agents have improved, errors where the code doesn't run at all have become rare, because the agent finds and fixes most of them by itself. What remains are the "bugs" where something is implemented differently from what the engineer intended.

What is interesting is that these bugs are harder to find. With an error where the code doesn't run at all, the software tells you where the problem occurred, so it is easy to know that there is a problem and where to look. You still have to think to find the cause, but you can grasp the problem quickly.

In agentic coding, on the other hand, the software almost never raises an error, so everything looks fine. As a result, you don't notice even as the software gradually turns into something different from what you intended.

![An error that shows itself and a bug that grows quietly. An error shows up at once as the program stops, and is soon fixed. A bug is the software drifting away from my intent little by little while the program runs fine, so it is hard to notice.](../img/en/silent-bug.png)

Look again at the example from Chapter 4. The engineer thought keywords were stored in a different file for each topic, but the agent implemented it so that one file stores all the keywords. The system works fine, with no errors. This is a bug in agentic coding. Until the engineer says, "Empty just the keyword file for the economy topic," nobody knows this bug is there.

## How to debug in agentic coding

How should we debug this new kind of bug, where the software and my mental model drift apart? In the end, you have to use the AI agent to understand the current state of the software closely, and find the bugs by comparing that with your mental model. In agentic coding, once you find a bug, fixing it is relatively easy. The hard part is finding it. So the way to debug is in effect the way to find bugs.

To find bugs, you have to keep making the effort to understand the software. There are broadly two ways: asking the agent questions, and asking it to write documentation.

The simplest way is to ask the AI agent. There is one thing to be careful about here. An LLM tends to agree with the premise in a question. Ask "Keywords are stored in a file per topic, right?" and it is likely to say yes. So instead of asking whether what you know is correct, it is better to ask an open question, such as "Explain how keywords are stored," and compare the answer with what you had in mind. In the example above, the agent would explain that all the keywords are stored in one file, and only then would the engineer realize that this differs from what they thought.

To be a little more systematic, ask the AI agent to write documentation. Read the documents, and keep checking whether your thinking and the software match and whether anything is wrong. But documents written by AI can be wrong too, because the agent may write down what it thinks it built and not what the code actually does. So have the documents written by reading the code directly, and have them updated whenever the code changes.

It is good to use a lot of visual material in documentation. A document that is all text is hard to read. Documents for debugging are read by people, so they should be written to be as easy for people to understand as possible.

![The loop of finding bugs through documents. The agent reads the code and writes the document, and the engineer reads the document and compares it with their own mental model. When the engineer finds a gap, they tell the agent to fix it.](../img/en/debug-loop.png)

Debugging continuously like this is not easy. So I often ask the agent about what I think I understand, and I have set up a system that documents automatically. As an example, I share [Cluedoc](https://keunwoopark.github.io/cluedoc/), a skill I built and use. You don't need to use it, but it can serve as one example of an automatic documentation system that helps with debugging. Cluedoc is a skill that makes the AI agent update the documents automatically whenever it changes the code. The documents take the form of papers, and each "paper" is written for one feature. This is so that, like a paper, it explains one topic from beginning to end and refers to other related documents. A paper shows the modules that make up the feature and explains how they work. The figure below is an example; a diagram like this helps you grasp the whole system or a particular module.

![An example of a document made by Cluedoc. This is the beginning of a document explaining the code of Flask, an open-source web framework. It first shows in a diagram how the modules connect and work together, and then explains in text below.](../img/en/cluedoc-example.png)

Having documents is no use if you don't look at them often. The problem is that looking at documents often is hard. So it is good to fix the times when you read them: for instance, after adding a feature, and before starting a big change, read the related documents. I think that looking at what has been documented and comparing it with my mental model is the main work of agentic coding.

In the end, three things matter. Keep documents that match the code and are easy for people to read. Look at those documents often. And ask the AI agent a great many questions about the code. That is a good way to bring my intent and the code into line.

But this approach has a limit: a person has to keep looking. Testing, covered in the next chapter, is a way of writing my intent down in code. With tests, a gap that crept in without my knowing shows up again as a visible error.
