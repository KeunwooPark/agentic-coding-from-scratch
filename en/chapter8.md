# Chapter 8: Version Control

Chapter 7 ended by saying that when a test fails, you need to know what changed to make it fail, and if necessary be able to go back to how things were before the change. Version control is a way of recording the history of changes to the code so that at any time you can look at a past state or go back to it.

Version control is a very old tool in software engineering, and every engineer uses it. But I think version control matters more in agentic coding than it used to, because an AI agent changes code much faster than a person does, and changes much more of it at once. This chapter explains the concepts of version control more than the commands of a version control tool. The agent runs the commands for you, but the engineer has to judge what to record and what to undo.

## What is version control?

When you work on documents, you sometimes end up with files like `report_final.docx`, `report_final_revised.docx`, and `report_really_final.docx`. This, too, is a kind of version control. But done this way, it is hard to tell which file is the latest, what changed between two files, and why it was changed.

Managing software is much more complex than managing one document. Adding a single feature often changes dozens of files together, and because those files work in mesh with each other, you can't roll back just one of them. So software engineering uses a tool called a version control system. A version control system records and manages the change history of the whole project automatically. The most widely used one today is [Git](https://git-scm.com/). A project folder managed by Git is called a repository. A repository holds not only the current code but also the entire history of changes up to now.

## Commits

The most basic concept in version control is the commit. A commit is a record of the state of the whole project at a particular moment. You can think of it as something like a save point in a game. Along with the code at that moment, a commit records who changed it, when, and why. The text that records the "why" is called the commit message.

Commits pile up into a history. That lets you do three things: see what changed between two commits, learn why it changed from the commit messages, and go back to the state of any commit you choose. The display of what changed between two commits is called a diff.

Take the news summary report system as an example. Its history holds commits such as "Add keyword manager module," "Add summary archive module," and "Add interest-learning module," one after another. One day, news for keywords nobody approved starts showing up in the report. It is the very problem we saw in Chapters 3 and 7. Without version control, you would have to search through all the code from scratch to find where the problem is. With a history, you can start from the commits near the point where the problem began. The diff of the "Add interest-learning module" commit shows that this commit added code that edits the settings file directly. And if the problem has to be dealt with right away, you can go back to the state before this commit and take your time fixing the cause.

![A history made of commits. Each commit records what changed and why, so you can find the commit where a problem began and go back to the state before it.](../img/en/commit-history.png)

There is something to learn from this. The smaller a commit, the better. If the addition of three modules were all in one commit, it would be hard to find which of them caused the problem, and to undo it you would have to undo all three. Chapter 3 said to give one job to one module; commits are similar. One commit should hold one change.

## Branches

With commits alone you can already go back. But while you are building a new feature, the code may sit unfinished for days. Meanwhile the news summary report still has to arrive every morning. Isn't there a way to leave the working code alone and do the new work separately?

What makes this possible is the branch. A branch is a line of work that splits off from the original code. There is usually a default branch called `main`, and only code that works is kept on it. New features are worked on in a separate branch split off from `main`. When the work is done and the tests pass, the branch is joined back into `main`; this is called a merge. If, on the other hand, you don't like the result or can't get the tests to pass, you simply throw the branch away. `main` is not affected at all.

![Working on a branch and merging. The main branch is left as it is while work happens on a separate branch. A branch whose tests pass is merged into main; one whose tests don't is thrown away.](../img/en/branch-merge.png)

If two branches changed the same part in different ways, a conflict arises when they are merged. You then have to decide which side's change to keep. What is interesting is that, as Chapter 2 said, the better the modules are separated, the fewer conflicts there are, because different pieces of work end up changing different modules.

## Remote repositories

If the repository exists only on my computer, the code and its history are all lost when the computer breaks. So the repository is usually also kept in a remote repository on the internet. The most widely used service is [GitHub](https://github.com/). Sending the commits on my computer to the remote repository is called a push, and bringing the commits in the remote repository to my computer is called a pull.

A remote repository is more than a backup. It becomes the place where several people, and several agents, work together on the same code. In a remote repository you can show the diff and ask for a review before merging a branch; this is called a pull request. And deployment and CI/CD, covered in Chapters 9 and 10, also start from the remote repository.

![Sharing through a remote repository. The repository on my computer and the repositories of other people or agents all exchange commits with the remote repository. Review before merging, deployment, and CI/CD also happen at the remote repository.](../img/en/remote-repo.png)

## Version control in agentic coding

Git has a great many commands, and people new to it often struggle with them. But in agentic coding you don't need to memorize commands. Say "Commit the changes so far" or "Work on a new branch," and the agent runs the right ones. What the engineer has to judge is when to commit, which branch to merge, and where to go back to. That is why understanding the concepts matters more than the commands.

I think that in agentic coding a commit is the unit in which you check what the agent did. Chapter 4 said that the code is the standard for comparing mental models, and a diff shows how that code changed this time. Even if you don't read the code, you can see which files changed, and you can ask the agent, "Explain what changed in this change and why." If you asked only for a change to the report's format and a file related to keywords changed along with it, that is worth a second look.

Commits are best made through the agent, and often. An agent changes a lot of code in a short time, so if you keep going without committing, you are left with no point to go back to. What I recommend is committing each time one change is finished and the tests pass. Then the next time a test fails, the cause is somewhere in what changed since the last commit. If the tests of Chapter 7 tell you that there is a problem, version control narrows down where you have to look for it. These days agents sometimes ask first whether to commit, but in my experience the unit they choose is not always right. Whether one change is finished is for the engineer to judge, and it matters that the commit happens at that point.

I said above that smaller commits are better. Thinking about the size of a commit this way makes it easy to see why having an agent write a huge amount of code at once is a bad idea. When one commit gets too big, finding the cause of a problem becomes very hard.

The agent writes the commit messages too. Have them say not only what was changed but also why. What changed can be seen from the diff, but why it changed is lost unless it is written down. A history built up this way also does the job of the documents from Chapter 6. As in Chapter 7, you can also put rules about commits in a file such as `AGENTS.md` or `CLAUDE.md`.

There are things to watch out for, though. Version control protects only what has been committed. Git has commands that wipe out uncommitted changes or rewrite the existing history, and an agent trying to solve a problem sometimes runs them. So when an agent is about to discard changes or alter history, be sure to check what will be lost. Committing often and pushing to the remote repository is the easiest safeguard.

And secrets such as passwords and API keys must never be committed. Once something is committed it stays in the history, and after it has reached the remote repository it is hard to remove completely. Chapter 12 comes back to this.

With version control, you know which version of the software is the one that works. Then how do you get that version to real users? The next chapter is about deployment.
