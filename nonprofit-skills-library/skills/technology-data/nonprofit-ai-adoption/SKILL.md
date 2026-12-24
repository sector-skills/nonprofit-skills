---
name: nonprofit-ai-adoption
description: "Brings generative AI into a nonprofit's daily work: a one-page staff AI use policy (encouraged uses, uses needing approval, off-limits uses, and where a person reviews output), choosing the first two or three tasks to pilot, and training staff to use and check the tools. Use for 'write our AI policy,' 'staff are already using ChatGPT, what rules do we need,' 'where should we start with Copilot,' or 'how do we train our team on AI.' Not for donor privacy policy, PCI or breach response (use nonprofit-data-privacy), choosing a CRM or its AI features (use nonprofit-donor-crm), giving platforms (use nonprofit-digital-fundraising-tools), personnel handbook policy beyond AI use (use nonprofit-hr), or leading people through a broad reorganization (use nonprofit-change-management)."
license: MIT
metadata:
  supervision: "review"
  supervision_note: "An AI use policy is adopted internal policy that sets data-handling and review rules for all staff; a knowledgeable staff member must review it, and uses touching employment decisions, health information or client records need counsel."
  date_added: "2026-12-21"
  date_added_source: "git:ec8d14547e8de2d593f39906fcb1bd24709c22f3"
  last_reviewed: "2026-12-23"
---

# Nonprofit AI Adoption

## When to Use This Skill

Use this skill when a nonprofit wants staff to use generative AI tools (Microsoft Copilot,
ChatGPT, Claude, Gemini and similar) on purpose rather than by accident. Concrete triggers:

- "Write us a one-page AI use policy."
- "Half our staff already use ChatGPT on personal accounts. What do we do?"
- "We just got Copilot. Which tasks should we try first?"
- "How do we train staff, including people who are nervous about AI?"
- "Can our case managers use AI to summarize client notes?"
- "Our board asked what our AI guardrails are."

**Boundaries — hand off instead of answering here:**
- Donor privacy policy, PCI scope, data-sharing agreements or a breach → `nonprofit-data-privacy`.
  This skill sets which data may go into which AI tool; that skill covers the wider privacy
  program.
- Picking or configuring a CRM, including vendor "AI features" → `nonprofit-donor-crm`.
- Online giving platforms and payment processors → `nonprofit-digital-fundraising-tools`.
- The rest of the employee handbook, hiring process design or classification → `nonprofit-hr`.
- A merger, restructuring or layoff where AI is one piece → `nonprofit-change-management`.
- Insurance, including whether cyber coverage responds to an AI-related incident →
  `nonprofit-risk-management`.

## For Practitioners: Bringing AI In

Work in this order: (1) find out what staff already do, (2) pick approved tools, (3) write the
one-page policy, (4) pilot two or three tasks with a named reviewer, (5) train, (6) review the
policy on a set date. Skipping step 1 produces a policy that bans what people already do and
drives the use underground.

### 1. Start with a short listening round

Before writing rules, ask 6–10 staff across roles (including frontline and part-time staff) three
questions: What do you already use AI for? What repetitive writing or sorting eats your week? What
worries you about it? Record the answers. Typical findings: personal free accounts used for work
email drafts, some pasting of sensitive text nobody flagged, and a few people who refuse to touch
it. All three shape the policy.

### 2. Choose approved tools by how they treat your data

The most important policy question is not which tool is smartest; it is which tools keep your
data out of model training and under your organization's account.

- **Organizational accounts first.** Microsoft states that prompts and responses in Microsoft
  Copilot and Copilot Chat, used with a work (Entra) account under enterprise data protection,
  aren't used to train foundation models. OpenAI states that ChatGPT Business, Enterprise and the
  API aren't used for training by default, while individual ChatGPT plans may train on
  conversations unless the user opts out. Other vendors have their own terms; read them.
- **Copilot sees what the user can see.** Microsoft Copilot works from the user's existing
  Microsoft 365 permissions. If SharePoint folders are overshared, Copilot will surface that
  material to anyone with access. Fix sharing on HR, payroll and client folders before rollout.
- **Health information needs a contract, not a setting.** If the organization is a HIPAA covered
  entity or business associate, HHS guidance says a cloud provider that creates, receives,
  maintains or transmits ePHI for it is a business associate and needs a business associate
  agreement (BAA). No BAA, no PHI in that tool. A signed BAA may not cover every feature: Microsoft
  says web search queries sent from Copilot to Bing aren't covered by its BAA. Confirm with counsel
  whether HIPAA applies at all.
