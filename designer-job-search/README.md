# Designer job search, a skill for Claude

## How it helps

Helps designers find roles that match their specialization instead of sorting through every opening.

- Searches only the sources you choose
- Keeps the search specific: company type, product, seniority and pay
- Shows the gaps in your resume, LinkedIn and portfolio for each role, so you know what to improve

## How it works

1. **A three-step intake.**
   - How it works: what Claude will do, in four points.
   - About you: name (optional), resume upload, LinkedIn profile, portfolio.
   - About the role: job titles, locations, company size and B2B or B2C, remote, hybrid or on-site, which job boards to search (plus specific companies), salary range.
2. **A search of the boards you chose.** LinkedIn, Indeed, company job pages (Greenhouse, Lever, Ashby, Workday), Wellfound, Glassdoor, Built In, Dribbble Jobs, remote boards, Hacker News "Who is hiring?" and local boards. Claude confirms each role is still open before showing it.
3. **Honest scores.** Each role gets a match % with a breakdown, the keywords you match and the ones you're missing, and flags such as pay below your minimum, hidden office days or a language requirement.
4. **A private shortlist page.** One card per role, with Apply (opens the employer's form), Optimize for this job, Read more, Mark as applied and Discard.
5. **A 30-day log.** Roles you mark as applied or discarded disappear from the page and from Claude's next searches for 30 days, then come back so you can follow up. Your decisions are saved with the page, so Claude reads them on the next run without you retyping anything.

## What it never does

- Post, message, comment, or turn on "Open to Work" on any platform.
- Create accounts, solve CAPTCHAs or type passwords for you.
- Submit an application without showing you everything first and getting two yeses: one for the summary and one before the final submit.
- Invent experience, numbers or job titles.

## Install

**In Claude (web, desktop or mobile)**
1. Download [`designer-job-search.skill`](https://github.com/mihaitocitu/skills/raw/main/designer-job-search.skill). It's a ZIP of this folder.
2. Make sure **Code execution and file creation** is on under **Settings → Capabilities**.
3. Go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and choose the file.
4. In a new chat, type `/designer-job-search`. The intake opens.

Team and Enterprise plans: an owner may need to turn on Skills in the organization settings first.

**In Claude Code**
Skills you turn on in your Claude account also load in Claude Code. Or copy the whole folder, `assets/` and `references/` included:

```bash
git clone https://github.com/mihaitocitu/skills.git
cp -r skills/designer-job-search ~/.claude/skills/
```

## Works best with

- **A browser Claude can use**, set up before your first search:
  - **Claude in Chrome** (comes with any paid Claude plan): install it from the Chrome Web Store, sign in with your Claude account, pin it, and sign in to LinkedIn in that Chrome.
  - **Or the Claude desktop app's built-in browser**: nothing to install. Sign in to LinkedIn there the first time Claude opens it.
  - Without a browser, Claude still searches company job pages and public job boards, but not LinkedIn's own search, so you'll see fewer LinkedIn roles and some may be out of date.
- **Artifacts turned on**, so the shortlist page and its 30-day log work. Without them, Claude sends the page as a file and decisions stay in that browser. A "Copy log for Claude" button lets you paste them back into the chat.

## Files

```
designer-job-search/
├── SKILL.md                      the workflow Claude follows
├── assets/
│   ├── intake-1-how-it-works.html    intake step 1, how it works
│   ├── intake-2-about-you.html       intake step 2, about you
│   ├── intake-3-about-the-role.html  intake step 3, about the role
│   └── shortlist-template.html   the shortlist page and its decision log
└── references/
    ├── search-playbook.md        how to search each board and verify roles
    └── scoring.md                rubric, deal-breakers and data formats
```

## Privacy

Your profile and decisions are saved where you work with Claude: on your private shortlist page, in a folder you connect, or in a Claude project. Nothing is sent anywhere else. The shortlist page is private until you choose to share it.
