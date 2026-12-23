---
source: "https://www.docker.com/blog/how-to-sandbox-claude-code/"
title: "How to Sandbox Claude Code: Run It Unattended, Safely"
author: "Srini Sekaran"
date_published: "2026-12-21"
date_clipped: "2026-12-23"
category: "Security & Ethical Hacking"
source_type: "rss"
additional_categories: ["Developer Tooling & AI Coding", "AI / LLM Research & Tooling"]
---

# How to Sandbox Claude Code: Run It Unattended, Safely

You get the most from Claude Code when you’re able to just hand it a task and walk away. To do that safely, you need a sandbox for Claude Code that contains the whole session: every shell command, file write, and call. A microVM does that. With its own kernel, there’s deeper isolation between the agent session and your laptop. [Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) gives you one optimized for agent isolation in a couple of commands.

Claude Code works by acting on your machine. It reads and edits files, runs shell commands, installs packages, and calls tools. But often, before it does anything risky, it stops and asks you to approve.

Those permission prompts keep you in control but they also keep you tethered at your desk. A refactor or a dependency upgrade can take dozens of steps, and each prompt pauses the work until you answer. That’s why Claude Code has a flag that turns the prompts off: `--dangerously-skip-permissions.` With it, Claude Code can work through a task while you do something else.

