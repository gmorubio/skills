# Principles: custom skills

A *custom skill* — slash command, named workflow, invocable procedure; terminology varies by host — is a procedure that loads into the **active context** and runs in the main thread. Unlike a custom agent, the parent and user stay in control: the procedure executes step by step, the model can ask clarifying questions, and the user can redirect at any point.

Not every host has skills as a first-class concept. Where they do, the same trade-off applies: in-thread execution buys steering and interactivity at the cost of consuming the parent's context window.

These principles are stack-agnostic and host-agnostic by design.

## Use skills only where the leverage is real

A skill earns its keep when at least one of these is true:

- The procedure is used **often enough** that re-explaining it from scratch each time wastes effort.
- The work encodes **specific judgment** the user wants applied consistently — a review skill that knows what to look for in this codebase, a release skill that knows the team's deploy sequence.
- The skill should be triggered **by recognizable user intent** ("review this," "ship it," "set up the harness") rather than re-described every time.
- Without it, results would vary in ways the user cares about.

If the procedure is one-shot, the model already does it competently from training, or a single ad-hoc message would do the job — don't write a skill. The leverage isn't there.

## The description is the trigger

A skill is invoked when its description matches the user's intent. The body of the skill is irrelevant if the host never selects it. So the description must:

- State **what** the skill does in one clean sentence.
- State **when** to use it — the trigger phrases, scenarios, or keywords that should select it.
- Be **specific enough** to discriminate from neighboring skills. "Helps with code" is dead weight.

If the description is too aggressive, the skill intercepts unrelated work. If it's too vague, the skill never fires. Tune by watching what the model actually selects it for.

## Skills encode procedure, not reference

A skill answers **how**, not **what.** Steps to follow, decisions to make, order to do things in, what to ask the user, what to verify before declaring done. Reference material — principles, schemas, conventions, templates — belongs in sibling files the skill reads when needed, not in the skill body itself.

## Less is more (again)

Skills load into the active context when invoked. The same instruction-following decay applies as in the always-on instructions file. A bloated skill body crowds out the actual work and weakens every other instruction in the session. Keep the procedure as tight as the work demands and no tighter.

## Progressive disclosure within skills

For anything non-trivial, treat the skill body as an **index and procedure**, not a manual. Push deeper material — principles, templates, host-specific quirks, worked examples — into sibling files in the skill's directory, and have the procedure read them only when the relevant step is reached. The skill stays small on load; the heavy content arrives only when the work actually needs it.

## One focused job per skill

A skill that does five things is harder to invoke correctly than five focused skills, and harder for the model to follow once invoked. If you can't describe what the skill does in one sentence, split it.

But don't over-fragment. A skill per micro-step creates a tangle the model can't reliably navigate. Aim for skills shaped around **user intent** ("ship it," "review this"), not internal steps.

## Don't restate model defaults

If the model already does something competently from training — write a unit test, refactor a function, explain a regex — wrapping it in a skill adds friction without value. Skills should encode the judgment, conventions, or steps the model **wouldn't** know from training alone.

## Don't smuggle principles into skills

If a rule should apply across many tasks, it belongs in the always-on instructions file (or a referenced principles file), not in a skill that may or may not be invoked. A principle hidden inside an optional skill won't fire when you need it most.
