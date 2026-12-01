# Chapter 3: Complexity and Complicatedness

Nobody sets out to build a complicated system. Most systems grow bigger and more complex as decisions that each made sense at the time pile up. But if you keep building on top of the wrong structure, the whole system easily becomes complicated.

Think of your own home. At first, you sort things into boxes by rules of your own. Then something comes along that doesn't fit the rules, and it goes into some box anyway, even though it doesn't quite belong. After this happens enough times, you lose track of what is in which box. Only then do you fix the rules and buy more boxes. This chapter uses the ideas from Chapter 2 to look at how systems become complicated, and why it matters to design from the point of view of the whole system.

## Complex versus complicated

One thing I want to stress is that a complex system and a complicated system are different. A system can be as complex as it needs to be. You can't make a space shuttle simple. The harder the job a system does, the more complex it naturally becomes. But even a complex system can be made easy to understand.

This distinction follows Don Norman's *Living with Complexity* (MIT Press, 2010). Norman treats complexity as a state of the world, and complicatedness as the confusion people feel, a state of mind. This chapter is about the complicatedness that can be avoided, not the complexity that can't.

## Six patterns that make systems complicated

The six patterns below show up often as software grows. For each one, we start with an everyday example, then look at how the pattern appears in a system and what goes wrong in terms of Chapter 2's ideas.

For the system, we keep using the news summary report system from Chapter 2. It started out neatly split into five modules. Now imagine that over several months you asked an AI to add features to it, one at a time. Each request made sense at the time, but the system slowly becomes complicated.

### Ambiguity

The roles of the modules in a system must not be ambiguous. But you can't foresee every case from the start, so sooner or later situations come up that the original criteria can't settle.

Say you organize the folders on your computer by project, and one day you create a folder called "2025." Where do the files for Project A, which you worked on in 2025, go: the "Project A" folder or the "2025" folder? With no set answer, you put them in different places each time, and later you have to search both whenever you look for something.

The same thing happens in the news summary report system. At first there was a single summarize module. Then, because economic news needs careful summaries of the numbers, you added a separate "economic news summary" module. A while later, you wanted YouTube videos summarized too, so you added a "video summary" module. The first new module was split off by topic, the second by content format. So which module should summarize a video about economic news? With no set answer, the AI picks a different module each time, and the same kind of video gets summarized a different way from day to day.

The cause of the problem is that the two criteria for splitting are independent of each other. Take the news summary report example. Here the trouble comes from turning two independent categories, "video" and "economy," into modules at the same level. In Chapter 2's terms, the modules are not Mutually Exclusive. When modules with different purposes are scattered like this, you need to ask whether each module is really necessary, and split the modules again by a single criterion. In the news summary report system, what matters for "summarizing" is the content, not its format. So it's better to split the summary modules by topic only, like "economic news summary," and put a "video to text" module in front of them, so the system can handle economic news both as video and as text.

![Two ways to split the summary modules. Above, two criteria, topic and format, are mixed, so it is unclear which module should handle an economy video. Below, the modules are split by topic only, and videos are turned into text first.](../img/en/summary-split.png)

### Duplication

There should be only one module for each job, and each piece of information should live in only one place. But as you add features one by one, it is easy for a new feature to end up doing a job that an existing module already does. And once several modules do the same job, the information tied to that job can easily pile up in several places as well.

In the news summary report system, for example, keywords are handled as follows. At first, a "keyword manager" module managed the keywords written in the settings file, and the news search module got its keywords from the keyword manager. Then the engineer had an AI agent build a feature that adds a keyword when you reply to the report email with "Add this keyword too." But instead of having this reply handler ask the keyword manager, the AI built it to save the keywords it received in a separate "user preferences" note by itself. It also changed the news search module to get keywords from both places. Now two modules manage keywords, and the keyword list lives in two places. You can then delete a keyword from the settings file and still keep getting news about it, and finding out why takes extra time.

The cause of the problem is that two modules are doing the same job (managing keywords). In Chapter 2's terms, they are not Mutually Exclusive, and as a result "keywords" becomes a leaky abstraction: to change a single keyword, you have to know the detail of which module holds it. In this case, before building a new feature, first check whether a module already does that job, and if so, hand the job to that module. In the news summary report system, only the keyword manager handles keywords. The reply handler doesn't save keywords itself; it asks the keyword manager to add them, and the news search module gets keywords only from the keyword manager. Only the keyword manager needs to know where and how the keywords are stored.

