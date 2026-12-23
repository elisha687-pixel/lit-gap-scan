# Rules for every session in this folder

Read `SEED.md` first. These rules are not style preferences — most of them exist because
the failure they prevent is the one this whole exercise is about.

## The one that matters

**A rule in a prompt is not a guard.** Everything below that can be made executable must
be: a claim that cannot fail a check is not evidence. Where a check cannot run, the output
says *unverified*, never nothing.

## Retrieval, not recall

- **No claim about what exists may rest on model knowledge.** The field moves faster than
  any training cut-off. Every statement about a paper, repository, product or company comes
  from a retrieval performed in this session.
- **Every identifier is resolved before it is written.** A PMID, DOI, arXiv ID or URL goes
  into the output only after a retrieval returned it. Record the retrieval in
  `log/<sub-area>.md` **at the time it happens**, not at the end of the session.
- **A verification pass runs before any report is written.** Re-resolve every identifier in
  the draft. Anything that does not resolve is deleted, and the deletion is logged. Do not
  "fix" a broken identifier by substituting a plausible one.
- If a retrieval fails or a source is paywalled, say so in the log and mark the record
  partial. A partial record is usable; an invented one poisons everything downstream.

## Searching

- **Search preprints.** Most AI-methods work is on arXiv, bioRxiv and medRxiv and never
  reaches PubMed. PubMed alone will manufacture false gaps.
- **Search the builders' terms, not ours.** See the terminology list in `SEED.md`.
- **Stopping criterion:** a sub-area search is done when two consecutive query variants
  return no record not already in the log. Record that this happened. Without this the
  session runs until the context dies.
- **Date bounds:** anything older than 2023 is background, not state of the art, unless it
  is still the standard approach — in which case say so explicitly.

## Repositories

- **A repo existing does not mean the problem is solved, and a repo missing does not mean
  it is unsolved.** Commercial and closed tools do not appear on GitHub at all.
- Classify every repo: ACTIVE AND ADOPTED / ACTIVE NICHE / ABANDONED / PAPER ARTIFACT ONLY.
  Most academic repos are unmaintained prototypes nobody runs.
- Capture per repo: URL, what it does, last commit, release cadence, stars **and dependent
  usage**, open-issue health, licence, tests present or not.

## Closed and commercial tools

GitHub will not find these. Check, and log which channels were checked:
company websites, funding announcements, conference exhibitor lists, and **job
advertisements** — job ads are the best public signal of what is being built and has not
shipped.

## Gaps

- **Prove absence before claiming it.** Every candidate gap gets a negative search using
  the builders' terminology, across literature, repositories and products. Report what that
  search found and how hard it looked. If something close exists, the gap is narrower than
  claimed — state what is actually missing.
- A gap survives only if the negative search came back genuinely empty, or found only
  abandoned or inadequate attempts.
- **Every gap needs a reason it persists.** Unnoticed or newly possible (rare — be
  sceptical); technically hard; blocked by data access; blocked by regulation, validation
  burden or liability; no economic incentive; or tried and failed. Finding the failed
  attempts is the most useful and most-skipped step. **A gap with no explanation for its
  persistence is probably not a gap — say so.**
- **Every gap names a buyer.** Who pays, and why now. "Important" without a payer is a
  research topic, not an opportunity. State which it is.

## Judgement

- **Distinguish what a paper or repo CLAIMS from what it DEMONSTRATES.** Benchmark
  performance is not a working tool. This literature overstates routinely.
- **Rank by buildability for one person**, not by importance. An important gap that cannot
  be filled from here is noise — say so plainly and move on.
- Be blunt where a gap is real but not ours to fill.
- No hype in either direction. Calibrated to the evidence retrieved.

## Output

- Australian spelling. Terse. First principles.
- Write findings to files as you go. Nothing of value lives only in the conversation — a
  long session will compact and the log is one of the required outputs.
