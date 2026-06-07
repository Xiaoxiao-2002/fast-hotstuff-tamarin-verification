# Fast-HotStuff Tamarin Results

This file summarizes the proof results obtained for the Fast-HotStuff final
project. The detailed data table is maintained in
`VERIFICATION_SUMMARY.md`.

## Modeling Approach

The project uses a broader abstraction file,
`fast_hotstuff_complete.spthy`, to document the intended Fast-HotStuff model:

- proposal,
- honest voting,
- quorum certificate construction,
- commit justification,
- timeout/view-change structure,
- abstract AggQC behavior.

During proof development, the complete model caused expensive source saturation
in Tamarin. This is a common issue when fresh block generation, repeated
protocol phases, and several proof goals are combined in one symbolic theory.

The final verified results therefore use smaller proof-oriented slices:

- `fast_hotstuff_vote_core.spthy`
- `fast_hotstuff_qc_core.spthy`
- `fast_hotstuff_commit_core.spthy`
- `fast_hotstuff_conflict_core.spthy`

Each slice focuses on one safety invariant.

## Verified Properties

### 1. Honest voting discipline

Model:

```text
fast_hotstuff_vote_core.spthy
```

Verified lemma:

```text
vote_once_per_view
```

Meaning:

An honest replica cannot vote for two different blocks in the same view.

### 2. QC construction validity

Model:

```text
fast_hotstuff_qc_core.spthy
```

Verified lemmas:

```text
qc_requires_three_honest_votes
qc_members_are_distinct
```

Meaning:

A QC must be backed by three honest votes for the same block and view, and the
three quorum members must be distinct.

### 3. Commit justification

Model:

```text
fast_hotstuff_commit_core.spthy
```

Verified lemmas:

```text
commit_requires_valid_qc
commit_requires_three_honest_votes
```

Meaning:

Every commit event is justified by a prior QC, and every commit can be traced
back to three honest votes through QC construction.

### 4. Conflicting commit safety

Model:

```text
fast_hotstuff_conflict_core.spthy
```

Verified lemmas:

```text
no_conflicting_commits
conflicting_commits_require_conflicting_qcs
```

Meaning:

Two explicitly conflicting blocks cannot both be committed in the bounded
`n = 4`, `f = 1` abstraction.

## Result Interpretation

The proof slices support the main safety intuition of Fast-HotStuff:

1. Honest replicas do not double vote in one view.
2. QCs require distinct quorum evidence.
3. Commits require QCs.
4. Conflicting commits would require incompatible quorum evidence, which the
   honest voting rule prevents.

These results are formal checks over the Tamarin traces of the selected
abstractions. They are not a full implementation-level proof of Fast-HotStuff
and do not automatically verify liveness.

## Reproduction

Example command:

```bash
tamarin-prover --prove=no_conflicting_commits fast_hotstuff_conflict_core.spthy
```

See `TAMARIN_SETUP.md` for the complete command list.