The flag doesn’t remove the risk but moves it. With no prompts, nothing checks an action before it runs, so the environment around Claude Code has to contain whatever happens. [Anthropic’s own docs](https://code.claude.com/docs/en/sandbox-environments) recommend exactly that: run those sessions inside a container, a VM, or a sandbox.

We’ll cover what a Claude Code sandbox has to contain, how the common options compare, and how to set one up in a few minutes.

**KEY TAKEAWAYS**

- Claude Code asks before it acts. Turning those prompts off lets it work on its own, but then the sandbox is the only thing protecting your machine.
- A Claude Code sandbox has to cover the whole session: shell commands, file edits, MCP servers, and hooks.
- [Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) runs Claude Code in a microVM with its own kernel. It’s free to run locally, and setup takes four commands.

## **What a Claude Code sandbox has to cover**

A Claude Code sandbox has to cover everything Claude Code does in a session. Claude Code acts on your machine in four ways:

- It runs shell commands, like `npm install` or `git push`.
- It reads and writes files with its own file tools.
- It starts MCP servers, which connect it to tools like GitHub or a database.
- It runs hooks, which are scripts you set to run at certain points in a session.

A sandbox protects you only from the actions it covers. If any one of the four runs outside the sandbox, it runs on your machine, with your files and your credentials.

## **Why should you sandbox Claude Code?**

Most Claude Code sessions go fine. The boundary, the line between what Claude Code can reach and what it can’t, is for the sessions that don’t. A session can go wrong in two ways.

The first is a mistake. Claude Code runs `rm -rf` one directory too high, or prints your `.env` file into a log while it debugs something else.

The second is a bad instruction. Claude Code reads issues, docs, web pages, and other people’s code, and any of them can contain text written to steer an agent. This is called prompt injection. In one [published attack](https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/), a malicious issue in a public GitHub repo led an agent to leak private repo data through a pull request it opened itself.

In both cases, the boundary decides how far the damage goes. If Claude Code can only reach what’s inside the sandbox, a bad command breaks a disposable environment, not your laptop. A key that was never inside the sandbox can’t leak from it.

## **Claude Code sandbox options compared**

Here are the common ways to run Claude Code, and how much of a session each one covers.

| Approach | What’s inside the boundary | Safe without prompts? |
| --- | --- | --- |
| Permission prompts | Nothing. You approve each action. | No |
| Auto mode | Nothing. A classifier approves actions instead of you. | No. Fewer prompts, but no isolation |
| Built-in Bash sandbox (/sandbox) | Shell commands only | No. File edits, MCP servers, and hooks run on your machine |
| Container | The whole sessions, on your machine’s kernel | No. It shares your machine’s kernel. |
| microVM | The whole session, on its own kernel | Yes |

Claude Code’s built-in Bash sandbox is a good default when you’re watching the session, and Anthropic recommends it for that. But it only covers shell commands. Once the prompts are off, file edits, MCP servers, and hooks still run on your machine.

A container covers the whole session, but it shares your machine’s kernel. If something breaks out of the container, it lands on your machine. A microVM runs its own kernel, so the hardware separates the session from your machine. For a session with no prompts, that’s the boundary you want. It’s the reason we [built Docker Sandboxes on microVMs](https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes/).

## **Run Claude Code in Docker Sandboxes**

Docker Sandboxes runs each Claude Code session in its own microVM, with its own kernel. It’s free to run locally, and it works without Docker Desktop. Anthropic’s sandbox guide lists it among the VM-based options. Here’s what that means for you:

**Every action stays inside.** Shell commands, file edits, MCP servers, and hooks all run in the microVM. Nothing in the session runs on your machine.

**Your machine is out of reach.** Your `~/.ssh` keys, your `~/.aws` credentials, and your other repos aren’t in the microVM, so Claude Code can’t read them. The only part of your machine it can see is the project folder you share, so commit your work before you start.

**A full Docker setup inside.** Claude Code can `docker build` and `docker compose up` the services your tests need, like a database, inside the microVM. It gets its own Docker daemon, so it never touches yours.

**Keys it never holds.** Store your Anthropic key with `sbx secret set anthropic`. The sandbox adds the key to Claude Code’s requests from outside the microVM, so Claude Code uses the key without ever seeing it. A prompt injection can’t steal a key that isn’t there.

**No prompts, by default.** Docker Sandboxes starts Claude Code from a kit: a pre-built sandbox with Claude Code installed. The kit runs `claude --dangerously-skip-permissions` for you, because the sandbox is what makes skipping the prompts safe.

## **How to sandbox Claude Code in four steps**

Before you start, you need a Docker account and either an Anthropic API key or a Claude subscription. You don’t need Docker Desktop. The commands below are for macOS and Windows. Linux is supported with KVM enabled; the install docs list the requirements for each platform.

**1. Install the CLI.**

```
# macOS
$ brew install docker/tap/sbx

# Windows
$ winget install Docker.sbx
```

**2. Sign in to Docker.**

```
$ sbx login
```

**3. Give Claude Code a key.** Use an Anthropic API key, or skip this step and run `/login` inside Claude Code to use your Claude subscription.

```
$ sbx secret set anthropic
```

**4. Point it at your project.**

```
$ sbx run claude ~/my-project
```

This starts a microVM from the Claude Code kit, shares your project folder with it, and opens a Claude Code session that won’t stop to ask for permission. Because the kit is pre-built, Claude Code spends its first turns on your task, not on installing itself.

To give Claude Code a task right away, add the task after `--:`

```
$ sbx run --name login-fix claude -- "Add error handling to the login function"
```

The [Claude Code sandbox docs](https://docs.docker.com/ai/sandboxes/agents/claude-code/) cover local models, remote control, and custom base images.

## **Settings worth knowing**

Three Docker Sandboxes settings change how a Claude Code session behaves: where the code lives, which model runs, and what the network allows.

**Choose where the code lives.** By default, Claude Code edits your project folder directly, and you see each change in your working tree as it happens. To keep your working copy untouched, use clone mode (`--clone)`. Claude Code then works on its own copy of the repo inside the microVM.

**Use a local model.** Use `--model` and `--provider` to point Claude Code at a model running on your own machine. This works in local sandboxes only.

**Limit the network.** Network policy can allow or block requests by HTTP method and path. For example, you can let Claude Code download packages but block requests that send data out.

## **Run several sessions, or hand off to the cloud**

Once one Claude Code session is safe, you can run several. Claude Code’s agents view runs background sessions side by side, and in a clone-mode sandbox they all run inside the same boundary:

```
$ sbx run --clone claude . -- --dangerously-skip-permissions agents
```

Ask Claude Code to give each task its own Git worktree. Separate branches aren’t enough when the sessions share one working directory, because they still edit the same files.

Some tasks take longer than your laptop can stay open. For those, run the same kit in the cloud. It’s the same microVM and the same CLI, billed by the second:

```
$ sbx --cloud run claude
```

If Claude Code is the only agent you use, its own cloud sessions are a good option too. Docker Sandboxes is for when you want one boundary around every agent you run, on your laptop and in the cloud.

## **Where to go next**

If you use other agents, the same sbx run command works with kits for Codex, Copilot, OpenCode, and more. Tasks that run for hours [belong in the cloud](https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/), and you can move a sandbox there with one command. For a limited time, new Cloud Sandboxes accounts get [$250 in credit](https://www.docker.com/c/sbx-promo/).

Prompts were never the security model. The boundary is. [Set one up](https://www.docker.com/products/docker-sandboxes/) and let Claude Code run.

## Frequently asked questions

### What should I use to sandbox Claude Code so it can’t touch my host machine?

Run the whole Claude Code session inside a microVM. Docker Sandboxes gives each session its own microVM and kernel, so shell commands, file edits, Model Context Protocol (MCP) servers, and hooks all stay inside. Your ~/.ssh keys, ~/.aws credentials, and other repos aren’t in the microVM. Claude Code sees only the project folder you share.

### Is Claude Code’s built-in sandbox mode enough, or is a dedicated agent sandbox safer?

Claude Code’s built-in Bash sandbox (/sandbox) is a good default when you’re watching a session, and Anthropic recommends it for that. It covers shell commands only, so file edits, MCP servers, and hooks still run on your machine. For sessions you run unattended, a microVM contains the whole session, including those three.

### Which sandbox works with Cursor, Copilot, and Claude Code without switching tools?

Docker Sandboxes runs each agent from a kit, a pre-built sandbox with the agent installed, and the same sbx run command starts every one. It works with Claude Code, Copilot, Cursor, Codex, and OpenCode, so each agent you use runs inside the same microVM boundary, on your laptop and in the cloud.

### Do I need Docker Desktop to sandbox Claude Code?

No. Docker Sandboxes works without Docker Desktop and is free to use locally. You need a Docker account and either an Anthropic API key or a Claude subscription. Install the sbx CLI with brew on macOS or winget on Windows. Linux is supported with Kernel-based Virtual Machine (KVM) enabled.

### What does –dangerously-skip-permissions do, and is it safe to use?

The [–dangerously-skip-permissions flag](https://www.docker.com/blog/what-is-yolo-mode/) turns off Claude Code’s permission prompts so it can work without asking. With no prompts, nothing checks an action before it runs, so the environment around Claude Code has to contain whatever happens. The Docker Sandboxes kit for Claude Code starts with this flag set, inside a microVM.

### Can Claude Code run Docker commands inside a sandbox?

Yes. Each Docker Sandboxes microVM has its own private Docker daemon, so Claude Code can run docker build and docker compose up for the services your tests need, like a database. Claude Code doesn’t need your machine’s Docker socket or a privileged container to do it.
