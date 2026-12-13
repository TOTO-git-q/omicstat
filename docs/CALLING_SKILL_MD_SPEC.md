# Calling SKILL.md specification (Stage 2)

Every `skills/<module>/SKILL.md` is rewritten as a short calling card: the page an
LLM reads to decide whether to call the module and how to call it correctly the
first time. Long method background stays in `references/`. This file is the
only template; `tools/check_calling_skill_md.py` enforces it.

## Hard rules

1. At most **60 lines** including front matter, blank lines and the code block.
2. Exactly the front matter below, then exactly these six H2 sections, in this order:
   `When to Use / Do Not Use`, `Canonical Pipeline Position`,
   `Key Parameters & Empirical Defaults`, `Minimal Calling Example`,
   `Guardrails & Refusals`, `Outputs & Figures`. No other headings.
3. Every flag you name exists in the module's `--help` (`omicstat_describe`). Never
   invent a flag, a default, a threshold or a refusal code.
4. Forbidden anywhere in the file: `pending`, `待独立`, `S3`, `candidate`,
   `acceptance`, owner/coordinator adjudication history, dates, build or seal status,
   and `reference_advise` boilerplate ("consult reference_advise before ..."). Status
   lives in module.json and the module lock, not in prose.
5. English, ASCII punctuation, present tense, imperative voice. No marketing words.
6. Editing SKILL.md never breaks a seal: prose is recorded under the lock's advisory
   `doc_hashes` only. Do not touch `scripts/`, `calls_registry.json` or goldens.

## Where each value comes from (all on disk in the repository)

| Field | Source |
|---|---|
| `name`, `lane` | `skills/omicstat/registry.json` record of the module |
| `modality` | `skills/omicstat/pipelines.json`: the `modality` of every pipeline whose steps name the module (as module or alternative); `[utility]` if none |
| `empirical_hits` | `pipelines.json` `module_hits[<module>]` (797-paper corpus count; 0 when absent) |
| pipeline position | `pipelines.json`: the module's step, plus every edge into / out of it (`via` = handoff object, `file` = table input) |
| flags and locked defaults | `--help` (authoritative; generated from the `os_flag(...)` declarations in `scripts/`), `scripts/calls_registry.json` `flag_defaults`; module.json `inputs[]` is incomplete |
| empirical consensus | `pipelines.json` `parameter_consensus[<module>]`: report the top value and its paper count, e.g. `0.05 (73)` |
| refusal codes | `tests/refusals.csv` `expected_code` and the `OS_*` codes raised in `scripts/` |
| outputs and figures | `module.json` `handoff.outputs`, `figure_builders`, `publication.legacy_override.artifact_expectations` |

## Template

````markdown
---
name: <module>
description: <One sentence, 60-200 characters, starting with a verb: what it estimates or produces and from what input.>
modality: [<modality>, ...]
lane: <R|py>
empirical_hits: <int>
---
## When to Use / Do Not Use
- Use: <input + question that routes here>.
- Use: <second typical case, if any>.
- Do not use: <near-miss question> (use `<other-module>`).
- Do not use: <statistical misuse this module refuses or cannot answer>.

## Canonical Pipeline Position
`<upstream-module>` --(<handoff object or file>)--> **<module>** --(<handoff>)--> `<downstream-module>`
Pipelines: `<pipeline id>`, ...

## Key Parameters & Empirical Defaults
| Flag | Default | Empirical consensus | Guidance |
|---|---|---|---|
| `--<flag>` | <locked default or required> | <top value (papers) or -> | <12 words at most> |

## Minimal Calling Example
```json
{"module": "<module>", "engine": "container", "args": {"<flag>": "<value>"}}
```

## Guardrails & Refusals
- `OS_<CODE>`: <when it fires, in one clause>.
- Trap: <the statistical mistake a caller is most likely to make here>.

## Outputs & Figures
- `<relative path>`: <what it is>.
- Figures: <figure names>.
````

### Field rules

- `description`: quote it with double quotes when it contains `: `. Its first sentence
  is what `omicstat_list_modules` shows; make it self-sufficient.
- `When to Use / Do Not Use`: 3 to 5 bullets; at least one `Do not use` naming the
  correct alternative module.
