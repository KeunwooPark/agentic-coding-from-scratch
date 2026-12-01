# Chapter 10: CI/CD

Chapter 9 ended by saying that deploying often means repeating the same work every time: run the tests, check that they pass, put the code on the server, and check that it works. CI/CD is a way of automating this process. Every time the code changes, the set checks and the deployment run without passing through a person's hands.

CI/CD, too, has long been used in software engineering. But I think the things covered in Chapters 7 to 9 only really work once CI/CD is in place. Tests are no use if they aren't run, and fixing a single path for changing the production environment is no use if it isn't kept. This chapter talks about what CI/CD is and what role it plays in agentic coding.

## What is CI/CD?

The basic idea of CI/CD is simple. When code arrives in the remote repository, a set of jobs decided in advance runs automatically, in order. A set of jobs that runs in order like this is called a pipeline. A typical tool is [GitHub Actions](https://github.com/features/actions).

Two things matter here. The first is that the pipeline runs not on my computer but on a separate one. Each time, the pipeline starts from a clean state with nothing on it, fetches the code from the repository, and runs it. Chapter 9 said it is common for something that worked on my computer not to work on the server; because the pipeline runs the code in a clean environment that isn't my computer, it finds this kind of problem early.

The second is that the configuration file that says what the pipeline does also lives in the repository. In other words, the pipeline is itself under the version control of Chapter 8. When and why the pipeline changed is in the history too.

CI/CD has two parts, CI and CD. Let's look at each.

## CI: continuous integration

CI stands for continuous integration. It means merging the changes made by many people, and many agents, often, and checking automatically at every merge that nothing is wrong.

Chapter 8 said that work is done on a branch and merged into `main` once the tests pass. Then who checks that the tests passed? CI does. Every time a commit arrives on a branch, CI runs the tests from Chapter 7. It runs all the unit tests, integration tests, and structure tests, and reports the result as pass or fail. And the remote repository can be set so that a branch that hasn't passed CI can't be merged into `main`.

Go back to the example from Chapter 7. An agent builds an interest-learning module that edits the settings file directly and pushes it to a branch. CI runs all the tests and reports that the structure test failed. This branch can't be merged. Even if the engineer forgot to run the tests, code that breaks the rule doesn't get into `main`.

## CD: continuous deployment

CD deploys the code that passed CI automatically. When a new commit is merged into `main`, the pipeline puts that version on the server and runs it.

CD actually has two meanings. Continuous delivery prepares everything automatically up to the point where the code can be deployed at any time, and a person approves the final deployment. Continuous deployment deploys automatically all the way to the production environment with no human approval. The terms can be confusing; what matters is that you can decide how far to automate and where a person checks.

Chapter 9 said that deployment should be the only path that changes the production environment. Once CD is set up, that path is the pipeline. Whoever changed the code, person or agent, it goes through the same tests and is deployed the same way. And which version is running in production right now can be seen from the pipeline's records.

![The CI/CD pipeline. When code arrives on a branch, CI runs all the tests, and only changes that pass are merged. CD deploys the merged code to the production environment. If a test fails, the pipeline stops there and reports the failure.](../img/en/cicd-pipeline.png)

## CI/CD in agentic coding

An AI agent can write the pipeline's configuration file too. Just ask, "Make a pipeline that runs all the tests every time code is pushed." The engineer has to decide what to automate and how much.

In the past, CI/CD may have paid off only for teams of a certain size. But as agentic coding increases the amount of code produced and the complexity of systems, I think having good CI/CD has become important for individuals and small teams too. CI/CD has a really big effect on productivity and reliability, because it cuts the time spent on checking and deploying and prevents checks from being skipped. You don't need to make it perfect from the start. Starting with a single step that runs the tests every time code is pushed is enough.

Chapter 7 said you can write in a file such as `AGENTS.md` or `CLAUDE.md` that tests should always be written and run. But a rule written in a prompt is closer to a request that the LLM may not follow. Think of CI as the mechanism that enforces that request. Even if the agent skips running the tests, CI can't be skipped, because it runs automatically regardless of the agent. Even when the agent reports "All tests passed," you can trust the result of CI and not that report. So the more a rule has to hold, the better it is to put it in the pipeline and not in the prompt.

![Two ways of checking an agent's work. If you check only through the agent, the agent may give a wrong report. CI runs all the tests every time regardless of the agent's report, and reports the result.](../img/en/agent-report-vs-ci.png)

There is one thing to watch out for, though. Chapter 7 said that an agent sometimes changes or deletes tests to make them pass; the same goes for the pipeline. The pipeline's configuration file is also a file in the repository, so the agent can change it. Take the failing step out of the pipeline, and CI passes. So whenever a test file or the pipeline's configuration file has changed, be sure to check why.

Chapters 7 through 10 were about checking that the software was built as the engineer intended, and about delivering it to users safely. The next chapter is about how web and mobile applications, the typical form of the software we build and deploy, are put together.
