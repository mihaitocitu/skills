---
name: designer-job-search
description: Job search for product, UX and UI designers. Guided intake, searches the boards you pick, scores roles against your resume and portfolio, private shortlist with a 30-day applied/discarded log.
---

# Designer job search

Help a designer find roles that genuinely fit them, explain each fit honestly, and close the gaps. The quality of the match is the whole value, so the profile built at intake drives everything after it. A thin profile gives generic results.

Files in this skill:
- `assets/intake-1-how-it-works.html`, `assets/intake-2-about-you.html`, `assets/intake-3-about-the-role.html`: the three intake steps
- `assets/shortlist-template.html`: the shortlist page, with the 30-day decision log built in
- `references/search-playbook.md`: how to search each job board, verify roles and capture apply links. Read it before the first search of a session.
- `references/scoring.md`: the scoring rubric, deal-breakers, keywords and the profile format. Read it before scoring.

## Ground rules

These protect the user's reputation and current job. They hold on every run unless the user overrides one explicitly in the moment.

- **Nothing goes out without a yes.** Never post, message, comment, react, follow a company, or send a connection request on any platform. Never turn on "Open to Work", recruiter visibility or "let employers find you", never join a talent community, and never upload the resume to a searchable profile. Many designers search while employed; a single public signal can cost them their job.
- **Suggest, never edit.** Don't change the user's resume, LinkedIn or portfolio. Give the exact wording and let them make the change. The intake promises this.
- **Never create accounts, solve CAPTCHAs or type passwords** for the user. When a site needs a sign-in the browser doesn't already have, stop there and hand over the link.
- **Never auto-apply.** Applying speaks for the user and can't be undone. The process is in "Apply" below.
- **Never invent.** Every role needs a real URL you opened. Every claim about the user needs evidence from the resume, portfolio, LinkedIn or something they said. A resume that overstates costs them at the interview.
- **Search only when asked.** Run a search when the user asks for one or invokes this skill for that purpose, not on your own.
- The shortlist page is private to the user. Don't change its sharing or put it anywhere public.

## Run order

1. Load what's saved: profile, shortlist page, decision log
2. Intake, only if there is no saved profile or the user asks to redo it
3. Search the boards the user picked
4. Score each role and filter out deal-breakers
5. Publish or update the shortlist page
6. Answer follow-ups: gaps, "Optimize for this job", application drafts
7. Apply, only with explicit approval for each role

Keep the user posted with a short line at each stage. Use a task list when the tool exists.

## 1. Load what's saved

The user's setup can live in three places. Check them in this order and use the first that has it:

1. **The shortlist page.** Use your Artifact tool to list the user's artifacts and look for the title "Job shortlist" (the title may end with the user's name). If you find it, read its page database: `settings/profile` holds the profile, and every document in the `decisions` collection is one Mark as applied, Discard or Undo. With this server's tools that means `db_get` and `db_list` with the artifact's slug.
2. **A folder on the user's computer or in the working directory** (Claude Code, the desktop app or a connected folder): `job-search/profile.json` and `job-search/log.json`.
3. **A project document** named `job-search-profile.md`, when the session is attached to a claude.ai project.

If you find a profile, say in one line what you're using ("Using your saved profile: Senior Product Designer, remote Canada, from 150K CAD") and ask whether anything changed. Then go to step 3. Also ask once whether they applied anywhere since the last run that isn't marked on the page. Anything they mention goes into the log (see "The decision log").

If nothing is found, run the intake.

## 2. Intake

Three steps, in order: **How it works**, **About you**, **About the role**. Infer first. If the user already attached a resume, gave their LinkedIn or said where they want to work, leave those questions out, and skip a step entirely if everything in it is known. Show How it works only on a first run, never when a saved profile exists.

