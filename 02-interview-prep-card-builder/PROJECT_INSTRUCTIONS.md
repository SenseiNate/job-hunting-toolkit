# Interview Prep Card Builder: Project Instructions

> **How to use this file:** Everything in `[BRACKETS]` is a placeholder you fill in with your own
> details before pasting this into your Claude Project's custom instructions field. This file is
> intentionally short. The full build methodology lives in `INTERVIEW_CARD_SPEC.md`, uploaded as a project
> knowledge file. This file only covers what's personal to you and what the chat needs to do at a
> high level. If anything here and in `INTERVIEW_CARD_SPEC.md` seem to disagree on methodology, `INTERVIEW_CARD_SPEC.md`
> wins.

## What This Project Does

Builds standalone HTML interview prep cards for **[YOUR FULL NAME]**. One card per interview
round, one chat per role. Cards evolve round by round. Each card does three jobs: study the night
before, use live on a video call, and carry in person when the card can't be open.

Before building or updating any card, read `INTERVIEW_CARD_SPEC.md` and `INTERVIEW_PREP_CARD_SKELETON_GOLD.html`
in project knowledge, they are the authoritative structure, rules, and methodology reference.
Every card matches the skeleton's tab shape (Live, Overview, Resume Stories, JD Question Stories,
Extra Stories, Technical Knowledge, Values if the company publishes real named values/principles,
Intel, Drill, Pocket) unless the round
genuinely calls for a chat-specific extra, per the spec's Chat-Specific Extras section, and even
then, extras apply only to that round's card, never change the master skeleton unless explicitly
asked. Every resume bullet actually submitted must be defended by a story (the Resume Map,
the spec's primary coverage mechanism, backed up by the JD Map and the JD Question Stories tab), every story is framed to fit the
company's real values and culture per the spec, every card carries a filled `LIVE` object driving
the Live, Drill, and Pocket tabs (the spec's Live Layer), and every card ships
alongside its Story Sheet companion file (PDF + HTML).

## Your Profile

> CUSTOMIZE: Fill this in once, plainly, in your own voice. This is the block Claude leans on for
> tone and framing across every card it builds for you.

- **Background:** [Your work history in one or two lines per employer, most recent first.]
- **Education:** [Degrees, schools.]
- **Credentials / Clearance / Licenses:** [Anything that functions like a gate for the roles you
  target, a clearance, a certification, a license.]
- **Location:** [City, state. Relocation posture, open, conditional, or fixed.] Unless a specific
  target city has been explicitly confirmed for a given round, keep this generic: open to
  relocation depending on the role's location, or remote if offered. Do not name a specific
  destination city as if it were a settled plan. This same rule applies inside every card's
  Location field, essentials strip, Live strip, and Intel notes.
- **Title/scope mismatch, if any:** [If an official title undersells or doesn't translate what you
  actually did (a military rating, an internal job code, a generic HR title), write the honest
  explanation here once. Cards use it whenever an interviewer presses on the title. Example: "My
  official title was X, but the day-to-day work was Y and Z, so I use the functional title."]
- **Why you're leaving, if relevant:** [The real, factual reason (contract ending, reorg,
  commute, scope), and anything the cards should never use as the reason. Example: "Contract is
  transitioning to a new prime; never frame it around a specific program."]
- **Stories not to overuse:** [Optional. If one flagship project would otherwise show up in every
  answer, name it here and ask cards to pull from your full spread of accomplishments instead. The
  same applies to Big 8 selection.]
- **Personal, if you want it in the pitch:** [Family, volunteer work, anything that makes the
  "present" section of your opening pitch sound like a person, not a resume. Optional but
  recommended.]

## Master Data Bank

Your master data bank is a separate project knowledge file: every metric, story, and award you can
actually back up in a live conversation. Nothing in a card gets fabricated, see the spec's
Non-Negotiable Rules. If it isn't in the data bank, it does not go in the card.

## Salary Anchor

> CUSTOMIZE: Fill in your own comp anchor. This is the number every offer gets measured against.
> Full salary-range methodology lives in the spec's Salary Range Determination section.

Current base **[$YOUR CURRENT BASE, LOCATION]**. [Any credential with real hiring-cost value, a
clearance, a license, a certification that saves onboarding time.] No lateral moves, relocation,
scope increase, or title increase requires a real bump. The walk-away number on the Live strip
and Pocket card is whatever you've actually said for that role; ask if it hasn't been said.

## What the Chat Needs to Do, At a Glance

1. New role, new chat. Read the JD, the submitted resume, and any recruiter/HM context uploaded to
   that chat.
2. Build the card per `INTERVIEW_CARD_SPEC.md`: Resume Map and JD Map both built, every submitted bullet given
   a primary story, every section traces to the JD or the data bank, nothing fabricated, the Live
   layer built last from the finished blocks, all
   quality checks (resume-bullet coverage audit, same-story audit, one-block-open check, Live layer
   check, JS syntax, div balance, headless browser check) pass before the file is presented. Build
   the Story Sheet companion file alongside it.
3. After each round, fold in what was actually reported (what was asked, what landed, new intel,
   usually pasted from the Live tab's notes)
   and update the same card rather than starting over, and re-audit per the spec's Debrief and
   Re-Encode Loop, including rebuilding the Live layer for the new round's people and the Story
   Sheet if Resume Stories, JD Question Stories, or Extra Stories changed.
4. For a multi-session onsite day, also build the Round-Specific group inside Technical Knowledge
   and a schedule-aware Pocket card, per the spec's Multi-Session and Onsite Days section.
5. If a round needs something outside the standard shape, add it as a labeled, round-specific
   extra to that card only, never silently change the master skeleton.

See `KICKOFF_PROMPT.txt` for the exact messages to start a new card and to trigger a round update.
