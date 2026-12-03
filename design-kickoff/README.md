<div align="center">

# /design-kickoff

**A first-day guide for designers bringing AI into their design process.**

A Claude skill by [Mihai Tocitu](https://mihaitocitu.ca/), product designer · Free to use

[**⬇ Download design-kickoff.skill**](https://github.com/mihaitocitu/skills/raw/main/design-kickoff.skill) · [Portfolio](https://mihaitocitu.ca/) · [LinkedIn](https://www.linkedin.com/in/mihaitocitu/)

</div>

---

## Why I made it

Most designers I talk to have tried a chatbot, but few use AI *inside* their design process. The hard part isn't the prompts. It's the setup: every new chat starts with no idea what the project is, where the docs live, or how you like to work.

`/design-kickoff` does that setup once. You answer a short form, and every chat in your Claude Project starts out knowing your project, your links and your rules.

> AI speeds up the thinking and making around design. **You keep the judgment, the contact with real users, and the decisions.**

## What you get

- **A Project Instructions block** that's ready to paste. It holds your project's context, links to your docs, GitHub and Figma, and the working rules you picked.
- **A paste guide** in four short steps.
- **Starter prompts for your design phase** (discovery, definition, ideation, testing and so on), or a guided first project if you're new to AI.

## How it works

| Step | What happens |
|---|---|
| **1. Welcome** | What the skill does, whether it's safe, and how much you've used AI so far. Your answer picks a simple path or a full path. |
| **2. Your project** | Project name, plus where your docs, prototypes and design files live. |
| **3. GitHub and Figma** | Optional links. Claude can turn prototypes into live links you can share. |
| **4. Rules** | Pick how Claude works with you: *ask before assuming*, *never invent research*, *challenge my decisions*, plus shortcuts like `challenge:` and `safe`. |
| **5. Your setup** | The block, the paste guide and your first steps. |

**Safe by design:** the skill only reads and writes text. It never creates, edits or deletes anything in your tools, your memory or your Project's settings. You paste the result in yourself, and you can rerun `/design-kickoff` any time to update links, the phase or your rules.

## Install

1. [Download `design-kickoff.skill`](https://github.com/mihaitocitu/skills/raw/main/design-kickoff.skill). It's a ZIP of this folder.
2. In Claude, go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the file.
3. Make sure **Code execution and file creation** is on under **Settings → Capabilities**.
4. In a new chat, type **`/design-kickoff`**, or just say *"I'm a designer and new to AI, help me set up my project."*

Full details: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## What's inside

| File | Role |
|---|---|
| [`SKILL.md`](SKILL.md) | The instructions Claude follows |
| [`assets/wizard.html`](assets/wizard.html) | The five-step intake form |
| [`assets/journey.html`](assets/journey.html) | The "first project" card for people new to AI |
| [`assets/template.md`](assets/template.md) | The Project Instructions block it fills in |
| [`references/rules.md`](references/rules.md) | The catalog of working rules |
| [`references/design-process.md`](references/design-process.md) | Starter prompts for each design phase |
| [`references/commit-guide.md`](references/commit-guide.md) | A step-by-step guide to a first GitHub commit |

---

<div align="center">

Feedback and ideas are welcome. Reach me on [LinkedIn](https://www.linkedin.com/in/mihaitocitu/).

[← All skills](../) · [Portfolio](https://mihaitocitu.ca/)

</div>