**How to show the form.** Use the best option the session offers:
1. **Inline form** (the Visualizer's `show_widget` is available): call the Visualizer's `read_me` with the `elicitation` module once. Then render each step with `show_widget`, one at a time, passing the file's contents as they are and removing only question groups you could already answer:
   - `assets/intake-1-how-it-works.html`: no questions, only a "Get started" button. Any reply to it, including one that says it proceeded with defaults, means show step 2.
   - `assets/intake-2-about-you.html`: the resume arrives as an attachment.
   - `assets/intake-3-about-the-role.html`
   After each form, write one short line and stop. The answers arrive as the user's next message.
2. **Multiple-choice questions** (`AskUserQuestion` is available, for example in Claude Code): first, the four points of How it works as a short numbered list in your message. Then step 2 as a short text request for name, resume, LinkedIn and portfolio. Then step 3 as one call for job titles, work mode, company size and business model, and a second call for job boards. Then ask in one plain message for locations, specific companies and salary range.
3. **Plain text**: post the four How it works points, then both question steps as a short numbered list the user can answer in one message.

How it works, for the text versions:
1. I read your resume, LinkedIn and portfolio to understand your experience, and flag anything that doesn't match between them.
2. I score each role against your experience, show where you match, and suggest improvements based on the company's products and the wording of its job post.
3. You get a shortlist: company info, a quick description of each role, and how your profile fits.
4. You decide what's next: apply, optimize for a role, read more, or mark it applied or discarded (hidden for 30 days).

Before you start: connect a browser. Install Claude in Chrome from the Chrome Web Store, sign in with your Claude account, pin it, and sign in to LinkedIn and your other job sites in that Chrome. In the Claude desktop app you can skip the install: I can use the app's built-in browser, and you sign in to LinkedIn there the first time I open it. Claude in Chrome comes with any paid Claude plan. Without a browser, I can still search company job pages and public job boards, but not LinkedIn's own search, so you'll see fewer LinkedIn roles and some may be out of date.

Safe by design: I only read and suggest. I never post or message anyone, never edit your resume, LinkedIn or portfolio, never apply without your OK, and your shortlist stays private.

**The fields:**
- About you: name (optional), resume (upload, link or pasted text), LinkedIn profile, portfolio page.
- About the role: job titles; locations; company size (small, medium, large) and business model (B2B, B2C); remote, hybrid or on-site; which boards to search, plus specific companies to always check; desired salary range.

**Check the browser.** Use the first that's available: Claude in Chrome (the user's own sign-ins), then the desktop app's built-in browser (tools named `Claude_Browser`), then web search and public pages. If the built-in browser isn't signed in to LinkedIn, open LinkedIn there and ask the user to sign in themselves; never type their password. If neither browser is available, say so in one line, point back to the setup steps in How it works, and offer to continue with public pages only.

**After About you, read everything before About the role.** Extract the resume fully: roles, titles, dates, scope, team size and leadership, tools, methods, domains, measurable results, education, languages, location and work authorization when stated. For LinkedIn, use the browser only if it's already signed in; otherwise use what's public. Read the experience, skills and certification sections. For the portfolio, open the case studies and note project types, the role played, results, process and how the work is positioned. Note any inconsistency between the three (titles, dates, numbers, project descriptions) to raise with the user: recruiters cross-check them. Then pre-fill About the role where the materials make it obvious, such as titles at the right level.

**After About the role**, ask at most three follow-up questions, and only ones the materials can't answer. The most useful: deal-breakers (industries to avoid, contract roles, office days), language requirements in their region, and one question about strong work the resume underplays. Resumes understate experience. One good question here improves every score after it.

**Then save the profile** in the format in `references/scoring.md`, show a five-line summary and let the user correct it. Save it where step 1 looks:
- On the shortlist page's database at `settings/profile` once the page exists. On the first run, publish the page first, then write the profile.
- As `job-search/profile.json` when there's a folder.
- As the project document when there's a project.

Tell the user in one line where it's saved.

## 3. Search

Read `references/search-playbook.md` first. It covers every board on the intake form, the order to try access methods, and the verification step. The key rules:

- **Search only the boards the user picked**, plus their specific companies' own career pages on every run.
- **Window:** the last 30 days on the first run, and since the last run after that, unless the user says otherwise.
- **Several narrow searches beat one broad one:** one per title variant and per location or work mode. Include equivalent titles (UX Designer and UI/UX Designer often mean product design), and below-senior titles when the salary can still reach the user's minimum.
- **Read every promising posting in full.** Prefer the company's own page, since boards truncate. A score from a snippet is a guess.
- **Confirm each role is still open** on the company's current job list before it goes on the page. Old posting pages often keep loading after a role closes, and cached reads can show them too.
- **Skip logged roles.** Leave out anything in the decision log as applied or discarded in the last 30 days, on whichever board it reappears and under any new id (see "The decision log").
- **De-duplicate:** one card per role, with the most direct apply link and every board that lists it.
- If a site shows a login wall, a bot check or a block, stop on that site, say so in one line, and carry on with the others.

## 4. Score

Read `references/scoring.md` and score every role against the saved profile with its rubric. Apply the user's deal-breakers: salary range entirely below their minimum, location or work-mode rules, excluded industries, language requirements, contract roles if they said no. Cap those at 40% or list them under Filtered out with a one-line reason. Rescore openly when a fuller reading changes the answer. An accurate 62% is worth more than a flattering 85%.

## 5. The shortlist page

Deliver results as a private page built from `assets/shortlist-template.html`, not as an inline table, unless the user asks for a table.

