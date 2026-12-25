# Architecture

This is the version 1 design. Everything runs on one server.

## The parts

```mermaid
flowchart TD
    owner([App owner])
    visitor([Visitor])
    caddy[Caddy: HTTPS]
    api[Dashboard and API]
    gateway[Gateway]
    db[(Platform database)]
    builder[Builder]
    runner[Runner]
    apps[App containers]
    files[(One SQLite file per app)]

    owner --> caddy
    visitor --> caddy
    caddy -->|cloudnest site| api
    caddy -->|app links| gateway
    api --> db
    gateway -->|check access| db
    builder -->|take next job| db
    builder -->|image ready| runner
    gateway -->|wake app| runner
    gateway -->|allowed requests| apps
    runner -->|start and stop| apps
    apps --> files
```

| Part | Its one job |
| --- | --- |
| Caddy | Receive all traffic and handle HTTPS |
| Dashboard and API | Let owners deploy apps and manage emails |
| Gateway | Decide who gets in, and send them to the right app |
| Platform database | Store users, apps, allowed emails, deployments and sessions |
| Builder | Turn a GitHub repo into a Docker image |
| Runner | Start and stop containers. Nothing else can control Docker |

## Flow 1: an owner deploys an app

```mermaid
sequenceDiagram
    actor Owner
    participant API
    participant DB as Platform database
    participant Builder
    participant Runner

    Owner->>API: Deploy this repo
    API->>DB: Save deployment as queued
    API-->>Owner: Accepted
    Builder->>DB: Take the oldest queued job
    Builder->>Builder: Download code and build image
    Builder->>Runner: Start this image
    Runner->>Runner: Start container and check it responds
    alt App responds
        Runner->>DB: Mark as live
    else App fails
        Runner->>DB: Mark as failed and save the log
    end
```

The API answers before the build starts, because a build can take minutes. The owner sees the progress on the dashboard.

## Flow 2: a visitor opens a link

```mermaid
flowchart TD
    start([Visitor opens app link]) --> public{Is the app public?}
    public -->|Yes| asleep{Is the app asleep?}
    public -->|No| signed{Is the visitor signed in?}
    signed -->|No| google[Sign in with Google]
    google --> allowed{Is the email on the list?}
    signed -->|Yes| allowed
    allowed -->|No| denied([You do not have access])
    allowed -->|Yes| asleep
    asleep -->|Yes| wake[Runner wakes the app]
    wake --> open([App opens])
    asleep -->|No| open
```

Access is checked before waking the app, so strangers cannot use up the server's memory by opening private links.

