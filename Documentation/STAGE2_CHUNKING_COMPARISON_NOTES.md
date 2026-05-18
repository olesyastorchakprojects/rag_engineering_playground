# Stage 2 Chunking Comparison Notes

Working notes for the focused Stage 2 comparison:

- retriever: `Hybrid - bm25`
- reranker: `PassThrough`
- judge: `openai/gpt-oss-20b`
- dataset: `20 questions`
- goal: compare `structural`, `fixed`, and `fixed_in_structural`

## Executive Summary

Across three runs per configuration, `fixed_in_structural` is the strongest overall Stage 2 candidate on end-to-end answer quality.

- `fixed_in_structural` has the best three-run averages on answer completeness, groundedness, and answer relevance.
- `fixed` is strongest on chunk-level retrieval relevance, but that advantage does not convert into the best final answers.
- `structural` remains a solid baseline, but it is the noisiest of the three on generation-facing metrics.
- The overall ranking is now stable enough for a directional conclusion: `fixed_in_structural` > `fixed` / `structural`, with `fixed` strongest on retrieval-only chunk judging.

## Three-Run Summary

### Means across three runs

| config | avg answer completeness | avg groundedness | avg answer relevance | avg retrieval relevance mean | avg weighted topk | avg retrieval@12 nDCG | avg generation-context nDCG | overall read |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `structural` | 0.7500 | 0.7750 | 0.7500 | 0.3191 | 0.4978 | 0.7941 | 0.8023 (`@4`) | Strong retrieval baseline, but weakest chunk-level relevance and the noisiest generation profile |
| `fixed` | 0.7833 | 0.8000 | 0.8000 | 0.4562 | 0.6000 | 0.7766 | 0.7790 (`@6`) | Best retrieval judged per chunk, improved in run 3, but still trails `fixed_in_structural` on context-to-answer quality |
| `fixed_in_structural` | 0.8250 | 0.8417 | 0.8500 | 0.4138 | 0.5423 | 0.7739 | 0.8038 (`@6`) | Best overall generation winner across three runs and strongest Stage 2 candidate |

### Current overall read

- `fixed_in_structural` remains the best overall choice for end-to-end answer quality.
- `fixed` is no longer clearly weak on generation, but its main advantage still shows up more strongly in retrieval relevance than in final answer quality.
- `structural` recovered in run 3, which suggests run 2 was not enough to declare it bad, but it is still the least stable of the three on generation metrics.
- Retrieval-only metrics and final answer metrics continue to tell different stories:
  `fixed` looks strongest on chunk-level retrieval relevance, while `fixed_in_structural` looks strongest on answer quality.

## Category Analysis

### Source

- Stage 2 tagged aggregates were recomputed across all 9 runs and written to:
  - [tmp/stage2_tagged_metrics/tagged_metrics.md](/home/olesia/code/prompt_gen_proj/tmp/stage2_tagged_metrics/tagged_metrics.md:1)
  - [tmp/stage2_tagged_metrics/tagged_metrics.csv](/home/olesia/code/prompt_gen_proj/tmp/stage2_tagged_metrics/tagged_metrics.csv:1)
- The baseline comparison report is:
  - [Documentation/TAGGED_QUESTION_METRICS_REPORT.md](/home/olesia/code/prompt_gen_proj/Documentation/TAGGED_QUESTION_METRICS_REPORT.md:1)

### Three-run means by tag

