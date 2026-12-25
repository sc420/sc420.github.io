+++
title = "Daily AI workflow"
date = 2026-12-23
updated = 2026-12-23
+++

With near-infinite AI tokens at work, the bottleneck has shifted from the model to the developer. The hard part is no longer getting AI to write code. It is keeping the **quality** high when output scales up.

Here is how I actually use AI every day to ship faster without the AI burnout.

---

## Output is the next reader's input

We used to complain about AI being dumb. Not anymore. Agents now catch edge cases that a team can miss even after staring at the code all day.

The real trap happens when raw AI output gets passed downstream without editing:

| Handoff                 | What goes wrong                                                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AI code to next AI**  | Skip reading the code changes and miss unnecessary code. The next fresh chat assumes it is important and builds on top of it, creating a snowball. |
| **AI spec to human**    | A bloated wall of text makes teammates skim or feed it to their own AI, dropping key details along the way.                                        |
| **AI writing to human** | Once a teammate spots AI-ish phrasing in an email or code review comment, they put on skeptical glasses for everything else you wrote.             |

AI defaults to walls of text and formal filler because of how it was trained. I fight that with three layers: a baseline tone skill, reusable slash commands, and knowing when to turn them off.

### 1. Kill AI smells with a tone skill

I use this `dev-communication-style` skill across my personal Gemini and Grok Build (formerly Cursor) at work:

````markdown
# Developer communication style

Text in the codebase and in team chat should read like a teammate typed it, not like polished AI output.

- **Short and direct.** Short sentences, plain words, straight to the point.
- **No formal transitions.** Start with the point. No "furthermore", "additionally", or "moreover".
- **Commas and periods only.** No em dashes (—) and no semicolons. Split the sentence or use a comma instead.

## Example

```text
before: This change refactors the config loader; additionally, it introduces caching — which should improve startup time.
after:  Refactored the config loader and added caching. Startup should be faster now.
```
````

### 2. DRY prompts into slash commands

A tone skill alone is not enough. I still caught myself typing "make this shorter" or "get to the point" over and over. Patching paragraphs one by one also creates a whack-a-mole effect where the whole doc feels inconsistent.

So I applied DRY[^dry] and bundled my recurring edits into a `slash-commands` skill:

```markdown
# Slash commands

This file follows `/skim`.

## Reply modifiers

- **`/aha`:** Build the right mental model. Drop fluff, and weave in the why and the consequence so the idea clicks fast.
- **`/critic`:** Anticipate pushback. Build the argument for a skeptical reader and leave no logical holes.
- **`/tldr`:** Absolute minimalism. No prose. Output only the raw code, the exact steps, or the bare answer.
- **`/scan`:** Optimize for fast visual parsing. Short bullets, tables, and structured markdown over long paragraphs.

## Document modifiers

- **`/skim`:** Structure the whole doc for fast skimming and `Ctrl-F`.
  - Ask first who the audience is and what lives in other docs, if context is not clear.
  - Write for the audience's mental model, layering sections and naming headings so each reader knows what to enter or skip.
  - Lead with the takeaway, or skip the intro when a list or table speaks for itself.
  - Drop filler, repeated explanations, details owned by other docs, and anything the audience or a fresh agent can reliably infer.
  - Pick layouts that scan fast over prose walls, and add an example only when it speeds up skimming.
  - Reuse one exact name everywhere a concept appears, so readers can `Ctrl-F` to every mention instead of hunting.
  - Keep structure uniform and brief across sibling sections and recurring concepts, so any break in length or format flags what needs attention.

## Interaction modifiers

- **`/grill-me`:** Interview the user relentlessly about every part of their plan until you both share the same understanding. Walk each branch of the design tree and resolve dependencies between decisions one at a time. If the codebase can answer a question, explore it instead of asking. Give a recommended answer with every question.
- **`/measure`:** Never assert a claim that can be tested. Run it first. A failed first attempt is not proof that something is impossible, so chase the root cause. If something truly cannot be verified, label it "unverified" and say exactly how it could be tested.
```

Now I can steer an entire doc in one line:

```text
Let's /skim the whole doc, make section 2 slightly /aha, and /scan me the result section.
```

When that still feels a bit robotic, I just add a quick tone nudge:

```text
Make it slightly blunt and not lecturing.
```

One underrated bonus of `/skim`: reusing one exact term everywhere makes a doc `Ctrl-F` friendly for humans, and it also helps the AI. Consistent naming removes ambiguity for transformer[^transformer] attention and produces cleaner output.

### 3. Know when to leave it AI-ish

This is not about pretending I hand-typed everything. It is about **signifiers**[^signifier].

AI-ish phrasing signals "this was automated". That is fine for an automatic release notification because everyone already expects a bot to send it. It sends the wrong signal in a formal release approval request to a teammate.

I always ask myself who is reading next.

---

## Let agents handle the glue work

Using AI to write code is common sense now. The bigger win for me is handing off the tedious ops work I used to do by hand:

