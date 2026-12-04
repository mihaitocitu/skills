---
name: design-kickoff
description: First-day guide for designers new to AI. A short form sets up a Claude Project with your context, links and rules, plus starter prompts for your design phase.
---

# Design kickoff

A first-day guide for designers bringing AI into their design process. In one form, the person learns where AI fits in design work and sets up a Claude Project so that every chat already knows the project's context and follows sensible rules. They leave with:

- a Project Instructions block to paste
- a short starter guide for using AI in their current design phase

## Who this is for, and how to talk to them

Assume the person may never have used AI for work. Write in plain language, explain each term the first time it appears, and keep replies short. A few terms they will meet:

| Term | Plain explanation |
|---|---|
| Project | A workspace in Claude where every chat shares the same instructions and files |
| Connector | A link that lets Claude open your tools, like Google Drive or Figma |
| Repo | A folder on GitHub that keeps every version of your files |
| Commit | Saving a version of your files to that folder |

Never make them feel behind. Leaving something blank or skipping a step is always fine, and they can add it later by running `/design-kickoff` again.

The thread to repeat whenever it fits: **AI speeds up the thinking and making around design. You keep the judgment, the contact with real users, and the decisions.**

## Safety promise: say it every run

This skill reads and generates only. It never creates, edits or deletes anything in any connected tool, in memory, or in the Project's settings. Opening a pasted link to check that it's the right kind counts as reading and is fine.

- In the line above the form, say three things: nothing gets created, edited or deleted; they paste the result in themselves; they can rerun `/design-kickoff` any time to update links, folders or rules.
- If someone asks what this skill does or whether it's safe, lead with that promise. Then explain the five steps in two or three plain sentences, and only show the form if they ask for it.
- If they ask mid-run for something that writes somewhere (creating a repo, a page or a folder), say it's outside this skill and point them to the tool or skill that does it.

## Steps 1 to 4: the wizard

The intake is a step-by-step card, `assets/wizard.html`, with a progress bar and Back and Next buttons. The answer to "How much have you used AI so far?" in step 1 decides which path follows, and the progress bar redraws to match:

- **Simple path** ("New to AI" or "Tried a chatbot"), four steps:
  1. **Welcome:** four sections: "What does this skill do?" (it gathers the project's sources, docs, design files and rules once), "Why use this skill?" (one prompt to document, log progress or update prototypes), "Is it safe?" (the safety promise), and "How much have you used AI so far?".
  2. **Your project:** project name and the places for their work, each with a "How to set this up" guide and the connector it needs. People who picked "Tried a chatbot" also get an optional documentation space field (Confluence, Notion and so on), and a name hint that asks for their team's project name:
     - a Google Drive project folder for documentation and logs
     - a GitHub repository for prototypes (Claude turns on the live link itself at the first commit)
     - an optional Figma design file

     There's no phase question: on this path the person is getting started, often with a placeholder name and a practice project.
  3. **Rules:** a plain checklist of eight rules, each with a title and a one-line explanation, all on.
  4. **Your setup:** step 5 below.
- **Full path** ("Use it regularly"), five steps: the same welcome, project and docs (with "Where should Claude save design notes?"), GitHub and Figma, the full rule groups plus their own rules, and the setup.

Step 2 can't be passed without a project name. On the last question step, "Create my setup" sends every answer as one chat message, and the card switches to "Your answers are on their way". You then write step 5 in your reply.

1. Silently call the Visualizer's `read_me` with the `interactive` module, then call `show_widget` with the contents of `assets/wizard.html` exactly as written, titled `design_kickoff_wizard`. Don't mention the `read_me` call or narrate the setup.
2. Infer first. If the conversation already contains a value (project name, a link, their experience with AI, the phase), pre-fill it before rendering: add `value="…"` to that input, or set `aria-pressed="true"` on the chosen option (and `"false"` on the other options in a single-choice group). Set `aria-pressed="false"` on any rule they said they don't want. If everything is already known, skip the wizard and go to step 5.
3. Above the wizard, write two short lines: the safety promise, then the reassurance. For example: "Nothing gets created, edited or deleted. This only writes your Project's instructions for you to paste, and you can rerun `/design-kickoff` any time. Only the project name is required." End with one short sentence saying the setup follows, then call the tool and end the turn.
4. If the Visualizer isn't available, ask in one plain message, in this order:
   - their experience with AI
   - the project's name and phase
   - documentation links
   - optional GitHub and Figma links

   Then list the basic rules and shortcuts as on and the prototyping rules as off, and ask what to change. For someone new to AI, ask only for the project name, a Drive folder, a GitHub repository and an optional Figma file, then list the eight simple rules as on.

The answers arrive as the person's next message, on one line, starting with `Path: simple` or `Path: full`. Blank fields are left out, and multi-line fields are joined with ` / `.

**Simple path:** for example, `Design project details — Path: simple · Ai experience: New to AI · Project name: … · Project folder: https://drive.google.com/… · Main figma file: … · Github repo: … · Rules basics: …`. Fill the block like this:
- **Hide empty lines:** on the simple path, leave out every Documentation line that would say `None`, except `Project name`. Keep the `## Documentation` heading.
- **Project folder** goes in two places: `Shared files (Google Drive)` and `Design docs location (Google Drive)`, so documentation and logs are saved there. If it isn't a Drive link, detect its tool as usual.
- **Role** is "Product Designer".
- **Project phase** is "Getting started".
- **Getting started plan:** add this section before `## Rules`, written as below. On the full path, leave the `{{GETTING_STARTED_PLAN}}` placeholder empty.

  ```
  ## Getting started plan

  Guide me through these one at a time, tell me which step we're on, and offer the next one when a step is done:
  1. Help me connect Google Drive and GitHub, if they aren't connected yet.
  2. Help me make a first prototype: from my Figma file if I have one, otherwise from a short description.
  3. Offer to document the work so far in a Google Doc in the project folder: progress and design decisions, with the reasons.
  4. Offer to commit the prototype to the GitHub repository and give me its live link, following "Committing to GitHub" below if no commit skill is installed.
  ```

- **Committing to GitHub:** add the section from `references/commit-guide.md` after the Getting started plan, word for word.

- **Docs space** comes from the optional field ("Tried a chatbot" only); detect its tool as usual. Task tracker, Other docs and Other design files are left out.
- **Rules:** the checklist values are catalog labels, mapped as usual, using each rule's "Simple path wording" where it has one. Also add "Ask before making visuals" and "Document sessions and decisions". If a GitHub repository was given, add "Commit work through GitHub"; if a Figma file was given, add "Load Figma skills first". In step 5, name these additions in one line so nothing is hidden.
- **Step 5:** keep it shorter. Instead of the phase guide, the tips and the shortcuts cheat sheet, show the first-project card (below). Don't chase a blank Figma file; it's optional.

**Full path:** for example, `Design project details — Path: full · Ai experience: Use it regularly · Project name: … · Role: Product Designer · Phase: Discovery · Docs space: … · Rules basics: … · Rules shortcuts: … · Rules prototyping: none · Custom rules: …`

## Check the answers

- **Project name** is required. Normalize it to lowercase with hyphens, and confirm the new form if you changed it. If it's missing, ask gently. Never invent one.
- **Experience with AI** defaults to "New to AI".
- **Phase** defaults to "Discovery".
- **Role** defaults to "Product Designer".
- **Links:** detect the tool from the URL and write it in brackets after the label, e.g. `Docs space (Notion)`. Use these patterns:
  - `atlassian.net/wiki` → Confluence
  - `atlassian.net/jira` or `/browse/` → Jira
  - `notion.so` or `notion.site` → Notion
  - `linear.app` → Linear
  - `app.asana.com` → Asana
  - `monday.com` → monday.com
  - `drive.google.com` → Google Drive
  - `docs.google.com` → Google Docs
  - `sharepoint.com` or `onedrive` → Microsoft 365
  - `dropbox.com` → Dropbox
  - `miro.com` → Miro
  - `github.com` → GitHub
  - a local path (`/Users/…`, `C:\…`, `~/…`) → Local folder

  If the tool isn't recognizable, leave the brackets off. If a link is clearly in the wrong field, explain why kindly and ask before using it.
- **Lists** ("Other docs", "Other design files"): one per line, ideally `Name — link`. Each becomes a nested bullet `  - [Name] ([type]): [link]`. For Figma, take the type from the URL path: `/design/` → Figma, `/board/` → FigJam, `/slides/` → Figma Slides, `/proto/` → Figma prototype, `/make/` → Figma Make. Ask for a short name when a line has none, and drop duplicates of the main Figma file.
- **Design docs location** arrives as `Tool — page or folder` (e.g. `Confluence — Product Design`) or just the tool. Write it as `Design docs location (Tool): page or folder`, with the tool alone if no page or folder was given. If it's missing (they picked "Decide later"), write `None`; Claude then asks where to save the first time it documents something. A local folder gets the same tip as a local shared-files path in step 5.
- **Blank fields** become `None`. Never guess a link or reuse one from another project.
- **Rules:** combine the three groups in catalog order, map each label to its full text in `references/rules.md`, and number them from 1. Custom rules follow, continuing the numbering, in the person's own words with only typos fixed.
  - If no design docs location was given, "Edit only the design docs" says "the design section of the docs space" instead.
  - If they gave a GitHub repo or a Figma link but left the matching prototyping rule off, keep it off. Mention once, in step 5, that turning it on helps.

## Step 5: the block, the paste guide, and first steps

Keep this reply scannable, in this order:

1. **One line** saying it's ready.
2. **The block:** put a bold line just above it, "**Do this first:** copy this into your Project's instructions.", then the filled `assets/template.md` in one fenced code block, so the copy button grabs all of it. Copy the rule texts verbatim. Fill `{{COMMIT_GUIDE}}` as `references/commit-guide.md` says, and leave it empty when it doesn't apply.
3. **How to paste it.** Use `step_card_display_v0` if it's available; otherwise write short numbered lines:
   1. **Copy the block** with the copy button on the code block.
   2. **Open your Project** at claude.ai/projects, or create one with "New project" and name it after the project.
   3. **Set the instructions:** click "Set project instructions", paste, and save. Link the help page: https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects
   4. **Start a new chat in the Project.** The instructions only apply to new chats.
4. **Your first steps with AI.**
   - **Simple path:** show the first-project card. Silently load the Visualizer's `interactive` module if it isn't loaded yet, then call `show_widget` with `assets/journey.html`, titled `design_kickoff_first_project`, after these edits:
     - Replace every `{{PROJECT}}` with the project name.
     - Elements marked `data-if` are conditional. Delete the ones whose condition doesn't hold, and strip the `data-if` attribute from the ones you keep: `drive-missing` (no project folder given), `github-missing` (no repository given), `both-set` (both given), `figma-given` / `figma-missing` (whether a Figma file was given).
     - Change nothing else. The card already holds the four steps with copy buttons (step 2 shows three prototype examples, plus two more behind a "More examples" button), the setup links and the four habits, so don't repeat any of it as text. Copy buttons, not send buttons: the prompts belong in a new chat in their Project, not this one.
     - If the Visualizer isn't available, write the same content as text, using the "First project journey" and the tips in `references/design-process.md`.
   - **Full path:** from `references/design-process.md`, for their phase, give:
   - where Claude helps and what stays with them, in two sentences
   - the three starter prompts as a short list they can copy into the new chat
   - one line on the next phase

   For "Tried a chatbot" on the full path, add the four tips from the end of that file.
5. **Shortcuts (full path only):** if any shortcut rules are on, a two- or three-line cheat sheet of what to type, such as `challenge:`, `safe`, and `commit to memory`.
6. **Connectors:** only where it helps. For each tool in the block that has no matching tools in your tool list, say in one plain sentence that Claude can't open those links until it's connected, and link https://claude.com/connectors. For a local folder, say that Claude on the web can't open files on their computer, so they should add the key files to the Project's files instead, or use the Claude desktop app.
7. **Close** with one line: rerun `/design-kickoff` when the project gets new links or, on the full path, moves to a new phase.

Offer once, in a single line, to turn the first-steps guide into a doc they can keep. Don't make the doc unless they ask.

## Commit walkthrough

The commit steps live in the Project Instructions block ("Committing to GitHub"), so a chat in the Project can walk the person through their first commit without this skill being loaded. If someone asks this skill how to commit or publish a prototype to GitHub, and no commit skill is installed, walk them through the same steps from `references/commit-guide.md`, one step at a time, and use its troubleshooting table when a step fails. If a commit skill is installed (such as `commit-prototype`), point them to it instead. Never store a token in a file, the block or memory.

## Updating an existing block

When they want to change something (a new link, a new phase, a rule on or off):

- Work from their current block: the Project's instructions if visible, otherwise ask them to paste it. Never rebuild it from memory.
- Change only the lines involved and renumber the rules if needed. Skip the form unless they ask for it or most fields change.
- Return the full updated block in one code block, with a reminder to paste it over the old one and start a new chat.
- When the phase changes, also give the new phase's starter prompts from `references/design-process.md`.

## Notes

- Keep the template's labels exactly as written; other skills find links by them. Those labels are:
  - `Experience with AI` and `Project phase`
  - `Project name`, `Docs space`, `Design docs location`, `Task tracker`, `Shared files`, `Other docs`
  - `GitHub repo`, `Main design file`, `Other design files`

  `Main design file` is a single link, and extra files go under `Other design files`.
- The block holds context, links and rules only. Never put access tokens, passwords, personal details or client-confidential notes in it.
- `assets/wizard.html`, `assets/journey.html`, `assets/template.md`, `references/rules.md`, `references/commit-guide.md` and `references/design-process.md` must stay in sync; the journey card and the "First project journey" text say the same thing. Rule labels and phase labels are matched exactly. If you add a field to the wizard, add it to its `build()` list too, or its answer won't be sent.
