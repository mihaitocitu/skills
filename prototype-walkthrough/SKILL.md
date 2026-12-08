---
name: prototype-walkthrough
description: Prepares a designer's live prototype walkthrough. Asks about the prototype, audience, goal and sources, writes talking points page by page, and loads them into the Walkthrough Companion page that listens during the session, fades covered points and captures questions. Also handles the wrap-up afterwards - re-checking coverage against a meeting transcript, refining the points and drafting the follow-up. Use when the user wants to prepare, rehearse or follow up on a prototype walkthrough, demo, design review or presentation of screens, even if they don't name the skill.
---

# Prototype walkthrough

Two parts work together:

- **This skill, in chat**: prep before the walkthrough, wrap-up after it.
- **The Walkthrough Companion**: an artifact the user keeps open in a tall narrow window beside the prototype. It holds every walkthrough as a saved session, listens with Claude's dictation during the live session, fades points as they are covered, and ends with a summary.

The skill and the companion share data through the companion's database. Claude reads and writes it with the artifact database tools (`db_get`, `db_list`, `db_write`), passing the companion's slug.

## Step 0: Find the companion

1. List the user's artifacts and look for one titled **Walkthrough Companion**. Note its slug.
2. If there is none, publish `assets/companion.html` from this skill's folder as a new artifact titled `Walkthrough Companion` (icon: checklist), then declare its capabilities as `{"db": {}, "dictation": {}}`. Publish first, then declare.
3. Never publish a second companion if one exists. All walkthroughs live in one companion.

## Phase 1: Prep

### Gather context first

The user usually runs this inside a Claude project. Read what is already there before asking anything: project knowledge, files, earlier chats in the project. Then use connectors where they exist:

- **Figma link**: read the file's frames and flow with the Figma tools to get the page list in prototype order and what each screen shows.
- **Confluence, Jira, user stories, journey maps**: read them through their connectors if connected. If a source is not reachable, ask the user to paste or attach it rather than guessing.

### Intake

Ask only what the context did not answer, in one round, using AskUserQuestion where it is available. Confirm what you found instead of asking from scratch ("I found the Figma file for the onboarding flow, 6 screens. Is that the prototype?").

1. **Prototype**: Figma link or screens.
2. **Audience**: executives, internal team, engineers, front-end, clients. Sets depth and angle.
3. **Goal**: approval, feedback, or handoff to engineering. Decides what is must-say.
4. **Time available** in minutes.
5. **Sources**: Confluence pages, Jira tickets, user stories, journey maps. Several are fine.
6. **Room mode**: open room (no headphones, default) or headphones.

### Write the points

- **Intro**: 2 to 4 sentences for the presenter on what the prototyped solution does and the outcome it targets.
- **Pages**: one per prototype screen or step, in the order the presenter clicks through.
- **Points**: usually 5 to 10 per page, about 40 in total.
  - A cue of 6 to 8 words, written to be glanced at, not read. "Sorted by due date, overdue on top", not a sentence of explanation.
  - Angle every point to the audience. Executives: outcomes, risk, cost, timeline. Engineers: states, edge cases, data, components. Internal team: rationale and trade-offs.
  - **Must-say**: at most about a third of the points, chosen by the goal. If everything is must-say, the marker means nothing.
  - **Keywords**: 3 to 6 words or short phrases the presenter is likely to say aloud for this point. Include the screen's on-screen labels and the plain words for the idea. Multi-word phrases are stronger matches than single words. Avoid words shared by many points ("screen", "user", "button").
  - **Detail**, prepared now so it is instant during the session: `why` (1 to 2 lines of rationale), `sources` (links to the Jira ticket, user story or doc it comes from, https only), and where useful a likely audience question `q` with a short answer `a`.
- **Time check**: at roughly 45 to 60 seconds per point, if the points do not fit the slot, say so and suggest which optional points to cut.

### Save and hand off

