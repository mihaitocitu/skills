# First project journey (simple path)

Use this in step 5 of the simple path instead of the phase sections below. People on this path are getting started: the name may be a placeholder and the work a practice run. The goal is to finish one small loop end to end:

- make a prototype
- write down what was done
- see the prototype live

Give the four steps below as a short numbered guide, with each prompt copy-ready and `[project]` filled in. Skip the parts of step 1 that are already connected, and in step 2 lead with the Figma option if they gave a Figma file.

1. **Connect your places.** Connect Google Drive (https://claude.com/connectors/google-drive) so Claude can save notes in the project folder. The first time Claude commits to GitHub, the commit skill walks you through a one-time access setup.
2. **Make your first prototype.** Pick one way to start:
   - **From Figma:** "Turn this Figma frame into a clickable HTML prototype: [paste the frame's link]."
   - **From a description:** "Design a simple clickable prototype of [a sign-up flow for a plant-care app], with realistic sample content."
   - **Dashboard:** "Design a simple dashboard using Tailwind components."

   More examples (in the card, these sit behind a "More examples" button):
   - **Mobile login:** "Design a mobile login form."
   - **Website:** "Design a simple website for a [service] company."

   Then ask for changes the way you'd give feedback to a colleague.
3. **Write down what you did.** "Create a Google Doc in my project folder called '[project] progress and decisions'. Include what we've done so far, the design decisions we made, and why."
4. **See it live.** "Commit this prototype to my GitHub repository so I can see it live." The first time, Claude walks you through creating a GitHub access token, then saves the prototype, turns on the live link and gives it to you. It can take up to 10 minutes to appear the first time.

Close the guide with one line: once this loop feels easy, rerun `/design-kickoff` and pick "Use it regularly" to set up the full design process.

# AI across the design process

Use this in step 5 to build the "Your first steps with AI" guide. Each `##` heading matches a `data-value` of the phase pills in `assets/wizard.html`. For the person's phase, give "Where Claude helps" and "What stays with you" in two short sentences, then the three starter prompts as copy-ready lines, with the project name filled in where the prompt has `[project]`. Then add the next phase's heading in one line, so they can see where the process goes.

The principle behind every section: Claude speeds up the thinking and making around the work, while the designer owns judgment, real user contact, and decisions. Say this plainly to people who are new to AI.

## Discovery
**Where Claude helps:** turning a brief into research questions, drafting interview guides and surveys, summarizing desk research, and listing assumptions to test.
**What stays with you:** talking to real users and stakeholders. Claude can't replace what people actually say, and it must never invent quotes or findings.
**Starter prompts:**
- "Read the brief in our docs and list the assumptions behind [project] that we should test, grouped by user, business and tech."
- "Draft a 30-minute interview guide for the first round of user interviews on [project]. Keep questions open and non-leading."
- "Here are my notes from today's interview. Summarize the key points and quote only what's in the notes."

## Definition
**Where Claude helps:** clustering research notes into themes, drafting problem statements, how-might-we questions, and journey maps from your findings.
**What stays with you:** deciding which problem matters most and checking that every theme traces back to real evidence.
**Starter prompts:**
- "Cluster these research notes into themes, and show which note supports each theme."
- "Write three problem statement options for [project] based on the themes we found, and the trade-offs between them."
- "Draft a current-state journey map from our research, and mark every step we don't have evidence for."

## Ideation
**Where Claude helps:** generating many directions quickly, challenging ideas, and sketching flows and concepts to react to.
**What stays with you:** taste, picking directions, and judging what fits the users and the brand.
**Starter prompts:**
- "challenge: give me eight different ways to solve [the problem] for [project], including two unconventional ones."
- "Play a skeptical user and poke holes in this concept: [paste concept]."
- "Map the main user flow for this idea as a simple diagram."

## Prototyping
**Where Claude helps:** building clickable HTML prototypes from a description or a Figma frame, writing realistic content, and iterating fast on feedback.
**What stays with you:** the design decisions, visual quality, and whether the prototype tests the right question.
**Starter prompts:**
- "design a clickable prototype of the [screen] for [project], with realistic sample content."
- "Look at this Figma frame [link] and build it as a working HTML prototype."
- "Write the empty states, error messages and button labels for this flow."

## Testing
**Where Claude helps:** drafting test plans and tasks, reviewing a design against usability heuristics before testing, and summarizing test sessions.
**What stays with you:** running sessions with real people and deciding what the results mean for the design.
**Starter prompts:**
- "Write a usability test plan for this prototype with five tasks and what success looks like for each."
- "Review this screen against usability heuristics and rank the issues by severity."
- "Summarize these test notes: what worked, what didn't, and how many participants hit each issue."

## Handoff
**Where Claude helps:** writing specs, edge cases and acceptance criteria, documenting decisions, and checking the prototype for loose ends.
**What stays with you:** agreeing scope with developers and reviewing what gets built.
**Starter prompts:**
- "Write a developer handoff for this screen: states, edge cases and responsive behavior."
- "List the design decisions we made on [project] and why, for the team's docs."
- "Check this prototype for leftover placeholder text, broken links and inconsistent labels."

# Tips for people new to AI

Give these only to people who picked "New to AI" or "Tried a chatbot", as four short lines.

- **Give context, not just a task.** Say who it's for, what it's for and what good looks like. This Project already gives Claude your links and rules.
- **Treat the first answer as a draft.** Reply with what to change, just as you would give a colleague feedback.
- **Check its work.** Claude can be confidently wrong. Verify facts, numbers and anything that will reach a client.
- **Keep real users real.** Use Claude to prepare for and make sense of research, never to replace it.
