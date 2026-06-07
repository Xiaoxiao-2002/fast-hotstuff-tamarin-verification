# Fast-HotStuff Formal Verification Project

This repository contains the final project materials for a formal modeling and
verification study of Fast-HotStuff, a Byzantine fault tolerant consensus
protocol for blockchain systems.

## Main Report

- LaTeX source:
  `IEEE_Conference_Template/fast_hotstuff_verification.tex`
- Generated PDF, if present:
  `IEEE_Conference_Template/fast_hotstuff_verification.pdf`

The report is written in English using the IEEE conference template. It
describes the protocol abstraction, Tamarin models, verified properties,
experimental results, limitations, and future work.

## Tamarin Models

The verified Tamarin models are in the `tamarin` directory:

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

The file `tamarin/fast_hotstuff_complete.spthy` is retained as a broader
abstract model of proposal, vote, QC, commit, timeout, and AggQC behavior. The
final automatic proofs are performed on the smaller proof-oriented slices above
to avoid source-saturation blowup.

## Verification Summary

The verified results are recorded in:

```text
tamarin/VERIFICATION_SUMMARY.md
```

This summary records the model, lemma, result, proof steps, and processing time
for each verified property. The full Tamarin proof scripts are not copied into
the report because they are verbose and can be regenerated.

## Reproducing Proofs

Run Tamarin under WSL/Ubuntu from the `tamarin` directory:

```bash
cd "/mnt/d/MyStudy/博一下/区块链/Final/tamarin"
tamarin-prover --prove=vote_once_per_view fast_hotstuff_vote_core.spthy
```

General command form:

```bash
tamarin-prover --prove=<lemma> <model>.spthy
```

When proving one lemma, other lemmas in the same file may appear as
`analysis incomplete`. This is expected because only the selected lemma is
proved in that run.

## Environment Used

- Tamarin Prover 1.12.0
- Maude 3.5.1
- WSL/Ubuntu on Windows

## Notes

- The project verifies safety-oriented protocol slices, not a full
  implementation-level proof of Fast-HotStuff.
- Liveness is discussed analytically in the paper, but it is not automatically
  verified.
- Temporary Tamarin output files such as `qc_votes.out` and `qc_distinct.out`
  may be kept as local proof logs, but they are not required for the report.
