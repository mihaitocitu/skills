# Prototype walkthrough, a skill for Claude

## How it helps

Helps designers present prototypes with confidence, without missing points or losing questions.

- Prepares talking points page by page, matched to your audience and goal
- Listens while you present: covered points fade, and questions are logged on the right point
- Wraps up for you: re-checks what you covered against the meeting transcript and drafts the follow-up

## How it works

1. **Prep in chat.** Claude reads your Claude project first, then asks only what's missing:
   - the prototype (a Figma link or screens)
   - the audience: executives, internal team, engineers, front-end, clients
   - the goal: approval, feedback or handoff to engineering
   - the time you have
   - sources: Confluence pages, Jira tickets, user stories, journey maps
   - the room: open room or headphones
2. **Talking points.** An intro on what the prototyped solution does, then about 40 short cues grouped by page in prototype order. Each is marked must-say or optional and comes with prepared detail: the rationale, links to its sources, and a likely question with a short answer.
3. **Review and rehearse.** In the companion you edit, reorder, add or remove points. A rehearsal teaches the companion the words you actually use, and ends with a summary of what you covered.
4. **The live session.** Keep the companion in a tall, narrow window beside the prototype.
   - Only the page you're on is open, and covered points fade, then fold away.
   - Saying a page's name opens that page. "Wait" or "there's a question" takes you back.
   - Skipped must-say points move to a "Still to cover" box.
   - Click a point to see its detail when someone asks for more.
   - Open room: questions are detected from what's said. Headphones: add them with one click.
5. **Wrap-up.** A summary of covered and missed points and questions by point. You choose what to save. Paste a meeting transcript from Granola, Gemini, Zoom or Teams, and Claude uses it to re-check what you covered and find the questions the mic missed. Back in chat, Claude refines the points for next time and drafts the follow-up message.

## What it never does

- Keep audio. The companion turns speech into text with Claude's dictation and keeps only the text.
- Save the full transcript without asking. The summary and questions are saved; the transcript is a separate choice.
- Show your notes to the audience. On calls, share only the prototype window, never your whole screen.

## Install

**In Claude (web, desktop or mobile)**
1. Download [`prototype-walkthrough.skill`](https://github.com/mihaitocitu/skills/raw/main/prototype-walkthrough.skill). It's a ZIP of this folder.
2. Make sure **Code execution and file creation** is on under **Settings → Capabilities**.
3. Go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the file.
4. In a chat inside your project, type `/prototype-walkthrough`, or ask Claude to prepare a walkthrough.

The first time, Claude creates the **Walkthrough Companion** page in your account. Every walkthrough after that is saved there as a session.

**In Claude Code**
Copy the whole folder, `assets/` included:

```bash
git clone https://github.com/mihaitocitu/skills.git
cp -r skills/prototype-walkthrough ~/.claude/skills/
```

## Works best with

- **The Claude desktop app.** Open the companion there; listening works in the app's main window. Chrome or Edge also work. Safari and Firefox don't support listening, but you can still mark points by hand.
- **A Claude project** with your project's context, so Claude asks fewer questions.
- **Connectors** for Figma, Confluence, Jira and Google Drive, so Claude can read your sources and find Gemini meeting transcripts by itself.
- **Artifacts turned on**, since the companion is an artifact.

## Limits

- English only for now.
- Detection is keyword based, so a point said in very different words can be missed. The ✓ button, the rehearsal and the transcript re-check cover that. Smarter matching is planned as an option.
- Listening needs the companion window to stay visible. If it stops, a Resume button appears.

## Files

```
prototype-walkthrough/
├── SKILL.md              the workflow Claude follows: intake, points, session format, wrap-up
└── assets/
    └── companion.html    the Walkthrough Companion page
```

## Privacy

Sessions are saved in your private Walkthrough Companion page in your Claude account. Nothing is sent anywhere else. The page is private until you choose to share it.
