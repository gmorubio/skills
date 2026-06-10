# Principles: custom agents

A *custom agent* — subagent, delegated agent, whatever the host calls it — is a scoped, named worker the main thread can dispatch to. The defining feature is **context isolation**: the agent runs with its own context, does some work, and returns a single result. The parent never sees the intermediate reads, tool calls, or reasoning.

Not every host has this primitive. Where it exists, the same trade-off applies: isolation buys parent-context cleanliness at the cost of mid-flow steering.

These principles are stack-agnostic and host-agnostic by design.

## Use agents only where the leverage is real

A custom agent earns its keep when at least one of these is true:

- The task involves heavy exploration that would otherwise pollute the parent's context with intermediate file reads and tool results.
- The task is **well-scoped and independently verifiable** — there is a clear definition of "done."
- Multiple sub-tasks are independent and can run **in parallel.**
- The work calls for a different framing or expertise than the parent's current one (e.g. a reviewer agent that approaches code skeptically by default).

If none of these is true, just do the work in the main thread. Wrapping a single tool call in an agent is pure overhead.

## Don't agent-ify work that needs steering

Agents are fire-and-forget. The parent dispatches, the agent works, the result comes back. The user cannot redirect mid-flow. So don't reach for an agent when:

- The user is likely to want to course-correct partway through.
- You'd want to inspect intermediate decisions before they commit to action.
- The work writes files and you'd want per-file approval.

These belong in a skill — or in the main thread — not in an agent.

## Briefs must be self-contained

Context isolation cuts both ways. The agent starts with no knowledge of the conversation that dispatched it. Anything load-bearing — file paths, line numbers, prior findings, the actual goal, what counts as done — must be **in the prompt.** Never write "based on what we discussed, fix the bug." Write the file path, the symptom, the suspected cause, and what the agent must verify before declaring success.

## Trust but verify

An agent's summary describes what it intended to do, not necessarily what it did. For agents that write or edit files, check the actual changes against the summary before reporting work as complete.

## One sharp purpose per agent

The leverage of a custom agent is that it encodes specific judgment for a specific kind of task — code review, migration planning, security audit, dependency triage. Vague "general helper" agents collapse into the catch-all and never trigger. If you cannot state the agent's purpose in one sentence, do not define it.

## Minimum tool scope

Give each agent the smallest tool set it actually needs. Granting every agent every tool wastes context and creates surprising side effects (an audit agent that can also push to a remote, a researcher that can also delete files).

## Prefer existing skills over re-implementation

If a skill already encodes the procedure an agent would need to follow, point the agent at that skill instead of rebuilding the procedure inline. This applies in two places:

- **At design time:** before defining an agent for a workflow, check whether an existing skill already covers it. If a skill covers the entire workflow, you probably don't need the agent at all. If it covers part of it, the agent's brief should invoke or follow the skill rather than re-state the same procedure.
- **At runtime:** the agent's prompt should explicitly tell it to use available skills when the task overlaps with one. Without that nudge, agents tend to re-derive procedures from scratch and produce results that drift from skill-driven runs.

Skills are where consistent, refined judgment lives. An agent that re-implements that judgment ad-hoc throws away the leverage.

## Agent or skill?

Quick heuristic when choosing between the two:

- **Agent:** delegate-and-isolate. Parent dispatches a scoped task and gets back a report. Best for research, parallel work, and well-defined independent sub-tasks.
- **Skill:** procedure-in-main-thread. The user and model stay in control while the procedure runs. Best for interactive workflows where mid-flow steering and incremental approval matter.

If a workflow genuinely needs both — heavy exploration plus interactive steering — write it as a skill that delegates the exploration to an agent.