| config | tag | completeness | groundedness | relevance | strict recall | nDCG |
|---|---|---:|---:|---:|---:|---:|
| `structural` | `causal` | 0.9047 | 0.9047 | 0.9047 | 1.0000 | 0.8462 |
| `fixed` | `causal` | 0.8095 | 0.8333 | 0.8571 | 0.7976 | 0.7432 |
| `fixed_in_structural` | `causal` | 0.9524 | 1.0000 | 1.0000 | 0.9524 | 0.7865 |
| `structural` | `contrast` | 0.8148 | 0.7963 | 0.8148 | 1.0000 | 0.7866 |
| `fixed` | `contrast` | 0.9630 | 0.9074 | 0.9630 | 0.9444 | 0.8388 |
| `fixed_in_structural` | `contrast` | 0.8519 | 0.8333 | 0.8519 | 0.9630 | 0.8131 |
| `structural` | `failure` | 0.6667 | 0.7273 | 0.6667 | 1.0000 | 0.7974 |
| `fixed` | `failure` | 0.6970 | 0.7727 | 0.7273 | 0.7803 | 0.7404 |
| `fixed_in_structural` | `failure` | 0.8030 | 0.8485 | 0.8485 | 0.9242 | 0.8140 |
| `structural` | `tradeoff` | 0.6667 | 0.7500 | 0.6667 | 1.0000 | 0.8243 |
| `fixed` | `tradeoff` | 0.7500 | 0.7500 | 0.7500 | 0.8958 | 0.7774 |
| `fixed_in_structural` | `tradeoff` | 0.7292 | 0.7292 | 0.7500 | 0.8958 | 0.7986 |

### Comparison with the existing tagged report

The earlier tagged report established a broad diagnosis:

- `contrast` was the most retrieval-sensitive category
- `causal` and especially `failure` were often generation-limited
- `tradeoff` sat between retrieval-sensitive and generation-limited
- better ranking metrics did not necessarily translate into better final answers

Stage 2 keeps the same dataset and tags, but changes the question:

- not `which categories depend on retrieval vs generation?`
- but `how does chunking strategy interact with question category once retriever and generator are fixed?`

### What is confirmed

- `contrast` still behaves like the most retrieval/context-organization-sensitive category
- `tradeoff` still looks mixed rather than cleanly dominated by one bottleneck
- retrieval-oriented metrics and final answer metrics still do not tell the same story

### What is new in Stage 2

#### 1. `Contrast` is the clearest chunking-sensitive slice

- `fixed` is the strongest config on `contrast` by a clear margin:
  - completeness `0.9630`
  - groundedness `0.9074`
  - relevance `0.9630`
- `fixed_in_structural` is second
- `structural` is third

Interpretation:

- more local chunk boundaries appear especially helpful for contrast-style questions
- this strengthens the earlier retrieval-sensitivity finding, but now specifically at the chunking layer

#### 2. `Failure` is no longer just a generation story

The previous tagged report showed `failure` as the strongest generation bottleneck category.

Stage 2 adds a more specific observation:

- with the same strong generator and the same retriever family, chunking still matters a lot for `failure`
- `fixed_in_structural` is now the strongest config on this slice:
  - completeness `0.8030`
  - groundedness `0.8485`
  - relevance `0.8485`

Interpretation:

- for failure-oriented questions, answer quality depends not only on generation strength but also on how supporting evidence is packaged into chunks

#### 3. `Causal` is more chunking-sensitive than the old report suggested

- `fixed_in_structural` is strongest on `causal`
- `structural` is second
- `fixed` is clearly weaker

This is notable because:

- `structural` has the strongest context metrics on `causal`
- but `fixed_in_structural` produces the strongest final answers

Interpretation:

- better retrieval/context metrics alone do not guarantee better causal explanations
- chunk layout still changes how well the model can synthesize causal chains

#### 4. `Tradeoff` remains the most mixed slice

- `fixed` and `fixed_in_structural` are close
- `structural` is somewhat weaker on answer metrics despite stronger context metrics

Interpretation:

- `tradeoff` questions still appear intermediate:
  - not as retrieval-sensitive as `contrast`
  - not as clearly generation-limited as `failure`

### Category-level Stage 2 conclusions

- `fixed` is the best chunker for `contrast`
- `fixed_in_structural` is the best chunker for `causal`
- `fixed_in_structural` is also the best chunker for `failure`
- `tradeoff` remains mixed, with no single dramatic winner

### Caveat

