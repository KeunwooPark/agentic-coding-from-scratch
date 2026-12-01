# Chapter 11: Web/App Applications

People who are just starting out with agentic coding will probably, more often than not, be building a web or app application. Even if not, most software these days is a web or app application, so I think it is important to understand the basic structure of this kind of software. You have to know how it is structured and how it works to be able to talk with an AI agent. Otherwise you won't understand much of what the agent says.

This chapter looks at the basic concepts and structure of web and app applications.

## Client and server

A web application runs split across two places. One is the user's device, and the other is the server from Chapter 9. A program that runs on the user's device and asks the server for things is called a client. Web browsers and phone apps are clients. The client sends a request, and the server returns a response. This happens every time we press a button on a website.

Why split it this way? Because each user has their own device, but the data has to be reachable by everyone. For someone else to see a post I wrote, the post has to be somewhere everyone can reach, not on my phone. And my data should still be there even when I change phones.

## Frontend, backend, database

A web application is usually divided into three parts.

The frontend is the part that runs on the user's device. It draws the screen the user sees, takes the user's input, and sends requests to the server.

The backend is the part that runs on the server. It receives a request, checks that it follows the rules, does the processing needed, and returns a response. Rules such as who may do what live here.

The database is the part that keeps the data. It keeps the data from being lost when the server is turned off and on, and it lets you quickly find what you need among a lot of data.

The frontend and the backend exchange requests and responses through an API (application programming interface). An API is an agreement that sets out which requests the backend accepts and which responses it returns. This is exactly the interface from Chapter 2. With a well-defined API, you can change the screen without touching the backend, and the other way round.

Say we add a web screen to the news summary report system. The user can manage keywords and read past reports on the web. Showing the keyword list and an "Add" button is the frontend's job. When the user presses the button, the frontend sends a request through the API: "add this keyword." In the backend, the keyword manager from Chapter 3 receives the request, checks that the user approved it, and saves the keyword. The keywords are stored in the database, because once there are many users, a single file is hard to manage.

![The three parts of a web application. The frontend draws the screen on the user's device, the backend checks rules and does the processing on the server, and the database keeps the data. The frontend and the backend exchange requests and responses through the API.](../img/en/web-app-structure.png)

## Web and app

A web application and a phone app look different to the user, but their structure is similar. Both are clients, and both can send requests to the same backend through the same API. So it is common to have one backend and build both a web version and an app.

What differs is how they reach the user. On the web, the user gets the latest frontend from the server every time they visit. So after the deployment of Chapter 9, every user is on the new version right away. An app, on the other hand, is installed from an app store, and the user has to get the updates too. Releasing a new version means going through the app store's review, and users who haven't updated keep using the old version. So the backend of a service that has an app has to keep handling requests from old versions of the app for some time. The rollback from Chapter 9 is also much harder with an app, because what is already installed on users' phones can't be taken back.

## Where to deploy

Chapter 9 said that deployment is putting a particular version of the code onto a server and running it. A web application has three parts, so you need to know where each of the three runs. Commonly, the frontend's files are placed where users' browsers can download them, the backend runs on a server, and the database uses a service that manages databases for you.

The preface asked: "People say you can upload it to Vercel, but what is Vercel, and is that the only way?" We can now answer this. [Vercel](https://vercel.com/) is one of the cloud services that deploy and run a web application for you. Connect it to your remote repository, and it deploys automatically every time code is pushed. It does the CD of Chapter 10 for you. It is convenient, but it is not the only way. Many services do similar work, and you can also rent a server and deploy to it yourself. Whichever service you use, what matters is knowing where the frontend, the backend, and the database are each running. There are a great many deployment platforms for web and app services, and they vary widely, so this booklet can't cover them in detail. It is worth looking at what the major cloud providers offer (for example AWS, Google Cloud, and Microsoft Azure).

Deploying a web application also means that anyone on the internet can now send it requests. That includes attackers who are after our service's data. The next chapter is about security.
