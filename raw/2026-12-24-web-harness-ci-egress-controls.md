---
source: "https://www.harness.io/blog/your-ci-build-can-reach-the-entire-internet-it-shouldnt"
title: "Your CI Build Can Reach the Entire Internet. It Shouldn't."
author: "Raghav Gupta, Rajatha Ranganath"
date_published: "2026-12-19"
date_clipped: "2026-12-24"
category: "Security & Ethical Hacking"
source_type: "web"
additional_categories: ["DevOps & CI/CD"]
discovered_via: "https://tldr.tech/devops/2026-12-23"
---

# Your CI Build Can Reach the Entire Internet. It Shouldn't.

Think about what a typical CI build does in the first two minutes.

It clones a repository. It pulls a base image. It installs a few hundred packages from npm, PyPI or Maven Central, and runs whatever install scripts those packages ship with. It downloads a CLI with curl | bash. Then, holding the cloud credentials, signing keys and deploy tokens it was given for the job, it builds something and sends it toward production.

That machine has more privilege than most laptops in your company. It runs more code that nobody reviewed than any server you operate. And on most CI platforms it can open a connection to any host on the internet.

We would never let a production database do that. CI has been the exception mostly because locking it down is inconvenient: builds need the internet, and nobody wants to be the person who broke the build.

This post covers why that exception has become the most exploited gap in the software supply chain, why the obvious fixes don't close it, and how we built Egress Control for Harness CI so that security teams can decide exactly where builds are allowed to talk, down to the path.

