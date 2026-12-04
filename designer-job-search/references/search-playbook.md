# Search playbook

How to search each board on the intake form, confirm roles are real and open, and capture a working apply link. Sites change their layouts often. When something here no longer works, adapt and tell the user what changed.

## Contents
1. Access methods, in order
2. Board by board
3. Verifying a role
4. Capturing the apply link and company details
5. De-duplication
6. Pace and limits

## 1. Access methods, in order

1. **Claude in Chrome**, when the session has it: the user's real Chrome with their own sign-ins. Best for LinkedIn and for career sites that build their job lists with JavaScript. Read the browser skill before the first step and work in a new tab.
2. **The desktop app's built-in browser** (tools named `Claude_Browser`), when Chrome isn't connected. It has its own sign-ins, separate from the user's Chrome: if LinkedIn isn't signed in there, open the LinkedIn sign-in page and let the user sign in themselves. It may ask the user to approve each site; ask once for the job sites you'll need, rather than page by page.
3. **Web search with `site:` filters**, then open each posting with WebFetch or the browser. Works well for applicant tracking boards (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Workday), public listings and the Hacker News thread. Results can be stale or skewed to one country, so always open the posting.
4. **The user pastes links or text.** Always fine; score those the same way.

A workspace shell usually can't reach job sites, so don't fetch them from the shell. If a site is declined, blocked, or shows a login wall or a bot check, stop on that site (never work around it), say so in one line, and continue with the rest.

## 2. Board by board

Search one title variant at a time, with the user's locations and work modes. Include equivalent titles (Product Designer, UX Designer, UI/UX Designer, Interaction Designer, Experience Designer) and the local-language forms where employers post in another language. In Quebec, for example, add "designer de produit" and "concepteur UX".

**LinkedIn**
- Search URL: `https://www.linkedin.com/jobs/search/?keywords=<query>&location=<place>&f_TPR=r2592000&f_WT=<mode>`. `f_TPR`: r604800 is the past week, r1814400 three weeks, r2592000 30 days. `f_WT`: 1 on-site, 2 remote, 3 hybrid.
- LinkedIn may redirect to `/jobs/search-results/` and drop or add filters on its own (a salary filter, for example), so read the location and pay on every card instead of trusting the filters.
- Cards: `div[componentkey^="job-card-component-ref-"]` (the job id is the attribute minus that prefix) or `li[data-occludable-job-id]`. Signed out, the public page uses `.base-card`. Scroll the results list a few times before reading cards.
- Read postings at `https://www.linkedin.com/jobs/view/<id>/`. Wait about 3 seconds, take the text after "About the job" and cut it at "About the company", or pay figures from the sidebar get mixed in.
- Browser tool output is often cut off after about 1,000 to 1,500 characters and may be blocked if it contains `?`, `=` or `&`. Return compact findings: id, title, company, location, pay, plus regex hits for pay, location rules, language, years and leadership. Strip those characters.
- A posting the user already applied to shows "Application submitted". Ask about any you find that aren't in the log.
- Collect only roles whose title contains a design term.

**Company job pages (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Workday)**
- Example queries: `site:job-boards.greenhouse.io "senior product designer" <country>`, `site:jobs.lever.co "product designer" remote`, `site:jobs.ashbyhq.com "UX designer" <city>`, `site:myworkdayjobs.com "product designer" <country>`.
- The posting page is usually the application form itself, which makes these the best Apply links.
- Always confirm on the company's board index (for example `job-boards.greenhouse.io/<company>`) that the role is still listed. See section 3.

**The user's specific companies.** Find each company's official careers page once (check it's the company's own domain) and search it every run. Big companies use their own titles and levels: judge the level from qualifications and pay, not the title alone. Never join a talent community or create a profile there.

**Indeed.** Search one title at a time with a date filter. Indeed often shows pay. Prefer the "Apply on company site" destination. Indeed shows bot checks quickly: if one appears, stop on Indeed.

**Wellfound.** Startup roles, usually with salary and equity. Some pages need a login; if the browser isn't signed in, use `site:wellfound.com/jobs` searches and open the public pages.

**Glassdoor.** Mostly behind a login. Use it only when the browser is already signed in, and mainly for salary and company signals. Never sign up.

**Built In.** Good for tech companies by city (Built In Toronto, NYC, Austin and others). Postings link to the company's form.

**Dribbble Jobs.** More agency and visual roles. Check that each posting is product design.

**Remote boards (We Work Remotely, Remote OK, Welcome to the Jungle).** Keep only roles open to the user's country or time zone.

**Hacker News "Who is hiring?"** The monthly thread, posted on the first weekday of each month. Search the current and previous threads for "designer" and keep rows matching the user's locations or remote rules. Good for AI and developer-tool startups.

**Local boards.** Ask which country, or infer it from the locations, then use that country's main boards. Examples: Canada: Job Bank, Talent.com, Jobillico, Jobboom. UK: Otta, Reed, Totaljobs. US: Built In, USAJobs for public sector. Many local boards list agencies; apply the user's company-type preferences.

## 3. Verifying a role

Before a role goes on the page:
1. Open the posting and read it to the end, including the qualifications and the location rules ("excluding Quebec", "must be in the office 3 days").
2. **Confirm it's still open on the company's current job list.** Closed postings often keep loading at their old address, and cached page reads can return them. If the role isn't on the company's list, it's closed: put it under Filtered out as "Closed" with the date.
3. Note the posting or repost date and, when shown, the applicant count. Old reposts with many applicants matter for the user's odds.
4. Note anything that contradicts the listing: a "remote" role whose text names office days, a band in another currency, a role posted by a staffing agency for an unnamed client.

## 4. Capturing the apply link and company details

While the posting is open, record:
- **Apply link.** Don't click Apply. On a company or applicant-tracking page, the posting address is usually the form. On LinkedIn, an external apply button's `href` contains `safety/go` or `externalApply`: read its `url` parameter and keep host and path (plus `gh_jid` for Greenhouse). If the destination is only a careers home page, use the board posting instead and label the button "Apply on <board>". Easy Apply roles use the LinkedIn posting.
- **Source:** the board where it was found and every other board listing it.
- **Company website and a one-line summary** (about 20 words: what the company does). Take them from the posting, the company's site or its LinkedIn page. Leave either empty rather than guess.

## 5. De-duplication

Merge postings into one card when the company matches and the title matches once level words in brackets, "Remote", location suffixes and language twins are removed. Big companies often post one role for several cities: keep one card and list the cities. Keep the most direct apply link (company page, then LinkedIn, then other boards). When boards disagree on pay or location, trust the company's own page. Check every new posting against the decision log before scoring it.

## 6. Pace and limits

Keep a modest pace on every site: no mass scraping and no parallel hammering of one site. Batch browser steps when the tool allows it (about four postings per batch keeps output readable). Never use a workaround for login walls, rate limits or verification checks.
