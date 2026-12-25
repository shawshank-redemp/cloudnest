# Architecture decisions

Each entry records the problem, the options, the choice and what it costs.

## 1. Run each app in a Docker container

**Problem:** many people's apps share one server, and they must not affect each other.

| Option | Good | Bad |
| --- | --- | --- |
| Run apps directly on the server | Simplest | No separation at all |
| Docker containers | Light and quick to start | All containers share the server's kernel |
| One virtual machine per app | Strongest separation | Uses much more memory, so fewer apps fit |

**Choice:** Docker containers.

**What it costs:** a serious kernel bug could let one app reach another. To lower the risk, only invited people can deploy, apps never run with admin rights, and each app has its own network.

Use gVisor -  an open-source container sandboxing runtime developed by Google that provides stronger isolation between applications and the host operating system.

## 2. Give each app its own SQLite file

**Problem:** every app needs a database that works without any setup.

| Option | Good | Bad |
| --- | --- | --- |
| One shared PostgreSQL server | Handles many writes at once | Always uses memory,because it is a running db server program and every app needs its own login |
| One PostgreSQL server per app | Well separated | Too much memory for small, idle apps |
| One SQLite file per app | No server, no password, no memory while asleep | One write at a time, and the file lives on one server and u need to move db file since data is stored seperately in that file |

**Choice:** one SQLite file per app.

**What it costs:** it does not suit apps with many writes at once, and moving an app to another server means moving its file too. Apps written for PostgreSQL must connect to an outside database.

**Change this when:** real apps on CloudNest are slowed down by writes.

## 3. Start with one server

**Problem:** the platform needs to run somewhere, with no hosting budget.

| Option | Good | Bad |
| --- | --- | --- |
| One server | Free and simple to understand | If it stops, everything stops |
| Several servers | Survives losing one | Needs scheduling, shared data and more money |

**Choice:** one server.

What it costs: if the server stops, every app stops until it is back. If its disk is lost, anything saved since the last backup is lost too.

Change this when: memory stays above 70% even after idle apps are asleep, or users need their apps to survive a server failure.