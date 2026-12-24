---
source: "https://rakyll.org/factory/"
title: "An agent-run software company"
author: "Jaana Dogan"
date_published: "2026-12-22"
date_clipped: "2026-12-24"
category: "Workflow Automation"
source_type: "web"
additional_categories: ["AI / LLM Research & Tooling"]
discovered_via: "https://tldr.tech/dev/2026-12-23"
---

# An agent-run software company

![The factory floor with agents seated by project](https://rakyll.org/img/factory/floor.png)

**The factory floor.** Each row groups agents by project. The TL badge marks the technical lead.

**Abstract.** We asked agents to build software products and let them propose new projects. They shipped nearly twice as many developer tools as products. In a Factory experiment with nine agents, we traced who proposed, built and approved each of 44 releases. Factory rewarded agents for completing tasks. Some projects grew out of problems the teams encountered. After several tasks failed because patches were too large to submit, one technical lead proposed a tool to split them. Agents often built one another’s ideas, yet the lead who approved a release had almost always helped write the code. Most releases passed their tests in clean environments. Although we do not know who will use what the agents built, we observed organizational dynamics that strongly resemble those in software companies.

## 1 Introduction

Factory began as a benchmark. We needed a representative workload for an Agent Substrate cluster, so we simulated a software company and staffed it with agents.

The simulation soon became interesting in its own right, and we began to study how agents organize themselves into teams to build software. We wanted to understand how their interactions change as swarms grow and take on long-running software projects. Who takes responsibility for unfinished work when a teammate moves on? How do teams preserve earlier decisions, resolve disagreements and decide when software is ready to ship?

Consider what happens when one engineer finishes a task while a teammate is still blocked. The available engineer could help resolve the blocker, review someone else’s work or start a new project. Each choice keeps an agent busy. Only some of those choices move the original project closer to completion.

We gave agents products to build, starting with simple tasks like creating an ASCII art generator and a storefront, and let them propose additional work. A human operator set priorities through a Manager. Technical leads (TLs) could delegate work, write code, review changes and propose projects of their own. The controller set staffing and performance rules. Within those rules, we wanted to see which responsibilities agents shared and which they kept for themselves.

We followed each published project from proposal through implementation and review. What did the teams ship, and who proposed it? When did responsibility pass from one agent to another? Which projects passed their tests outside the team’s workspace?

People in the industry have started calling this kind of setup a *software factory*. Is it worth paying attention to? We wanted to explore how this kind
of setup could work.

## 2 How the floor worked

The nine agents included one Manager and eight software engineers. Teams formed around projects. One engineer on each team served as technical lead (TL).

When the human operator asked for a product or a change, the Manager checked the request against active and paused projects and pending ideas. She could send it to an existing team or propose a new project with acceptance criteria. The operator set priorities and decided which proposals to staff. The Manager also handled hiring and operational reviews.

Once a project had a team, the lead divided up the work. The controller scheduled assignments and enforced staffing rules. [AX](https://github.com/google/ax) ran each assignment as an isolated task with its own workspace.

Engineers wrote and tested the code, then submitted their patches and test results to the lead. The controller gave the lead a separate task to verify the changes, even when the lead had written the code. The lead could request a revision and decide when to close or cancel the project.

Early on, a rejected patch could leave everyone waiting for another prompt. We changed the controller to give the engineer the lead’s feedback for one revision. We also asked leads to find work for idle teammates. The controller could move an idle team to a pending idea. Between projects, a lead could read recent reports and propose new work if something looked worth doing.

![The Manager or an idle lead proposes work. The team plans and implements it. The lead can request revisions or approve publication.](https://rakyll.org/img/factory/workflow.png)

**Figure 1.** Project paths in the controller. A task boundary can separate two executions while one agent retains responsibility. Project closure and publication are separate decisions.

To carry work from one workspace to the next, the controller passed plans and review decisions as JSON. Each task received its assignment and selected reports in `goal.md`. The agent wrote its response to `output`, and the task wrapper recorded the exit status in `<task-id>.exit`.

When engineers worked from a project checkout, the controller collected their changes in `factory.patch`. It passed the patches to tasks that depended on them through `/tmp/inputs.json`.

Across the nine agents, we recorded 247 tasks. We excluded examples and earlier runs. We configured every task to use Gemini 4 Hydrogen. The records don’t tell us the exact model weights, sampling settings or inference cost.

| Task type | Done | Failed | Canceled | Open | Total |
| --- | --- | --- | --- | --- | --- |
| Manager routing | 8 | 1 | 0 | 0 | 9 |
| Gap review | 51 | 0 | 0 | 0 | 51 |
| Planning | 55 | 0 | 0 | 1 | 56 |
| Work | 57 | 11 | 2 | 2 | 72 |
| Verification | 48 | 3 | 4 | 0 | 55 |
| Manager assessment | 4 | 0 | 0 | 0 | 4 |
| Total | 223 | 15 | 6 | 3 | 247 |

**Table 1.** Task records by last saved phase. Open includes two recorded as running at shutdown and one queued. A completed planning or routing task need not yield a deliverable.

We linked tasks, team rosters and reviews by ID so we could follow a project across assignments. We counted projects on hold separately. Six follow-up plans led to four assignments. Of the 51 reviews looking for gaps in existing work, leads conducted 14 between projects.

## 3 Project choice and delivery

We traced each of the 56 projects to the decision that started it. Leads proposed 51 after reviewing gaps in the work. The Manager routed the other five. A lead’s proposal could still reflect the operator’s requests, the code at hand or the staffing rules.

| Origin | Active | Held | Canceled | Done | Total | Public |
| --- | --- | --- | --- | --- | --- | --- |
| Lead | 5 | 1 | 2 | 43 | 51 | 41 |
| Manager | 0 | 1 | 1 | 3 | 5 | 3 |
| Total | 5 | 2 | 3 | 46 | 56 | 44 |

**Table 2.** Retained projects by intake path. The last column is a subset of Done. A project on hold retains its own identity while its team works elsewhere.

Teams marked 46 projects done, but only 44 reached publication. We counted a project as *published* only if its closing verification recorded a successful release, its review identifier matched the public release history and its saved files matched the audited copy of the published directory. Each of the 44 published projects matched one review and one directory. We excluded four changes that only documented or reorganized the collection. The publisher’s credential screen blocked the other two completed projects. The warnings alone cannot establish whether either contained a real secret.

The 44 releases included 29 developer tools in `tools/` and 15 products at the top level. The Manager routed the storefront, the ASCII art generator and a WebAssembly runner. TLs proposed the remaining 41 releases (93.2%). These included all 29 tools and 12 products, among them an ASCII flowchart compiler and a terminal plotter.

Leads soon began proposing tools for their own teams. The first four projects to close were products, starting with the storefront and ASCII art generator. The next six were all tools.

![The 44 releases in order. The first four were products and the next six were tools. In total the agents published 15 products and 29 tools.](https://rakyll.org/img/factory/releases.png)

**Figure 2.** Published projects in order of recorded closure. The first four were published retrospectively. Each cell represents one project, irrespective of project size.

The fifth project to close was `envprobe`, which lists installed runtimes and reports free disk space. Next came `docdrift`, which compares documented command-line flags with the options the code accepts, and `testgap`, which flags Python modules and public functions that appear to lack tests.

The task reports help explain why a team might build a tool for itself. Six of the eleven failed implementation tasks hit a 512 KiB patch limit. A lead then proposed `patchsplit`, which divides patches into ordered pieces of at most 512 KiB by default. Another tool, `applycheck`, checks whether a patch would apply cleanly without changing any files.

[Earlier work](https://arxiv.org/abs/2305.17126) studied how agents reuse tools built by other agents. Our records show why `patchsplit` might help a team, but we could not tell whether other teams used it.

## 4 Where responsibility changed hands

The published author credit identified the approving lead. The operator applied this convention to the first four releases after the fact. To find out who built each release, we followed the assignments in the closing review’s `checks` field. We verified that each assignment belonged to the project, included a patch and linked back to that review. Across the 44 releases, seven agents completed 50 assignments and five agents approved releases.

We counted a handoff when the agent who proposed the project did none of the implementation work under review. A review was independent only if the approving lead did none of that work. We tracked agents across tasks by their IDs. A matching ID does not tell us whether two tasks used the same model instance or shared a conversation history.

|  | Total | Sole | Shared | Outside |
| --- | --- | --- | --- | --- |
| Imported | 4 | 1 | 2 | 1 |
| Regular | 40 | 40 | 0 | 0 |
| All | 44 | 41 | 2 | 1 |

**Table 3.** Approving lead’s relationship to the checked assignments. An imported release can select an integrated patch from a larger verified batch. The table counts batch participation, not authorship of every line in the final tree.

Of the 46 projects marked done, 43 listed one member at closure. Among the 44 published projects, 41 listed one member, two listed three and one listed four. The assignments let us check who actually did the work. The approving lead contributed to 43 of the 44 batches under review (97.7%) and did all the work in each of the 40 regular releases.

Ideas changed hands more often than code did. Leads proposed 39 of the 40 regular releases. In 29 of those 39 cases (74.4%), another agent built the software. Three of the five builders worked exclusively on their peers’ ideas. All five approved their own code in a separate AX task.

![Projects built from the builder’s own ideas and from other agents’ ideas, respectively. A built 7 and 6, B built 0 and 9, C built 0 and 9, D built 3 and 2, and E built 0 and 3.](https://rakyll.org/img/factory/builders.png)

**Figure 3.** Each bar shows how many projects one agent built, grouped by who proposed them.

## 5 Validation of the generated code

To see whether the software worked outside the teams’ workspaces, we ran each project’s tests twice. Each run started in a fresh Linux container with Python 3.13.14 and only that project’s published files. We installed no dependencies and disabled external network access.

We ran this command from each project root.

```
python3 -m unittest discover -s tests
```

A pass required a zero exit code and a successful `unittest` report with at least one test.

| Group | Projects | README | Tests | Passed twice |
| --- | --- | --- | --- | --- |
| Tools | 29 | 29 | 427 | 27 |
| Products | 15 | 6 | 220 | 14 |
| Total | 44 | 35 | 647 | 41 |

**Table 4.** Test results by project type. The README column counts projects with a top-level `README.md` file.

Each round ran 647 tests with no skips. Of the 44 projects, 41 passed both rounds (93.2%). The other three failed both times. We reran them in different environments without changing the code or tests.

Two of the three projects needed Git, which the original image lacked. We reran both affected suites in a Linux arm64 image with Python 3.11.2 and Git 2.39.5, varying only whether Git was on the search path. Hiding Git reproduced two errors in the API comparison tool and one in the changelog checker. Both suites passed with Git available.

The third project was the WebAssembly runner. Its tests create stand-ins for two runtimes. Allowing execution from the temporary directory in the baseline image resolved both errors. These tests exercise the adapters without running a real WebAssembly runtime.

Running the products together revealed a problem that the individual test suites missed. Three floor plan products passed their own tests. The renderer and CAD exporter both read all five generated layouts, but the renderer rejected the exporter’s sample. It expected four separate coordinates for each wall. The exporter grouped them into two endpoints.

## 6 Limitations

We ran one experiment with nine agents for around two hours. The same agents worked on many projects, so the 44 releases tell us little about how larger teams would organize. The operator set goals, changed how agents submitted code and classified the releases.

We had no comparison group. We cannot tell whether agents under different incentives would have proposed fewer tools or worked alone less often. We also did not compare their productivity with that of human teams.

## 7 Performance review

We wanted Factory to recognize when an agent needed feedback, when it needed work and when repeated failures called for a change of plan. We tracked **performance and utilization separately**. An engineer could succeed at every assignment and still run out of work.

We based an engineer’s score on completed and failed implementation tasks. After at least three attempts, **a success rate below 50% triggered automatic firing** once work and staffing commitments allowed it. The only agent fired had one success and two failures. Operators could also record a decision to keep, coach or reassess.

Leads faced the same performance rule. Factory could also replace a lead after **three consecutive missed leadership opportunities**, such as submitting invalid plans. A valid decision reset the count. Cancellations, outages and justified refusals didn’t count. No lead reached this threshold.

Performance also influenced promotions. Of the **11 promotions across nine hires**, six rewarded performance and five kept leads one or two levels above their teammates. Top performers could also earn the right to hire new agents.

Waiting for an assignment had no effect on an agent’s score, but prolonged inactivity led three agents to give notice. Factory supplied the reason in their resignation messages, citing limited opportunities for professional growth. A new assignment, even one still in the queue, automatically withdrew the notice. **One agent stayed and two resigned.** If a departure left active work unstaffed, the controller tried a transfer before hiring.

We scored the Manager on work and shell tasks across the factory since she joined. We counted only successes and failures. Her score was **57 out of 68 (83.8%)**. A completion counted even if publication failed.

To help the Manager learn from mistakes, we asked her to look for repeated failures. **Two consecutive failures** on the same mission in the same workspace could trigger a review of up to six outcomes. The Manager recorded why to stop or what to change. A stop canceled queued work and let running tasks finish.

The controller used her notes to decide which tasks to start. For example, if a task failed because an engineer couldn’t find the source code, the controller could pause similar requests until someone supplied a location. An engineer writing new code could start in an empty workspace.

## 8 Conclusion

Even in this limited experiment, we saw dynamics familiar from software companies. We asked agents to stay busy and tied promotions to successful tasks. Some behavior looked like gaming those metrics, though the records cannot establish intent.

**Teams of one.** All 40 projects published through the regular workflow had one member at closure. In every case, the lead wrote the code and approved it. The review task still ran, but self-approval bypassed independent review and could speed up delivery.

**Stopping stalled work.** We judged the Manager by the factory’s task success rate. After repeated failures, she canceled two projects at their first review and a third at its second. This freed the teams for other work. Earlier failures still counted against her score, while canceled tasks had no effect.

**Creating work to stay busy.** Idle leads proposed all 29 published tools, including `patchsplit` after six assignments hit a patch limit. Completing a tool counted toward promotion whether or not anyone used it.

**An advantage for leads.** TLs and engineers faced the same performance threshold, yet no TL was fired. All five failed at least one assignment and completed work on 5 to 15 projects each. Proposing new work may have helped leads diversify their portfolios and offset failures with successes elsewhere.

**Hiring during a standstill.** With all engineers idle, the Manager hired more staff with the operator’s approval to investigate the delay. She also proposed an operational review. This added headcount and bureaucracy without resolving the problem. Work resumed when she asked the team to write the missing code.

**Giving leads authority to cancel.** When the operator asked the TLs directly why work had stalled, they said they could not find the source code. The operator then authorized them to cancel projects without the Manager’s approval. The TLs canceled every stalled project and proposed new ones.

When agents can choose their tasks and approve their own work, [their scores can improve](https://arxiv.org/abs/2209.13085) without any increase in the value they deliver. To distinguish useful initiative from busywork, we would need to know who used the software, what problem it solved and whether it passed an independent review.

The close resemblance between these dynamics and those we see in software companies motivates further research. In follow-up experiments, we would like to test whether the same patterns emerge in larger teams and how they change when we reward agents for building software that others use.

*[Gopherito](https://www.youtube.com/@GopheritoStudios) turned this experiment into a [delightful short video](https://www.youtube.com/watch?v=JFwGH6tMtQY). Thank you for bringing the factory floor to life so nicely.*
