# Chapter 7: Testing

Chapter 6 talked about finding gaps between the engineer's intent and the code by reading documents and asking the agent questions. But with that approach the engineer has to keep checking. Testing is a way for the engineer to write intent down in code and have the software checked against that intent automatically.

Without tests, both the engineer and the AI agent make mistakes easily. The more complex a system gets, the more easily a change to one part affects the whole. And being an AI agent doesn't mean it can check the whole system every time it changes the code. With tests, when a code change causes a problem you can see it immediately, and you can solve it before the faulty code reaches real users, that is, before it goes to the production environment. The production environment comes up again in Chapter 9.

Traditionally, testing has focused on checking the behavior of software: seeing whether the expected output comes out for a given input. This still matters. But I think agentic coding needs one more thing. The structure of the system, which this booklet has kept talking about, has to be tested too. It isn't a familiar approach to me either, but it seems necessary when an agent writes the code for you. This chapter looks at tests that check behavior and tests that check structure, in that order.

## What is a test?

A test is a requirement the software must meet, such as "with this input, this result must come out," written down in code. Run a test, and it checks whether the software works as expected and tells you pass or fail.

I think the biggest strength of a test is that it is code. Chapter 5 said that LLMs are probabilistic and code is deterministic. You can write rules in a prompt, but those are closer to requests that the LLM may not follow. A rule written as a test, by contrast, is checked the same way every time, quickly and automatically.

Chapter 6 said that bugs in agentic coding are hard to find because they raise no error. With tests, a test fails where something was implemented differently from the engineer's intent, so such bugs turn back into visible errors.

## Behavior tests

A behavior test puts in an input and checks that the output is as expected. In software engineering, this is what "testing" has traditionally meant. Depending on what they cover, behavior tests fall broadly into unit tests and integration tests.

### Unit tests

A unit test checks a single module on its own. You put an input into one module and see whether that module's output is as expected. For the news summary report system, you could write tests like these.

| Module | Input | Expected result |
|---|---|---|
| Fetch link content | A news page saved in advance | The article's title and body are extracted |
| Report formatter | Three summaries | A report with the three items in order |
| Keyword manager | A request to add a keyword the user hasn't approved | The keyword list doesn't change |
| Article status | An article whose email failed to send | The status is saved as "summarized," not "sent" |

When the interfaces from Chapter 2 are well defined, unit tests are easy to write, because what the module takes in and what it puts out is settled. Conversely, if a module is hard to test, it is worth suspecting that its interface is vague.

A unit test runs just one module, so it is fast, and when it fails you know at once which module has the problem. But each module working well doesn't mean the whole system works well. Problems can appear when the modules are connected. Checking for those is the job of integration tests.

### Integration tests

An integration test connects several modules and checks them together. Among these, a test that runs the system from start to finish the way it is really used is called an E2E (end-to-end) test. For the news summary report system, you could write tests like these.

| Modules connected | Input | Expected result |
|---|---|---|
| Fetching and summarizing | A news page saved in advance | A summary of that article is produced |
| The whole system | Three news pages saved in advance | One report email with the three summaries is delivered |
| The whole system | A run on the day after an email failed to send | The article that wasn't sent the day before is in the report again |

If an integration test used real news sites and real email, the results would change every time, and an email would go out with every test. So you normally use news pages saved in advance and a fake email sender.

Integration tests find the problems that arise between modules. They are also the tests closest to what users actually experience. In return, they are slower than unit tests, and when one fails it is hard to tell right away which module is the cause. So you normally write many unit tests, and only a few integration tests for the important flows.

Unit tests and integration tests still matter, and you must have them. But in the end both check only whether the output is right for the input. An integration test, too, only connects the modules and runs them; it can't check how the modules are supposed to be connected to each other.

## Structure tests

Chapter 3 showed six patterns that make systems complicated. What is interesting is that in all of those patterns the features work fine. Keywords still get added when the reply handler saves them directly, and reports still get made when the report formatter and article search depend on each other. In other words, the behavior tests all pass, so behavior tests alone can't find problems of structure. Then how can structure be checked?

A structure test checks rules about which module may use which module. For the news summary report system, what we fixed in Chapter 3 can be written down as rules as it stands.

