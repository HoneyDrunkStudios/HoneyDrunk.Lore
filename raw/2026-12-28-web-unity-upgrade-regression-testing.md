---
source: "https://oceanviewgames.co.uk/blog/posts/unity-upgrade-regression-testing"
title: "Testing a Unity Upgrade: What a Successful Build Does Not Prove"
author: "David Edgecombe"
date_published: "2026-12-15"
date_clipped: "2026-12-28"
category: "Game Development / Unity"
source_type: "web"
discovered_via: "https://dev.to/oceanviewgames/testing-a-unity-upgrade-what-a-successful-build-does-not-prove-3e55"
---

# Testing a Unity Upgrade: What a Successful Build Does Not Prove

## The editor opening is the start, not the finish

A Unity project that opens in a newer editor can look reassuring. The Console is quieter, scripts compile and the first scene runs. None of that proves that a player will get the same experience as before the upgrade. Legacy code, shaders and packages may behave differently without showing a straightforward error.

That is why our migration work moves from critical compile fixes to package and shader checks, then a gameplay playthrough and testing on the devices the game actually supports, the same order we follow when [taking over an existing Unity project](https://oceanviewgames.co.uk/blog/posts/taking-over-existing-unity-project). The order matters. You need a stable project before you can sensibly look for smaller behavioural differences.

The test plan should start with what the player could lose: progression, purchased content, saved games, reliable controls or a stable session. Those risks deserve more attention than purely cosmetic warnings.

## Make the old version your reference

If a known-good build is available, preserve it and use it to compare behaviour. Keep notes of important game flows: opening the game, completing a level, saving, loading, entering a new scene and using any online or monetisation features. A reference build cannot reveal every original defect, but it can help show whether a migration introduced a difference.

A test checklist is only useful if it names the actions and expected results. 'Test saving' is vague. 'Complete a level, exit, reopen and confirm the unlock is still present' is something another developer can repeat.

For a very large game, agree representative paths and clearly state what remains untested. A limited engagement should not quietly imply full regression coverage. Unlike an initial project takeover check, a release-focused regression plan should also identify who owns each test, which build was used and what evidence the client needs before sign-off.

## Shaders and packages are a separate risk

Older projects may depend on packages that were discontinued or replaced. A package might compile yet behave differently in a production build. Shaders may change appearance or render incorrectly after an engine or pipeline change.

We work through affected dependencies rather than assuming Unity's automatic API Updater and package upgrades can make every decision correctly. Where a package must be replaced, document what functionality the old one provided and how the replacement has been checked.

The more dependencies and historical customisations a project carries, the more testing paths it may create. We moved [Nova Blast](https://oceanviewgames.co.uk/projects/novablast) from Unity 2019 to Unity 6 in about a week. [When Ski Lifts Go Wrong](https://oceanviewgames.co.uk/projects/when-ski-lifts-go-wrong) started from Unity 2018, with Odin Inspector and custom shaders to update, and relied on side-by-side play comparisons with the original to confirm that gameplay stayed consistent.

## Test where the game will ship

The last major phase is real-device testing. Mobile titles should be checked on agreed Android and iOS devices, not only in the editor or a desktop simulator. Store SDKs, touch controls, memory use and platform-specific rendering can behave differently outside development.

Record which build, device and operating-system version were tested. For performance changes, use like-for-like measurements where possible. If the team only observed an improvement but did not capture a repeatable benchmark, describe it as an observation, not a published performance result.

Finally, leave the client with a clear summary of what was tested, which issues were fixed, and which risks remain. A release decision should be based on known coverage rather than the words 'upgrade complete'.

## Make a regression checklist that can actually be repeated

Write test cases around player actions and observable results. A useful checklist is specific: launch a fresh install, finish the tutorial, save progress, close the app, reopen it and confirm the expected state. If the game has levels, pick representative examples that exercise its unusual mechanics. If it includes adverts or purchases, test those flows in the supported test environment.

Keep screenshots or short recordings where behaviour is difficult to describe. When a difference is found, the team can compare it with the original version instead of guessing what was intended. The baseline does not need to be elaborate; it needs to be clear enough that somebody else can reproduce the check.

For each issue, record severity and whether it blocks release. A visual change in a rarely used menu and a broken save system should not compete for attention as if they were equivalent.

## Who should approve the final build?

The development team can confirm the checks it ran, but the client is often best placed to say whether the updated game still feels like the original. Agree who will carry out acceptance testing and what they will receive: the build, a summary of fixed issues, the regression checklist and the known limitations.

A short acceptance period can reveal details a developer does not know are important, such as a particular control timing or a level interaction the original team relied on. The goal is to find those differences while there is still time to address them.

Where the work is destined for stores, acceptance should be separate from any external platform approval. Passing internal QA does not guarantee approval by an app store or console programme.
