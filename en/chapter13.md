# Chapter 13: Development Methodology

So far we have gone through, one by one, how to design software, build it, check it, and deploy it. Then in what order should these things be done? Should you plan everything from the start, or build something first and fix it as you go? A development methodology is an organized answer to this question.

There are many development methodologies, but broadly they fall into two paradigms: waterfall and agile. They were originally meant for teams of several people working together, but I think they are worth knowing even when you work alone with an agent, because deciding the order of the work is still up to the engineer. This chapter looks at the two paradigms and at what changes in agentic coding.

## Waterfall

Waterfall divides development into several stages and moves to the next stage only after finishing the one before. It usually follows this order. First you set out what has to be built. These are called requirements. Next you design how the system will be put together, implement it according to the design, test it, and finally deploy it. It is called waterfall because, like water that flows only downward, it assumes you don't go back to an earlier stage. This order is said to come from the paper "Managing the Development of Large Software Systems," published by Winston Royce in 1970.

Say we build the news summary report system the waterfall way. First you write down every feature that is needed: news collection, summarizing, sending email, keyword management, interest learning, and the web screen, all of it. Next you design the modules and interfaces of the whole system. When the design is done, you implement all the modules; when the implementation is done, you test; and finally you deploy. The user receives a report for the first time only after all of this is finished.

There are cases where waterfall is reasonable: when what has to be built is clear, and the cost of changing it later is very high. Think of putting up a building. Changing the structure of a building once it is built is very hard, so the design has to be finished first. Waterfall also has the advantage that progress is easy to see, because it is clear which stage you are in.

The problem is that in software it is hard to know from the start what has to be built. Users often don't know what they want until they have used it. Only after receiving the report for a month do you find that the summaries are too long, or that you'd rather choose by topic than by keyword. In waterfall, you learn these things at the very last stage. By then everything has been built, and if the requirements were wrong, the design and the implementation built on them have to be redone too. What is interesting is that Royce himself said in that paper that following this order as it stands is risky.

## Agile

Agile came out of reflection on this problem. In 2001, seventeen developers got together and published the [Manifesto for Agile Software Development](https://agilemanifesto.org/). The manifesto states four values: individuals and interactions over processes and tools, working software over comprehensive documentation, customer collaboration over contract negotiation, and responding to change over following a plan.

I think the heart of agile is the short iteration. You don't build the whole thing at once; you first build something small that can actually be used. You let users use it, and what you learn from that decides what to build next. You keep repeating this. The best known way of practicing agile is [Scrum](https://scrumguides.org/), which calls one iteration a sprint and usually sets it at a month or less.

Building the news summary report system the agile way could go like this. In the first iteration, you build only this: collect articles from one news site, summarize them, and email them to the user. You receive the report for a few days. You find that there are too many articles you don't care about, and in the second iteration you build the keyword feature. You use it again. You find that editing the keywords by hand every time is a chore, and in the third iteration you build interest learning. Some of the features you would have built if you had planned everything at the start would turn out never to be needed.

![The difference between waterfall and agile. Waterfall goes through every stage once, in order, and the user first uses the software at the end. Agile runs many short iterations and gets the user's feedback at the end of each one.](../img/en/waterfall-agile.png)

There is something to learn from this. Agile is possible only with the things covered in Chapters 9 and 10. To iterate in short cycles you have to be able to deploy often, and to deploy often, testing and deployment have to be automated. Chapter 9's advice to deploy small and often comes from the same thinking. Showing users the product quickly and getting feedback is far better than thinking it over alone for a long time.

Agile has things to watch out for too. Agile doesn't mean having no plan. The manifesto itself doesn't say that plans and documents have no value. But agile sometimes seems to be taken to mean "just build it and see." If you keep adding features with no design, the system becomes more and more complicated, as Chapter 3 said. Even if features are built in short iterations, the structure of the system needs continuous care.

## Development methodology in agentic coding

What changes in agentic coding? The biggest change is the time implementation takes. In the past, implementation was the longest part of an iteration. Now an agent implements in minutes. So iterations can become much shorter. If you don't know what to build, building something and trying it has become the fastest way to find out. Instead of thinking long about the requirements, you can build two or three versions in different ways and compare them. In this respect agentic coding fits agile well.

But this has side effects too. People can become so focused on building that they neglect using the product themselves, thinking deeply about it, and meeting users. They build because they can, and they build because it feels like a waste to leave the agent idle. If all that hard work produces software nobody uses, it only wastes money, time, and energy. What to watch out for in agentic coding is getting too absorbed in building.

![One iteration, as changed by agentic coding. In coding by hand, implementation took the longest. In agentic coding only implementation gets shorter; using the product yourself and getting users' feedback take as long as before. The lengths are illustrative.](../img/en/iteration-bottleneck.png)

What is interesting is that the things waterfall valued have become important again. The Agile Manifesto values working software over comprehensive documentation. That is possible because people can share context by talking. But an agent can't know an intent that isn't written down. So in agentic coding, writing down clearly what is to be built, that is, setting out the requirements and the design first, has become important again. This is the same reason Chapter 6 called documents a tool for debugging.

That doesn't mean you should develop the waterfall way. I think the approach that fits agentic coding is close to repeating a small waterfall in short cycles. Within one iteration, you keep the order: decide what to build, talk with the agent first about which module it goes in and how, then have it implemented, check it with tests, and deploy. And you make these iterations small and frequent. Things that are hard to change later, like the structure of the system, are best decided by the engineer first; things that are easy to change, like features, are best decided as you build.

You don't have to choose one of waterfall and agile. What matters is to build what is needed first while extending the system in a stable way.

So far we have covered the basics of software engineering for agentic coding. The last chapter is about what matters more than coding.