- **Pre-review merge requests:** Instead of waiting 3 minutes for an agent to inspect files when I open my laptop, a tiny Python loop in `tmux` wakes up a background agent hourly and drops the initial review into a markdown file.
- **Catch systemic CI[^ci] slowdowns early:** A background bot scans across merge requests for shared failures or slowdowns and alerts me before teammates waste time debugging locally. Mechanical scripts struggle with fuzzy calls like "how slow is too slow" or whether the root cause is IT maintenance, memory pressure, or an NFS hiccup.
- **Babysit long-running pipelines:** After a coding task, a skill spins up a headless agent in `tmux` to watch the pipeline, retry intermittent failures or small config errors, and only stop when a human call is needed.
- **Make runbooks agent-ready:** I updated our release wiki to mark clear boundaries between human-only steps and safe commands, so an agent can drive the rest smoothly.
- **Clean up dev environment:** Letting an agent simplify messy Linux startup scripts and tool configs makes them easier to maintain, and keeps agents from tripping over weird env quirks and burning tokens debugging them.

### Designing agent workflows that last

AI tooling moves fast, so overengineering gets punished quickly. Some habits I adopted over time through some lessons:

- **Simple over clever.** While we were tuning an in-house RAG[^rag] setup on the cloud, newer agents showed up that could run live search over the knowledge base via MCP[^mcp] and beat it. You do not always need a heavy cloud setup. A local background agent plus a plain instruction file is often enough.
- **Design for easy deployment.** A clever system with a rigid server-client stack, or a repo skill hardcoded to one person's local tools, is hard for other teams to roll out. I try to design around how teammates will actually use it, so picking it up feels easy and inviting.
- **Separate stable rules from fast-changing details.** I avoid hardcoding MCP tool names or API endpoints into my core prompt. Keeping a generic layer and a volatile layer lets me swap tools with minimal edits.

For bots I share with teammates, I split this into two files:

- `instructions.md`: Generic workflow rules that work with any model or tool.
- `preferences.md`: Personal response formats, trigger conditions, and local repo paths.

For fast-changing commands, I just point the prompt to the source of truth:

```text
Fetch the wiki `Release-process.md` for all commands to run.
```

---

## Keep context in files, not long chats

Some teammates jump straight from spec to code. Others lock themselves into rigid five-step frameworks. Every task is different, from a quick bug fix to a major feature that evolves as you build it. I think humans should pick the workflow, while AI handles the low-level work.

At minimum, I find that putting a **coding plan** markdown file between the spec and implementation boosts code quality the most:

````markdown
# 123: Add --blah flag

## TL;DR

Add a `--blah` parameter to support fast-path simulation for `blah`.

| Item          | Summary                                  |
| ------------- | ---------------------------------------- |
| CLI flag      | Parse `--blah` and pass it to the runner |
| Output format | Write summary stats when enabled         |

## When to error out

When `--blah` is given, the following conditions should stop the script before calling the tool:

- `--another` parameter is also given.
- Simulation file `A` doesn't exist.
- The env var `REGRESSION_MODE` is active.

## 1. CLI flag

- Add `--blah` option in `cli.py`.
- Pass the flag into `runner.py`.

## 2. Output format

Write the following sections in a new `blah.yaml` report:

- **Result:** "OK" when no errors, otherwise "n errors".
- **Error items:** List of error items.
- **Warning items:** List of warning items.
- **Waived rules:** List of waived rules, don't count as errors.

Example output:

```yaml
(...)
```

## Open questions

- **Remove legacy `--foo`:** Ask the user if we can drop the old `--foo` parameter since `--blah` replaces it.
- **Threshold for `bar`:** Confirm the right threshold for `bar` before writing output.
````

Handing a fresh chat both the spec and this coding plan produces much cleaner code than handing it the spec alone. Most of the time, the only things left to tweak are formatting and comment readability.

Long chats degrade over time as they hurt the attention mechanism. Tools like Grok Build even compress earlier messages once the context gets too big. Instead of cramming everything into one thread, I split bigger tasks into focused chats as needed, for example:

- **Plan chat:** Turn the spec into a coding plan.
- **Coding chat:** Write the code from the coding plan.
- **Verification chat:** Run the pipeline and verify the output against the spec or code.
- **Merge request chat:** Draft an easy-to-read merge request description for reviewers.

---

## Break work-life balance (the good way)

The heading feels like a cliche lol. I just mean using AI aggressively in my personal life too, no matter how small the task. Purchases, workouts, meals, finances, anything.

AI helped me build a home workout habit I can finally stick to, which keeps my head clearer when reading code at work. It also helped me research a niche keyboard setup that makes typing all day feel way better. Small personal wins compound back into the day job.

The point is, sometimes thinking outside the box for what AI can do leads to unexpectedly good results.

---

## Takeaway

Keeping AI output clean for the next reader, offloading boring glue work with simple files, and keeping context in files across fresh chats is how I maintain quality and productivity.

Good system design and user experience are still as important as before.

_Note: This article was refined with `/skim` and `/critic` using Gemini._

[^dry]: "Don't Repeat Yourself", a software principle for avoiding duplicate work.

[^transformer]: Most state-of-the-art AI models are still built on the transformer architecture, which relies on the attention mechanism.

[^signifier]: A cue that communicates what something is or how it should be treated. A slick term I picked up from _The Design of Everyday Things_.

[^ci]: Automated servers that build and test code changes.

[^rag]: Retrieval-Augmented Generation, a setup that indexes external docs so an AI can pull relevant snippets when answering.

[^mcp]: Model Context Protocol, a standard way for AI agents to plug into external tools and data sources like GitHub or an in-house knowledge base.
