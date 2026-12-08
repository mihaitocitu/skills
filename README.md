<div align="center">

# Claude skills for designers

**Skills I build to bring AI into the design process. Free to use and adapt.**

By [Mihai Tocitu](https://mihaitocitu.ca/), product designer · AI-native enterprise UX · Montreal

[Portfolio](https://mihaitocitu.ca/) · [LinkedIn](https://www.linkedin.com/in/mihaitocitu/)

</div>

---

👋 **Hi, welcome to my GitHub.** I design AI-native tools for large enterprises, and along the way I build Claude skills that speed up my own design work: setting up projects, documenting decisions, and turning ideas into prototypes. The ones that can help any designer, I share here.

> AI speeds up the thinking and making around design. **You keep the judgment, the contact with real users, and the decisions.**

## Skills

| Skill | What it does | |
|---|---|---|
| **[/design-kickoff](design-kickoff/)** | A first-day guide for designers bringing AI into their process. A short form sets up a Claude Project with your project's context, links and working rules, then gives you starter prompts for your design phase. | [⬇ Download](https://github.com/mihaitocitu/skills/raw/main/design-kickoff.skill) |
| **[/designer-job-search](designer-job-search/)** | A job search assistant for product, UX and UI designers. A guided intake reads your resume, LinkedIn and portfolio, searches the job boards you pick, scores each role against your real experience, and gives you a private shortlist. Roles you apply to or discard stay hidden for 30 days. | [⬇ Download](https://github.com/mihaitocitu/skills/raw/main/designer-job-search.skill) |
| **[/prototype-walkthrough](prototype-walkthrough/)** | A presenter companion for prototype walkthroughs. Claude writes your talking points page by page from your project context, then a companion page beside your prototype listens while you present, fades the points you've covered, captures questions, and ends with a summary of what you missed. | [⬇ Download](https://github.com/mihaitocitu/skills/raw/main/prototype-walkthrough.skill) |

More are coming. ⭐ Star the repo to follow along.

## What's a skill?

A skill is a folder of instructions that teaches Claude a workflow. Once it's added, Claude uses it whenever it fits, or when you call it by name, like `/design-kickoff`.

## Install a skill

1. Download its `.skill` file from the table above. It's a ZIP of the skill's folder.
2. In Claude, go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the file.
3. Make sure **Code execution and file creation** is on under **Settings → Capabilities**.
4. In a new chat, type the skill's name, like `/design-kickoff`.

Full details: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Using Claude Code?

Copy the skill's whole folder into your personal skills folder. Its `assets/` and `references/` files are needed too, so don't take `SKILL.md` alone.

```bash
git clone https://github.com/mihaitocitu/skills.git
cp -r skills/design-kickoff ~/.claude/skills/
```

To share it with a team inside one project, copy it to the project's `.claude/skills/` folder instead.

## Feedback

Using one of these skills? I'd like to hear how it went.

- **Something broke or behaved oddly:** [report a bug](https://github.com/mihaitocitu/skills/issues/new?template=bug_report.yml).
- **An idea or a missing feature:** [suggest an improvement](https://github.com/mihaitocitu/skills/issues/new?template=feature_request.yml).

## Repo layout

| Folder | What's in it |
|---|---|
| `design-kickoff/` | The skill, readable file by file: start with its README, then `SKILL.md` |
| `design-kickoff.skill` | The ready-to-upload file for that skill |
| `designer-job-search/` | The job search skill, readable file by file: start with its README, then `SKILL.md` |
| `designer-job-search.skill` | The ready-to-upload file for the job search skill |
| `prototype-walkthrough/` | The walkthrough skill, readable file by file: start with its README, then `SKILL.md` |
| `prototype-walkthrough.skill` | The ready-to-upload file for the walkthrough skill |

---

<div align="center">

Found a bug or have an idea? [Open an issue](https://github.com/mihaitocitu/skills/issues/new/choose).
A skill you'd like to see? Reach me on [LinkedIn](https://www.linkedin.com/in/mihaitocitu/).

</div>
