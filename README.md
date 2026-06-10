# Fast-HotStuff Tamarin Verification

This repository contains Tamarin models and reproduction notes for a final
project on formal modeling and verification of Fast-HotStuff, a Byzantine fault
tolerant consensus protocol for blockchain systems.

## Repository Scope

This repository contains the verification artifacts only:

- Tamarin model files;
- proof result summaries;
- setup and reproduction notes.

The course paper cites this repository, but the paper source and reference PDFs
are not required to reproduce the Tamarin proofs.

## Verified Tamarin Models

The verified models are in the `tamarin` directory:

- `fast_hotstuff_vote_core.spthy`
  - verifies honest voting discipline;
  - main lemma: `vote_once_per_view`.
- `fast_hotstuff_qc_core.spthy`
  - verifies QC construction evidence;
  - main lemmas: `qc_requires_three_honest_votes`,
    `qc_members_are_distinct`.
- `fast_hotstuff_commit_core.spthy`
  - verifies commit justification;
  - main lemmas: `commit_requires_valid_qc`,
    `commit_requires_three_honest_votes`.
- `fast_hotstuff_conflict_core.spthy`
  - verifies conflicting-commit safety;
  - main lemmas: `no_conflicting_commits`,
    `conflicting_commits_require_conflicting_qcs`.

The file `fast_hotstuff_complete.spthy` is retained as a broader abstract model
of proposal, vote, QC, commit, timeout, and AggQC behavior. The final automatic
proofs are performed on the smaller proof-oriented slices above to avoid
source-saturation blowup.

## Verification Summary

The verified proof results are recorded in:

```text
tamarin/VERIFICATION_SUMMARY.md
```

The summary records the model, lemma, result, proof steps, and processing time
for each verified property.

## Reproducing Proofs

Run Tamarin from the repository root:

```bash
cd tamarin
tamarin-prover --prove=vote_once_per_view fast_hotstuff_vote_core.spthy
```

General command form:

```bash
tamarin-prover --prove=<lemma> <model>.spthy
```

When proving one lemma, other lemmas in the same file may appear as:

```text
analysis incomplete
```

This is expected because only the selected lemma is proved in that run.

## Environment Used

- Tamarin Prover 1.12.0
- Maude 3.5.1
- WSL/Ubuntu on Windows

## Limitations

- The project verifies safety-oriented protocol slices, not a full
  implementation-level proof of Fast-HotStuff.
- The verified models use a bounded `n = 4`, `f = 1` abstraction.
- Liveness is discussed analytically in the paper, but it is not automatically
  verified.