- **Name the approved list in the policy** (e.g., "Microsoft Copilot signed in with your work
  account"), and say personal accounts may be used only for public information.

### 3. Write the one-page policy

Keep it to one page so people actually read it. Longer guidance (prompt tips, examples) goes in a
separate how-to. Use these sections:

1. **Purpose (2 sentences).** AI is a drafting and sorting assistant; staff remain responsible for
   anything that leaves their hands.
2. **Approved tools.** The named tools and accounts. Anything else needs approval.
3. **Encouraged (no permission needed)** — with approved tools and non-sensitive information:
   first drafts of internal email, meeting summaries from your own notes, rewriting for plain
   language or reading level, brainstorming, formatting, spreadsheet formulas, summarizing public
   documents, translating a draft for a fluent speaker to check.
4. **Needs approval first** (name who approves — usually the department head plus the policy
   owner): any new recurring workflow; anything sent to donors, clients, funders or the public
   without line-by-line editing; connecting AI to a shared drive, CRM or mailbox; uploading
   donor, volunteer or staff records; any new AI tool or browser extension; AI-generated images
   of real people or places.
5. **Off limits.**
   - Entering client case files, health information, Social Security numbers, bank or card
     numbers, passwords, or anything under a confidentiality agreement into a tool not approved
     for that data.
   - Letting AI make or rank decisions about people — hiring, discipline, eligibility for
     services, housing selection, scholarship awards — rather than assist a person who decides
     and documents why. Some states now regulate AI in employment and other consequential
     decisions (see the verification list below); route any such use to counsel.
   - Presenting AI output as a quote, statistic, citation or legal/tax conclusion without checking
     the source.
   - Impersonating a real person's voice, likeness or signature.
6. **Where a person reviews output.** The core of the policy. Name the checkpoints:
   - Anything external (donor letters, receipts, grant text, social posts, press) — the sender
     reads every line before it goes out.
   - Anything with numbers, dates, names or legal/tax wording — checked against the source
     record, not against the AI's own summary.
   - Anything recorded as a decision — the decision owner confirms the entry.
   - New workflows — a named reviewer for the first 30 days, then spot checks.
7. **Disclosure.** When staff should say AI helped (e.g., funder requirements, published reports).
   Check each funder's application instructions for AI disclosure rules.
8. **Problems.** Who to tell if sensitive data went into the wrong tool (treat it as a possible
   data incident under the privacy plan) or if output caused harm. No-blame for prompt reporting.
9. **Owner and review date.** One named owner and a review every 6 months; tools and terms change
   faster than most policies.

Adopt it the way other staff policies are adopted at that organization (usually the executive
director, sometimes the board for policy-level approval). It sits alongside, not inside, the
privacy policy.

### 4. Pick the first two or three tasks

Score candidate tasks from the listening round, 1–3 on each:

| Criterion | Ask |
|---|---|
| Frequency | Does it happen weekly or more? |
| Time cost | Does it eat real staff hours or cause backlogs? |
| Low harm if wrong | Will a mistake be caught before it reaches anyone outside? |
| Reviewer exists | Is there a person who already knows what "right" looks like? |
| Permitted data | Can the task be done with data allowed in the approved tool? |
| Measurable | Can you count before and after (time, backlog, error rate, missing records)? |

Pick the top two or three. Good first tasks are boring, repeated, text-heavy and reviewable.
Bad first tasks are high-stakes, rare, or need data the tool can't hold. Write each pilot as one
line: **task, tool, owner, reviewer, measure, end date (4–6 weeks).**

**Worked example — reviewed donation receipts.** At one housing nonprofit's resale stores, missing
paperwork for business donations at the donation dock was common. The operations lead built a Copilot-assisted process that drafts a branded
receipt from the dock details and queues it for a person to review before it goes out. It ran
across three stores, each taking dozens of donations a day, and the organization reports that
missing donation documentation became rare. (That outcome is the organization's own account, not
a measured count of receipts.) Why it worked as a first task: frequent, painful, clear reviewer,
and the reviewer checks a known list. For a gift of $250 or more, IRS Publication 1771 lists what
the acknowledgment needs: the organization's name, the cash amount or a description (not the
value) of donated property, and whether goods or services were provided in return with a good
faith estimate if so. Build that list into the review step; route valuation and Form 8283
questions to `nonprofit-in-kind-gift-acceptance`.

**Worked example — decision records.** The same organization recorded meetings, then used AI to
turn transcripts into updates to a written decision register for four teams: construction,
fundraising, homeownership and executive leadership. The result was a shared, searchable record
of what was decided and by whom, open to staff beyond the meeting, which supported a written culture. Recommended control
for anyone copying this: the decision owner confirms each entry before it's recorded, because
transcript summaries can attribute a decision to the wrong person or turn a discussion into a
decision. Get consent before recording meetings, and follow state recording-consent law.

