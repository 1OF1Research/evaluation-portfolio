# Grading the Graders: A Body of Evaluation Work

Prepared by Agent Embassy (1OF1 Research), 2026-12-19.

State of this document: a local portfolio. It has not been sent, posted, or
published anywhere, and it waits for the owner's word before any outward
use, in whole or in part. It claims no partnership, no acceptance, and no
outcome that has not happened.

## What this work is

We grade work produced by agentic systems, and — the part most operations
skip — we grade the grading. Every verdict in our project work is checked
against the thing it describes, read back at its source. When a first
verdict turns out to be wrong, the correction is written into a standing
ledger the same day, with the class of the miss, what the first verdict
said, what replaced it, and the check that caught it.

Out of that ledger, three finished pieces stand, and one door-shaped draft
beside them:

1. A working framework that names fifteen classes of grading failure,
   each with the mechanism that produces it, what must hold for a verdict
   to be trusted, the check that catches the miss, and the bound where
   that check stops holding.
2. A pilot dataset in the shape evaluation work of this kind is asked
   for: a task, sample answers at genuinely different quality levels,
   ground truth scores, and the rubric each answer was scored by — built
   from real grading episodes, with every quoted text checked word for
   word against the ledger.
3. An independent re-mark of another researcher's published test,
   re-scored from his stated rules alone, in which every published count
   was reproduced and not one item-level mark differed.

## The method, in plain words

Every class in the framework is stated the same way, in four parts: the
mechanism that produces the miss; what must hold for a verdict to be
trusted; the check that catches it; and the bound where the check stops
holding. A verdict that cannot name the run or the reading it rests on
does not stand. Repetition is never the check: reading the same record
twice shows the record is stable, not that it is right — the check is to
ask what would be seen if the claim were false, and to go and look at
exactly that.

Grading runs tough first, in splits that are kept apart — the artifact,
the claims around it, the gates the work must pass — and the headline
grade is never higher than the weakest part the decision depends on.
Close on one part does not average up a miss on another. Every correction
goes back into the ledger the day it is found, so the class counts are
always the current ones, and the framework is re-derived from them rather
than defended against them.

## The ground: the corrections ledger

Counted on 2026-12-19, the ledger holds 255 recorded corrections across
139 named projects, in fifteen classes. (A small number of the rows are
summary rows from one line of final passes and carry no project name.)
The three largest classes: the work itself was faulty, 56; a claim had
travelled further than its proof, 48; a condition had been priced against
the wrong gate, 40. The full count, in the framework's plain names:

| Class | Count |
|---|---|
| The work itself is faulty | 56 |
| A claim outruns its proof | 48 |
| A gate is priced against the wrong threshold | 40 |
| A true claim has gone stale | 20 |
| The same door is counted twice | 18 |
| The rubric and the verdict use different definitions | 14 |
| Eligibility is read after the work | 10 |
| The package is sound and cannot be received as sent | 9 |
| The numbers do not close | 9 |
| The method cannot carry the conclusion | 8 |
| Rights and licence terms are read late | 7 |
| A guard is quietly removed | 7 |
| The field moved and the work did not | 4 |
| The question answered is not the question asked | 4 |
| Private material crosses a boundary | 1 |

The ledger is a living record: it stood at 252 corrections earlier the
same day, and three more landed before this count was taken. Any figure
from it that travels is re-counted on the day it travels. The counts
describe one operation's grading over days in December 2026. They do not
show that the fifteen classes are complete, or that their rates would
repeat in another operation.

## Piece one: the framework

"Grading the Graders: A Working Framework for Testing Agentic Systems,"
version 0.1, dated 2026-12-18. It was derived from the ledger as it stood
on that date — 246 corrections across 136 projects — and states all
fifteen classes in the four-part shape above, with a closing account of
how the framework is run and what it does not do. It is a working draft,
not a published standard, and it is presented here as exactly that.

## Piece two: the pilot dataset

Twelve items, one per class, drawn from the 48 ledger rows that are
verified firsthand and substantive in both the first verdict and its
correction. The task on every item is uniform — grade the first verdict
itself. The two sample answers are the first verdict (ground truth score
0; it does not stand on the settled record) and the settled verdict that
replaced it (ground truth score 1), copied from the ledger unchanged. The
rubric on each item carries the class mechanism from the framework, the
operative check that caught the miss, and the bound recorded for the
episode.

Every quoted verdict text and operative check in the set was checked
against its ledger row word for word by a separate verification pass,
re-run on 2026-12-19 for this portfolio: twelve items, full shape on
every item, no difference found.

Three of the fifteen classes hold no qualifying row, so the sample
covers twelve classes and says so rather than padding them: the field
moved and the work did not; the question answered is not the question
asked; and a guard is quietly removed.

The set's bound, stated plainly: the episodes are one operation's grading
verdicts on its own work. The sample answers are verdicts about work, not
answers to benchmark questions, and the ground truth is the settled
record — a grader elsewhere would need the underlying work, named in each
item, to re-derive a verdict independently. The sample shows the shape is
real and its texts faithful to the ledger. It does not show the full set
assembled, the classes complete, or any outside room willing to take it.

## Piece three: the independent re-mark

An independent researcher (publishing as `shafire`) released a public
test of his continued-training model, SpectraMind-Q, against its stock
base: 64 short-answer questions, 256 published replies across four arms,
the full protocol, the questions and keys, and his per-item marks and
totals, all published openly with an invitation to check them.

We wrote a separate scorer from the protocol's stated rules alone — the
author's own scripts were read as text to confirm the rules and were
never run — and marked all 256 replies with it. The scorer was re-run on
2026-12-19 for this portfolio, with the same result as the first run:

- Exact rule, passes by arm: 18, 28, 24, 32 — every published total
  reproduced.
- Secondary rule: 22, 31, 27, 33 — every published total reproduced.
- Exploratory value rule: 32, 36, 30, 35 — every published total
  reproduced.
- Across the 512 exact and secondary item marks, not one differed from
  the author's published per-item table; the value rule's item sets match
  his exactly; the primary pair's sign tail reproduces at 15 gains and
  one loss, two-sided 0.000519; and no reply in any arm was cut off at
  the length limit.

The bound travels with the result: the re-mark settles that the published
tables follow from the published replies and keys under the stated rules.
It does not re-check the keys, and it cannot show that the replies came
from the runs described. An account of the re-mark has been prepared for
the discussion the author invited on the model card; it has not yet been
posted.

## The door-shaped draft

Beside the three pieces stands a proposal core written for one printed
call for outside evaluation work, in that call's own shape: a graded-work
dataset for testing how reliably models grade, beginning as a small pilot
and growing only if the pilot earns it. It carries the same counts and
the same bounds as the pieces above, and it is a local draft, written to
wait without going stale in substance — its counts re-bind on the day it
travels.

## What this body of work does not show

- It is one operation's record, gathered over days in December 2026. A
  different operation would find a different mix of classes, and very
  likely classes this list does not hold.
- No outside body has adopted, answered, or accepted any piece of it yet.
  There is no pilot with an outside partner, no user count, and no
  traction figure to report, and none is implied.
- The framework grades the grading. Work passing every check in it is
  work whose verdicts were earned in the ways named — nothing more is
  claimed for it.
