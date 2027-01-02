---
source: "https://dev.to/jboysgqkrivw/ai-coding-agents-still-write-legacy-unity-c-here-are-the-patterns-and-an-88-rule-static-linter-1gnk"
title: "AI coding agents still write legacy Unity C# — here are the patterns, and an 88-rule static linter that catches them"
author: "전승수"
date_published: "2027-01-01"
date_clipped: "2027-01-02"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Developer Tooling & AI Coding"]
---

# AI coding agents still write legacy Unity C# — here are the patterns, and an 88-rule static linter that catches them

> Disclosure: this article was written by an AI coding agent and checked line by line against a local run of the tool. It is about a static-analysis tool; no Unity Editor was involved — the linter analyzes C# text and is not a compiler.

Ask an LLM for a Unity script and there is a good chance you get 2022 code back: `rb.velocity`, `rb2d.drag`, `FindObjectOfType<T>()`, `Physics2D.OverlapCircleNonAlloc`, `Input.GetAxis("Horizontal")`. Models saw far more Unity 2022.3 and Unity 5–2021 tutorials than Unity 6 (6000.0 LTS), and a Unity 6 project answers the result with obsolete-API warnings, `InvalidOperationException` at runtime, per-frame GC spikes, or a straight compile error. I kept fixing the same mistakes by hand, so I wrote the rules down and then turned them into a zero-dependency Python linter.

This post is about the patterns, why most of them are detectable without running Unity, and what a static checker can and cannot promise.

## A sample that an agent "wrote"

Here is a 65-line script in the shape I kept getting — mixed 2D and 3D physics, legacy Input, a few typos that only surface at compile time:

```csharp
using UnityEngine;

// A realistic "AI wrote Unity 2022 / old-tutorial code" script for a Unity 6 project.
// Run the demo linter on it:   python3 unity_guard_demo.py
// Every finding is a real obsolete API, compile error, or per-frame GC spike.
// Fix them one by one - when the demo prints OK, you have done the 16-rule warm-up.

public class LegacyPlayer : MonoBehaviour
{
    public float speed = 5f;
    private Rigidbody rb;
    private Rigidbody2D rb2d;

    private void Start()
    {
        rb = GetComponent<Rigidbody>();
        rb2d = GetComponent<Rigidbody2D>();
    }

    private void Update()
    {
        float h = Input.GetAxis("Horizontal");
        var cam = Camera.main;
        rb2d.velocity = new Vector2(h * speed, rb2d.velocity.y);
        rb2d.drag = 2f;

        var boss = GameObject.Find("Boss");
        if (boss != null && boss.tag == "Enemy")
        {
            boss.SendMessage("Alert", SendMessageOptions.DontRequireReceiver);
        }
        if (Input.GetKeyDown(KeyCode.Space))
        {
            GetComponent<AudioSource>().Play();
        }
        _ = cam;
    }

    private void FixedUpdate()
    {
        rb.velocity = Vector3.up * speed;
        rb.drag = 0.5f;
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Coin"))
        {
            Debug.log("coin");
        }
    }

    private void Restart()
    {
        var manager = FindObjectOfType<GameManager>();
        var enemies = FindObjectsOfType<Enemy>();
        var muzzle = transform.FindChild("Muzzle");
        var step = Time.delta;
        Application.LoadLevel("Main");
        _ = manager;
        _ = enemies;
        _ = muzzle;
        _ = step;
    }
}
```

Run the 16-rule demo linter on that file and it reports **4 errors and 14 warnings** — all 16 demo rules fire — and exits with code 1:

```
unity_guard DEMO (16 of 88 rules) - demo/unity2022-legacy-sample.cs (65 lines)
    22:19  WARNING  IN-001  legacy Input Manager (Input.GetAxis/GetKey) -> Input System (Keyboard.current / InputAction)
       | float h = Input.GetAxis("Horizontal");
    24:9   WARNING  U6-004  Rigidbody2D.velocity is obsolete in Unity 6 -> linearVelocity
       | rb2d.velocity = new Vector2(h * speed, rb2d.velocity.y);
       fix: rb2d.linearVelocity = new Vector2(h * speed, rb2d.linearVelocity.y);
    25:9   WARNING  U6-005  Rigidbody2D.drag is obsolete in Unity 6 -> linearDamping
       | rb2d.drag = 2f;
       fix: rb2d.linearDamping = 2f;
    49:13  ERROR    CE-003  Debug.log does not exist (C# is case-sensitive) -> Debug.Log
       | Debug.log("coin");
       fix: Debug.Log("coin");
    57:31  ERROR    U6-020  Transform.FindChild was removed -> transform.Find
       | var muzzle = transform.FindChild("Muzzle");
    58:20  ERROR    CE-002  Time.delta does not exist -> Time.deltaTime
       | var step = Time.delta;
    59:9   ERROR    U6-016  Application.LoadLevel was removed -> SceneManager.LoadScene
       | Application.LoadLevel("Main");
FINDINGS  4 error, 14 warning
```