| Rule | Pattern from Chapter 3 | Problem it catches |
|---|---|---|
| Only the keyword manager may read and write the settings file | Duplication, exceptions | The reply handler saving keywords directly; the interest-learning module editing the settings file directly |
| The report formatter and article search may not use each other; both may use the summary archive | Dependency | The two modules coming to depend on each other again |
| No modules may form a dependency that goes round in a circle | Dependency | Any newly tangled dependency |
| Only the article status module may read and write the article status store | Mismatch | A module keeping its own separate list of "processed articles" |

Let's go through the exception from Chapter 3 again, this time with tests in place. You ask the AI agent to add an interest-learning module. The agent builds it to edit the settings file directly. The unit tests and the integration tests all pass, because keywords get added and the report arrives. But the structure test fails, because the interest-learning module broke the rule that only the keyword manager may write to the settings file. The agent sees the failed test and changes the interest-learning module to go through the keyword manager. This way, a stable system structure can be kept even though the engineer doesn't look at the code.

![Two test results for the same change. With behavior tests only, every test passes even though the interest-learning module edits the settings file directly. With a structure test, the path that breaks the rule shows up as a failure.](../img/en/structure-test.png)

What would have happened without the structure test? You would learn of the problem only weeks later, once news for keywords you never approved started showing up. This is the bug from Chapter 6, the kind that creeps in without your knowing.

Testing structure may sound unfamiliar. I'm not used to tests like this either, and I am still studying and thinking about them. For now, structure tests don't seem to be as widely used as behavior tests. In fact, when engineers wrote the code themselves, structure tests were less urgent. It was hard for a system's structure to change abruptly, and when it did change, several engineers were bound to know. But an agent can change structure quickly, and the engineer can easily miss the change. So I think that as agentic coding spreads, structure tests will be talked about more among engineers.

Structure tests are not entirely new. In software engineering they are called architecture tests or architectural fitness functions. The term fitness function comes from *Building Evolutionary Architectures* (Neal Ford, Rebecca Parsons and Patrick Kua, O'Reilly, 2017). Tools that check dependency rules between modules include [ArchUnit](https://www.archunit.org/), [import-linter](https://github.com/seddonym/import-linter), and [dependency-cruiser](https://github.com/sverweij/dependency-cruiser).

## Limits of structure tests

Of course, structure tests don't check everything. A structure test only checks who uses whom; it can't judge whether the design is good. The ambiguity from Chapter 3 is the typical case. Whether a module's role is ambiguous is something a person has to judge in the end, so there is no way around checking it by reading documents, as in Chapter 6.

Also, to test structure, the code has to be split into modules. If everything is in one file, there is no structure to check.

And most important of all, someone has to set the rules. Deciding which module may use which module is the design work from Chapters 2 and 3, and I think it is still the engineer's job.

## Testing in agentic coding

So does the engineer have to write these tests by hand? No. Once the engineer sets the rules, the agent writes and runs the tests. The engineer's job is to decide what has to be checked. Tell the agent a module's inputs and outputs for a unit test, the important flows that must hold for an integration test, and the rules between modules for a structure test, and have it write the tests.

Telling it to write tests every time can be a nuisance. In that case you can say, in a file the agent always reads such as `AGENTS.md` or `CLAUDE.md`, that whenever feature code changes it should always write and run tests. This mainly helps with unit tests, though. Integration tests don't have to change every time the code changes, so the engineer needs to check on them and add them deliberately. The engineer is the one who knows best which flows matter.

Tests often fail while an agent is changing code, and that is part of how the agent develops a system reliably. The agent runs the tests, and when one fails, it finds the cause and fixes it by itself. In other words, once the engineer's intent is in the tests, it becomes hard for the agent to stray from the intent the tests hold. Chapter 4 said the engineer's attention is a bottleneck; with tests, code checks part of what the engineer would otherwise have to check.

There is one thing to watch out for, though. To make a test pass, an agent sometimes changes or deletes the test instead of fixing the code. A test is the engineer's intent written down, so if a test changed, the engineer's intent should have changed. So when an agent has modified a test, be sure to check why. Of course there are times when a test has to change because the requirements changed. What matters is checking that the change agrees with the engineer's intent.

You don't need to make the tests perfect from the start, and you couldn't anyway. When you find a new bug by the methods in Chapter 6, don't stop at fixing it; add a test that catches the same bug. Then at least you won't meet the same problem twice.

When a test fails, you need to know what changed to make it fail, and if necessary be able to go back to how things were before the change. Apart from failing tests, there can also be situations where the system has a problem and you need to go back to an earlier version quickly. The next chapter is about version control, which makes this possible.
