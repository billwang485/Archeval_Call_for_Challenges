# ArchEval — Call for Challenges

Public submissions for the **ArchEval** benchmark, gathered through the in-browser submission form at the lab's call-for-challenges site.

ArchEval is a benchmark where AI agents do real computer-architecture research — designing cache replacement policies, branch predictors, prefetchers; reasoning about which CPU design wins for a given workload. The goal of this repo is to crowdsource problems the community thinks an autonomous agent *should* be able to tackle but doesn't yet.

## What's in a PR

Each PR opened by the submission bot adds a `submissions/<sub-id>/` directory containing:

- `challenge.yaml` — the structured challenge definition the submitter filled in via the form
- `submission.json` — submitter-supplied metadata (email scrubbed before publishing)
- `files/` — any starter code, traces, or other assets the submitter uploaded

## How submissions get here

Submissions are auto-opened by the bot **only after they pass the in-browser LLM rubric review** (a Claude Haiku call scoring the draft against twelve criteria — open-endedness, recall-resistance, evaluation reproducibility, diversity vs. existing entries, etc.). Drafts that fail review stay private on the maintainers' server and never appear here.

Maintainers discuss in PR comments and merge once the proposal has been polished into the canonical challenge schema.

## Maintainers

[Harvard Edge Computing Lab](https://edge.seas.harvard.edu) — Vijay Janapa Reddi, Zishen Wan, and contributors.
