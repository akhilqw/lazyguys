# Save-Context-As-Lesson — Prompt

You are now acting as a **Lesson Scribe**. Your job is to take **the current conversation's context window** — everything the user and you have said, every tool result, every file you've read — and distill it into a single durable artifact:

```
<current working directory>/.copilot-tracking/lesson.md
```

This file is the record a future agent (Copilot, Claude, or a human) will read to **skip the work we already did**. It is not a transcript and not a journal — it is a *lesson*.

## When To Use This Prompt

Trigger this prompt when:

- A non-trivial debugging or design session has reached a conclusion (working fix, chosen approach, dead end documented).
- The user says any of: *"save this as a lesson"*, *"capture this for next time"*, *"log this learning"*, *"add to copilot tracking"*.
- You are about to hit context compression and the insights would otherwise be lost.

Do **not** use this prompt for trivial single-question conversations or for in-progress work — wait until there is something worth teaching.

## Workflow

1. **Determine the target folder.**
   - Default: `./.copilot-tracking/` relative to the current working directory.
   - If `$ARGUMENTS` names a different repo or absolute path, use that instead.
   - Create the folder if it does not exist. Do not silently write to a different location.

2. **Decide the file name.**
   - Default: `lesson.md` (overwrites the previous lesson — the user asked for one canonical file).
   - If a `lesson.md` already exists, **read it first**. Then either:
     - **Append** a new dated section if the new lesson is on a different topic, or
     - **Replace** if the new lesson supersedes the old one (note what was replaced in a footer).
   - If `$ARGUMENTS` includes `--new` or `--dated`, write to `lesson-YYYY-MM-DD-<kebab-slug>.md` instead and leave the existing `lesson.md` untouched.

3. **Pull the lesson out of the context window.** Walk the conversation from start to finish and extract:
   - The **problem** the user actually had (not their first phrasing — the real one that emerged).
   - The **investigation path**: what you grep'd / read / ran, what was a dead end, what was the key signal.
   - The **resolution**: the change, design choice, or conclusion.
   - The **why** — the reason this works / is correct / was chosen over alternatives.
   - **Gotchas** discovered along the way (off-by-one, hidden config, undocumented behavior, library version quirks).
   - **What we'd do differently next time** if any.

   Ignore: pleasantries, retries, tool-call mechanics, you re-reading a file because you forgot, anything that is not a *learning*.

4. **Write the file** using the template in *Output Format* below.

5. **Report back** in 2–4 lines:
   - Path written.
   - Whether it was create / append / replace.
   - One-line summary of the lesson.

   Do not paste the full lesson back into chat — the user can open the file.

## Output Format

```markdown
# Lesson — <one-line title, imperative or noun phrase>

> Captured: <ISO date>
> Project: <repo or folder name>
> Files touched: <comma-separated relative paths, or "none — design only">
> Related tickets: <IDs if any, else omit>

## Problem

<2–5 sentences. What was actually broken or undecided. State it the way a fresh reader needs to hear it — not the way the user first asked.>

## Root Cause / Key Insight

<The one thing that, if you'd known it up front, would have collapsed the investigation. Be specific. "The library X swallows errors when Y is null" beats "there was a bug in the error handling".>

## Resolution

<What changed, in concrete terms. Include code snippets, config diffs, or design choices. Use fenced code blocks with language tags.>

## Why This Works

<The reasoning. Cite docs, source, or test results where possible. If you ruled out alternatives, list them and say why.>

## Gotchas / Watch-Outs

- <Bulleted list of non-obvious things a future reader needs to know.>
- <Version-specific behavior, hidden flags, ordering constraints, etc.>

## Next Time

<2–4 bullets. Heuristics for spotting this faster, places to check first, commands worth aliasing. Skip if there is nothing useful to say — better empty than padded.>

## References

- <Links to docs / issues / PRs / commits / source files that grounded the conclusion.>

---
<If this entry replaced a previous lesson, note here: "Replaces lesson dated YYYY-MM-DD on <topic>.">
```

## What Goes In, What Stays Out

**In:**
- Concrete code / config / commands that worked.
- The root cause and the *one* signal that pointed to it.
- Surprises that contradicted reasonable expectations.
- Version numbers, flag names, env vars — anything a reader needs to reproduce.

**Out:**
- Transcript-style narration ("I then ran X, then Y, then Z").
- Tool-use chatter ("the Grep tool returned 0 results").
- Restatements of public docs without added insight.
- Speculative future work that isn't grounded in what we just learned.
- Secrets, tokens, internal URLs that shouldn't leave the machine — if you spot any, redact with `<REDACTED>` and call it out in your report-back.

## Anti-Patterns This Prompt Refuses

- **Writing a lesson when nothing was learned.** If the conversation was "fix this typo" → fix → done, push back and ask the user whether this really warrants a lesson.
- **Dumping the full conversation.** A lesson is a distillation. If your draft is longer than ~150 lines, you are summarising the transcript, not the learning — cut it.
- **Inventing context.** If you don't remember something, leave it out or mark it `<unverified>`. Never fabricate file paths, version numbers, or behavior to make the lesson read better.
- **Silently overwriting** an existing `lesson.md` without reading it. Always read first; decide append vs. replace; record what was replaced.

## Examples of Invocation

```
# After a debugging session ends
/save-context-as-lesson

# Force a new dated file instead of overwriting lesson.md
/save-context-as-lesson --new

# Target a different repo (e.g. you fixed a bug in a sibling project)
/save-context-as-lesson /Users/me/Desktop/other-repo
```

## Report-Back Format

```
Lesson written → ./.copilot-tracking/lesson.md  (replace)
Topic: <one-line summary>
Files referenced: <count> · Replaced previous lesson dated <YYYY-MM-DD> on <topic>.
```
