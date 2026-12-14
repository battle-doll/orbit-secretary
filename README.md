# Orbit Secretary (궤도 조정자)

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [Русский](README.ru.md)

**0.3.2 · battle-doll** · [Windows / macOS / Linux](docs/PLATFORM_SUPPORT.md)

On Windows, macOS or Linux, enable the skill and start a new conversation. Try “$orbit Summarize the tasks you can read. Do not send anything.” If the host lacks task tools, paste a status update for a text-only summary. Python is only needed for the separate source demo.

**Your Codex tasks. One conversation. Your direction.**

> When countless tasks follow their own orbits, Orbit watches, weighs the choices and adjusts their courses to help them avoid collisions.

![Orbit Secretary: one conversation for observing, discussing and coordinating selected tasks](assets/social-card.png)

Orbit is a secretary for people who run several long Codex tasks. Get the essentials in one conversation, decide what deserves attention, and ask Orbit to carry your direction to the tasks you select.

## What Orbit helps you do

- **Catch up in one place.** See what changed, what finished and what is waiting for a decision without opening every conversation.
- **Choose where to spend your time.** Compare priorities, dependencies and expected benefit against the effort still needed.
- **Carry decisions into the work.** Set limits on time and follow-ups, then delegate agreed instructions to selected tasks.

## Observe · Discuss · Act

| Mode | What you can ask for |
|---|---|
| **Observe — get a briefing** | Lead with progress, meaningful blockers and decisions for you. Important failures and uncertainty stay visible. Reading and reporting alone do not send instructions to your tasks. |
| **Discuss — choose a direction** | Compare next steps, architecture choices and whether more effort is worthwhile. You choose which tasks to coordinate and how. |
| **Act — coordinate selected tasks** | By default, Orbit sends your instruction once and reports the handoff. Ask it to verify the result if you need evidence of completion. |

Ask for details, evidence or the full available task list when needed. One detailed request does not change the concise default for later replies.

## Choose when Orbit should report back

```text
$orbit Send the selected task one request to run the tests. Just confirm the handoff.
```

```text
$orbit Ask the selected task to run the tests once. Within five minutes, check which tests passed on the requested commit.
```

The second request keeps Orbit in the current conversation until it can verify the result, reaches a blocker or runs out of time. A result from a different commit leaves this check open. If you stop the check, Orbit reports what it already knows.

Orbit replies in your language and preserves task names, version numbers and error codes. Ask for a specific language to change the reply.

## Get started

After installing Orbit, open a Codex conversation or project where you want to receive your briefings. Call `$orbit` there:

```text
$orbit Give me a briefing on today's work and the decisions that need my attention.
```

Then continue naturally:

```text
Orbit, which of these tasks should I look at first, and why?
Orbit, compare continuing this task with reducing its scope.
Orbit, ask the task we just selected to organize its pending decisions. Send that instruction once.
```

1. **Read the briefing.** The first report starts at midnight in your timezone. Later reports use the last confirmed report as their starting point. Orbit tells you which information it could not collect.
2. **Select the work to coordinate.** Choose a task from the briefing or name the task you mean. Orbit identifies the target before sending anything.
3. **Set the boundaries.** Agree on the objective, permitted actions, time limit and number of sends. Specify whether you want a receipt or a verified result.

You can also use Orbit only for briefings and discussion. Delegating follow-ups is optional.

**Does Orbit do the work itself?**

Orbit handles quick answers, status, priorities and handoff updates directly. Benchmarks and work estimated to take **1 minute or more** normally go to another worker. Work estimated at **10 minutes or more** is handed off; if there is no authorized way to do that, Orbit prepares the handoff and explains what is missing instead of doing the long job itself.

For unavoidable direct work estimated at 1 to under 10 minutes, Orbit briefly explains why and limits the scope. Your later explicit request to do a particular job directly takes precedence. These thresholds are work estimates, not timers or schedules. Orbit creates a new task in your task list only when you explicitly ask.

## Use a name that suits you

After calling `$orbit`, you can give Orbit a nickname in that conversation. Start a new conversation with `$orbit` again before using the nickname.

## What to expect

- **You choose the scope.** Orbit coordinates the tasks you select. It does not make decisions or grant approvals reserved for you.
- **Coordination runs in the current conversation.** Unattended, recurring background management is not included.
- **Turning the plugin off does not retract work already sent.** Already delivered instructions and running tasks are not automatically cancelled. Use Codex's task controls when you need to stop a running task.
- **Available features depend on your Codex environment.** Reading and coordinating other tasks requires Codex to provide those tools. If a feature is unavailable, Orbit explains the limitation and can help with material you provide.
- **A sent instruction is not a completed task.** Orbit reports delivery, the task's response and confirmed results separately. Missing information stays visible.

See [feature details](docs/PUBLIC_SCOPE.md) for more about reporting and delegation.

## Platforms, cost and privacy

Orbit is designed for Codex environments on **macOS, Windows and Linux**. Use it directly in Codex without setting up a separate service.

Briefings and follow-ups use your Codex usage allowance. ROI discussions make assumptions explicit and account for the time and cost of coordination itself.

Orbit has no separate publisher-operated backend or telemetry service. Task content is processed through Codex and your configured model; reports remain in the conversation or in a workspace you choose.

[Privacy](docs/PRIVACY.md) · [Support](docs/SUPPORT.md) · [Terms](docs/TERMS.md) · [MIT license](LICENSE)

An independent plugin, not an official OpenAI product.