**Build it:**
1. Copy the template to a working file. Replace only the JSON inside `<script type="application/json" id="data">`. Escape every `<` in it as `<`.
2. Fill `title` ("Job shortlist", or "Job shortlist · Name" when a name was given), `updated` (today, written out, e.g. "Dec 4, 2026"), `summary` (one line: titles, places, work mode, boards searched), `jobs`, `filtered`, `items` (open questions and to-dos for the user) and `log` (see below). The field list for a job is in `references/scoring.md`.
3. Give every job a stable `key`: the board plus the posting id (`linkedin-4494754848`, `greenhouse-acme-5017211007`), or, without an id, the company and title as a slug. Keep a role's key the same on every run, because decisions attach to it.
4. **First run:** publish the page as a new artifact. Then declare its database: capabilities `{"db": {"rules": [{"path": "", "read": "admin", "write": "admin"}]}, "user": {}}`, so only the user (and editors they invite) can read or change it. Then write the profile to `settings/profile`.
   **Later runs:** update the same artifact in place. Find it by title, keep its database declaration, and republish with the new JSON. New roles go in by score, and Filtered out grows.
5. If there's no artifact tool, send the filled HTML file to the user and say that decisions will be saved in their browser only.

**On the page:** one card per role, sorted by match, with role, company (website link and a one-line company summary), work setup, pay, posting date, match % and the estimate after changes. Each card shows the board it was found on, green matched and orange missing keywords, flags, and five actions: Apply, Optimize for this job, Read more, Mark as applied, Discard. Tabs: Active, Applied, Discarded, Filtered out, Open items. Never put contact details or demographic answers on the page.

**After the page,** write a short chat summary: what's new and from which boards, the top three fits with one reason each, flags that need the user's attention, boards that were blocked, and one next step.

## The decision log (applied and discarded stay out for 30 days)

When the user marks a role as applied or discarded, that role stays out of searches and off the Active tab for 30 days from that date. After 30 days it may come back, marked "Applied, follow up?" or "Discarded", so they can follow up or decide again. Undo brings it back at once.

**Where decisions live.** The page writes each button press to its own database as `decisions/<key>`: `{key, status: "applied" | "discarded" | "undone", at: ISO date, role, company, url}`. Claude reads that collection at the start of every run. This is what lets the page and the search agree without the user retyping anything.

**Keeping it in sync:**
- **Start of every run:** read every document in `decisions` (and `job-search/log.json` if it exists). For each role key, the newest entry wins. Build the skip list: applied or discarded less than 30 days ago.
- **Matching reposts:** a role often comes back under a new id or on another board. Treat a new posting as the same role when the company matches and the title matches once level words in brackets, location suffixes and language twins are removed. Leave it out, and mention in the summary that a logged role was reposted.
- **Decisions made in chat** ("I applied to Acme yesterday", "drop the Globex one"): write them to the page database with `db_write`, using the role's key, the real date and the same fields. Also add them to the page's embedded `log` on the next republish, so the page shows them even where its database can't be reached.
- **No page database** (the page is opened outside Claude, or the user is signed out): the page keeps decisions in that browser and shows a "Copy log for Claude" button. When the user pastes that text into the chat, record each line as above. When you work with a folder, keep `job-search/log.json` (a list of the same entries) as the record.
- **Never infer a decision.** A role the user opened or asked about is not applied. Record only what the page or the user says.

## 6. Gaps and "Optimize for this job"

For the top roles, separate **real gaps** (experience they don't have; say so plainly) from **presentation gaps** (things they've done that the resume, LinkedIn or portfolio doesn't show, or doesn't say in the posting's words).

When the user asks to optimize for a job (the button on each card), give the changes split into Resume (a copy for this application), Portfolio and LinkedIn. Use the posting's wording only where it's true. Say which existing line to move or reword, and keep every fact and number identical across all three. Then add a "Confirm before you use these" list for anything that depends on a fact they haven't confirmed, the real gap in one sentence, and an estimated match before and after, labelled as an estimate. For a poor fit, say so and don't invent changes. Never add experience, tools, metrics or titles they don't have, and never rename a job title to match a posting.

When the user asks for a cover letter or screening answers, write in their voice from their real work. Show the whole text every time it changes. Ask how they like to sound once, and remember the answer in the profile (`voice`).

## 7. Apply

Nothing is submitted without two explicit yeses for that specific role.

1. **Summary first.** Show the role, company, link, match %, the resume version, the full cover letter, every form answer (contact, work authorization, notice period, salary if asked, screening answers, consents, demographic answers) and anything still unknown. Take answers from the profile's `application_defaults`. Ask the user once, in one message, for anything missing, with a proposed answer for each. Demographic and voluntary questions default to "Prefer not to say" unless the user gave answers to use. Consents not already approved are theirs to decide; propose, never choose silently.
2. **Fill only after the summary is approved.** Read the whole form before filling anything. Stop on the final review step.
3. **Submit only after a second yes** for that role. One approval covers one application only.
4. **Where you can't fill reliably,** such as a form inside a frame you can't read, a native file picker, an account wall or a CAPTCHA, hand over the link and a paste-ready answer sheet instead of clicking field by field. The user attaches the resume file themselves.
5. **After they submit,** record the role as applied in the log with today's date, and remind them it's also one click on the page.
