---
source: "https://dev.to/juegostudiosofficial/automating-nightly-unity-android-builds-for-a-team-in-india-an-eight-point-ci-checklist-3b13"
title: "Automating Nightly Unity Android Builds for a Team in India: An Eight-Point CI Checklist"
author: "Juego Studios"
date_published: "2026-11-29"
date_clipped: "2026-11-30"
category: "Game Development / Unity"
source_type: "rss"
secondary_categories: ["DevOps & CI/CD"]
---

# Automating Nightly Unity Android Builds for a Team in India: An Eight-Point CI Checklist

Source: https://dev.to/juegostudiosofficial/automating-nightly-unity-android-builds-for-a-team-in-india-an-eight-point-ci-checklist-3b13

When a Unity mobile team is split between a client in one city and developers in India, the nightly build becomes the main thing everyone shares. Producers test it over breakfast, QA files bugs against it, and the client judges progress by it. If it breaks quietly, a whole day of feedback is lost. Here is the checklist we'd want settled before automating nightly Android builds for a distributed team.

## 1. Pin the Unity version and modules in the repo

Record the exact editor version (for example in `ProjectSettings/ProjectVersion.txt`, which Unity already writes) and treat changing it as a reviewed decision, not something one developer does on a Friday. The build machine should install exactly that version plus the Android Build Support module, SDK, NDK and JDK it expects. "Works on my machine" usually means two different editor patches.

## 2. Build from a script, not from the editor menu

Write a small static build method that sets the scenes, scripting backend, target architectures and output path, and call it with `-batchmode -executeMethod`. If the build only works when someone clicks through Build Settings, it can't be automated or reproduced.

## 3. Keep signing keys off laptops

Store the release keystore and its passwords as secrets on the CI system, and use a separate debug or upload key for nightly builds. Decide who can rotate them and write it down. Losing access to a signing key is a far bigger problem than a slow build.

## 4. Version every build automatically

Generate the `bundleVersionCode` from the CI build number and stamp the commit hash into a visible place, such as the settings screen. When a tester in another time zone reports a bug, the first question should be answerable from a screenshot.

## 5. Cache the Library folder, carefully

A clean Unity import can take a long time on a large project. Caching the `Library` folder between runs speeds things up dramatically, but key the cache on the Unity version and package manifest so a stale cache doesn't produce strange results after an upgrade.

## 6. Fail loudly and to the right people

A broken nightly should post to the team's shared channel with the failing step and the last few log lines, and tag whoever merged since the last green build. Silence is the worst outcome: the team in India finishes for the day, the client wakes up to nothing, and nobody knows why.

## 7. Time the build around the overlap

Schedule the nightly so it finishes before the team that tests it starts work, and leave enough time for one fix-and-rebuild during the hours both sides are online. We wrote more about planning that shared window in [a weekly review rhythm across the IST overlap](https://gamedev.net/blogs/entry/2298708-working-across-the-ist-overlap-a-weekly-review-rhy/).

## 8. Smoke-test the artifact, not just the build

A build that compiles can still crash on launch. Add an automated step that installs the APK or AAB on at least one emulator or low-end test device, launches it and checks it reaches the main menu. It catches missing scenes and broken asset bundles before a human does.

None of this needs an elaborate DevOps setup; a single build machine and a few scripts cover most of it. If you're looking for a team in India to build or support a Unity mobile project, Juego Studios is a [Unity game development company](https://www.juegostudio.com/unity3d-game-development) that works with studios and publishers on exactly this kind of shared pipeline.