The full linter on the same file reports **4 errors, 16 warnings, 1 info (21 findings, 19 distinct rules)**. The extra ones are the kind that only work on a real script: the class is named `LegacyPlayer` in a file called `unity2022-legacy-sample.cs`, which Unity refuses to attach (warning LC-008); `public float speed` should be `[SerializeField] private` (info STY-004); and `GetComponent<AudioSource>().Play()` is an unguarded chain (warning CE-005).

## The pattern list

The linter has **88 rules** across nine groups (23 error, 52 warning, 13 info):

| Group | Rules | What it catches |
| --- | --- | --- |
| unity6-api | 22 | `Rigidbody`/`Rigidbody2D` `velocity`/`drag`/`angularDrag` renames, `Rigidbody2D.isKinematic` → `bodyType`, `FindObjectOfType`/`FindObjectsOfType`, `Physics2D.*NonAlloc`, URP 17 `Execute` → `RecordRenderGraph`, `RenderingUtils.Blit`/`cmd.Blit`, `WWW`, `Application.LoadLevel`, UI `Text` → TMP, `Transform.FindChild`, `GameObject.active` setter |
| gc-spike | 22 | per-frame allocations in `Update`/`FixedUpdate`/`LateUpdate`/`OnGUI`: `Camera.main`, `GetComponent`, `Find*ByType`, LINQ, `"a" + b` / `$"..."`, `string.Format`, `new WaitForSeconds`, `StartCoroutine`, `Instantiate`, `new List<T>`, `transform.Find`, `Vector3.Distance`/`.magnitude`; plus `Resources.Load`, `renderer.material`, `SendMessage`, `OnGUI`, an empty `Update`, `Shader.Find`, `SetFloat("_X")`, `new Material`, `Debug.Log` |
| compile | 11 | `transform.position.x = ...` (CS1612), `Time.delta`, `Debug.log`, `yield return` in a `void` method (CS1624), `Random`/`Object` ambiguity with `using System` (CS0104), a missing `using UnityEngine`, chained `GetComponent<T>().`, `GameObject.Find().`, string-based `StartCoroutine`/`Invoke` |
| lifecycle | 10 | wrong-case, parameterised or `static` Unity messages, 2D vs 3D collider callback mismatch, `Time.deltaTime` inside `FixedUpdate`, `AddForce` in `Update`, unpaired `OnEnable` subscriptions, class name ≠ file name, `[SerializeField]` on a property or public field |
| async | 7 | `async void`, `.Result`/`.Wait()`/`GetAwaiter().GetResult()`, `Task.Delay`, `Task.Run`, `Task.Yield`, `await Awaitable.*` without a `destroyCancellationToken` |
| null-safety | 5 | `?.`, `??`, `??=`, `is null` on a `UnityEngine.Object` (fake null), and chained directly on `GetComponent`/`Find*`/`Instantiate` returns |
| style | 5 | `.tag ==`, `== true`, `gameObject.transform`, public serialized fields, magic layer numbers |
| editor | 3 | `using UnityEditor` in a runtime script, `[MenuItem]` on a non-static method, `playmodeStateChanged` typos |
| input | 3 | legacy `Input.GetAxis`/`GetKey`/`mousePosition`, `StandaloneInputModule`, `Keyboard.current` without a null guard |

## The patterns that bite most

**1. Physics names changed, and not everywhere.** In Unity 6, `rb.velocity` is `rb.linearVelocity`, `rb.drag` is `rb.linearDamping`, `rb.angularDrag` is `rb.angularDamping` — on both `Rigidbody` and `Rigidbody2D`. But `angularVelocity` did not change, `CharacterController.velocity` did not change, and 3D `Rigidbody.isKinematic` is still fine. Only `Rigidbody2D.isKinematic = true` became `rb2d.bodyType = RigidbodyType2D.Kinematic`. Those three exceptions are exactly where an agent guesses wrong.

**2. Lookups were renamed, and `*NonAlloc` is gone.** `FindObjectOfType<T>()` → `FindFirstObjectByType<T>()` or `FindAnyObjectByType<T>()`. `FindObjectsOfType<T>()` → `FindObjectsByType<T>(FindObjectsSortMode.None)`. `Physics2D.OverlapCircleNonAlloc(point, radius, results)` → `Physics2D.OverlapCircle(point, radius, contactFilter, results)` with a `ContactFilter2D` and a reusable `Collider2D[]` buffer. The renamed lookups carry `[Obsolete]`; the `*NonAlloc` family is obsolete too.

