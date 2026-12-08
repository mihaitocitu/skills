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
| **[/design-kickoff](design-kickoff/)** | Helps designers who are bringing AI into their workflow set up their projects in Claude.<br>• Brings docs, sources, GitHub and Figma links into one place, for you and Claude<br>• Lets you document, make design changes and commit prototypes with one prompt<br>• Gives you starter prompts for your design phase, or a guided first project | [⬇ Download](https://github.com/mihaitocitu/skills/raw/main/design-kickoff.skill) |
| **[/designer-job-search](designer-job-search/)** | Helps designers find roles that match their specialization instead of sorting through every opening.<br>• Searches only the sources you choose<br>• Keeps the search specific: company type, product, seniority and pay<br>• Shows the gaps in your resume, LinkedIn and portfolio for each role | [⬇ Download](https://github.com/mihaitocitu/skills/raw/main/designer-job-search.skill) |
| **[/prototype-walkthrough](prototype-walkthrough/)** | Helps designers present prototypes with confidence, without missing points or losing questions.<br>• Prepares talking points page by page, matched to your audience and goal<br>• Listens while you present: covered points fade, questions are logged<br>• Re-checks coverage with the meeting transcript and drafts the follow-up | [⬇ Download](https://github.com/mihaitocitu/skills/raw/main/prototype-walkthrough.skill) |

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
