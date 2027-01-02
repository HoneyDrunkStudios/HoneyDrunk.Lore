---
source: "https://about.gitlab.com/blog/whats-new-in-git-2-98-0/"
title: "What's new in Git 2.98.0?"
author: "Kaartic Sivaraam"
date_published: "2026-12-21"
date_clipped: "2027-01-02"
category: "DevOps & CI/CD"
source_type: "rss"
---

# What's new in Git 2.98.0?

The Git project released [Git 2.98.0](https://lore.kernel.org/git/xmqqa4lya7or.fsf@gitster.g/) on December 21, 2026. Let's look at some of the highlights of the release, including contributions from the [Git team](https://handbook.gitlab.com/handbook/engineering/infrastructure-platforms/tenant-scale/git/) at GitLab.

## Getting ready for Git 3.0

As we covered in our [Git 2.56 article](https://about.gitlab.com/blog/whats-new-in-git-2-56-0/), Git jumps from 2.56 straight to 2.98 to signal that Git 3.0 is close. The [plan](https://lore.kernel.org/git/xmqqpky346fr.fsf@gitster.g/) is now one more release, 2.99, followed by 2.99.1 and 3.0 shipping together in Spring 2027. The two will differ only in whether the breaking changes are switched on. If all goes well, the 2.99.x series will be a long-term support release. How long it will be supported is still being discussed on the mailing list.

The headline changes in 3.0 are:

- SHA-256 as the default hash for **new** repositories
- [Reftable](https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/) as the default reference storage format
- `main` as the default branch name
- Rust as a required build dependency

By default, Git will also only work with a bare repository if you point it there explicitly with `--git-dir` or `GIT_DIR` (`safe.bareRepository=explicit`). This closes off attacks that hide a bare repository with malicious hooks inside a cloned project. A handful of long-deprecated features go away, including [git-whatchanged(1)](https://git-scm.com/docs/git-whatchanged) and [git-pack-redundant(1)](https://git-scm.com/docs/git-pack-redundant). The full list is in [BreakingChanges](https://git-scm.com/docs/BreakingChanges).

To try Git 3.0 behavior today, build Git with the breaking changes switched on:

```shell
$ make WITH_BREAKING_CHANGES=YesPlease
# or
$ meson setup -Dbreaking_changes=true build
```

## Git's storage layer becomes pluggable

When we [looked back at Git's 20-year history](https://about.gitlab.com/blog/journey-through-gits-20-year-history/), one of the first things we ran was `init-db` from the very first commit, which helpfully told us that it was "defaulting to private storage area". That storage area was `.dircache/objects`, and `init-db` filled it with 256 subdirectories, one for each possible first byte of an object ID. If you wanted to, you could even point Git at a different directory via the `SHA1_FILE_DIRECTORY` environment variable. What you could not change, though, was how objects were stored in there.

Now, take a look at any repository you created yesterday: The directory is now called `.git/` instead of `.dircache/`, but other than that the structure in there still looks the same. We still have the sharding directories for loose objects, but we nowadays also have packfiles sitting next to them. And over 20 years the assumption that objects are stored exactly like this has crept into all corners of Git.

Loose objects and packfiles are really good at what they were designed for, of course. But Git is used quite differently today than it was back in 2005: repositories have grown huge, and a single one may be hit by thousands of CI jobs and AI agents at the same time. There simply is no one format that is ideal for every use case, so we want Git to be able to use different storage backends, each tailored to its job.

Getting there has been a long journey. We started working on it in Git 2.48, released in January 2025, and with [Git 2.54](https://about.gitlab.com/blog/whats-new-in-git-2-54-0/#pluggable-object-databases) the object database backend finally became pluggable. Git 2.98 now adds the first piece that you can actually see: A repository can declare which object storage backend it uses. Git itself only ships the `files` backend for now. But other Git implementations are free to store objects differently, and they now have an official way to say so in the repository. Git, in turn, knows to refuse a repository whose backend it doesn't understand, instead of misreading it.

You pick the backend with `--object-storage-format=` when running [`git init`](https://git-scm.com/docs/git-init), which records it in the new `extensions.objectStorage` setting. For now, we only have the "files" backend though, which is Git's good old loose objects and packfiles. But that format has learned to take an optional path so that you can move your objects to a different location:

```shell
$ git init --object-storage-format=files:///home/user/objects/my-repo my-repo
Initialized empty Git repository in /home/user/my-repo/.git/
$ cd my-repo
$ git rev-parse --show-object-storage-format
files:///home/user/objects/my-repo
$ echo hello >README && git add README && git commit -qm "Initial commit"
$ ls /home/user/objects/my-repo
7d  7f  ce  info  pack
$ ls .git/objects
```

As we can see, the objects of our commit went into the directory we chose, and `.git/objects` stayed empty. Note that the extension is still experimental, so we don't recommend using it in production yet. And if you do try it, only set it when creating a repository: Changing it after the fact makes all existing objects inaccessible.

Git went through the same exercise for references a while ago. References, like branches and tags, are the names that point to your commits, and Git 2.45 brought the [reftable backend](https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/) as an alternative way to store them. That's the same format that becomes the default in Git 3.0, and the ref storage extension that came with it is what we modeled the object storage extension on.

While at it, we also took the chance to clean up the naming. Until now, you picked the reference backend with `--ref-format=`. That's confusingly close to the existing `--object-format=` switch, which doesn't pick a storage format at all, but the hash function used for your objects! With an object storage format joining the party, this would only have gotten more confusing. So all switches, environment variables, and configuration options now consistently talk about the "ref storage format" and the "object storage format". For example, `--ref-format=` is now `--ref-storage-format=`, and `init.defaultRefFormat` is now `init.defaultRefStorageFormat`. Of course, the old names still work as aliases, so your existing scripts and configuration keep working.

So why does this matter? At GitLab, we are using these interfaces to build a new backend for heavily concurrent workloads, for example many AI agents that read and write the same repositories at the same time. The source of truth lives in cloud object storage, which will allow us to horizontally scale our fleet of Gitaly servers. Our new backend uses multi-version concurrency control, so many processes can read a consistent snapshot while others are writing. If you want to dig deeper, we have two recordings for you:

- [Rebuilding Git](https://www.youtube.com/watch?v=8dFBpblOsZY), our Git Merge talk on why Git's storage layer is being rebuilt upstream and what that makes possible.
- [Under the Hood: Rebuilding the Git Backend for Thousands of Concurrent Clients](https://vimeo.com/1247717029/59b88f1652?fl=pl&fe=cm), a webinar on stateless Git, how concurrency works with multi-version concurrency control, and a first look at the backend GitLab is building on this foundation.

*The [object storage extension](https://lore.kernel.org/git/20261027-b4-pks-odb-extension-v4-0-5d28ca0ea1dc@pks.im/) and the storage refactorings were submitted by [Patrick Steinhardt](https://gitlab.com/pks-gitlab), and the [ODB transaction work](https://lore.kernel.org/git/20261016022901.3838402-1-jltobler@gmail.com/) by [Justin Tobler](https://gitlab.com/justintobler).*

## For everyday Git users

Here are the highlights of Git 2.98 everyday Git users will want to check out.

### A new tutorial and a guide to merge conflicts

Git's beginner tutorial has been rewritten from scratch. The new [gittutorial(7)](https://git-scm.com/docs/gittutorial) sticks to the handful of commands you need to create a repository, make commits and push them, and aims to take about an hour. There is also a new guide, [gitmergeconflicts(7)](https://git-scm.com/docs/gitmergeconflicts), that walks through resolving conflicts, and the pages for [git-merge(1)](https://git-scm.com/docs/git-merge), [git-rebase(1)](https://git-scm.com/docs/git-rebase), [git-cherry-pick(1)](https://git-scm.com/docs/git-cherry-pick), [git-revert(1)](https://git-scm.com/docs/git-revert), and [git-pull(1)](https://git-scm.com/docs/git-pull) now link to it.

Also, [`git status`](https://git-scm.com/docs/git-status) now tells you to run `git merge --continue` instead of [`git commit`](https://git-scm.com/docs/git-commit) once you've resolved the conflicts in a merge.

*These were written by [Julia Evans](https://jvns.ca/).  [gittutorial series](https://lore.kernel.org/git/pull.2248.v5.git.1793393787.gitgitgadget@gmail.com/)  [gitmergeconflicts series](https://lore.kernel.org/git/pull.2237.v5.git.1793018405.gitgitgadget@gmail.com/)  [status change patch](https://lore.kernel.org/git/pull.2249.v3.git.1791558823445.gitgitgadget@gmail.com/)*

### git-blame(1) skips reformatting commits by default

Many projects use a `.git-blame-ignore-revs` file to list commits that only reformat code. This lets blame skip those commits and point at commits that actually changed a line. Some forges already honor this file, but until now [`git blame`](https://git-scm.com/docs/git-blame) only did if you set `blame.ignoreRevsFile` in every clone. Git 2.98 reads the file automatically:

```shell
$ git blame app.py
^8dcfd7c (Alice 2026-10-01 10:00:00 +0000 1) def greet(name):
f0be87aa (Bob   2026-11-01 10:00:00 +0000 2)     return "Hello, " + name
$ git rev-parse HEAD >.git-blame-ignore-revs
$ git blame app.py
^8dcfd7c (Alice 2026-10-01 10:00:00 +0000 1) def greet(name):
^8dcfd7c (Alice 2026-10-01 10:00:00 +0000 2)     return "Hello, " + name
```

You can pass `--no-ignore-revs-file`, or set `blame.ignoreRevsFile` to an empty value, to see every commit again. Because the file now comes from the repository, its parser was also hardened.

*These [patches](https://lore.kernel.org/git/pull.2224.v6.git.1791922928.gitgitgadget@gmail.com/) were submitted by [Ravi Mistry](https://github.com/rmistry).*

### Conditional configuration by hostname

`includeIf` learns to match the machine's hostname. This comes in handy if you share one set of dotfiles between a work laptop and a personal one:

```ini
[includeIf "hostname:work-laptop-*"]
    path = ~/.gitconfig-work
```

Run [`git var GIT_HOSTNAME`](https://git-scm.com/docs/git-var) to see the name Git matches against.

*These [patches](https://lore.kernel.org/git/20261015105859.3184108-1-bellacaselli20@gmail.com/) were submitted by Isabella Caselli.*

### `@{p}` as shorthand for `@{push}`

`@{upstream}` has always had the short form `@{u}`. Now `@{push}`, the branch [`git push`](https://git-scm.com/docs/git-push) would update, has gained the short form of `@{p}`. With it, [`git log @{p}..`](https://git-scm.com/docs/git-log) shows the commits you haven't pushed yet.

*This [patch](https://lore.kernel.org/git/pull.2431.v2.git.git.1790927399813.gitgitgadget@gmail.com/) was submitted by [Harald Nordgren](https://github.com/HaraldNordgren).*

### git-history(1)

The still-experimental [git-history(1)](https://git-scm.com/docs/git-history) picked up `fixup` in Version 2.55 and `drop` in Version 2.56. Now it also has `squash`, which folds a range of commits into one without going through an interactive rebase. The new commit keeps the oldest commit's author. Git opens an editor so you can combine the messages, or you can pass `--no-edit` to keep the oldest message as it is. Any commits after the range are replayed on top:

```shell
$ git log --oneline
46e9269 Use the parser in the CLI
0af7f2d Parser: add tests
4dad999 Parser: fix typo
c88c8e6 Parser: handle empty input
eadcfad Add parser
$ git history squash --no-edit HEAD~4..HEAD~1
$ git log --oneline
0f2478c Use the parser in the CLI
7020881 Parser: handle empty input
eadcfad Add parser
```

All git-history(1) subcommands now also honor `commit.gpgSign` and accept `--gpg-sign`, so both the rewritten commits and the replayed ones are signed.

*`squash` was [submitted](https://lore.kernel.org/git/pull.2337.v15.git.git.1788900119.gitgitgadget@gmail.com/) by [Harald Nordgren](https://github.com/HaraldNordgren), and signing support was [submitted](https://lore.kernel.org/git/20261003134058.23494-1-git@5ouma.me/) by Souma.*

## For platform and infrastructure teams

Here are the highlights of Git 2.98 platform and infrastructure teams will want to check out.

### A `git log --follow` slowdown, and the fix

Git 2.56 [taught](https://gitlab.com/gitlab-org/git/-/commit/304812ed33) `git log --follow` to track a file's renames separately through each parent of a merge. That made the results more correct, but on large repositories with many merges it made the command far slower. A Git user first reported it on IRC. Patrick Steinhardt reproduced it on linux.git, where `git log --stat --follow -- include/linux/rsc_table.h` went from about 33 seconds in Git 2.55 to almost 8 minutes in 2.56 on his machine. He bisected it to the change and [forwarded the report](https://lore.kernel.org/git/as44NVKZA9C9S5ae@pks.im/) to the mailing list on October 13. A few days later, GitLab.com hit the same problem: the file history page started timing out on some large projects.

The author of the original change, Miklos Vajna, sent patches to speed it up. While reviewing them, Justin Tobler [benchmarked](https://lore.kernel.org/git/avOzVCHdGBNIG8sT@jtobler--20250820-SHC54/) the same command on linux.git:

```shell
Benchmark 1: git log --stat --follow -- include/linux/rsc_table.h (rev = 304812ed33 reverted)
  Time (mean ± σ):     23.493 s ±  0.645 s    [User: 23.001 s, System: 0.389 s]
Benchmark 2: git log --stat --follow -- include/linux/rsc_table.h (rev = 304812ed33)
  Time (mean ± σ):     335.883 s ±  4.866 s    [User: 333.773 s, System: 0.577 s]
Benchmark 3: git log --stat --follow -- include/linux/rsc_table.h (rev = v5)
  Time (mean ± σ):     38.688 s ±  0.379 s    [User: 38.081 s, System: 0.415 s]
```

The speedup (v5 above) helped a lot, but it was still more than 1.6 times slower than before the change. Justin suggested making the new behavior opt-in instead, and Patrick agreed, since that would get a fix out sooner. Miklos followed up with a patch that introduced the switch, and the speedup series was dropped in its favor. In Git 2.98, plain `--follow` behaves as it did before 2.56. If you want the more thorough rename tracking through merges and can accept the slowdown, you can get it with `git log --follow=merges`, or set `log.follow=merges`.

Once the fix reached GitLab.com, file history was fast again. On a copy of GitLab's own repository, the `git log --follow` runs behind the file history page are back to the speed they had before Git 2.56. For one file, that means 2.5 seconds, down from 5.5 seconds.

*The fix was [submitted](https://lore.kernel.org/git/avqyVuMvKeQshZYS@collabora.com/) by [Miklos Vajna](https://github.com/vmiklos), with review from [Justin Tobler](https://gitlab.com/justintobler), [Patrick Steinhardt](https://gitlab.com/pks-gitlab), and [Toon Claes](https://gitlab.com/toon).*

### Faster connectivity checks and commit-graph writes after fetch

After every fetch and push, Git checks that all objects reachable from the new commits are present. By default, it walks everything those commits reference, which is costly for large repositories. Git 2.98 adds an opt-in alternative, `transfer.connectivityCheck=incremental`. It compares each incoming commit's tree with its parent's and only looks into the parts that changed. It wins when new commits touch a small part of a big tree and can lose when there are many incoming commits, so there is also `auto`, which picks `incremental` for up to 1,000 incoming commits (tunable with `auto=<cutoff>`) and `full` otherwise. The default stays `full`.

Separately, with `fetch.writeCommitGraph` enabled, Git now updates the commit-graph using only the newly fetched commits instead of scanning every reference, which cuts the post-fetch time in repositories with many references.

*These patches were submitted by [Kristofer Karlsson](https://github.com/spkrka).  [faster connectivity check series](https://lore.kernel.org/git/pull.2211.v5.git.1792761119.gitgitgadget@gmail.com/)  [writeCommitGraph series](https://lore.kernel.org/git/pull.2239.v3.git.1791382977.gitgitgadget@gmail.com/)*

### A `receive-report` hook

`receive-report` is a new server-side hook. [git-receive-pack(1)](https://git-scm.com/docs/git-receive-pack) runs it after the references for a push have been updated, but before the status report goes back to the client. The hook reads that report on standard input, and the client gets whatever the hook prints instead. A server can use this to mark the whole push, or just some references, as failed when work that can only happen after the update goes wrong. Git doesn't roll back the reference updates, though, so this is only useful on servers that keep an update hidden until it's confirmed. At GitLab, we need it for the multi-version concurrency control backend we described above: There, a push creates a new version that only becomes final once some follow-up steps succeed, and the client should learn whether they did.

*This [feature](https://lore.kernel.org/git/20260910-758-introduce-hook-v10-0-06f9c506631c@gmail.com/) was submitted by [Karthik Nayak](https://gitlab.com/knayakgl).*

### Lazy fetching in trusted repositories

In a partial clone, Git fetches missing objects on demand from a promisor remote. [git-upload-pack(1)](https://git-scm.com/docs/git-upload-pack) won't do that while serving a repository, though, because the fetch could run commands from that repository's configuration and hooks. The new `uploadpack.lazyFetchTrusted` setting lets you name the repositories you trust enough to allow it. Add one entry per repository, using the absolute path to its git directory. For a non-bare repository at `/srv/repo`, that's usually `/srv/repo/.git`. A path ending in `/*` trusts every repository under that directory, and `*` trusts them all. Git reads this setting only from system or global configuration, so a repository can't mark itself as trusted:

```ini
[uploadpack]
    lazyFetchTrusted = /srv/git/*
```

*This [feature](https://lore.kernel.org/git/20261002082322.2682869-1-christian.couder@gmail.com/) was submitted by [Christian Couder](https://gitlab.com/chriscool).*

## Other changes

- **A page on Git's security boundary.** The new [gitsecurityboundary(7)](https://git-scm.com/docs/gitsecurityboundary) page lists what Git protects you against and what's left to you. That makes it easier to tell whether a problem you found is really a security vulnerability in Git. *[Written](https://lore.kernel.org/git/pull.2286.git.1793362370899.gitgitgadget@gmail.com/) by [Toon Claes](https://gitlab.com/toon) and [Johannes Schindelin](https://github.com/dscho).*
- **Shallow fetches with tags no longer download objects twice.** Since Git 2.51, a shallow fetch that also picked up tags could download the same objects twice, because Git didn't tell the server about the commits it had just received. Mitja Bezenšek [noticed](https://gitlab.com/gitlab-org/git/-/work_items/799) it when the fetches in their CI jobs got twice as slow. *[Submitted](https://lore.kernel.org/git/20261029-799-shallow-fetch-with-tags-v6-0-e6ddd5201def@gmail.com/) by [Karthik Nayak](https://gitlab.com/knayakgl).*
- **A fix for a rare corruption bug in the delta base cache.** When Git closed and freed a packfile, its entries stayed in the cache. If a new packfile then landed at the same memory address, Git could read the wrong data. It showed up during merges in repositories with many submodules. *[Submitted](https://lore.kernel.org/git/20261006-pks-packfile-stale-delta-base-cache-v2-0-69669a2fc6ce@pks.im/) by [Patrick Steinhardt](https://gitlab.com/pks-gitlab).*

## Read more

This article highlighted just a few of the contributions made by GitLab and the wider Git community for this latest release. You can learn about these from the [official release announcement](https://lore.kernel.org/git/xmqqa4lya7or.fsf@gitster.g/) of the Git project. Also, check out our [previous Git release blog posts](https://about.gitlab.com/blog/tags/git/) to see other past highlights of contributions from GitLab team members.
