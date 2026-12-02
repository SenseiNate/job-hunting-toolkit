# Job Hunting Toolkit

Two Claude Projects that run a job search end to end: one screens postings and builds tailored
resumes and cover letters, the other builds interview prep cards for every round. Both follow one
hard rule: **the AI can only use accomplishments you actually wrote down.** No made-up skills, no
invented metrics, nothing that falls apart when an interviewer asks a follow-up question.

Free and self-hosted. Everything runs inside Claude Projects on claude.ai. Nothing to install and
no subscription beyond the Claude plan you already have.

Repo: https://github.com/SenseiNate/job-hunting-toolkit

## Why this exists

Most AI resume tools fail in one of two ways. They invent plausible-sounding experience you don't
have, which gets caught in the interview. Or they produce generic, keyword-stuffed bullets that
read like every other applicant's. This toolkit avoids both with one rule: the AI only uses content
you already wrote down. Its job is to pick which real accomplishments fit a posting and phrase them
for it.

## The pipeline

```
1. Find a job posting
        │
        ▼
2. RESUME SCANNER & BUILDER  ──▶  screening verdict + tailored resume + cover letter
   (/01-resume-scanner-builder)
        │
        │  (the resume you actually submitted)
        ▼
3. Get an interview
        │
        ▼
4. INTERVIEW PREP CARD BUILDER  ──▶  a live-reference prep card, one per round
   (/02-interview-prep-card-builder)
        │
        ▼
5. Debrief after each round → card updates for the next one
```

Both Projects read from **the same Data Bank file**. You build it once, upload it to both Projects,
and update it in one place (Mode 3 of the resume system) whenever something new happens. You never
keep two records of your own work.

## What's in the repo

```
job-hunting-toolkit/
├── README.md                               this file
├── LICENSE                                 MIT
│
├── 01-resume-scanner-builder/
│   ├── SETUP_GUIDE.md                      zero to working system, start here
│   ├── PROJECT_SYSTEM_PROMPT.md            paste into the Project's custom instructions
│   ├── MANIFESTO_TEMPLATE.md               your rulebook: tracks, screening, format, translation
│   ├── DATA_BANK_TEMPLATE.md               your accomplishments, the shared source of truth
│   ├── BRAND_TEMPLATE.md                   optional voice and brand doc
│   ├── Resume_Application_Rejection_Tips.txt  21 starter rejection patterns for Mode 4
│   └── templates/
│       ├── Skeleton_Resume.docx            one-page, ATS-safe resume in the locked layout
│       ├── Skeleton_Cover_Letter.docx      four-paragraph cover letter in the locked layout
│       └── Skeleton_Format_Example.txt     plain-text map of the layout, spacing, and bullet counts
│
└── 02-interview-prep-card-builder/
    ├── INTERVIEW_CARD_SPEC.md              the full card-building ruleset (uploaded as project knowledge)
    ├── PROJECT_INSTRUCTIONS.md             paste into the Project's custom instructions
    ├── MASTER_DATA_BANK_TEMPLATE.txt       slimmer data bank, if you only use interview prep
    ├── INTERVIEW_PREP_CARD_SKELETON_GOLD.html  structure, styling, and JS every card matches
    └── KICKOFF_PROMPT.txt                  exact messages to start a card and update it
```

If you set up both Projects, fill in `DATA_BANK_TEMPLATE.md` and upload that same file to both. The
interview folder's `MASTER_DATA_BANK_TEMPLATE.txt` is there if you only want the interview side.

## What each side gives you

**Resume Scanner & Builder.** Paste a job description and Claude runs a fixed screening protocol
against your Manifesto: a PASS or SKIP verdict with the reason, a base-pay check, any real gaps
named plainly with options, then a tailored one-page resume and matching cover letter as .docx
files. Every pick cites the Data Bank entry it came from so you can check it. It has four modes:

1. Resume tailoring and job screening (the default when you paste a JD)
2. LinkedIn optimization
3. Manifesto and Data Bank maintenance
4. Rejection analysis, using `Resume_Application_Rejection_Tips.txt`

**Interview Prep Card Builder.** Give it the job description and the resume you actually submitted
and get one HTML file per round with:

- **Live** tab for video calls: your top 8 stories on number keys, a "they ask, you tell" router, an
  answer timer, and a notes box for the debrief.
- **Resume Stories** and **JD Question Stories**: every submitted bullet and every JD line gets a
  real story or an honest gap answer.
