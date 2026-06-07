# Tamarin Setup and Run Guide

This guide explains how to run the Tamarin verification models for the
Fast-HotStuff final project.

## Environment

The experiments were run with:

- Tamarin Prover 1.12.0
- Maude 3.5.1
- WSL/Ubuntu on Windows

Check your installation:

```bash
tamarin-prover --version
maude --version
```

Tamarin also prints the detected Maude version when a model is loaded.

## Enter the Model Directory

From WSL/Ubuntu:

```bash
cd "/mnt/d/MyStudy/博一下/区块链/Final/tamarin"
```

If you are using Windows PowerShell, the WSL path `/mnt/d/...` will not work.
Use the Windows path only for Windows-side tools:

```powershell
cd "D:\MyStudy\博一下\区块链\Final\tamarin"
```

The Tamarin commands in this guide assume WSL/Ubuntu.

## Syntax and Wellformedness Check

Before proving a lemma, load the model:

```bash
tamarin-prover fast_hotstuff_vote_core.spthy
```

If the output says all wellformedness checks were successful, the model is
ready for proof attempts.

## Proving Lemmas

Use this command form:

```bash
tamarin-prover --prove=<lemma> <model>.spthy
```

Examples:

```bash
tamarin-prover --prove=vote_once_per_view fast_hotstuff_vote_core.spthy
tamarin-prover --prove=qc_requires_three_honest_votes fast_hotstuff_qc_core.spthy
tamarin-prover --prove=qc_members_are_distinct fast_hotstuff_qc_core.spthy
tamarin-prover --prove=commit_requires_valid_qc fast_hotstuff_commit_core.spthy
tamarin-prover --prove=commit_requires_three_honest_votes fast_hotstuff_commit_core.spthy
tamarin-prover --prove=no_conflicting_commits fast_hotstuff_conflict_core.spthy
tamarin-prover --prove=conflicting_commits_require_conflicting_qcs fast_hotstuff_conflict_core.spthy
```

## Reading the Output

The important line is in the final summary, for example:

```text
vote_once_per_view (all-traces): verified (31 steps)
```

If one lemma is selected with `--prove=<lemma>`, other lemmas in the same file
may show:

```text
analysis incomplete
```

This is normal. It means those lemmas were not selected in that run.

## Saving Long Output

Tamarin prints the full proof script, which can be long. To save it and inspect
only the summary:

```bash
tamarin-prover --prove=no_conflicting_commits fast_hotstuff_conflict_core.spthy > result.out 2>&1
tail -n 20 result.out
```

## About the Complete Model

`fast_hotstuff_complete.spthy` records a broader abstraction of the protocol,
including proposal, vote, QC, commit, timeout, and AggQC behavior. It is useful
for documentation, but it is not the final automatic proof target. The verified
results use smaller proof-oriented slices to keep Tamarin's search tractable.
