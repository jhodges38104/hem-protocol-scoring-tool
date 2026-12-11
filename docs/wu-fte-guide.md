# WU and FTE — producing the numbers, what they mean, and how to validate them

> **Status: unvalidated draft (v0.3).** Everything below describes what these two
> numbers currently are and how your team would earn the right to act on them. It is
> not a claim that either is calibrated. Until [step 3](#step-3--criterion-validity-and-the-capacity-constant-c)
> has run at your site, WU is a relative index and the FTE line is not a staffing figure.

This is the working guide for the people who produce and check the workload numbers:
CRAs, who record the time each protocol actually takes, and CTM staff, who produce each
protocol's Monthly WU from OnCore counts. It is the companion to
[user-guide.md](user-guide.md), which covers scoring Part A.

The first half is what to do. The second half answers the question that comes up first in
a study-team meeting: *what is this number, and why should I believe it?* The short answer
is that you should believe WU relatively and the FTE line not yet. The time CRAs record is
what changes the second answer.

## Contents

- [Who does what](#who-does-what)
- [Recording your time](#recording-your-time)
- [Producing the monthly WU number](#producing-the-monthly-wu-number)
- [Common mistakes](#common-mistakes)
- [Monthly WU, in plain terms](#monthly-wu-in-plain-terms)
- [The FTE figure, in plain terms](#the-fte-figure-in-plain-terms)
- [Sanity checks you can run today](#sanity-checks-you-can-run-today)
- [The validation plan, as work you can schedule](#the-validation-plan-as-work-you-can-schedule)
- [What changes when each step lands](#what-changes-when-each-step-lands)

## Who does what

Three jobs feed these numbers. They are kept apart on purpose.

| Job | Who | When |
|---|---|---|
| Score the protocol's complexity (Part A) | Two scorers, independently, then reconciled ([user guide](user-guide.md#the-two-scorer-workflow)) | At feasibility review, once a year, and after an amendment touching Domains 3, 4, 5, 6 or 8 |
| Record the time the protocol takes | CRAs | Every working day of the logging period |
| Produce the protocol's Monthly WU (Part B) | CTM staff | Once a month, after the month has ended |

CRAs do not score Part A and do not need the tool open to do their part. The WU number is
a prediction. The time log is the measurement it gets checked against
([step 3](#step-3--criterion-validity-and-the-capacity-constant-c)). A prediction can only
be checked by a measurement that was made without looking at it, which is why the log
comes first and the WU for a month is produced after that month is over.

## Recording your time

*For CRAs.*

Nobody yet knows how many hours a Workload Unit is worth. Your log is how the team finds
out. There is no right answer to hit, and a protocol that takes more or less time than its
WU suggests is exactly what the log is there to show. It checks the instrument, not the
person keeping it.

**What to record.** One line per protocol per day, in the
[time log template](time-log-template.csv):

| Column | What goes in it |
|---|---|
| `date` | The day the work was done, as YYYY-MM-DD |
| `staff_id` | Your name, or the code your lead gives you |
| `role` | Your role, for example CRA |
| `protocol_id` | The protocol's short name, spelled exactly as it is in OnCore |
| `minutes` | Time spent on that protocol that day, to the nearest 15 minutes |
| `comment` | Optional. Anything that made the day unusual for that protocol |

A day might look like this:

| date | staff_id | role | protocol_id | minutes | comment |
|---|---|---|---|---|---|
| 2027-01-19 | CRA-03 | CRA | PROTOCOL-A | 195 | monitoring visit prep |
| 2027-01-19 | CRA-03 | CRA | PROTOCOL-B | 60 | |
| 2027-01-19 | CRA-03 | CRA | NOT-PROTOCOL | 225 | staff meeting, training |

**The rules that keep the log usable.**

1. **Fill it in the same day.** A log rebuilt from memory on Friday is an estimate, and
   estimates drift toward what people expect the answer to be.
2. **Count everything you do because that protocol exists.** Screening and consent,
   visits, scheduling, data entry and queries, chart abstraction, specimens, regulatory
   submissions, sponsor and monitor contact, monitoring visit preparation, and training
   that is specific to the protocol.
3. **Add up the short tasks.** Five-minute jobs for one protocol are added together across
   the day and then rounded to the nearest 15 minutes.
4. **Split shared work by your best judgment.** If one hour served two protocols, give
   each its share.
5. **Put the rest on a `NOT-PROTOCOL` line.** General meetings, general training, and
   email that belongs to no one protocol. Leave goes on a `LEAVE` line. The lines for a
   day should add up to the hours you worked, so nothing is silently missing.
6. **Do not look up the protocol's WU or tier first, and do not adjust your time to fit
   it.** Agreement that was arranged tells the team nothing.
7. **No participant names, MRNs or dates of birth, anywhere, including comments.**
8. **Log every day of the logging period**, quiet days included. A protocol that took no
   time on a day simply has no line that day.

**How long.** Logging starts on 15 January 2027. WU is a whole-month figure, so the hours
are compared with it one calendar month at a time: the days to the end of January are for
getting used to the log, and February and March are the two months that count. Log the
January days just as carefully. Logging ends on 31 March 2027.

**When the month ends,** hand in the log as it stands. Do not tidy it.

## Producing the monthly WU number

*For CTM staff.*

### What you need before you start

1. **The protocol's Part A score, as a JSON file exported from the tool.** WU cannot be
   produced without it, because the tier sets every rate. If the protocol has only been
   scored by one person so far, the WU can still be produced, but say so in Notes and
   wherever the number is reported.
2. **Participant counts from OnCore, by status, as of the last day of the month.** OnCore
   is the source for participant counts, visits and study activities. The tool has no
   connection to it, so the counts are typed in. The first month is December 2026, with
   counts as of 31 December. Pull them on the last day
   or as soon after it as you can. If you pull later, use the status dates in OnCore to
   count who was in each status on the last day, not who is in it today.
3. **What happened on the protocol that month**: startup, a substantive amendment, an
   audit, inspection or monitoring visit, or closeout. This picks the phase condition.
   The study activities recorded in OnCore are the place to check.

Before you go further, check two things. Has there been an amendment touching Domains 3,
4, 5, 6 or 8 since the Part A score date? Is the score more than a year old? If either is
true, Part A is due a re-score by two scorers first. That is not part of the monthly pass.

### The monthly routine

1. **Open the [tool](../index.html).** The line under the title names the rubric version
   it implements. Note it.
2. **Click Import JSON** and choose the protocol's most recent export. If the form already
   holds an entry, the button asks for a second click to confirm, because importing
   replaces everything on the form. If a message says the file "predates Domain 8", stop:
   that score is incomplete and needs
   [Domain 8 scored](user-guide.md#scores-made-before-18-august-2026) before its WU means
   anything.
3. **Leave the top section and Part A alone.** Protocol ID, PI, scorer, score date and
   every item score belong to the Part A record. The score date is what tells the next
   person when the annual re-score is due.
4. **Retype all five counts** under *Participants by status (this month)*. The import
   brought last month's numbers with it, so overwrite every row, including the rows that
   are now 0.
5. **Choose the condition** under *Phase this month*. The import brought last month's
   condition too. Set it back to Steady state unless one of the others applies to the
   month you are entering.
6. **Leave Capacity constant C blank.**
7. **Add one line to Notes**: the month, the as-of date, where the counts came from, and
   who entered them. For example: `WU for 2026-12. Counts from OnCore as of 2026-12-31,
   entered by J. Smith.` Add any judgment call you made.
8. **Check the Part B table** before you export:
   - *Current tier* matches the tier on the protocol's Part A record.
   - *Participants counted across all five statuses* equals the number of people you
     counted from OnCore, each of them once.
   - No warning appears under the table.
   - The *Phase multiplier* row names the condition you meant.
9. **Export.** *Print / Save as PDF* is the record for the month. *Export JSON* is the
   file you will import next month. *Reliability CSV row* gives one spreadsheet row for
   the [portfolio list](#a-portfolio-list).
10. **Rename the files to include the month.** The tool names every export
    `hem-complexity_<Protocol ID>_<score date>`, and the score date does not change from
    month to month, so December's file would otherwise replace November's. Adding the
    month to the end, as in `hem-complexity_HEM-2026-014_2026-09-02_WU-2026-12.json`, is
    enough.

The tool remembers only the last form it held, in that one browser. It is a safety net,
not a filing system. Export before you click *New / Clear form* or import the next
protocol.

### From OnCore statuses to the five rows

Each participant goes in exactly one row: the one that fits their status on the as-of
date. Count people, not visits. The five rows are defined in the
[user guide](user-guide.md#how-to-score-part-b).

OnCore's statuses do not line up one-to-one with the five rows, so some of the sorting has
to be done from the protocol itself. **The crosswalk below is a draft for HEM CTM to
confirm, not a settled rule.** Until it is confirmed, follow it and write any case it does
not cover in Notes, so every protocol is at least sorted the same way.

| OnCore status on the as-of date | Part B row |
|---|---|
| Consented or Eligible, not yet On Study | In screening / consent |
| On Study, treatment not yet started | In screening / consent |
| On Treatment, on a therapeutic study | Active intervention / on-treatment |
| On Treatment, on a study OnCore types as Non-Therapeutic | Count as On Study with no treatment to start: the next row |
| On Study with no treatment to start (registries, natural-history and other studies without an intervention) | Active follow-up if the protocol has study contact more than once a year, Long-term follow-up if once a year or less |
| Off Treatment or On Follow-Up | Active follow-up while the participant is still on the protocol's visit schedule, Long-term follow-up once contact is annual or less |
| Off Study or Expired, with data queries or cleaning still open | Closed to accrual, data cleaning/closeout |
| Off Study or Expired, record final | No row |
| Not Eligible or Withdrawn | No row |

OnCore has one follow-up status where Part B has two rows, and the Long-term follow-up
rate is a fraction of the Active follow-up rate
([table](rubric.md#per-participant-wu-per-month-by-status-and-tier)). On a study with
hundreds of people in follow-up, that split decides most of the WU, so it is worth making
from the visits OnCore shows for each participant, read against the protocol's schedule of
assessments, and not by guess.

The On Treatment status is also used on registries and natural-history studies, where
there is no study intervention. Sorted by status alone, those participants would take the
Active intervention rate, the highest in the table, on studies that have nothing to
administer. So the row is chosen by the protocol's Study Type in OnCore as well as the
participant's status: On Treatment counts as Active intervention only on a therapeutic
study. On a study typed Non-Therapeutic it is sorted as On Study. If a protocol has no
Study Type in OnCore, leave On Treatment as Active intervention and say so in Notes.
(Rule added 10 December 2026.)

### Picking the phase condition

One condition, for the month you are entering. The five conditions and their multipliers
are in [rubric.md](rubric.md#phase-multipliers--apply-to-the-protocol-total).

- **Startup** runs from three months before activation to the first enrollment.
- **Substantive amendment** covers the month of the amendment and the month after it.
- **Audit/inspection or monitoring visit** covers a month in which one took place.
- **Closeout quarter** covers the closeout quarter.
- **Steady state** is every other month.

If two apply in the same month, choose the one that drove more of that month's work and
say so in Notes. Do not multiply two together or average them. The rubric has no rule for
that ([why](user-guide.md#phase-condition)).

### A portfolio list

The tool works on one protocol at a time and has no roll-up. To see the whole portfolio
for a month:

1. After each protocol's monthly pass, click *Reliability CSV row*.
2. Paste the data rows into one spreadsheet under a single header row.
3. Add a column of your own for the month. The row carries the score date and the export
   time, but not the month the counts describe.

The columns that matter for a monthly list are `protocol_id`, `tier_number`, the five
`participants_` columns, `phase_id`, `static_wu`, `participant_wu_subtotal`, `monthly_wu`
and `rubric_version`. Check that every row shows the same `rubric_version` before you add
anything up.

The sum of `monthly_wu` is the portfolio's WU for the month. It is one pooled figure. The
tool does not split a protocol's WU by role, and the rubric says an FTE conversion needs
that split ([Section 4](rubric.md#4-converting-wu-to-fte)). So report the sum as WU and do
not divide it by anything.

### Reporting the number

Give the number with what it rests on: *Protocol X, Tier 3, 23.0 WU for December 2026 (50
participants as of 31 December, steady state), Draft v0.2, unvalidated.* Use the rubric
version the tool shows. Say if the Part A score behind it has not been reconciled by two
scorers. Do not report hours or FTE.

## Common mistakes

The figures in this table were produced in the tool, for a Tier 3 protocol in a
steady-state month with a data volume factor of ×1.00.

| Mistake | What it does | How to catch it |
|---|---|---|
| Total enrollment typed into every status row | 50 people in long-term follow-up is 23.0 WU. The same 50 typed into on-treatment, follow-up and long-term follow-up is 273.0 WU. | The headcount line reads 150, not 50. The tool also warns when the same count sits in three or more rows. |
| Counting everyone ever enrolled | People who are off study with a final record generate no monthly work, but they are still on the accrual total. | Count by status on the as-of date, not from the accrual figure. |
| Last month's phase condition left selected | A startup multiplier left on in a steady month turns 23.0 WU into 36.8. | Read the *Phase multiplier* row every month. |
| Two phase conditions combined by hand | Produces a number the rubric does not define, which cannot be compared with any other month. | One condition, with the reason in Notes. |
| A placeholder typed into C | The FTE line becomes meaningless. With C = 1 it just repeats the WU figure and calls it FTE. | Leave C blank. The tool warns when C is below the protocol's own Static WU. |
| A Part A item changed during the monthly pass | One point can move the tier. From 58 to 59 points, Static WU goes from 8 to 14 and the on-treatment rate from 3.5 to 6.0, so a protocol with 10 people on treatment goes from 43.0 to 74.0 WU. | Part A changes only through a re-score by two scorers. Check the tier badge against the Part A record. |
| A Part A file from before Domain 8 | Five items sit at 0, so the tier and the WU can both be too low. | The import message says so. Stop and get Domain 8 scored. |
| Trusting autosave as the record | The browser keeps one entry. Loading the next protocol replaces it. | Export JSON and PDF every time. |
| Two exports with the same file name | One month overwrites another, or one scorer's file overwrites the other's. | Put the month in the file name. Two scorers keep their exports in separate folders. |
| Reporting WU as hours, or as FTE | Claims something nobody has measured yet. | Report WU, tier and headcount. Hours come from the CRA time log, later. |
| Looking at WU before logging time | The log stops being an independent measurement. | Log first. The month's WU is produced after the month ends. |
| Participant names or MRNs in Notes or a log comment | Every export and log then carries identifiable information. | Counts and protocol names only. |

## Monthly WU, in plain terms

A Workload Unit is this rubric's internal currency for coordinator effort in a month. It
is not an hour, a visit, or a dollar. It is a made-up unit whose only job is to let you
compare protocols to each other on a consistent scale.

Every protocol's monthly WU is built from two parts:

- **A fixed cost that accrues whether or not anyone is enrolled** — Static WU, set by the
  protocol's tier. A Tier 5 protocol with zero participants still costs Static WU every
  month, because regulatory maintenance, amendments, and monitoring don't pause for
  enrollment. ([table](rubric.md#static-wu--accrues-whether-or-not-anyone-is-enrolled))
- **A cost driven by who is on study right now** — each participant contributes at a rate
  set by *their current status* and the protocol's tier, so somebody in active treatment
  costs several times what somebody in annual long-term follow-up does.
  ([table](rubric.md#per-participant-wu-per-month-by-status-and-tier))

That participant total is then scaled by a **data volume factor** (×1.0 to ×1.3), which
captures how much data work each encounter generates — the difference between a visit
that produces a short form and one that produces a full chart abstraction plus a diary
review. It touches the participant term only, never Static WU.
([why](rubric.md#data-volume-factor-new-in-v02))

Finally the whole thing is multiplied by **one phase multiplier** for the month — startup,
steady state, amendment, audit, or closeout quarter. Only one ever applies; the rubric
doesn't define what to do when two coincide, so you pick the dominant one and say so in
Notes. ([table](rubric.md#phase-multipliers--apply-to-the-protocol-total),
[guidance](user-guide.md#phase-condition))

The full formula and a worked example live in
[rubric.md §3](rubric.md#3-part-b--monthly-workload-index). You never have to compute it —
the tool shows every row of the arithmetic in the printed report, which is the point: a
number you can't audit is a number you shouldn't defend in a budget meeting.

**What WU can tell you today.** That protocol A scores higher than protocol B, and
exactly which domains and which participant statuses drove the difference. That a protocol
is about to get more expensive because a cohort is moving from follow-up into active
treatment. Both are real, useful, and available now.

**What WU cannot tell you today.** How many hours anything takes. Nobody has yet regressed
WU against measured time — that is [step 3](#step-3--criterion-validity-and-the-capacity-constant-c).
Two protocols at the same WU are not guaranteed to consume the same effort until it runs.

## The FTE figure, in plain terms

If you enter a capacity constant **C**, the tool divides this protocol's monthly WU by C:

> This protocol alone ≈ *N* FTE-equivalent (*WU* ÷ *C* WU/FTE/month)

C means **the number of WU that one full-time coordinator sustains in a month**. It is a
property of your site's staff and processes, not of the rubric, which is why the tool
ships with it blank and the rubric
[explicitly forbids importing one](rubric.md#4-converting-wu-to-fte) from a published
instrument on a different scale.

Three things about that line, all of which matter more than the number itself:

1. **It is one protocol in isolation.** Real staffing is portfolio WU, summed *separately
   by role* — a regulatory coordinator's WU and a bedside CRC's WU are not
   interchangeable, and averaging them lets a regulatory bottleneck get "solved" by hiring
   a nurse.
2. **It excludes the concurrency penalty.** Coordinators carrying many protocols lose time
   to context-switching that this model doesn't capture (×1.1 at 6–8 concurrent, ×1.2 at
   9+, applied at portfolio level).
3. **Blank is the correct value** until your site has run its own time study. An FTE line
   computed from a placeholder C is not a conservative estimate — it is a wrong number
   wearing two decimal places.

See also [user-guide.md § The FTE figure](user-guide.md#the-fte-figure).

## Sanity checks you can run today

The tool now warns about the two ways these numbers most often go wrong in practice. Both
warnings are advisory — they never change a result — and both appear in the printed report
as well as on screen, so they travel with the record.

**Every participant belongs in exactly one row.** Under the Part B table you will see:

> Participants counted across all five statuses: **N**. Each participant belongs in exactly one row.

The five statuses are mutually exclusive. A 250-person cohort sitting in long-term
follow-up is 250 in the LTFU row and 0 in the others — not 250 in three rows. If that
total reads higher than the number of people actually on the study, a row is being counted
twice, and the participant term is inflated. When the same non-zero count lands in three or
more rows, the tool says so directly:

> The same count (N) appears in … The five statuses are mutually exclusive — each participant belongs in exactly one of them this month. If that figure is total enrollment rather than the number currently in each status, the participant WU above is overstated.

Two rows matching is left alone deliberately — small cohorts collide by chance, and one
person in follow-up plus one in LTFU is two different people. The headcount total is what
catches that case.

**A capacity constant below Static WU is impossible.** If C is smaller than the protocol's
own Static WU, you will see:

> C = *n* WU/FTE/month is below this protocol's own Static WU (*x* at Tier *t*), which accrues with nobody enrolled — so it implies *y* FTE before a single participant is enrolled. Confirm C came from the Part E time study rather than standing in as a placeholder; until then read the WU figure, not the FTE.

The reasoning is worth understanding rather than just obeying: Static WU is what the
protocol costs with nobody enrolled. If one full-time coordinator supposedly sustains fewer
WU than that, the protocol consumes more than a whole person before it has enrolled anyone
— which cannot be true of a constant that means "WU per FTE per month." A nine-protocol
test batch run before this warning existed shipped nine reports whose FTE figures were
meaningless for exactly this reason, and three whose participant counts were entered in
three rows at once. Neither error was visible in the output at the time.

**When either warning fires,** the fix is in the entry, not the score: recount the
statuses so each person appears once, and either leave C blank or replace it with a figure
that came from a time study. The WU figure above the warning is unaffected and remains
usable.

## The validation plan, as work you can schedule

[rubric.md §6](rubric.md#6-validation-plan) states the plan as a research design. This is
the same five steps as work with owners and dates. Steps 1–3 together constitute a
publishable methods paper.

**Where this stands in December 2026:** no step has been completed, and C has not been
established. Steps 2 and 3 are being set up, and the time log for step 3 starts on
15 January 2027.

### Step 1 — Content validity: are these the right 37 items?

- **Who:** a panel of 6–8 — CRC, regulatory coordinator, data manager, nurse, PI, finance.
- **Effort:** roughly an hour each, once.
- **What they do:** rate every item for relevance to non-malignant hematology work.
- **What you record:** one rating per panelist per item.
- **The statistic:** I-CVI is the proportion of panelists rating an item as relevant;
  S-CVI averages that across the instrument. Plain version: *did most of the experts agree
  this item belongs?*
- **Pass:** I-CVI ≥ 0.78 per item. Below that, the item gets rewritten anchors or gets cut.

### Step 2 — Inter-rater reliability: do two people score the same protocol the same way?

- **Who:** two independent scorers, not conferring.
- **How many:** 20–25 protocols spanning all five tiers.
- **How:** the [two-scorer workflow](user-guide.md#the-two-scorer-workflow) — each scorer
  exports a **Reliability CSV row**, and the rows are pooled. Check `rubric_version`
  before pooling; a v0.1 row, a v0.2 row and a v0.3 row are not the same instrument
  (v0.3 changed no weights, but it gave five items the anchors scorers are compared on).
- **The statistic:** weighted κ per item (agreement beyond chance, on an ordinal scale);
  ICC on the total score (how much of the variation is real protocol difference rather
  than scorer difference).
- **Pass:** weighted κ ≥ 0.70 at item level, ICC ≥ 0.80 on the total.
- **When an item fails:** it needs better anchors, not removal. Disagreement means the item
  is ambiguously worded, not that the concept is worthless — record the disagreement
  rather than averaging it away.

This is the step your team can start soonest, because it needs no new instrumentation —
just two people, the tool, and the CSV export that already exists.

### Step 3 — Criterion validity and the capacity constant C

This is the step that makes the FTE line real, and the only one that can.

- **Who:** CRAs keep the [time log](#recording-your-time). CTM staff produce each
  protocol's [Monthly WU](#producing-the-monthly-wu-number) for the same months. Other
  roles can be added the same way.
- **How long:** 6–8 weeks, prospective. Logging starts on 15 January 2027. The rest of
  January is a run-in, and February and March are the two whole calendar months whose
  hours are set beside a monthly figure. Logging ends on 31 March 2027.
- **What you record:** actual time spent per protocol per day, and that protocol's WU for
  the month from OnCore counts as of the last day of the month.
- **How the two are joined:** total the logged hours for each protocol and month, by role,
  and set them beside that protocol's Monthly WU for the month. One row per protocol per
  month.
- **The statistic:** regress measured hours on WU. The slope is hours per WU. Dividing the
  protocol hours one full-time coordinator has in a month by that slope gives C. The
  residuals tell you which domains are mis-weighted: protocols that consistently take
  longer than predicted are pointing at an under-weighted domain.
- **Pass:** there is no threshold here; the output *is* the calibration. What you are
  looking for is a relationship tight enough that the slope means something.

Record hours by role, not pooled — the non-substitutability correction above depends on it.

Two things decide whether this step can be trusted. The log has to be kept without
reference to the WU, which is why the month's WU is produced only after the month ends.
And each protocol's WU is only as good as the Part A score under it, so a WU built on a
score that two scorers have not reconciled should be marked as such in the joined table.

### Step 4 — Known-groups: does it agree with what staff already know?

Scores should separate the protocols your team already calls heavy from the ones they call
light. **If they don't, the instrument is wrong and the staff are right.** Domain 8 and the
data volume factor were sanity-checked this way informally against the portfolio's existing
complexity ledger and the ordering held, but that is not the formal check on the full item
set.

### Step 5 — Re-calibrate every 24 months

Or sooner after any material change in portfolio composition. Between calibrations,
[freeze the weights](rubric.md#5-governance) — mid-cycle changes destroy the trend data
that makes any of this useful for a budget request.

## What changes when each step lands

| After | You can defensibly say |
|---|---|
| Nothing yet (today) | "Protocol A scores higher than B, and here is which domain drives it." |
| Step 1 | "The items were vetted by a multi-role panel for this specialty." |
| Step 2 | "Two coordinators score the same protocol the same way, within a stated tolerance." |
| Step 3 | "This portfolio needs *N* FTE" — the first point at which the FTE line is a staffing figure rather than an illustration. |
| Step 4 | "The instrument agrees with experienced staff judgment where we can check it." |

Until step 3, quote WU and tier, cite the domain breakdown for *what kind* of work a
protocol generates, and leave C blank. That is a defensible position. A calibrated-looking
FTE number resting on a placeholder is not.

---
Shorter version: [quick-guide.md](quick-guide.md). Interpreting a result, the two-scorer
workflow, FAQ, glossary: [user-guide.md](user-guide.md). Full tables, formulas, references:
[rubric.md](rubric.md).