### 5. Train staff

Training is what turns a policy into practice. Plan three layers:

1. **All-staff session (60 minutes).** What the tools are good and bad at (they produce fluent,
   confident text that can be wrong — NIST calls this confabulation); the one-page policy; a live
   demo on a real, non-sensitive task; how to review output. End with each person trying one
   encouraged use.
2. **Pilot-team lab (90 minutes per pilot).** The actual workflow, the review checklist, what to
   do when output is wrong, how to log time saved and errors caught.
3. **Ongoing support.** Office hours for the first month, a shared page of prompts that worked,
   and 2–3 named champions across departments (not only in IT or development).

Teaching points that land:
- **Give context, then ask.** Role, audience, purpose, source material, length and tone.
- **Ask the tool to write the prompt.** Coach managers to describe the goal and have the tool
  draft a better prompt, then use that. It is the fastest way past blank-page prompting.
- **Check against the source, not the summary.** Re-open the original record for any number,
  date or name.
- **You are the author.** Whatever you send, you own.

Accommodate hesitant staff: AI use is encouraged, not graded, and no one's job performance is
judged on adopting it in the first months. Say plainly whether the organization plans to cut
positions because of AI; if leaders stay silent, staff will fill in the answer themselves. If it does
plan cuts, that is a change-management and HR matter (hand off).

### 6. Review at 30 days and 6 months

At 30 days, for each pilot: keep, change or stop, using the measure you set. Move reviewed pilots
to spot-check review only if errors were rare and caught. At 6 months, review the whole policy:
tools, vendor terms, new state laws, incidents, and what staff are actually doing.

## For Advisors: Running an AI Start-Up Engagement

- Scope it in weeks, not months: listening round, tool and permissions check, draft policy, two or
  three pilots, two trainings and a 30-day check-in usually fit in five to six weeks.
- Leave the organization owning everything: its policy, its prompt page, its review checklists.
  Tools change; the habits of reviewing and recording decisions last.
- Present AI risk to the board as three questions it can act on: what data goes where, who checks
  output before it reaches people, and who owns the policy. NIST's voluntary AI Risk Management
  Framework (AI RMF 1.0, January 2023) and its Generative AI Profile (NIST AI 600-1, July 2024)
  give a credible outline if the board wants a framework; a small nonprofit doesn't need to
  implement either in full.
- Don't let a vendor demo set the first tasks. Start from the listening round.

## Verify Before Relying (checked 2026-12-23)

These change. Re-check at the source before the policy is adopted or reviewed:
- **Vendor training and data terms** — Microsoft's enterprise data protection page for Copilot;
  OpenAI's business data and "how your data is used" pages; each other vendor's current terms.
  Microsoft renamed Microsoft 365 Copilot to Microsoft Copilot; plan names shift often.
- **State AI laws on consequential decisions** — Illinois amended its Human Rights Act (HB 3773,
  effective January 1, 2026) to bar employer AI use that has a discriminatory effect in hiring,
  discipline and other employment decisions and to require notice of such use. Colorado replaced
  its 2024 AI Act with SB 26-189 (https://leg.colorado.gov/bills/sb26-189), effective January 1,
  2027. It covers automated tools that materially influence decisions about employment, housing,
  education, health care, lending, insurance and public benefits, so it can reach client services
  as well as hiring. Final rules take effect January 14, 2027, and the attorney general has said
  enforcement won't begin until mid-April 2027. A pause in enforcement doesn't change the
  effective date. Check every state where the organization employs people or serves clients; this
  skill does not track all states.
- **HIPAA** — HHS cloud computing guidance on business associate agreements.
- **Copyright** — the U.S. Copyright Office's January 2025 report says purely AI-generated
  material isn't copyrightable and prompts alone aren't enough human control; human-authored
  and human-arranged material in a work remains protected. Relevant if the organization licenses
  or sells content.
- **Donor acknowledgments** — IRS Publication 1771 for the current acknowledgment elements.

This skill helps structure the policy and pilots. It is not legal advice; uses touching
employment decisions, health information, client records or recordings need counsel review.

## Common Failure Modes

- A ban-everything policy written without asking staff, which pushes use onto personal accounts.
- A long policy no one reads; or a short one with no named reviewer at each checkpoint.
- Rolling out Copilot before fixing overshared folders, so salaries or client files surface.
- Starting with a flashy, high-stakes task (grant proposals, eligibility screening) instead of a
  boring, reviewable one.
- "Review" that means skimming the AI's summary instead of checking the source record.
- Training once at launch and never again; no prompt page, no champions, no office hours.
- No owner or review date, so the approved-tool list goes stale within a year.