1. Write the session to the companion with `db_write`, op `set`, path `sessions/<id>`, using the schema below. The id is a short slug: lowercase letters, digits and hyphens, for example `onboarding-execs-2026-12-12`. To change an existing session, `db_get` it first and write with its `ifVersion`.
2. In chat, give a short summary (pages, number of points, must-say count) and the companion link.
3. Remind the user, briefly:
   - Open the companion in the Claude desktop app (Chrome or Edge also work), in a tall narrow window beside the prototype.
   - On calls, share only the prototype window, never the whole screen.
   - A two-minute rehearsal (the Rehearse button) teaches the companion the words they actually use.

The user can edit, reorder, remove and add points in the companion. They can also ask for changes in chat: read the session, change it, write it back with `ifVersion`.

## Phase 2: Wrap-up

When the user comes back after a walkthrough ("I'm done", "re-check my walkthrough", "draft the follow-up"):

1. `db_get` the session. Statuses: `draft`, `live` (interrupted), `ended` (finished, not yet saved), `done` (saved).
2. Find transcripts:
   - `db_list` on `sessions/<id>/transcript`. Documents named `live-N` hold the companion's own transcript, `meeting-N` a pasted meeting transcript. Join parts in order of `n`.
   - If none was pasted, offer to look for one: Gemini meeting transcripts are saved as Google Docs in Google Drive, so search Drive for that meeting if Drive is connected. Granola or other notetakers: ask the user to paste or export it. The user can skip.
3. **Re-check coverage** with the meeting transcript when there is one: for each point not covered, decide whether the presenter actually covered it in other words. Mark those `covered: "transcript"`. Add audience questions the companion missed as questions with `src: "meeting"`, attached to the point they relate to. Write the changes back with `ifVersion`.
4. **Report in chat**: what was missed (must-say first), questions grouped by point, and anything the re-check changed.
5. **Refine for next time**: where detection missed a point the presenter clearly said, add the words they used to its keywords. Where a cue was unclear, offer a better one. Ask before writing these changes.
6. **Draft the follow-up in chat**: a message to the audience that answers open questions and covers missed must-say points in writing. Use the user's writing style if a writing-style skill is available.

## Session schema

```json
{
  "title": "Onboarding redesign: exec review",
  "date": "2026-12-12",
  "prototype": "https://www.figma.com/proto/...",
  "audience": "Executives",
  "goal": "Approval",
  "slot": 30,
  "mode": "room",
  "status": "draft",
  "intro": "2 to 4 sentences for the presenter.",
  "sources": [{"label": "PRD", "url": "https://..."}],
  "pages": [
    {
      "id": "p1",
      "name": "Sign-up",
      "points": [
        {
          "id": "p1a",
          "cue": "Email-first sign-up, social optional",
          "must": true,
          "keywords": ["email first", "social login", "sign up"],
          "detail": {
            "why": "Social-first lost 18% of enterprise users at SSO.",
            "sources": [{"label": "ABC-123", "url": "https://..."}],
            "q": "Why not Google sign-in first?",
            "a": "Enterprise accounts need SSO; Google stays one tap away."
          },
          "covered": null
        }
      ]
    }
  ],
  "questions": []
}
```

Field notes:

- `mode`: `room` or `head`. `slot`: minutes, a number.
- `covered`: `null`, `"auto"` (detected), `"manual"` (clicked), or `"transcript"` (found in the wrap-up re-check). The companion also writes `at` (seconds from start).
- `questions`: `{ "id", "text", "pointId", "pageId", "at", "src" }`, where `src` is `detected`, `manual` or `meeting`.
- The companion also writes `duration`, `savedAt`, `updated`, `meetingTranscript` and `liveTranscript` (booleans). Keep fields you don't change when writing back.
- Point and page ids must be unique within the session. Keep them stable when editing, so questions stay attached.

## Limits to tell the user about when relevant

- Listening uses Claude's dictation, available in the Claude desktop app main window and in Chrome or Edge, not Safari or Firefox. It needs the companion window to stay visible; minimizing it or covering it fully can stop listening, and the companion then shows a Resume button.
- Version 1 is English only.
- Detection is keyword based. It misses points said in very different words; the ✓ button and the wrap-up re-check cover that.
