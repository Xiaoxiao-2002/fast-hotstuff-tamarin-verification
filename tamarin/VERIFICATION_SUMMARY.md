# Tamarin Verification Summary

This file records the verified proof results used by the Fast-HotStuff final
project report. The large proof scripts printed by Tamarin are intentionally
not copied here; only the summary information is recorded.

## Environment

- Tamarin Prover: 1.12.0
- Maude: 3.5.1
- Platform: WSL/Ubuntu on Windows

## Verified Models

### 1. Voting discipline core

- Model: `fast_hotstuff_vote_core.spthy`
- Lemma: `vote_once_per_view`
- Result: verified
- Steps: 31
- Processing time: 0.33s
- Meaning: an honest replica cannot vote for two different blocks in the same
  view in the voting-core abstraction.

### 2. QC construction core

- Model: `fast_hotstuff_qc_core.spthy`
- Lemma: `qc_requires_three_honest_votes`
- Result: verified
- Steps: 17
- Processing time: 0.55s
- Meaning: every constructed QC is backed by three honest votes for the same
  block and view.

- Model: `fast_hotstuff_qc_core.spthy`
- Lemma: `qc_members_are_distinct`
- Result: verified
- Steps: 5
- Processing time: 0.39s
- Meaning: the three quorum members recorded in a QC are distinct.

### 3. Commit justification core

- Model: `fast_hotstuff_commit_core.spthy`
- Lemma: `commit_requires_valid_qc`
- Result: verified
- Steps: 8
- Processing time: 0.66s
- Meaning: every commit event is justified by a prior QC for the committed
  block.

- Model: `fast_hotstuff_commit_core.spthy`
- Lemma: `commit_requires_three_honest_votes`
- Result: verified
- Steps: 8
- Processing time: 0.64s
- Meaning: every commit can be traced back to three honest votes through QC
  construction.

### 4. Conflicting commit safety core

- Model: `fast_hotstuff_conflict_core.spthy`
- Lemma: `no_conflicting_commits`
- Result: verified
- Steps: 332
- Processing time: 4.30s
- Meaning: two explicitly conflicting blocks cannot both be committed in the
  conflict-core abstraction.

- Model: `fast_hotstuff_conflict_core.spthy`
- Lemma: `conflicting_commits_require_conflicting_qcs`
- Result: verified
- Steps: 260
- Processing time: 4.32s
- Meaning: if conflicting commits existed, they would require conflicting QCs;
  this auxiliary result helps explain the proof structure.

## Notes

- When proving one lemma with `--prove=<lemma>`, other lemmas in the same file
  appear as `analysis incomplete`. This is expected and does not indicate
  failure.
- The monolithic model `fast_hotstuff_complete.spthy` is retained as a broader
  abstraction, but the verified results are obtained from smaller proof-oriented
  slices to avoid source-saturation blowup.