- `Canonical Pipeline Position`: one line per distinct position (at most 3) plus the
  `Pipelines:` line. Use `(start)` when the module takes user files directly.
- `Key Parameters`: 4 to 10 rows. Required scientific flags first, then flags with
  empirical consensus, then display flags only if they change a reported number.
  `Default` is the literal locked default or `required`; `-` in the consensus column
  when the corpus has nothing. If the consensus differs from the locked default, say
  in Guidance that the user must state the value (do not recommend the majority).
- `Minimal Calling Example`: one JSON object, valid JSON, exactly the argument shape of
  `omicstat_run` (`module`, `args`, optional `engine`, optional `study_contract`). Keys
  of `args` are flags without `--`. Use `from-run` with `"<outdir of the upstream run>"`
  when the module sits mid-chain, else absolute paths under `/workspace/...`. Include
  every required flag and nothing optional.
- `Guardrails & Refusals`: 3 to 6 bullets; codes must occur in `tests/refusals.csv` or
  `scripts/`.
- `Outputs & Figures`: 2 to 5 bullets; real relative paths only.

## Worked example (deseq2-wald, 42 lines)

````markdown
---
name: deseq2-wald
description: Test one prespecified two-level contrast on raw bulk RNA-seq counts with DESeq2 Wald tests and shrunken log2 fold changes.
modality: [bulk_rnaseq, other, microbiome, atac_chip]
lane: R
empirical_hits: 250
---
## When to Use / Do Not Use
- Use: raw integer gene x sample counts and one prespecified target-vs-reference contrast.
- Use: the same design with batch or sex as extra design columns (`--covariates`).
- Do not use: three or more groups tested jointly or a time course (use `deseq2-lrt`).
- Do not use: normalized, TPM or batch-corrected values (use original counts).

## Canonical Pipeline Position
`deseq2-qc` --(count_matrix, sample_table)--> **deseq2-wald** --(feature_table / ranked_list)--> `clusterprofiler-ora` / `fgsea-prerank`
Pipelines: `CP-006-bulk_rnaseq-core`, `CP-016-atac_chip-core`, `CP-041-other-core`, `CP-060-microbiome-core`

## Key Parameters & Empirical Defaults
| Flag | Default | Empirical consensus | Guidance |
|---|---|---|---|
| `--reference` / `--target` | required | - | levels of `--condition`; fix before seeing results |
| `--covariates` | none | - | extra design factors, e.g. batch |
| `--alpha` | 0.05 | padj 0.05 (73) | FDR level of the reported calls |
| `--lfc-threshold` | 0 | abs log2FC 1 (21) | a fold-change criterion is a null hypothesis, not a filter |
| `--shrinkage` | apeglm | apeglm (3) | shrinks reported LFC; P values stay unshrunken |
| `--min-count` | 10 | - | pre-filter; the tested count is the denominator |

## Minimal Calling Example
```json
{"module": "deseq2-wald", "engine": "container", "args": {"from-run": "<outdir of the deseq2-qc run>", "reference": "control", "target": "treated"}}
```

## Guardrails & Refusals
- `OS_INVALID_PARAMETER`: `--target` or `--reference` is not a level of `--condition`.
- `OS_MISSING_PARAMETER`: covariates or more than two levels without a positive `--min-samples`.
- `OS_CONFLICTING_PARAMETERS`: `--counts` and `--from-run` together.
- Trap: filtering results by fold change after testing; use `--lfc-threshold` instead.

## Outputs & Figures
- `tables/feature_table.csv`: one row per tested feature (log2fc, pvalue, padj, filtered_reason).
- `qc/qc_results.csv`: rules DW-01..DW-12, including replicate counts and padj = NA reasons.
- Figures: volcano, MA, selected-feature points.
````

## Acceptance for each rewritten file

```
python3 tools/check_calling_skill_md.py skills/<module>/SKILL.md
python3 tools/check_skill_frontmatter.py
python3 tools/sync_registry.py --check
```

The checker verifies the line limit, front matter fields and their sources,
the six headings in order, forbidden wording, that the JSON example parses with
`module` equal to the directory name, and that every `--flag` named in the file
is declared by an `os_flag(...)` call in the module scripts (the spec that generates
`--help`; module.json `inputs` is not complete enough for this).