![01-open-door.png](https://cdn.prod.website-files.com/69e786e187c925d08ee02b92/6b260e9fbebbae51b8300f17_6b258543eaf5da4311f00a54_AIpPl2CPiW__aOmvDttlw5synq8M1owHW0ejZSAGgmMuHpEN_bqLmhX8nWAESuJGBeBFMk5r3NrLfjjS_0PYmIw8smqNErTh.png)

*The default: a build machine with secrets and an open door*

## The pattern behind CI breaches

Look at the CI incidents that made headlines over the last few years and a pattern shows up.

**Codecov (2021).** Attackers modified Codecov's Bash Uploader, a script thousands of teams fetched and ran in CI to upload coverage reports. For about two months, the altered script quietly sent the environment variables of every build that ran it to a server the attackers controlled. Those variables held cloud keys, tokens and credentials. ([Codecov post-mortem](https://about.codecov.io/apr-2021-post-mortem/))

**tj-actions/changed-files (2025).** A popular GitHub Action used by more than 23,000 repositories was compromised. The malicious version read secrets out of the runner's memory. In most cases it wrote them to build logs, and in at least one case it sent them out with a POST request to a GitHub Gist. ([Unit 42 analysis](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/))

**Shai-Hulud (2025 onward).** A self-replicating worm spread through npm packages. On every developer machine and CI runner it reached, it collected GitHub tokens, npm tokens and cloud credentials, then sent them to attacker-controlled endpoints and to public repositories created under the victim's own account. ([MITRE ATT&CK entry](https://attack.mitre.org/software/S9008/))

The way in was different each time: a vendor script, a third-party action, a transitive npm dependency. The way out was always the same. **The stolen data left over the network, from a build machine that was allowed to talk to anything.**

That's the important part. You cannot review every line of code your build runs. The dependency tree is too deep and it changes every day. But you can decide where that code is allowed to send things. Egress control won't stop malicious code from running, but it does take away the thing that code is usually there to do.

## What customers kept asking us for

When Harness Cloud customers talked to us about locking down hosted builds, their requests were remarkably consistent:

- **Only approved destinations.** Builds should reach the internal artifact proxy, the approved registries and the company's cloud account, and nothing else. A developer shouldn't be able to pull an unvetted public artifact just because it's one npm install away.
- **Granular rules.** A typical example: two storage buckets are both publicly accessible, and builds should be able to read from bucket A but never touch bucket B. The same applies to Git hosting: your organization's repositories are fine, but a random fork with the same name is not.
- **Visibility.** A record of what every build actually talked to, for audits, compliance evidence and incident response.
- **Coverage for all traffic.** HTTP, HTTPS and gRPC, including tools that ignore proxy settings. A control that only works when a tool cooperates isn't a control.
- **Every build OS, nothing to maintain.** The same rules should apply to Linux, macOS and Windows builds alike, without an agent to install on each runner or a proxy fleet for the customer to operate.
- **Central management.** The security team defines policy once and every hosted build picks it up. Developers shouldn't need to edit pipeline YAML to be protected, and shouldn't be able to edit it to opt out.

Most of these sound simple, but the granular rules are where a simple design stops working.

## Why a firewall rule isn't enough

There are three broad ways to control where a build machine can connect, and each one sees a different slice of the request.

![04-what-each-layer-sees.png](https://cdn.prod.website-files.com/69e786e187c925d08ee02b92/6b260e9fbebbae51b8300f14_6b258546202c8c15890e9459_AIpPl2DPSEO0JhlYGFn4rm020RIafCXSdAvciKSFNxRyerH9cRaCrXFZdZNp4zWiMGIuxyMKaoog0v8soX4zqyRBE9ru-ftd.png)

*What each kind of egress control can actually see*

**IP and port rules** are what most network firewalls give you. They work well for fixed internal services, but most of the public internet sits behind shared CDN and cloud front ends with addresses that change constantly. An IP allowlist for the public web is either always out of date or so broad that it means nothing.

**Domain filtering**, based on DNS or the hostname a TLS connection asks for, is a big step up. Rules are readable (registry.npmjs.org, *.your-company.com) and they don't break when IPs change. Most CI egress tools today stop here.

The problem is that a domain is a coarse unit. github.com serves your organization's private repositories and also every stranger's gist. storage.googleapis.com is the hostname for every public Cloud Storage bucket in the world. Allowing it so builds can read your cache also allows them to write your source code into someone else's bucket. Two of the three incidents above used GitHub itself as an exfiltration channel, and GitHub is on every CI allowlist.

![02-domain-vs-path.png](https://cdn.prod.website-files.com/69e786e187c925d08ee02b92/6b260e9fbebbae51b8300f1a_6b258549d010fcc81abd7a3f_AIpPl2AQn7OPUOXAwAs1QhukpUB7RPkt25XTk5z8OE_Rha0SKKbm6iLiHKlg_AzoO24pB6QsAZF3lY8EaS0uEaxhHOT9lMZd.png)

*Same hostname, very different requests*

**Request-aware filtering** looks at the actual request: the method, the host and the path. That's the only layer that can tell github.com/acme-corp/payments.git from github.com/unknown-user/payments-fork.git. It is also the hardest one to build, because almost all of that traffic is HTTPS, and the path is inside the encrypted part of the request.

Doing it properly means terminating TLS at a trusted checkpoint, inspecting the request, making a decision and opening a fresh connection to the real destination. It has to do that for every request from every build, without becoming the reason your builds are slow. That's what we built.

## How Harness CI Egress Control works

At a high level, every Harness Cloud build machine sends its outbound traffic through a Harness-managed egress gateway. The gateway runs **outside the build machine**, so nothing a build step does can switch it off or route around it.

It works the same way for Linux, macOS and Windows builds, and there is nothing for you to install or keep updated. There's no agent on the runner and no proxy to host. Harness runs and maintains the whole path, and you only manage the rules.

Tools that respect the standard HTTP_PROXY and HTTPS_PROXY settings use the gateway directly. Traffic from tools that ignore those settings is redirected to the gateway at the network level, so a script that skips the proxy doesn't get a free pass.

![03-how-it-works.png](https://cdn.prod.website-files.com/69e786e187c925d08ee02b92/6b260e9fbebbae51b8300f1d_6b25854cd010fcc81abd7a62_AIpPl2Bag6QrXIoyeNm43jU6stbt-JU7WG848dx4OvDkBfmRV35rWIzt0L6YZRzgw5sr84f1xnVJjXsUyxggmTiM5ygMPVTC.png)

*How* *Harness CI Egress Control* *handles an outbound request*

For each outbound request, the gateway does four things:

1. **Identifies the destination.** The hostname is visible before any decryption happens, so domain rules can be applied immediately.
2. **Inspects the request.** For HTTPS, the gateway terminates TLS using a Harness certificate authority that the build machine trusts. That lets it read the method, host, path and headers. Request bodies are not inspected, which keeps the overhead low.
3. **Asks the policy engine.** The request details are evaluated against your organization's rules, and the engine returns allow or deny in real time.
4. **Forwards or blocks the request, and records it.** Allowed requests go to the real destination over a *new, separate* TLS connection opened by the gateway. The build's connection and the upstream connection are never the same session. Denied requests never leave, and the build gets a clear denial rather than a mysterious timeout.

### Domain filtering

The first layer is the one most teams start with: a list of allowed destinations, with wildcards for the services you trust, such as your artifact proxy, your approved registries and your cloud provider's APIs. Anything not on the list is blocked. For many pipelines, especially ones that already route dependencies through an internal mirror, this alone shrinks the attack surface from "the whole internet" to a handful of hosts.

### Path-level filtering

The second layer is where Egress Control differs from a typical egress firewall. Because the gateway sees the decrypted request, rules can match on the path as well as the host:

| Rule | Effect |
| --- | --- |
| github.com/acme-corp/* | Allow clones and fetches from your organization's repositories |
| github.com/* | Deny everything else on the same host, including forks and gists |
| storage.googleapis.com/acme-build-cache/* | Allow your build cache bucket |
| storage.googleapis.com/* | Deny every other bucket, public or not |

*Rules shown for illustration. The exact rule format is covered in the product documentation.*

This is the "bucket A, not bucket B" requirement, and it's what closes the gap that domain allowlists leave open on shared hosts.

### Powered by Traceable

We didn't build a new rules engine for this. The allow and deny decisions are made by **Traceable by Harness**, the same engine Harness customers already use to discover, monitor and protect API traffic.

That choice came out of how the problem is shaped. Deciding whether an outbound request should be allowed is an API traffic question: who is calling, which host, which path, which method. Traceable was built to answer those questions at high request volumes. Putting the egress gateway in front of it gave us three things:

- **One policy model.** Security teams manage egress rules with the same platform and concepts they already use for API security, instead of learning another tool.
- **Visibility by default.** Every outbound request from a build becomes telemetry, so you get an inventory of every external service your pipelines actually depend on. That is useful for audits, and also for writing a tight policy in the first place.
- **Room to grow.** Because the requests are already flowing through an API security engine, richer analysis of build traffic becomes possible over time, beyond simple allow and deny.

### Fail-closed by design

Every egress control has to decide what happens when the policy engine is unavailable. Ours blocks the request.

That's a deliberate tradeoff. A failure degrades to "no egress" rather than "unfiltered egress", because a security control that silently turns off under pressure is worse than none: it gives you confidence you haven't earned. To make sure that tradeoff rarely matters in practice, the gateway and the policy engine both scale horizontally, run across multiple zones, and are monitored as part of the Harness Cloud platform.

## The part that takes some setup: certificate trust

Any system that inspects HTTPS depends on one thing: the client has to trust the inspecting certificate authority. If it doesn't, every HTTPS call fails certificate validation. Here is how that works in Harness Cloud today.

**On the build machine itself, it works out of the box.** The Harness CA is installed in the host's system trust store, so git, curl, pip, npm, Maven and most other tools work without changes. For accounts using Egress Control, we run steps directly on the host (containerless) by default, so most pipelines need no setup at all.

**Inside your own containers, it takes one step.** Each container image has its own trust store, and every Linux distribution manages certificates differently, with different paths, update commands and bundle formats. We can't safely rewrite trust stores in arbitrary customer images, so we don't try. Instead, the Harness CA certificate is mounted into the build and its location is available in the HARNESS_CA_PATH environment variable. You add it to your image's trust store once, typically in a shared base image, and every pipeline built on that image inherits it.

A practical tip: some language runtimes ship their own certificate bundle and ignore the system store. Java uses its own keystore, Python's requests reads REQUESTS_CA_BUNDLE, and Node.js reads NODE_EXTRA_CA_CERTS. If one tool fails TLS while curl works, that's almost always the reason.

## Built to sit in the hot path

Every request from every build passes through the egress gateway, so it can't become the slow part of CI. A few things we learned while building it:

- **Long transfers have to just work.** Proxies often have default request timeouts that are reasonable for web traffic and fatal for CI. We found this out when a multi-gigabyte download was cut off a few seconds in. The gateway doesn't put a duration limit on requests, so large image pulls and artifact uploads finish normally.
- **Decisions use request headers, not bodies.** That keeps inspection cheap without giving up the host and path information policies need.
- **We load-tested it the way builds use it.** Before rollout, we generated traffic equivalent to about 1,000 concurrent build machines, with more than 1.3 million requests over half an hour. Both the gateway and the policy engine autoscaled as load increased. The failure rate stayed below 0.1%, and no component restarted during the run.

## Where this fits in the industry

We aren't the only ones who have noticed this gap, and that's a good sign. GitHub has announced a native egress firewall for its hosted runners. Tools such as StepSecurity's Harden-Runner add network monitoring and egress filtering through an agent that runs inside the job. Teams running self-hosted runners in their own cloud accounts often build controls from VPC firewalls and NAT gateways.

The industry is clearly heading toward egress control as a standard CI requirement. When we designed Egress Control, three principles shaped our approach:

- **Enforce outside the build machine.** Code running in the build should not be able to disable the control that's watching it.
- **No agent to maintain, on any OS.** Protection shouldn't depend on installing and updating software on every runner, or stop at one operating system. It should cover Linux, macOS and Windows builds the same way.
- **Understand requests, not just hostnames.** On shared hosts like GitHub and cloud storage, domain-level decisions are too coarse to stop the attacks that actually happen.
- **Make it a platform policy, not a pipeline setting.** Security teams should set rules once and know that every hosted build follows them.

## Rolling out egress control without breaking builds

If you're introducing egress control to an existing set of pipelines, whether with Harness or anything else, this order tends to work well:

1. **Find out what your builds actually talk to.** Most teams are surprised. Turn on Egress Control in monitoring mode first. It records every outbound request without blocking anything, so you can build your first policy from real data rather than guesswork.
2. **Reduce the number of destinations.** Route package downloads through an approved registry or mirror where you can. Fewer destinations means a shorter, stricter policy.
3. **Start with domains, then tighten shared hosts with paths.** GitHub, cloud storage and package registries with scopes are where path rules add the most.
4. **Fix container trust once.** Add the Harness CA from HARNESS_CA_PATH to your shared base images so individual teams don't have to.
5. **Treat denials as signals.** A blocked request from a build that passed yesterday is either a new dependency someone should approve, or something worth investigating.

## Closing thought

Build systems have earned a lot of trust. They hold the keys to production and they run more outside code than almost anything else in the company. Most of the time they've had that trust without any limits on where they can send data.

Egress control changes the question from "can we be sure nothing malicious ever runs in CI?", which no one can answer, to "if something does run, where can it send what it finds?" With Harness CI Egress Control, the answer is: only where you've decided it should.

[Learn more about Harness CI](https://developer.harness.io/docs/continuous-integration)