- These category-level conclusions are meaningful but still directional.
- The benchmark is small.
- `structural` was evaluated with `max_context_chunks=4`, while `fixed` and `fixed_in_structural` used `6`, so the tag-level conclusions should be read as a focused comparative study rather than a final universal ranking.

## Appendix: Run Chronology

The sections below preserve the run-by-run progression of the comparison. They are kept mainly as a working log and audit trail for how the current overall read was formed.

## Run Group: First Pass

### Compared configs

| config | run report |
|---|---|
| `structural`, `max_context_chunks=4` | [171a5b8d](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T14-52-49.603681+00-00_171a5b8d-dd16-47db-af29-e20ab9821708/run_report.md:1) |
| `fixed`, `max_context_chunks=6` | [b2f90f37](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T15-58-01.086408+00-00_b2f90f37-8a21-4945-adf2-7c648831987e/run_report.md:1) |
| `fixed_in_structural`, `max_context_chunks=6` | [aa697fb0](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T16-20-32.010045+00-00_aa697fb0-db6b-4ce4-9888-21aecd6e14b7/run_report.md:1) |

### Snapshot table

| config | answer completeness | groundedness | answer relevance | retrieval relevance mean | weighted topk | retrieval@12 nDCG | generation-context nDCG | current read |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `structural` | 0.8000 | 0.8500 | 0.8000 | 0.3257 | 0.5000 | 0.7925 | 0.7968 (`@4`) | Strong baseline; best groundedness; more context loss into generation |
| `fixed` | 0.7500 | 0.7500 | 0.7500 | 0.4526 | 0.5932 | 0.7793 | 0.7820 (`@6`) | Best retrieval judge metrics, but weakest end-to-end answer quality |
| `fixed_in_structural` | 0.8500 | 0.8250 | 0.8500 | 0.4091 | 0.5380 | 0.7744 | 0.8043 (`@6`) | Best overall generation profile; strongest current Stage 2 candidate |

### First-pass takeaways

- `fixed_in_structural` currently looks strongest on end-to-end answer quality.
- `structural` remains a strong baseline and is slightly better on groundedness.
- `fixed` retrieves chunks that look good to the judge, but that advantage does not translate into better final answers.
- `fixed_in_structural` has the best `generation_context` nDCG and lower retrieval-to-generation context loss than `structural`.
- These are still single-run findings and should be treated as directional until repeated runs arrive.

## Notes For Next Pass

- Add second-run results under each config.
- Check whether the ranking between `structural` and `fixed_in_structural` stays stable.
- Watch whether `fixed` remains retrieval-strong but generation-weak.
- Revisit category-level differences after repeated runs are in.

## Run Group: Second Pass

### Compared configs

| config | run report |
|---|---|
| `structural`, `max_context_chunks=4` | [2072ced8](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T16-53-15.165143+00-00_2072ced8-6b85-430d-8d34-23e9f527641f/run_report.md:1) |
| `fixed`, `max_context_chunks=6` | [4f5b29e9](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T17-10-56.135090+00-00_4f5b29e9-defd-4349-9168-c99953ba69bf/run_report.md:1) |
| `fixed_in_structural`, `max_context_chunks=6` | [9ed275a3](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T17-28-08.735474+00-00_9ed275a3-a816-4c0f-b817-721df8811c7c/run_report.md:1) |

### Snapshot table

| config | answer completeness | groundedness | answer relevance | retrieval relevance mean | weighted topk | retrieval@12 nDCG | generation-context nDCG | current read |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `structural` | 0.6500 | 0.6500 | 0.6500 | 0.3158 | 0.5006 | 0.7957 | 0.8060 (`@4`) | Retrieval stable, but generation dropped sharply in run 2 |
| `fixed` | 0.7000 | 0.7750 | 0.7500 | 0.4745 | 0.6139 | 0.7785 | 0.7809 (`@6`) | Retrieval still strongest; generation still middling |
| `fixed_in_structural` | 0.8750 | 0.9000 | 0.9000 | 0.4196 | 0.5461 | 0.7744 | 0.8043 (`@6`) | Strongest run so far; improved generation again in run 2 |

