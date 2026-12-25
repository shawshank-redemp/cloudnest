# CloudNest

Deploy a small app, type the emails of the people who can use it, and share the link.

> **Status:** planning. Nothing is deployable yet.

## The problem

AI tools make it easy to build a small app in an afternoon: an expense tracker for flatmates, or an attendance app for a college club. Putting it online is easy too.

The hard part comes next. If only five people should use the app, you have to build a login and connect a database yourself. That can take longer than building the app.

## What CloudNest does

1. You connect a GitHub repo.
2. CloudNest builds it and gives you a link.
3. You type the emails of the people who can open it.

The app is private by default, and it comes with its own database.

## Who it is for

Students, hackathon teams and small groups who share an app with about 5 to 20 people.

If your app is public or expects a lot of traffic, Vercel or Render is a better choice.

## Version 1

**Will do**

- Deploy Node.js apps from a public GitHub repo
- Private or public setting for each app
- Google sign-in for visitors, checked against a list of allowed emails
- A SQLite database for each app that survives restarts and redeploys
- Put unused apps to sleep, and wake them when someone opens the link

**Will not do**

- Languages other than Node.js
- Large or high-traffic apps
- Storing sensitive data, such as passwords or bank details
- Guaranteed uptime, because version 1 runs on one server
- Open sign-up, because only invited people can deploy

## How I will know it works

| Goal | Target |
| --- | --- |
| Time from repo to live link | Under 3 minutes |
| Time to wake a sleeping app | Under 2 seconds |
| Apps running at once on one server | 30 |
| Teams using it | 3 by version 1 |

These are targets, not results. Measured numbers will replace them.

## Why I am building this
I noticed that building a small application has become much easier with AI tools, but sharing it with a specific group of people is still unnecessarily complicated. You often end up setting up authentication, databases and hosting just to make a simple app usable by five or ten people.

I want to explore whether these pieces can be built into one platform, so developers can focus on building their applications instead of managing the infrastructure around them. CloudNest is my attempt to make that possible.