# How to run this

Six phases, one session each, `/clear` between them. Files are the handoff; the
conversation is scratch. Each phase states what "done" means.

Phases 1 and 3 belong in **Claude Code** (gh CLI, filesystem). Phase 2 belongs in a
**session with the PubMed connector**, which is far better than web search for indexed
work. Phases 4-6 can run anywhere that can read the files.

Sub-areas, in order: **(A) validation and evaluation infrastructure**, then
**(B) biomarker discovery**. Do A completely before starting B. A may end the exercise.

---

## Phase 1 — repository landscape (Claude Code)

Paste:

> Read SEED.md and CLAUDE.md. Phase 1, sub-area A only. Map what is actually built on
> GitHub, using the builders' terminology from SEED.md. For each repo record URL, what it
> does, last commit, releases, stars, dependent usage, open-issue health, licence, and
> whether tests exist. Classify each as ACTIVE AND ADOPTED / ACTIVE NICHE / ABANDONED /
> PAPER ARTIFACT ONLY. Write every query and its result count to log/A-repos.md as you go.
> Stop when two consecutive query variants return nothing new, and record that. Do not draw
> conclusions yet.

Useful:

    gh search repos "<terms>" --limit 50 --json fullName,description,stargazersCount,updatedAt,url
    gh api repos/{owner}/{repo} --jq '{pushed:.pushed_at,issues:.open_issues_count,licence:.license.spdx_id}'
    gh api repos/{owner}/{repo}/commits --paginate --jq 'length'

**Done:** `log/A-repos.md` holds every query with counts, saturation is recorded, and every
repo found is classified.

---

## Phase 2 — literature (PubMed connector session)

Paste:

> Read SEED.md and CLAUDE.md. Phase 2, sub-area A only. Search PubMed **and** arXiv,
> bioRxiv and medRxiv separately — most AI-methods work is only on the preprint servers.
> Capture real records with PMIDs, DOIs or arXiv IDs. Report what each query returned and
> what it did not. Write every query and result to log/A-literature.md as you go. Stop at
> saturation and record it. Separate what each paper CLAIMS from what it DEMONSTRATES.

**Done:** `log/A-literature.md` holds the queries and the records, every identifier was
resolved by a retrieval in that session, and claims are separated from demonstrations.

---

## Phase 3 — closed and commercial (Claude Code)

Paste:

> Read SEED.md and CLAUDE.md. Phase 3, sub-area A. GitHub cannot see commercial tools.
> Check company websites, funding announcements, conference exhibitor lists and job
> advertisements for anything solving this. Log which channels were checked and what each
> returned to log/A-commercial.md, including the empty ones.

**Done:** every channel checked and logged, including the ones that found nothing.

---

## Phase 4 — what exists

Paste:

> Read SEED.md, CLAUDE.md and everything in log/. Phase 4. Write EXISTS-A.md: the
> established approaches, the leading tools, who is working on this, where the field has
> converged and where it is contested. Describe only — no gaps yet. Cite a logged record
> for every statement.

**Done:** `EXISTS-A.md` written, every claim traceable to a logged retrieval.

---

## Phase 5 — gaps, with the negative search

Paste:

> Read EXISTS-A.md and the logs. Phase 5. Propose candidate gaps. For each, BEFORE
> claiming it: run a negative search using the terminology its builders would use, across
> literature, repos and products, and report what it found and how hard you looked. A gap
> survives only if that search came back genuinely empty or found only abandoned or
> inadequate attempts. If something close exists, say what is actually missing instead.
> Then for each survivor give the reason it persists, and name who would pay. Discard any
> gap with no persistence reason. Write GAPS-A.md.

**Done:** every surviving gap has a negative search, a persistence reason and a named
buyer. Gaps without all three are deleted, not softened.

---

## Phase 6 — feasibility

Paste:

> Read GAPS-A.md. Phase 6. Rank by what one person could actually build: does it need data
> we can get; does domain expertise give a real edge or is it an ML-engineering problem
> against better-resourced teams; could a useful v1 be built solo in weeks; what would
> validate it cheaply; what is the honest failure mode. Be blunt where a gap is real but
> not ours. Write OPPORTUNITIES-A.md.

**Done:** ranked by buildability, each with a cheap validation and a stated failure mode.

---

## Then stop and decide

If Phase 5 finds the instrument already built, report that and stop. It is a good outcome:
it cost days rather than months, and it tells you to join rather than build.

Only start sub-area B if A is finished and did not settle the question.