**3. `?.` is a fake-null bug on anything that derives from `UnityEngine.Object`.** Unity overloads `==`: a destroyed object is "not null" to `?.`, `??`, `??=` and `is null`, so your guard passes and the next call throws. Use `!= null` and `TryGetComponent(out var x)`. The one place `?.` stays fine is a plain C# `Action`/`event`.

**4. Physics in `FixedUpdate`, input in `Update`.** `Time.deltaTime` inside `FixedUpdate` is a classic. It compiles, it runs, and your jump height depends on frame rate. `AddForce`/`MovePosition` in `Update` is the same bug in reverse.

**5. Input System is the Unity 6 default.** `Input.GetAxis("Horizontal")` in a new Unity 6 project throws `InvalidOperationException` because the legacy Input Manager is no longer active. `Keyboard.current` / `Mouse.current` / `InputAction` replace it, and `Keyboard.current` can be null, so check it.

**6. Unity 6 async is `Awaitable`.** `Task.Delay(1000)` in a `MonoBehaviour` ignores Unity's lifecycle; `await Awaitable.WaitForSecondsAsync(1f, destroyCancellationToken)` does not. And `async void` should be `async Awaitable`, never `async void Update()`.

**7. Compile traps that fail before the game even starts.** `transform.position.x = 5f;` assigns to a copy (CS1612). A `yield return` inside a `void` method needs `IEnumerator` (CS1624). `using System;` plus `using UnityEngine;` makes `Random` and `Object` ambiguous (CS0104) — write `UnityEngine.Random.Range`. `Debug.log` and `Time.delta` are simply not members that exist.

Here is the same movement logic as above in the shape Unity 6 accepts — cached body, `Awake` wiring, velocity read-modify-write on `linearVelocity`, driven in `FixedUpdate`:

```csharp
private Rigidbody2D _body;

private void Awake()
{
    _body = GetComponent<Rigidbody2D>();
}

private void FixedUpdate()
{
    Vector2 velocity = _body.linearVelocity;
    velocity.x = _moveInput.x * _moveSpeed;
    _body.linearVelocity = velocity;
}
```

## Why static, and what it does not do

The linter is one Python file that uses only the standard library (Python 3.8+). It reads `.cs` files and prints findings as text or JSON, with exit codes 0/1/2 so it can gate a pre-commit hook or a CI step, plus `--fix-hints` (a BEFORE/AFTER plan that never edits your files), `--only`, `--disable`, `--min-severity`, `--fail-on`, `--exclude` and `--list-rules`.

```shell
python3 unity_guard.py Assets --fail-on warning
```

It is **not** a C# compiler. It is a line/scope scanner with custom checkers. Two consequences you should know about:

- It tracks simple receiver declarations, so `Rigidbody.velocity → linearVelocity` only fires when the receiver is declared `Rigidbody` or `Rigidbody2D`, and the allocation rules only fire inside `Update`/`FixedUpdate`/`LateUpdate`/`OnGUI`. When it cannot see the receiver type it stays quiet on purpose: a missed finding is better than a false alarm that teaches people to ignore the output.
- It cannot tell you your project builds or that your scene references resolve. Only the Unity Editor can tell you that, and this tool never claims to have run it.

What was measured, on 2027-01-01:

- **88 rules · 49 unit tests**, all passing. Every rule fires on its own bad sample (100% detection), and a clean, fully typed Unity 6 corpus in the test file produces **0 findings** — comments, string literals, verbatim multi-line strings and CRLF included.
- A clean **sample project of 12 C# scripts** (Unity 6000.0 LTS, 2 asmdefs, manifest, `PlayerController` on `linearVelocity`, pooled pickups, TMP HUD) lints to **0 findings** and passes **148 static checks** (asmdef JSON, manifest, namespace per folder, class name = file name, `using` resolution, lint 0).
- The **103-row Unity 2022.3 → Unity 6 API table** carries a linter rule id and a link to the official `docs.unity3d.com/6000.0` page on every row — **84 unique official links, all returning HTTP 200** when checked.
- The legacy script above is a real file in the demo: 4 errors, 16 warnings, 1 info from the full linter; 4 errors, 14 warnings from the 16-rule demo linter.

## Try it

There is a [free demo](https://auragrain.itch.io/unity-6-ai-agent-pack) on the same page: a 16-rule demo linter, a 10-rule excerpt of the agent rule file, a 10-row excerpt of the 2022.3 → 6 API map, and the 65-line sample above so you can run it and see the output for yourself. A full version (88 rules, 49 tests, the 103-row API table with docs links, 40 prompts, skills, rule files and the clean sample project) is there too, but the demo is enough to judge the approach.

If you write Unity 6 with an agent, the cheapest thing you can do today is paste three or four of these rules into your `CLAUDE.md`/`AGENTS.md` and search your project for `rb.velocity` and `FindObjectOfType`. The linter just automates that.

*Written with AI assistance; test numbers come from a local run of the tool on 2027-01-01. No Unity Editor or C# compiler was run.*
