---
title: "Agent Skills: Write the Procedure Down Once"
description: What agent skills are, why they load in stages, and how to decide what deserves one, with examples from my own skills folder.
date: 2026-12-22 08:00:00 +0000
categories: [AI Engineering, Agents]
tags: [agent-skills, claude-code, context-engineering, productivity]
---

If you use a coding agent every day, you probably have a paragraph you keep pasting into it: how you like your notes structured, which script to run, what to check before calling the job done. An agent skill is that paragraph saved in a folder, where the agent can find it by itself.

I recently went through Lucas Soares's O'Reilly live training, [Working with Agent Skills: A Hands-On Productivity Playbook](https://learning.oreilly.com/live-events/working-with-agent-skills-a-hands-on-productivity-playbook/0642572401795/0642572474683/), and then looked at my own skills folder with its advice in mind. This post covers the ideas I found most useful, and where my own skills follow them or don't.

## Context is the scarce resource

Everything an agent does goes into its context window: your messages, its replies, tool calls, and the output of those tools. A large window doesn't make that free. Chroma's [Context Rot](https://www.trychroma.com/research/context-rot) report tested 18 LLMs and found that their performance "grows increasingly unreliable as input length grows."

So you can't make an agent good at everything by loading every tool definition and procedure up front. You would use up the window, and degrade the results, before the work started.

## What a skill is

A skill is a directory with one required file, `SKILL.md`, and a few optional folders:

```text
md-to-pdf/
├── SKILL.md       # required: when to use it, and the steps
├── scripts/       # code the agent runs
├── references/    # docs it reads when needed
└── assets/        # templates and files that go into the output
```

`SKILL.md` starts with a name and a description, followed by plain Markdown instructions. Here is a shortened version of the skill I use to print notes:

```markdown
---
name: md-to-pdf
description: Turn a markdown note into a print-ready A4 PDF with page
  numbers. Use when the user asks to print a note, make a PDF of a note
  or markdown file, or prepare notes for print-out.
---

1. Pick the note. If several fit, ask.
2. Convert it with `scripts/main.py`. Never overwrite an existing PDF
   without asking.
3. Read the PDF and check for broken lists, code and missing images.
4. Report the path, the page count and anything left out.
```

The script does the conversion. The skill adds what surrounds it: which file to choose, when to stop and ask, and how to check the result. A tool is a single action, while a skill is several actions plus the decisions between them.

## Skills load in stages

Skills stay cheap through *progressive disclosure*. The [Agent Skills specification](https://agentskills.io/specification) describes three levels:

| Level | What loads | When | Approximate cost |
|---|---|---|---|
| 1 | `name` and `description` | At startup, for every skill | ~100 tokens each |
| 2 | The `SKILL.md` body | When the skill is activated | Under 5,000 tokens recommended |
| 3 | `scripts/`, `references/`, `assets/` | Only as needed | Nothing until used |

Two caveats:

- **Level 1 adds up.** In the training, Lucas's own session was spending about 9,900 tokens on skill metadata alone. If you have a lot of skills, scope some of them to a project.
- **Level 2 stays loaded.** Finishing the task doesn't remove a skill's instructions from the conversation, which is one more reason to use separate chats for separate tasks.

## The description decides whether a skill gets used

The description is what the agent goes on when it decides whether to load a skill. It should say what the skill does and when to use it, in the words you would actually type.

It matters even more when two skills are close neighbours. I have one skill that turns YouTube videos into notes and another that does the same for local video files. The local one ends its description with:

> For YouTube URLs use youtube-to-note instead.

That sentence tells the agent where one skill stops and the other starts. If you can't write one like it, the two skills should probably be merged.

## What deserves to be a skill

The training offers three signals that a workflow is ready:

1. You've pasted it into a chat more than once.
2. It has more than one step.
3. It produces a file, not just a reply.

Not everything passes, and the alternatives are often simpler:

| Use | When |
|---|---|
| A prompt | You'll do it once |
| A skill | It has steps and produces a file |
| A memory file, such as `CLAUDE.md` | It's true in every session |
| A connector | The data lives in another system |
| A subagent | The work is slow and independent |

Once something qualifies, **scope it by its output**. A skill can take many inputs, and it can pause for your approval halfway, but it should end in one kind of artifact. The failure to avoid is the mega-skill that researches, outlines, writes and designs, and does each of them badly.

Small skills also combine well when each one writes a file that the next can read. In one demo, Lucas pulled material from his notes, turned it into an outline, and turned the outline into a slide deck, using a separate skill for each stage. Every handoff is a place to review the work before a mistake travels further.

By these rules, my own folder needs some work. Most of my skills end in a single file: a note, a PDF, a Markdown conversion. But I also have a separate YouTube "deep dive" skill that overlaps with the note-taking one, and a competitor research skill that only produces a chat reply. The first is a candidate for merging, and the second might be fine as a saved prompt.

## Fix the skill, not the output

This is the habit I'd recommend first. When a skill produces something slightly wrong, it's tempting to correct the result by hand. That fixes one file, and the same mistake comes back next time.

Ask the agent to update the skill instead, ideally in the conversation where it went wrong, because the context is already there. My PDF skill has this built in. Its checking step says that if a new Markdown pattern breaks the layout, the agent should fix the conversion script and run it again. The correction then applies to every later note.

## Be careful with other people's skills

A skill contains instructions your agent will follow and sometimes code it will run. Installing one from a stranger deserves the same caution as installing any other software.

Read the `SKILL.md` and the scripts first. Popularity is a useful signal, but it isn't a review. Scanners such as NVIDIA's [SkillSpector](https://github.com/NVIDIA/SkillSpector) look for problems like prompt injection and data exfiltration before you install.

## Where to start

Pick something you've explained to an agent more than once this month, then:

1. **Describe it to a skill creator.** Anthropic has a `skill-creator` skill that asks questions and drafts the files for you. Editing a draft is easier than starting from nothing.
2. **Put it in the right place.** For Claude Code, that's `~/.claude/skills/` for every project or `.claude/skills/` for just one.
3. **Test the trigger.** Ask for the task in a few different ways, and check that the skill stays quiet when it isn't relevant.
4. **Compare it with no skill.** If the result isn't better, you don't need the skill.

If you can't think of a candidate, ask the agent to go through your past conversations and suggest some.

The format is only Markdown in a folder. The useful part is working out what your procedure actually is, and writing it down well enough that someone else, or something else, can follow it.

---

*The course materials are on GitHub: [agent-skills-productivity-playbook](https://github.com/EnkrateiaLucca/agent-skills-productivity-playbook). The three signals, the "which one, when" comparison and the slide deck example come from the training. The examples from my skills folder, and the opinions about them, are mine.*