![Two structures for handling keywords. Above, the reply handler does the same job as the keyword manager on its own, so it is unclear which one the news search module should follow. Below, the keyword manager alone handles keywords, and the other modules ask it.](../img/en/keyword-duplication.png)

This example is a made-up scenario, but it is the kind of thing that happens often in agentic coding. So why did the AI agent build keyword storage into more than one module? Because the engineer never gave the agent any information about the overall structure and only described the feature they wanted. If the prompt is just "Add a feature that adds keywords straight from an email reply," the AI agent focuses only on achieving that goal, and doesn't design with the structure of the whole system in mind. That is why, when you give an AI agent an instruction, you need to either ask first, "How are keywords stored and managed right now?" so that the agent picks up the context, or explain the structure explicitly and propose a direction for the implementation.

### Dependency

Modules depend on other modules. If module A takes and uses module B's output, A depends on B. These dependencies should flow in one direction. Once they get tangled and modules start depending on each other, changing or fixing any one module becomes hard.

When you put up a building, the first floor goes on the foundation, and the second floor goes on the first. The second floor depends on the first, but the first floor stands without the second. But what if part of the first-floor ceiling were hung from the second-floor floor? The moment you tear up that floor to repair the second story, the first-floor ceiling comes down with it. The two floors now depend on each other.

This is what happened in the news summary report system. To answer questions like "Find that semiconductor article from last month," you added an "article search" module, which reads the report files made by the report formatter to build the keywords it searches with. So article search depends on the report formatter. A while later, to keep topics already covered last week from repeating, you changed the report formatter to ask article search for past articles before building a report. Now the report formatter depends on article search too. The two modules depend on each other. From then on, even a small change to the report format breaks article search, and when article search has a problem, no report gets made.

The cause of the problem is that nobody decided the dependencies between modules; each time, whatever module was needed just got pulled in. Chapter 2 said that with well-defined interfaces you can change one module on its own. But two modules that depend on each other get tied together as if they were one, so changing one means fixing the other too. In this case, restructure the system so dependencies flow in one direction only. When two modules need each other, a common approach is to move what they both need into a separate module. In the news summary report system, you create a separate "summary archive" module that keeps past summaries. The summarize module hands its summaries to the summary archive, and the report formatter and article search each take what they need from it. Now the report formatter and article search don't need to know about each other at all.

![Two dependency structures for the report formatter and article search. Above, the two modules depend on each other, so changing one breaks the other. Below, what both need is moved into a summary archive module, and dependencies flow in one direction only.](../img/en/module-dependency.png)

### Exceptions

A module's job should be done only through that module. But as you add new features, it is easy for an exceptional path to appear that skips the module and does its job directly. Once such paths start to appear, it becomes hard to tell which module is responsible for which job.

Say a company has two ways to spend money. One path requires approval; the other is paying directly with a company card. However carefully you design the approval process, as long as the company-card path exists, it is hard to control where the company's money goes.

The keywords in the news summary report system are the same. Since fixing the duplication above, only the keyword manager handles keywords, and it applies a new keyword only after you approve it. But later you added a "learn my interests" module that automatically adds keywords based on the articles you click in the report. The AI built this module to skip the keyword manager and edit the settings file that holds the keywords directly. That makes the keyword manager's approval step as good as useless. One day, news on unrelated topics starts showing up; the user doesn't remember approving any such keyword and can't work out what went wrong or where.

The cause of the problem is that the interest-learning module skipped the keyword manager and did its job directly. In the end, two modules change keywords again, so this, too, is not Mutually Exclusive. In this case, make sure a job owned by another module is only ever requested through that module's interface. In the news summary report system, the interest-learning module doesn't touch the settings file; it only suggests new keywords to the keyword manager. The keyword manager treats these suggestions like any other request and applies them only after you approve. However many modules you add, there is still only one way for the keywords to change: through the keyword manager.

![Two paths for changing keywords. Above, the interest-learning module skips the keyword manager and edits the settings file directly. Below, interest learning only makes suggestions to the keyword manager, and every change goes through user approval.](../img/en/keyword-approval.png)

When an exception like this appears, the "duplication" problem from earlier comes along with it. In the example, the agreement that "the settings file is updated through the keyword manager" is broken, so both the interest-learning module and the keyword manager can now change the settings file. This, too, is a problem that comes from having the AI agent simply achieve a goal. The difference from the duplication case is that this applies not only to how modules are organized but also to logic. Even if the interest-learning module updates the settings file through the keyword manager, the same problem appears if the keyword manager is changed to skip user approval under certain conditions. In other words, what matters is not creating exceptions in the flow of data. This is especially easy to miss when you code with an agent, because you don't look at the details of the implementation.