- **Drill** flashcards built from the card itself, for rehearsing out loud.
- **Pocket** card that fits a phone and prints to one sheet for in-person rounds.
- A **Story Sheet** companion (PDF and HTML) with every story laid out flat.

## What's new

**Resume side (v3)**

- Locked one-page, ATS-safe layout: single column, tested spacing, fixed bullet shape, no
  Professional Summary by default, location on the name line.
- Step 0 lane, level, and mission check, base-salary-only comp check, and a tracker log line.
- Altitude Tier, domain-depth refinements, sector purity checklists, and a silent compliance check
  before every file.
- Recency-weighted bullet counts, a strongest-fact rule, a single-proof-point cover letter hook, and
  a pre-present verification list.
- Optional `BRAND_TEMPLATE.md`, interview principles, and a starter rejection-tips list.

**Interview side**

- Live layer: Live, Drill, and Pocket tabs, all rendered from one `LIVE` object so they never drift
  from the card.
- JD Question Stories tab and JD Map, so coverage against the posting is checked separately from
  coverage of the resume.
- Open-ended question block on every card: clarify first, outline, stop.
- Story Sheet companion file and a debrief loop that updates the same card round to round.

## Setup

**Resume Project (do this first).** Full walkthrough in `01-resume-scanner-builder/SETUP_GUIDE.md`.

1. Fill in `DATA_BANK_TEMPLATE.md` with your real accomplishments, or bootstrap it from an existing
   resume (the guide has the prompt).
2. Fill in `MANIFESTO_TEMPLATE.md`: your tracks, screening rules, format, and translation table.
3. Create a Claude Project and paste everything below the line in `PROJECT_SYSTEM_PROMPT.md` into
   its custom instructions.
4. Upload your Data Bank, Manifesto, and `Skeleton_Format_Example.txt` as project knowledge, plus
   `BRAND_TEMPLATE.md` and the rejection tips if you use them.
5. Paste a job description and check the first build line by line against your Data Bank.

**Interview Project (once you have a real interview).**

1. Fill in `PROJECT_INSTRUCTIONS.md` with your profile and comp anchor.
2. Create a second Claude Project and paste `PROJECT_INSTRUCTIONS.md` into its custom instructions.
3. Upload the same Data Bank, `INTERVIEW_CARD_SPEC.md`, `KICKOFF_PROMPT.txt`, and
   `INTERVIEW_PREP_CARD_SKELETON_GOLD.html` as project knowledge.
4. One chat per role. Upload the JD and the resume you submitted, then send the first message in
   `KICKOFF_PROMPT.txt`. After each round, paste your Live tab notes and send the update message.

You end up with two Claude Projects with different custom instructions, sharing one source of truth.

## Why two Projects instead of one

A resume build and an interview card ask the AI to do different jobs. One screens and writes. The
other researches interviewers and builds a searchable reference tool. Each Project's instructions
are already long and specific, and combining them would have the two fighting for context. Keeping
them separate and sharing only the Data Bank keeps each one focused and keeps your record from
drifting.

## Ground rules both systems enforce

- No fabricated skills, tools, metrics, or experience. Anything a job needs that isn't in your Data
  Bank gets flagged as a gap, not invented.
- Every claim traces back to a specific Data Bank entry, by accomplishment ID in the resume system
  and by source line in the prep cards.
- Compensation and location are reported as information, never used as a silent pass/fail filter.
- You make every judgment call. The system lays out options and a lean. It doesn't decide for you.

## Before you publish your own fork

Your filled-in Data Bank, Manifesto, and brand doc hold personal details: pay, clearance, employer
specifics, contact info. Keep them out of any public repo. Upload them to your Claude Projects only,
or add them to `.gitignore`. If one ever lands in a commit, deleting the file later isn't enough
since it stays in the git history; rewrite the history or start the repo fresh.

## Contributing

Issues and pull requests are welcome. Useful contributions:

- A new pattern for `Resume_Application_Rejection_Tips.txt` you've actually seen cost an interview.
- A Domain Fundamentals block for a field other than systems engineering.
- Fixes where a template and its README disagree.

Keep the zero-fabrication rule intact in anything you submit.

## Who built this

Nathan Bienvenu ([@SenseiNate](https://github.com/SenseiNate)). Air Force veteran and systems
engineer. I built this for my own job search, then stripped my details out so anyone can use it.

## License

MIT, see [LICENSE](LICENSE). Use it, fork it, change it, share it. No warranty. These are prompts
and templates, not legal or career advice. Review everything before it goes to an employer or gets
said out loud in an interview.
