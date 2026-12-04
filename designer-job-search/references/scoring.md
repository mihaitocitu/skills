# Scoring, filters and data formats

## Contents
1. Scoring rubric
2. Deal-breakers and flags
3. Keywords
4. Profile format
5. Job and filtered entries for the shortlist page

## 1. Scoring rubric

Match % is a weighted sum of five dimensions, each scored 0 to 100 against the full posting, then rounded to a whole number.

| Dimension | Weight | What it measures |
|---|---|---|
| Role and seniority fit | 25% | Title level, scope and leadership expectations against the user's level |
| Skills and tools | 25% | Required and preferred skills, methods and tools the user has evidence for |
| Domain and industry | 20% | Industry, product type, customer type |
| Experience depth | 15% | Years and kind of experience asked for against real, documented experience |
| Preferences and logistics | 15% | Location, work mode, company size, B2B or B2C, salary, language |

- Separate **required** from **nice to have**. A missing requirement costs much more than a missing preference.
- Count a skill as matched only with evidence: a resume line, a portfolio project, a LinkedIn entry or something the user said. A skill they could probably claim but haven't shown is a presentation gap, not a match.
- A seniority mismatch counts in both directions. A junior role is a poor fit for a senior designer, not a safe one. Exception: when the user said pay matters more than title and the posted pay reaches their minimum, don't penalize a lower title, and flag the overqualification risk.
- When the posting is vague or truncated, mark the score "low confidence".
- For "Optimize for this job", also estimate the match if the presentation gaps were fixed. Keep it separate from the current score.

## 2. Deal-breakers and flags

From the profile, a role is a deal-breaker when:
- its salary range tops out below the user's minimum (a range that straddles the minimum is fine but flagged);
- its location or work mode conflicts with the user's (office days in a city they don't live in, a country they can't work in, "excluding <their region>");
- it's in an industry they excluded, or is a contract role when they said permanent only;
- it states a language requirement they don't meet. A posting written in another language, or a legally required translated twin, is not a requirement by itself. Quote the exact line when one is stated.

Cap deal-breakers at 40% or list them under Filtered out with a short reason. "Closed" is a reason too.

Before finalizing any score, check the full posting for these and put each in the role's flags:
- location text that contradicts the listing;
- pay: a band below or straddling the minimum, a band in another currency, variable pay (OTE) included in the range, or no range at all;
- contract or permanent; whether it manages people;
- staffing agency or recruiter posting for an unnamed company;
- a minimum requirement the user clearly lacks. Say it plainly.

## 3. Keywords

For each role, list 5 to 10 **matched** keywords (from the posting, in its wording, with evidence in the profile) and 5 to 10 **missing** ones (required or repeated in the posting, not evidenced in the profile). Prefer skills, domains and methods over generic words like "collaborative" or "passionate".

## 4. Profile format

Save it as JSON. Every field comes from the resume, portfolio, LinkedIn or the user's own words. Mark anything inferred with `"confidence": "inferred"` until they confirm it.

```json
{
  "updated": "YYYY-MM-DD",
  "name": "",
  "links": {"linkedin": "", "portfolio": "", "resume": "where the resume lives (file name or link)"},
  "summary": "2-3 sentence positioning in the user's own terms",
  "target": {
    "titles": ["Senior Product Designer", "UX Designer"],
    "locations": ["Toronto", "Remote (Canada)"],
    "work_modes": ["remote", "hybrid"],
    "company_sizes": ["small", "medium"],
    "business_models": ["B2B"],
    "boards": ["LinkedIn", "Company job pages", "Wellfound"],
    "companies": ["companies to always check"],
    "salary": {"min": 140000, "max": 180000, "currency": "CAD", "period": "year"},
    "pay_over_title": false,
    "languages": [],
    "deal_breakers": []
  },
  "experience": [
    {"company": "", "title": "", "start": "YYYY-MM", "end": "YYYY-MM | present", "scope": "", "team": "", "outcomes": [], "tools": [], "source": "resume | portfolio | linkedin | user"}
  ],
  "skills": {"design": [], "research": [], "leadership": [], "tools": [], "domains": []},
  "portfolio_projects": [{"name": "", "role": "", "problem": "", "outcome": "", "url": ""}],
  "keywords": {"titles": [], "domain_skills": [], "tools_methods": []},
  "known_gaps": [],
  "confidential": "work or client names that must never appear in public-facing text",
  "voice": "how they want letters and answers to sound, once they say",
  "application_defaults": {
    "contact": "only what they choose to give: email, phone, city, postal code",
    "work_authorization": "",
    "notice_period": "",
    "salary_answer": "what to put when a form requires a number",
    "approved_consents": [],
    "demographic_answers": "prefer not to say, unless they give answers"
  },
  "last_run": "YYYY-MM-DD"
}
```

Count years of experience from dates, design roles only, since postings ask for "X+ years in product design".

## 5. Job and filtered entries for the shortlist page

Each entry in `jobs`:

```json
{
  "key": "linkedin-4494754848",
  "role": "Lead Product Designer, Incubator",
  "company": "Acme",
  "site": "https://acme.com",
  "blurb": "One line on what the company does.",
  "setup": "Remote, Canada",
  "pay": "CAD 156K to 184K",
  "posted": "Posted Nov 25",
  "match": 74,
  "est": 78,
  "src": ["LinkedIn", "Company job page"],
  "apply": "https://jobs.ashbyhq.com/acme/...",
  "direct": 1,
  "target": false,
  "badges": [["New Dec 4", ""]],
  "matched": ["Trust and user control", "Design systems"],
  "missing": ["Production front-end code"],
  "flags": ["The band straddles your minimum."],
  "about": "Two or three sentences on the role.",
  "facts": ["About 50 applicants", "12+ years asked"],
  "opt": {"resume": [], "website": [], "linkedin": [], "questions": [], "gap": "The real gap in one sentence."}
}
```

- `direct`: 1 when `apply` is the employer's form, 0 when it's a board posting (the button then reads "Apply on <first source>").
- `target`: true for the user's specific companies.
- `badges`: `[text, ""]`, or `[text, "warn"]` for orange.
- Links must start with `https://`, or the page drops them.

Each entry in `filtered`: `{"role": "", "company": "", "why": "one-line reason", "url": "https://..."}`.

Each entry in `items`: `{"id": "short-id", "text": "An open question or to-do for the user"}`.

Each entry in `log`, for decisions made in chat that the page should show: `{"key": "", "status": "applied | discarded | undone", "at": "ISO date", "role": "", "company": "", "url": ""}`.
