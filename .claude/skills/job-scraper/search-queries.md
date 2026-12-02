# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary (global and market boards; scaffold more with `/add-portal`):
- **linkedin.com/jobs** - global; use the Visa sponsorship / relocation filters where available; also covered by the community `linkedin-search` CLI once installed
- **Germany:** StepStone.de, Xing, Indeed.de, Arbeitnow (visa-sponsorship friendly), Join.com, Berlin Startup Jobs, Honeypot/Talent.io-style marketplaces
- **Thailand:** JobsDB Thailand, LinkedIn Thailand, JobThai
- **Relocation/visa-focused boards:** Relocate.me, Landing.jobs, Otta/Welcome to the Jungle, Wellfound, Remote-friendly boards that state visa support
- **Europe:** Irish/Dutch/Nordic boards via LinkedIn (IrishJobs, Nationale Vacaturebank, Jobindex, Finn.no) only for English-language postings

Secondary: Google `site:` searches against target-company career pages (fintech and marketplace employers first).

## Query Categories

Languages: English only (see CLAUDE.md). Skip any posting that requires German/Thai as a job condition (Language Gate).

Each priority has **Plain terms** (one per line; portal CLIs, no location, no `OR`) and **WebSearch-only** blocks (Google syntax). Always combine role terms with the country tier being searched; run tier 1 countries first, then tier 2, then tier 3 (see `04-job-evaluation.md`, Candidate-specific rules).

Sponsorship matters on every query: prefer postings that say "visa sponsorship", "relocation", "Blue Card" or "international candidates welcome"; keep silent postings but mark `sponsorship: unverified`; drop postings that say "no sponsorship" / "must have right to work".

### Priority 1: Fintech - Tech Lead / Senior Engineer / Engineering Manager

#### Plain terms (portal CLIs)

```
Tech Lead fintech
Engineering Manager fintech
Senior Backend Engineer payments
Senior Software Engineer Golang
Staff Engineer payments
Tech Lead lending
Engineering Manager payments
Senior Software Engineer Java fintech
Lead Backend Engineer banking
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Engineering Manager" fintech Germany visa sponsorship
site:linkedin.com/jobs "Tech Lead" payments Germany relocation
site:linkedin.com/jobs "Senior Software Engineer" fintech Thailand
site:linkedin.com/jobs "Engineering Manager" fintech Bangkok
site:linkedin.com/jobs "Tech Lead" fintech Ireland OR Netherlands OR "United Kingdom" visa sponsorship
"Blue Card" "Senior Backend Engineer" payments OR lending OR banking
"visa sponsorship" "Engineering Manager" fintech Europe
```

### Priority 2: Marketplace / e-commerce

#### Plain terms (portal CLIs)

```
Engineering Manager marketplace
Tech Lead e-commerce
Senior Backend Engineer marketplace
Senior Software Engineer e-commerce platform
Engineering Manager growth platform
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Engineering Manager" marketplace Germany visa sponsorship
site:linkedin.com/jobs "Tech Lead" e-commerce Germany OR Netherlands OR Ireland relocation
site:linkedin.com/jobs "Senior Software Engineer" marketplace Thailand OR Bangkok
```

### Priority 3: Any industry (strong engineering product companies with sponsorship)

#### Plain terms (portal CLIs)

```
Engineering Manager
Tech Lead
Senior Software Engineer Golang
Senior Backend Engineer
Staff Software Engineer
Platform Engineer lead
```

#### WebSearch-only (`site:` fallback)

```
"visa sponsorship" "relocation" "Senior Software Engineer" Golang Germany
"visa sponsorship" "Engineering Manager" Germany OR Netherlands OR Ireland OR Sweden
site:linkedin.com/jobs "Tech Lead" "visa sponsorship" Canada
site:linkedin.com/jobs "Engineering Manager" "visa sponsorship" "United States"
```

### Priority 4: Agentic AI / platform engineering (adjacent)

#### Plain terms (portal CLIs)

```
AI platform engineer lead
Agentic AI engineer
Developer productivity engineering manager
Platform Engineering Manager
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Platform Engineering" "Engineering Manager" Germany visa sponsorship
site:linkedin.com/jobs "AI" "Tech Lead" Germany OR Thailand relocation
```

## Location Filter

**Never search for or list roles located in India** (no India, Bengaluru, Bangalore, Mumbai, Hyderabad, Pune, Delhi/NCR, Chennai, Gurgaon, Noida or "remote - India" locations). Drop any result whose location is in India before presenting it.

Relocation is wanted, so no commute limit applies. Search order and acceptance:
1. **Tier 1:** Germany (Berlin, Munich, Hamburg, Frankfurt, Cologne, remote-DE with visa support) and Thailand (Bangkok, remote-TH with visa support)
2. **Tier 2:** Ireland, Netherlands, Sweden, Denmark, Finland, Norway, Switzerland, UK, Portugal, Spain, Estonia (English-working-language postings only)
3. **Tier 3:** Canada, United States (flag H-1B lottery), UAE, Singapore, Australia, others
Reject postings that require existing citizenship, permanent residency or work authorization. Remote roles pass only with visa support or an employer-of-record.

## Language Filter

Your working language is English only (CLAUDE.md Languages table). Apply `04-job-evaluation.md`'s Language Gate: a posting requiring German, Thai or any other undeclared language as a job condition is excluded; a posting merely written in another language but not requiring it is fine, and "German is a plus" passes.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