## Two-Run Summary

### Means across first two runs

| config | avg answer completeness | avg groundedness | avg answer relevance | avg retrieval relevance mean | avg weighted topk | avg retrieval@12 nDCG | avg generation-context nDCG | stability read |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `structural` | 0.7250 | 0.7500 | 0.7250 | 0.3208 | 0.5003 | 0.7941 | 0.8014 (`@4`) | Weakest generation stability; strong retrieval baseline but noisy end-to-end quality |
| `fixed` | 0.7250 | 0.7625 | 0.7500 | 0.4636 | 0.6036 | 0.7789 | 0.7815 (`@6`) | Most consistent retrieval judge leader; generation remains clearly behind `fixed_in_structural` |
| `fixed_in_structural` | 0.8625 | 0.8625 | 0.8750 | 0.4144 | 0.5421 | 0.7744 | 0.8043 (`@6`) | Best overall generation profile and best two-run average so far |

### Updated takeaways after two runs

- `fixed_in_structural` is now the clearest Stage 2 leader on end-to-end answer quality.
- `structural` no longer looks tied with `fixed_in_structural`; the second run exposed noticeably worse generation stability.
- `fixed` still looks best on retrieval relevance judged per chunk, but that retrieval advantage still does not convert into best answers.
- `fixed_in_structural` continues to show the best balance between low context-loss and strong generation metrics.
- `correct_refusal` is still mostly inactive in this setup, though run 2 of `fixed_in_structural` produced one `unnecessary_refusal`, so that is worth watching in later runs.

### What to watch in run 3

- Does `fixed_in_structural` stay clearly ahead, or does it regress toward `structural`?
- Is `structural` genuinely unstable on generation, or was run 2 just a bad draw?
- Does `fixed` ever convert retrieval strength into noticeably better completeness/relevance?

## Run Group: Third Pass

### Compared configs

| config | run report |
|---|---|
| `structural`, `max_context_chunks=4` | [01944704](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T17-42-59.651500+00-00_01944704-b56c-4cbb-b65e-585af88eaa55/run_report.md:1) |
| `fixed`, `max_context_chunks=6` | [a84c0418](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T17-58-32.800560+00-00_a84c0418-4baa-4f64-bd84-b9b9f0641715/run_report.md:1) |
| `fixed_in_structural`, `max_context_chunks=6` | [128a477f](/home/olesia/code/prompt_gen_proj/Evidence/evals/runs/2026-05-17T18-11-20.616626+00-00_128a477f-6228-4653-b390-aa480c59af2e/run_report.md:1) |

### Snapshot table

| config | answer completeness | groundedness | answer relevance | retrieval relevance mean | weighted topk | retrieval@12 nDCG | generation-context nDCG | current read |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `structural` | 0.8000 | 0.8250 | 0.8000 | 0.3158 | 0.4928 | 0.7940 | 0.8042 (`@4`) | Bounced back after weak run 2; still noisier than the others |
| `fixed` | 0.9000 | 0.8750 | 0.9000 | 0.4416 | 0.5928 | 0.7719 | 0.7741 (`@6`) | Best generation run for `fixed`; retrieval still strongest overall by chunk-level judging |
| `fixed_in_structural` | 0.7500 | 0.8000 | 0.8000 | 0.4126 | 0.5428 | 0.7730 | 0.8028 (`@6`) | Weaker than its first two runs, but still strong overall across three runs |

### Decision after three runs

- Three runs are enough to support a directional Stage 2 conclusion.
- The ranking is now stable enough to say:
  - `fixed_in_structural` is the strongest overall Stage 2 candidate.
  - `fixed` is retrieval-strong but not clearly the best answer-quality variant.
  - `structural` remains a good baseline, but not the current winner.
- A move to `5` runs is optional, not required.
- Going to `5` would make sense only if we want stronger confidence intervals or category-level conclusions, not because the overall winner is still unclear.
