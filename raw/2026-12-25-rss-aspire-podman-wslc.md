---
source: "https://devblogs.microsoft.com/aspire/aspire-containers-without-docker/"
title: "Containers without Docker Desktop: Podman, WSLc, and Aspire"
author: "James Newton-King"
date_published: "2026-12-17"
date_clipped: "2026-12-25"
category: ".NET Ecosystem"
source_type: "rss"
additional_categories: ["DevOps & CI/CD"]
---

# Containers without Docker Desktop: Podman, WSLc, and Aspire

For a lot of developers, “containers” and “Docker” mean the same thing. Need
to run Postgres locally? Install Docker Desktop.

But containers aren’t a Docker-only technology. Images and runtimes follow
open standards from the [Open Container Initiative](https://opencontainers.org/)
(OCI), and there are good alternatives to Docker Desktop: **Podman** on
Windows, macOS, and Linux, and **WSL containers (WSLc)**, built into Windows.

In this post, I’ll compare their pros and cons. Then I’ll show how Aspire
supports all three, so your team can pick the runtime that suits them while
sharing the same app, dashboard, and tools.

## Why look beyond Docker Desktop?

Docker Desktop is the most popular way to run containers on a developer
machine. It’s polished and easy to use. So why switch?

- **Licensing.** Docker Desktop is free for small businesses (fewer than 250
  employees *and* less than $10 million in annual revenue), personal use,
  education, and non-commercial open source projects. Professional use in
  larger organizations and government entities requires a paid Pro, Team, or
  Business subscription for each user. See Docker’s
  [license agreement](https://docs.docker.com/subscription-billing/desktop-license/)
  and [pricing](https://www.docker.com/pricing/) for the details.
- **Procurement.** A per-user subscription means budgets, seat management, and
  sign-in policies. In some companies, getting a license approved takes longer
  than building the app.
- **Locked-down machines.** Some IT departments don’t allow third-party
  software that runs a privileged background service. If you can’t install
  it, you can’t use it.
- **Overhead.** Docker Desktop runs a daemon in a VM, plus a desktop app.
  That’s a lot of moving parts if you only want to start a Postgres container.

If licensing or IT policy is getting in the way, you have options.

## Popular alternatives: Podman and WSLc

There are many alternatives to Docker Desktop, including Rancher Desktop,
OrbStack, and Colima. You can also run the free Docker Engine without Docker
Desktop, for example in a WSL distribution on Windows or a Linux VM on macOS,
though it takes more work to set up.

This post focuses on two of the most popular alternatives, Podman and WSLc,
which Aspire supports alongside Docker.

### Podman

[Podman](https://podman.io/) is an open source (Apache 2.0) container engine
led by Red Hat. It runs on Windows, macOS, and Linux. Podman is daemonless,
so there’s no always-on background service, and it can run containers
without root privileges.

On Windows and macOS, Podman runs containers inside a Linux VM called a
Podman machine. [Podman Desktop](https://podman-desktop.io/) is an optional
GUI for managing it.

### WSL containers (WSLc)

WSL containers, or WSLc, is Microsoft’s container runtime built into the
Windows Subsystem for Linux. It
[became generally available](https://blogs.windows.com/windowsdeveloper/2026/09/29/wsl-containers-now-generally-available/)
in September 2026. If you have WSL, you’re one `wsl --update` away from
having it.

The big advantage of WSLc is that there’s no third-party software to install,
license, or get approved. It ships with WSL on Windows and comes with
[enterprise controls](https://learn.microsoft.com/windows/wsl/enterprise).

## Docker Desktop vs. Podman vs. WSLc

|  | Docker Desktop | Podman | WSLc |
| --- | --- | --- | --- |
| Platforms | Windows, macOS, Linux | Windows, macOS, Linux | Windows |
| Cost | Paid subscription for larger organizations | Free, open source | Free, included with WSL |
| Third-party software | Yes | Yes | No |
| Docker-compatible API | Yes | Yes, optional | No, CLI only |
| Docker Compose | Yes | Yes, with `podman compose` | Not yet |
| GUI for container state and logs | Docker Desktop | Podman Desktop, a separate install | None built in; community [TUI](https://github.com/craigloewen-msft/lazywslc) and [desktop](https://github.com/mhackermsft/wslcontainerdesktop) apps |
| Aspire support | Yes | Yes | Yes |

## Aspire works with all three

[Aspire](https://aspire.dev) lets you describe your app’s services, databases,
and containers in code, then run everything locally with one command. It uses
the container runtime you already have, whether that’s Docker Desktop, Podman,
or WSLc, and switching between them is one setting.

![An AppHost runs the same containers on Docker Desktop, Podman, or WSLc, and the Aspire dashboard shows them the same way.](https://devblogs.microsoft.com/aspire/wp-content/uploads/sites/90/2026/12/aspire-containers-without-docker-overview.webp)

Here’s an AppHost with PostgreSQL and Redis:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres");
var db = postgres.AddDatabase("db");
var cache = builder.AddRedis("cache");

builder.Build().Run();
```

That code is the same on Docker Desktop, Podman, and WSLc. Aspire takes care
of the differences between runtimes for you. For example, containers reach
the host machine using `host.docker.internal` on Docker,
`host.containers.internal` on Podman, and `host.wslc.internal` on WSLc. Aspire
uses the right one automatically.

That means developers on your team can each use the runtime that suits them.
For example, Windows developers might use WSLc while Mac developers use
Podman, all running the same AppHost.

### How Aspire picks a runtime

By default, Aspire auto-detects a container runtime. It checks for Docker,
then Podman, then WSLc, and uses the first one that’s installed and running.
If Podman or WSLc is the only runtime on your machine, there’s nothing to
configure.

To choose a runtime explicitly, set the `ASPIRE_CONTAINER_RUNTIME`
environment variable to `docker`, `podman`, or `wslc`.

To standardize on one runtime across your team, for example when everyone is
moving from Docker to Podman, add `ASPIRE_CONTAINER_RUNTIME` to a launch
profile in `aspire.config.json`. Because the file is checked into source
control, everyone who runs the app gets the same runtime:

```json
{
  "profiles": {
    "https": {
      "applicationUrl": "https://localhost:17039",
      "environmentVariables": {
        "ASPIRE_CONTAINER_RUNTIME": "podman"
      }
    }
  }
}
```

## Set up Podman or WSLc

The [Aspire prerequisites](https://aspire.dev/get-started/prerequisites/#install-an-oci-compliant-container-runtime)
cover setup for each runtime. In short:

- **Podman:** [Install Podman](https://podman.io/docs/installation) 5.0 or
  later. On Windows and macOS, also run `podman machine init` and
  `podman machine start`.
- **WSLc:** Run `wsl --update` and check that `wslc version` reports 3.0.4.0
  or later. Run Aspire from Windows, not from inside a WSL distribution.

Then set `ASPIRE_CONTAINER_RUNTIME` if needed and run `aspire doctor` to
check that Aspire picked the right runtime. For example, in PowerShell:

```powershell
$env:ASPIRE_CONTAINER_RUNTIME = "wslc"
aspire doctor
aspire run
```

## Aspire fills the tooling gap

Docker Desktop has stayed popular partly because of its GUI, which shows
running containers and their logs. Without it, where do you look?

When you use Aspire, the answer is the Aspire dashboard. It shows every
container in your app, whichever runtime started it:

- Resource state and health
- Endpoints, environment variables, and the container image
- Console logs for each container
- Structured logs, traces, and metrics from your app
- Commands to start, stop, and restart resources

![The Aspire dashboard showing a PostgreSQL container's state, health, image, endpoints, and console logs.](https://devblogs.microsoft.com/aspire/wp-content/uploads/sites/90/2026/12/aspire-dashboard-postgres-resource.webp)

Prefer the terminal? The Aspire CLI gives you the same information:

```bash
# List resources with their state, health, and URLs
aspire describe

# Stream a container's console logs
aspire logs postgres --follow

# Restart a container
aspire resource cache restart
```

These commands are also great for coding agents. An agent can check whether
your app is healthy and read its logs without knowing anything about the
container runtime underneath.

You might still reach for `wslc` or `podman` occasionally, for example to
clean up old images. But for day-to-day development, Aspire gives you what
you’d otherwise need Docker Desktop for.

## More reasons to use Aspire with containers

Aspire does more than start containers. A few lines in your AppHost make
them nicer to work with, on any runtime:

```csharp
var postgres = builder.AddPostgres("postgres")
    .WithLifetime(ContainerLifetime.Persistent)
    .WithDataVolume()
    .WithPgAdmin();
```

- **Persistent containers.** `WithLifetime(ContainerLifetime.Persistent)`
  keeps a container running between app restarts, so you don’t wait for your
  database to start every time.
- **Data that survives.** `WithDataVolume()` stores a database’s data in a
  volume, so it’s still there next run.
- **Admin tools in one line.** `WithPgAdmin()` and `WithRedisInsight()` add a
  database admin UI as another container in your app.
- **Startup order.** `WaitFor()` holds a service until the containers it
  depends on are healthy.
- **Isolated runs.** [`aspire run --isolated`](https://devblogs.microsoft.com/aspire/aspire-isolated-mode-parallel-development/)
  lets you run several copies of an app in parallel, each with its own ports.
  This is especially useful with parallel AI agents and git worktrees.

Features that would otherwise need custom scripts and pages of brittle YAML
take just a few lines in your AppHost.

## Pick your runtime

You don’t need Docker Desktop to build container apps with Aspire. Pick the
runtime that fits your platform, your license, and your IT policy:

- **WSLc** if you’re on Windows and want a container runtime with no
  third-party software.
- **Podman** if you want a free, open source runtime that works on every
  platform.
- **Docker Desktop** if you already have it and you’re happy with it.

Aspire takes care of the rest.

[Set up a container runtime](https://aspire.dev/get-started/prerequisites/)
