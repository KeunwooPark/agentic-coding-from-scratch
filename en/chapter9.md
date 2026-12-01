# Chapter 9: Deployment

Chapter 8 said that with version control you know which version of the software is the one that works. But that version is still only on my computer and in the repository. Deployment is the work of putting a particular version of the software somewhere users can actually use it, and running it there.

The preface said that many people struggle to go from a program for themselves to a product for everyone. I think much of that difficulty comes from deployment. Thanks to AI agents, building something that runs on my own computer has become really easy, but making it something other people can keep using still takes a lot of knowledge. This chapter explains the concepts you need when deploying, more than how to use any particular service.

## What is deployment?

Say you built the news summary report system on your laptop. It works fine on the laptop. But close the lid, and no report comes the next morning. For this system to run every morning, it needs a computer that is always on. A computer kept always on to run software like this is called a server. You can buy and manage a server yourself, but these days most people rent another company's servers. This is called the cloud.

Deployment is putting a particular version of the code in the repository onto a server and running it. The words "a particular version" matter here. In Chapter 8's terms, you are deciding which commit goes onto the server. That is how you know which version users are on right now, and how you can go back to an earlier version when a problem appears.

Deployment is hard because the server is different from my computer. It is really common for something that worked on my computer not to work on the server. A program that was already installed on my computer may be missing on the server, or the code may be using a file that exists only on my computer. The concept needed to deal with this difference is the environment.

## Environments

An environment is the place where software runs, together with the conditions there. Two environments are usually distinguished. The development environment is where software is built and changed. For most of us, it is our own computer. The production environment is where the software that real users use runs. Chapter 7 said problems should be solved before faulty code goes to the production environment; this is that production environment.

The reason for separating the two is simple. Code that is still being worked on must not affect real users. While you are fixing the news summary report system, test emails must not go out to real subscribers. So, as in Chapter 7, the development environment uses news pages saved in advance and a fake email sender, and the production environment uses real news sites and real email.

There is something to learn from this. The code running in the two environments should be the same; only the settings and the data should differ. Things like which email sender to use, whom to send to, and where to store data are not written into the code but set separately for each environment. Such values are often managed in a form called environment variables. The same goes for data. The development environment has test articles and fake subscribers; the production environment has real subscribers' data. If the code differed between environments, a feature that worked in development could fail in production, and the tests that passed in development could no longer be trusted.

![Two environments running the same code. The same version of the code runs in the development and production environments; what differs is settings such as where the news comes from and how email is sent.](../img/en/deploy-environments.png)

Secrets such as passwords and API keys are also set separately for each environment like this. Chapter 8 said that secrets must not be committed. Since they can't go in the code, they are put separately into the environment where it runs. Chapter 12 covers this in more detail.

At a somewhat larger scale, one more environment is sometimes placed between development and production. It is made as similar to production as possible, and it is where you check one last time before delivering to real users. It is usually called the staging environment.

## What to do after deploying

Deployment is not over once the code is on the server. After deploying, you have to check that the software works properly in the production environment, because even if every test passed, some problems appear only in production. The development environment uses a fake email sender, so whether real email goes out properly can be checked only in production.

Chapter 3 said that a module should be able to report its own state to the outside. It said this matters more the more complex the system is. On top of that, nobody is checking the production environment all the time. People can't keep watching a system that is in service. The record that software leaves of what happened as it ran is called a log. Only with proper logs, and something like the "status check" module from Chapter 3, can you know what problems appeared after deploying.

What should you do when a problem does appear? You could find the cause and fix it, but users keep hitting the problem in the meantime. So the usual first step is to deploy the previous version again. This is called a rollback. Chapter 8 said a commit is a point you can go back to; a rollback takes the production environment back to that point. First make it usable for users again, and then look for the cause at your own pace in the development environment.

There is one thing to watch out for, though. Code can be rolled back, but data can't. If the new version changed the format of the article status store, the data in the store stays in the changed format even after the code goes back to the previous version. Emails already sent can't be taken back either. So deploy changes that alter data with extra care, and keep separate backups of the data.

## Deployment in agentic coding

An AI agent can do the deploying for you too. You can even leave setting up the server or the cloud service to it. Then what does the engineer need to know about deployment? I think it is this: what is running in which environment, how the deployment and development environments are set up, and by what path code gets to the production environment.

The thing to watch most closely is the agent fixing the production environment directly. When a server has a problem, asking the agent to log in to the server and fix it looks like a quick solution. But a fix made that way isn't recorded in the repository. The code on the server and the code in the repository diverge, the fix hasn't gone through the tests, and the next deployment wipes it out. As with the exceptions in Chapter 3, a shortcut that skips the set path has appeared. Deployment should be the only path that changes the production environment.

![Two paths for changing the production environment. When the agent edits directly on the server, a change appears that isn't in the repository. When every change goes through a commit, the tests, and a deployment, you always know which version the production environment is.](../img/en/production-path.png)

It is also better for the engineer to decide when to deploy. Most of what an agent does in the development environment can be undone. But a deployment affects real users, and as we saw above, some of it can't be undone. So even if you let the agent work freely in the development environment, have anything that affects the production environment go through the engineer's confirmation.

Like commits, deployments are best made small and often. If a month of accumulated changes is deployed at once, it is hard to find which of them caused a problem. If you deploy one change, check it, and repeat, then even when a problem appears, the range in which to look for the cause is small.

But deploying often means repeating the same work every time: run the tests, check that they pass, put the code on the server, and check that it works. Work that people repeat by hand goes wrong sooner or later, and when you are busy it is tempting to skip the tests. The next chapter is about CI/CD, which automates this process.
