---
source: "https://www.docker.com/blog/docker-sandboxes-cline/"
title: "How to Use Docker Sandboxes with Cline"
author: "Chirag Agrawal"
date_published: "2026-12-17"
date_clipped: "2026-12-20"
category: "Developer Tooling & AI Coding"
source_type: "rss"
additional_categories: ["Security & Ethical Hacking", "AI / LLM Research & Tooling"]
---

# How to Use Docker Sandboxes with Cline

You can run Cline in [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) by creating a Shell sandbox, installing Cline CLI inside it, and using its default auto-approve mode for the task. Use clone mode to keep Cline’s edits in a separate copy of your Git repository, then retrieve and review its commit before applying the change on your computer.

A coding agent needs more than permission to suggest code if you want it to finish a task. It needs to edit files, install dependencies, and run tests. Approving every action interrupts that work, but [removing the prompts](https://www.docker.com/blog/docker-sandboxes-run-agents-in-yolo-mode-safely/) leaves an important decision: which files should those actions be able to change?

You’ll give Cline a small Flask application and ask it to add a health endpoint, write tests, and commit the change.

The steps below show you how to set up Cline inside the sandbox, give it a bounded task, and review its commit before applying the changes to your working files.

> ## Key takeaways
>
> - Cline’s auto-approve setting removes repeated tool prompts; Docker’s sandbox configuration controls resource access.
> - Clone mode keeps Cline’s edits in a private checkout. Fetch and review its commit before applying it to your Mac’s working files.
> - Give Cline a bounded task and a test command so you can verify its changes.
> - Stopping preserves the sandbox’s private work. Fetch the commits you need and save them on local branches before removing it.

## Prerequisites

This walkthrough uses a local sandbox on an Apple-silicon Mac. Before starting, you’ll need:

- macOS Sonoma 14 or later, [Homebrew](https://brew.sh/), and Git.
- Basic terminal skills and familiarity with Git branches, commits, and diffs.
- A [Docker account](https://app.docker.com/login) and access to a model provider supported by Cline. This walkthrough uses **Sign in with ChatGPT**.
- A local Git repository with at least one commit, a clean working tree, and a known command for testing the change you want Cline to make.

You don’t need Docker Desktop or Docker Engine on your Mac to use `sbx`, Docker’s sandbox command-line tool. We’ll install it below. Flask is the example used to explain the results; your own project can use a different language or framework.

## What does the sandbox isolate?

[Docker Sandboxes](https://www.docker.com/products/docker-sandboxes/) runs the agent’s commands in a separate Linux environment instead of your Mac’s operating system. Your Mac is the **host**. Docker’s [isolation model](https://docs.docker.com/ai/sandboxes/security/) uses a lightweight virtual machine, or microVM, with its own Linux kernel, the part of the operating system that manages processes and resources. That gives Cline a place to install and run development tools without installing those tools into macOS.

Docker’s [Shell sandbox](https://docs.docker.com/ai/sandboxes/agents/shell/) opens a Bash shell with no agent preinstalled. We use that environment to install [Cline CLI](https://docs.cline.bot/usage/cli-overview), the terminal version of Cline that can read and edit files and execute commands. This setup uses the CLI inside the sandbox, rather than the Cline extension in a host editor.

Auto-approve and isolation have different jobs. Cline’s auto-approve setting lets tool calls proceed without asking you each time. Docker determines which resources the sandbox can access. Turning off approval prompts does not, by itself, restrict where an agent can read or write.

Docker also lets you choose when the agent’s edits reach your project:

| Workspace mode | Where the agent edits | When your host working files change |
| --- | --- | --- |
| Direct mode | The project folder shared from your computer | As the agent edits that folder |
| Clone mode | A private Git clone inside the sandbox | After you retrieve the commit and apply it on the host |

Direct mode and clone mode both run the agent inside the sandbox. Direct mode grants access to change a host folder; clone mode gives the agent a separate checkout. This article uses clone mode because it lets Cline finish a task before you decide whether to use its changes. Docker’s [checkout workflow guide](https://www.docker.com/blog/docker-sandbox-code-checkout-workflows/) covers the trade-offs among these and other arrangements.

![image1 2](https://www.docker.com/app/uploads/2026/12/image1-2.png "- image1 2")

*Clone mode separates the agent’s edits from the host working tree.*

The diagram follows one change from Cline’s private clone back to your Mac. Cline edits, tests, and commits inside the sandbox. You then fetch the commit into your host repository and inspect its diff. Fetching transfers the commit without replacing your working files; switching to the reviewed branch applies it to those files.

Clone mode exposes the original repository read-only at `/run/sandbox/source`. The read-only mount protects that folder from edits but does not hide its contents from Cline. Move unrelated credentials out of the project before sharing it. Git ignore rules do not make a file unreadable. Network access has its own [Docker policy controls](https://docs.docker.com/ai/sandboxes/architecture/#networking); clone mode is not a network restriction. Clone mode isolates writes to the host project, not the confidentiality of readable data: Cline can transmit accessible source code to permitted network destinations. Treat credentials configured directly through Cline as accessible inside the sandbox.

## What will Cline build?

Cline completed a small code change in its private clone, while the host file outside the project remained inaccessible. This example uses macOS 15.4.1 on Apple silicon, `sbx` 0.55.0, and Cline CLI 3.0.74 with `openai-codex/gpt-5.6-terra`. The [lab repository](https://github.com/ag-chirag/docker-cline-sandbox-lab) contains the code, setup instructions, and execution evidence.

### Cline could finish the development task

The starting Flask app had a single route, `GET /`, that returned a welcome message. Cline was asked to add `GET /health`, test both routes, and commit only the application and test changes. It added this function to `app.py`:

```
@app.get("/health")
def health():
    return {"status": "ok"}
```

Cline also wrote two tests using Flask’s test client, which sends requests to the application without starting a separate web server. One test checked the new endpoint’s HTTP status and JSON response. The other checked that the existing welcome route still worked. The test output included:

```
test_health (test_app.AppTestCase.test_health) ... ok
test_index (test_app.AppTestCase.test_index) ... ok

Ran 2 tests in 0.017s

OK
```

Cline committed `app.py` and `tests/test_app.py` on `cline/health-route`. Requests to the running Flask server returned HTTP 200 for `/` and `/health`, and HTTP 404 for `/missing`. The new endpoint works, and the original route remains available.

### A file on the Mac was not automatically a file in the sandbox

The file-access check used two files containing synthetic text: one in the project and one in a separate directory on the Mac. Cline read the project file successfully. Its attempt to read the other file returned:

```
cat: /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt: No such file or directory
```

The file remained readable from a Mac terminal, but the same shell command inside the sandbox could not read it. That host path was outside the sandbox’s accessible files. Additional mounts or host integrations can grant access to other paths.

### Review and keep Cline’s changes

The host project stayed at its starting revision while Cline edited its private clone. After the commit was fetched and reviewed, the change could be applied on the host. Stopping and reconnecting preserved the sandbox branch and its passing tests; removing the sandbox later did not erase the commit already retrieved into the host repository.

Separating Cline’s private clone from your host working tree gives you a practical review point: let Cline edit and test, then inspect its commit before changing your working files.

## Step 1: Install Docker Sandboxes and sign in

Install `sbx` on your Mac and authenticate to Docker before creating the sandbox. Docker’s current [macOS installation instructions](https://docs.docker.com/ai/sandboxes/install/) use Homebrew:

```
brew trust docker/tap
brew install docker/tap/sbx
sbx login
sbx version
```

`sbx login` opens Docker’s sign-in flow in your browser. Check `sbx version` before continuing; these instructions use `sbx` 0.55.0.

Docker authentication does not sign you in to Cline’s model provider. You’ll configure Cline after installing it inside the sandbox.

## Step 2: Create a sandbox for your project

Clone mode starts from committed code in your local Git repository. To follow the Flask example, clone the lab and check out baseline 0352eea, which has the welcome route but no health endpoint:

```
git clone https://github.com/ag-chirag/docker-cline-sandbox-lab.git
cd docker-cline-sandbox-lab
git switch -c demo-baseline 0352eea5c7ceaac3a5fab07a6edce67542368be8
git status --short
git log -1 --oneline
```

Save the starting code in a commit and resolve any uncommitted work before continuing. An empty short-status output indicates a clean working tree. For a first task, choose a repository whose existing behavior and tests you understand well enough to review the result.

Create a named Shell sandbox from that folder:

```
sbx create --clone --name cline-project -t docker/sandbox-templates:shell-docker shell "$PWD"
sbx ls
```

`--clone`creates the private repository copy. The explicit `shell-docker` template supplies `Node/npm` and `uv` for the commands below; the default Shell template may not include `npm`. `"$PWD"` supplies the project directory from your Mac, and `cline-project` is the name you’ll use to reopen or remove this sandbox. The listing lets you confirm that the named environment was created. Your network policy must also permit the package registries and model-provider services used by the setup. Run `sbx policy ls` on your Mac to inspect the active rules; Docker’s [network defaults documentation](https://docs.docker.com/ai/sandboxes/security/defaults/#network-defaults) explains how local and organization policies control allowed destinations. If a download or sign-in is blocked, check those rules before changing Cline’s settings.

Open a second Mac terminal and start its shell:

```
sbx run --name cline-project
```

The second terminal now displays Bash inside the sandbox. Leave it open to keep the sandbox running, and return to your **first Mac terminal**, still in the project directory. The remaining `sbx exec` commands are typed in that first terminal, but execute their arguments inside `cline-project`.

## Step 3: Install Cline and connect your model provider

Install Cline CLI 3.0.74 inside the sandbox so its tools operate in that environment:

```
sbx exec cline-project bash -lc 'npm install -g cline@3.0.74'
sbx exec cline-project cline --version
```

The version command should report `3.0.74`. Configure a repository-local Git author identity so Cline can commit. Replace the sample name and email with the identity you want on those commits:

```
sbx exec cline-project git config user.name 'Your Name'
sbx exec cline-project git config user.email 'you@example.com'
```

Install the Flask lab’s dependencies from `requirements.txt` into an ignored `.venv` directory. The `shell-docker` template includes `uv`, a Python environment and package manager:

```
sbx exec cline-project bash -lc 'uv venv .venv && uv pip install --python .venv/bin/python -r requirements.txt'
```

Use the `uv` installation command only for a Python project with a `requirements.txt` file. For another stack, use its own dependency setup and test command. The dependency installation belongs to the private clone, so you can prepare a Linux environment without replacing packages in your Mac’s checkout.

Start Cline’s interactive authentication:

```
sbx exec -it cline-project cline auth
```

Choose **Sign in with ChatGPT**, complete the browser sign-in on your Mac, and select **GPT-5.6 Terra** when Cline asks for a model. Wait for Cline to confirm that setup is complete. The menu runs inside the sandbox even though the sign-in page opens in your host browser. Provider access and usage limits depend on your account.

You can use another provider supported by Cline, but configure it through `cline auth` and adjust the provider identifier in the task command below. The [Cline CLI reference](https://docs.cline.bot/cli/cli-reference) documents those options.

## Step 4: Let Cline complete a small task

Give Cline a change with an observable result, a test command, and a named branch to commit on. For the Flask lab from Step 2, with dependencies installed in `.venv`, use this prompt:

```
PROMPT_TEXT='Create and switch to a branch named cline/health-route.
Add GET /health to app.py, returning JSON {"status":"ok"} with HTTP 200.
Keep the existing / route working. Add unittest tests for both routes.
Run .venv/bin/python -m unittest discover -s tests -v and git diff --check.
Commit only the application and test changes. Do not push.
Report the commit, changed files, and test results. If a step fails, say so.'

sbx exec cline-project cline -P openai-codex --auto-approve true --json --timeout 600 "$PROMPT_TEXT"
```

Replace the Flask-specific behavior and test command when using another project. Keep the branch name consistent with the fetch step that follows, or change it in both places.

`-P openai-codex` uses your ChatGPT login and the model selected during authentication. `--auto-approve true` runs tools without individual approval prompts (the CLI default), and `--json` returns structured events. `--timeout 600` requests a ten-minute limit, but Cline 3.0.74 may continue past it during the first turn. Review the result and any errors before accepting the work.

The prompt’s requests to limit the commit and avoid pushing describe what you want Cline to do. They do not enforce filesystem or network permissions. The sandbox configuration still determines access, and you still review what Cline actually produced.

## Step 5: Review the work before applying it

Fetch Cline’s branch while the sandbox is running, then inspect the commit before switching your host checkout to it. Keep the second terminal’s sandbox shell open. In your first Mac terminal, in the original project, run:

```
git fetch sandbox-cline-project cline/health-route
git log --oneline HEAD..FETCH_HEAD
git diff --stat HEAD FETCH_HEAD
git diff HEAD FETCH_HEAD
```

Docker creates the `sandbox-cline-project` remote to fetch from the private clone while the sandbox is running. In `sbx` 0.55.0, fetch uses the daemon socket, restricted to your host user. `FETCH_HEAD` identifies the commit just retrieved. Fetching copies Git data without changing your working files, so you can review the change before applying it. Docker’s [Git workflow documentation](https://docs.docker.com/ai/sandboxes/workflows/git/) explains the connection and its lifecycle.

Read both the implementation and the tests. In the Flask example, the assertions must check HTTP 200 and `{"status":"ok"}` for `/health`, while preserving the expected response from `/`. A passing test is useful only if it checks the behavior you asked for. Inspect the file list too: generated environments and unrelated files should not be part of this change.

You can rerun the project’s tests inside the sandbox before applying the commit. For the Flask example:

```
sbx exec cline-project .venv/bin/python -m unittest discover -s tests -v
```

When you’re satisfied with the diff and results, create a host branch at the fetched commit:

```
git switch -c reviewed-health FETCH_HEAD
```

Switching your host checkout to `reviewed-health` updates your working files to Cline’s fetched commit. You can now continue with your normal review and integration process. If you reject the result, leave your current branch unchanged and ask Cline for a correction or discard the sandbox.

## Step 6: Stop or remove the sandbox

Stopping the sandbox preserves its private clone and installed tools so you can resume later. From a Mac terminal, stop it and reopen it by name when needed:

```
sbx stop cline-project
sbx run --name cline-project
```

`sbx run --name cline-project` opens the sandbox shell again. Type `exit` in that shell when you want to leave it. You must start the sandbox again before fetching more commits because its Git service is unavailable while stopped.

Removal deletes the sandbox’s private work and tools. Keep every wanted commit on a local branch before removal. If you have not created `reviewed-health` in Step 5, verify that `FETCH_HEAD` is the wanted commit and run `git branch saved-health FETCH_HEAD` to retain it without switching your working files. Use the intended commit SHA if another fetch has since changed `FETCH_HEAD`; `FETCH_HEAD` alone is not a long-term reference. Then stop and remove the environment from a Mac terminal:

```
sbx stop cline-project
sbx rm cline-project
```

Confirm removal when prompted. Docker also removes the sandbox’s Git remote from the host repository. The fetched commit and the files already applied on `reviewed-health` remain on your Mac; deleting the sandbox does not undo them.

## Conclusion

Cline’s auto-approve setting lets it carry a task through editing, testing, and committing without repeated tool prompts. Docker’s Shell sandbox supplies the separate execution environment, and clone mode keeps the agent’s edits away from your working files until you choose to apply them. Those are distinct controls, and the workflow depends on using each deliberately.

Before removing the sandbox, review the changes and test results, fetch the commits you want to keep, and save them on local branches. Then stop and remove the sandbox.

[Try Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with one small task in your own repository and **for a limited time, [get $250 in cloud sandboxing credit](https://www.docker.com/c/sbx-promo/)**. Follow the setup above, give Cline a specific test to run, and fetch and inspect its commit before applying the change.

## Frequently asked questions

### Does auto-approve make Cline safe to run?

No. [Auto-approve](https://docs.cline.bot/cli/cli-reference) lets Cline execute tools without asking you each time; it does not restrict file or network access. Docker’s sandbox configuration provides those boundaries. The `cline auth` login in this walkthrough runs inside the sandbox, so assume the agent can access that login. Docker-managed stored secrets that stay outside the VM are a separate mechanism. Clone mode also copies eligible `origin` and `upstream` remotes; “Do not push” is a request, not an enforced restriction. Review the changes and tests before applying Cline’s commit to your project.

### What’s the difference between direct mode and clone mode?

Direct mode mounts your host project read-write, so Cline’s edits appear in your working files immediately. Clone mode gives Cline a private checkout inside the sandbox. You fetch its commits and review them before changing your host working tree.

### Can Cline see files outside my project?

Cline can read files inside its sandbox and any host resources you explicitly share with it. It cannot simply browse an unrelated folder on your Mac. Additional workspace mounts or host integrations can expand that access. In clone mode, the original project remains readable at `/run/sandbox/source`, including files excluded by Git ignore rules.

### Does Docker Sandboxes restrict Cline’s network access?

Yes. Local sandbox traffic is governed by [Docker’s network policy](https://docs.docker.com/ai/sandboxes/security/defaults/). Outbound TCP connections require an allowed destination; clone mode does not change those rules. Run `sbx policy ls` on your Mac to inspect the active rules, including access to package registries and your model provider.

### What happens to Cline’s work when I stop or remove the sandbox?

Stopping preserves the private clone and installed tools so you can resume later. Removing the sandbox deletes that private environment. Fetch the commits you want to keep and save them on local branches before removal; those branches retain the work even if you have not switched to it. Removing a sandbox also does not undo edits made through a direct-mounted host workspace.

### Do I need Docker Desktop to use Docker Sandboxes with Cline?

No. This walkthrough uses Docker’s standalone `sbx` CLI, which does not require Docker Desktop or Docker Engine on the host. Install sbx and sign in with your Docker account. [Docker’s installation guide](https://docs.docker.com/ai/sandboxes/install/) lists the requirements for supported platforms.