### Mismatch

For modules to work together, they need an agreement on what to exchange and how to judge each input, that is, an interface. Without such an agreement, their data ends up logically contradicting each other.

Say a team's to-dos are scattered across a chat app, a spreadsheet, and an issue tracker. If the chat says a task is done but the spreadsheet still says it's in progress, the team gets confused.

To avoid sending the same article twice, the news summary report system started filtering out "already processed" articles. The AI added this check to the fetch, summarize, and delivery modules separately, and each module decides whether an article was processed by looking at its own list. The fetch module counts articles it fetched as processed, the summarize module those it summarized, and the delivery module those it sent. One day, an article gets summarized but the email fails to send because of a network error. After that, the fetch and summarize modules treat the unsent article as a duplicate and drop it. In the end, the user never receives some of the information.

The cause of the problem is that the modules don't decide from a single source, and that the interfaces between them aren't defined. First, the structure makes it easy for the data the modules look at to contradict each other, because there are several sources. On top of that, there is no agreement on what "processed" means, or on what the modules share with each other. In this case, give the decision to one module, and have the other modules exchange information with it according to a set agreement. As in the examples above, the job is handled by a single module. In the news summary report system, add an "article status" module that keeps one status per article: "fetched," "summarized," or "sent." Each module reports to it when it finishes its step, and everyone agrees that an "already processed" article is one whose status is "sent." An article whose email failed then stays at "summarized," so it simply goes out the next day.

![Two structures for deciding which articles were processed. Above, each module decides on its own from its own list, so their decisions drift apart. Below, one article status module manages the article status store, and every module reports to it by the same agreement.](../img/en/article-status.png)

### Transparency

A module should be able to report its own state to the outside. If you can't tell whether a module is running fine or has hit an error, you can't notice when something goes wrong. The more complex the system, the more this matters.

You may have set up automatic backups, only to find, when you finally needed one, that they had stopped months ago. The backup stopped without telling the user, so it isn't there when the user needs it.

Take the news summary report system once more. It runs automatically every morning. One day, a news site changed the structure of its pages, and the fetch module could no longer get the body of that site's articles. But the fetch module didn't raise an error; it passed along an empty body, and the summarize module quietly skipped it. The report kept arriving every morning without a problem. It just had a few fewer articles. For a long while the user doesn't notice that the site's articles have been missing for months.

The cause of the problem is that modules have no way to report their own state. The fetch module's interface carried "the article body" but not "whether it got the body properly." In this case, include a module's state in its interface along with its results, and add a module that collects those states and shows them to people. Not being told when a problem occurs is a problem too. In the news summary report system, the fetch module has to record, for each site, whether it got the article bodies, and if not, why. A "status check" module then collects these and adds a warning to the report for any site whose articles couldn't be fetched for more than a day. You would notice the very next day after a news site changed its structure.

![Two structures for handling the fetch module's state. Above, the fetch module passes along empty bodies without an error, so the report alone shows nothing wrong. Below, the fetch module reports its state too, and a status check module collects it and adds warnings to the report.](../img/en/fetch-status.png)

## How to deal with complicatedness

We have talked about complicatedness as a problem, but a system becoming complicated is in itself a very natural thing. It is impossible to build a system that stays intuitive from start to finish. That is why, even when you build step by step, you need to keep improving the system's structure and framework along the way. Rather than trying to start with a perfect structure, it is better to tidy up the structure again whenever the system starts to feel complicated. This ties into software development methodology, which we pick up again in Chapter 13. For now, it is best to design while keeping the six principles below.

### Six principles that prevent complicatedness

Turn these patterns around and you get the principles a system needs to keep from becoming complicated.

1. **One criterion for splitting.** Modules at the same level are split by a single criterion. When something doesn't fit the criterion, don't squeeze it into some module; put a module in front that converts it to fit, or set the criterion again.
2. **One job, one module.** Keep only one module for each job. Before building a new feature, first check whether a module already does that job.
3. **One-way dependencies.** Dependencies flow in one direction only. When two modules need each other, move what they both need into a separate module.
4. **Requests through the interface.** A job owned by another module is always requested through that module's interface. Don't create exceptions that break the agreement between modules.
5. **One source, one managing module.** Information and decisions that several modules share are owned by one module. The other modules exchange information with it according to a set agreement.
6. **Interfaces that report state.** A module reports its own state along with its results. Silence counts as a problem too.
