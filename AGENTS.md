# AGENTS.md

## Scope
This repository is a paper-writing workspace centered on a NeurIPS-format manuscript. The main target is:

- `neurips_2026.tex`: primary paper source
- `references.bib`: bibliography database
- `figures/`: all paper figures and supplementary plotting assets
- `chapter1.tex`, `chapter4.tex`, `chapter4 copy.tex`: source thesis chapters used as content references, not final submission files
- `论文审稿建议_2026-03-22_23-08.md`: review notes to be addressed conservatively

Agents working in this repository should treat `neurips_2026.tex` as the canonical manuscript unless the user explicitly requests edits elsewhere.

## Working Rules

### 1. Manuscript ownership
- Write final paper content into `neurips_2026.tex`.
- Use `chapter1.tex` and `chapter4*.tex` as source material for extraction, translation, and reorganization, but do not assume their structure should be preserved in the NeurIPS draft.
- Remove thesis-style wording such as `this chapter` or `Chapter 4` when writing the paper draft.

### 2. Figures
- Keep all figures under `figures/`.
- When adding new figure files, prefer ASCII filenames for LaTeX compatibility.
- If an existing figure has a non-ASCII filename and the paper uses `pdflatex`, create an ASCII copy rather than relying on the original Chinese filename.
- Do not reference figures from outside `figures/`.

### 3. Citations and bibliography
- Store references in `references.bib`; do not hand-write bibliography entries directly in the paper body.
- If a model name appears in prose, place the citation immediately after the model name when appropriate.
- Add citations conservatively and only when the statement actually needs support.
- Do not invent BibTeX entries.

### 4. Experimental claims
- This manuscript may be incomplete experimentally. Do not fabricate:
  - quantitative results
  - ablation tables
  - implementation hyperparameters that are not available
  - efficiency numbers
  - missing baseline comparisons
- If evidence is incomplete, weaken the claim or label the discussion as qualitative/pending rather than pretending the experiment exists.
- Prefer conservative wording such as `current results indicate` or `qualitative evidence suggests` when the evidence is partial.

### 5. Method writing
- Distinguish clearly between:
  - the actual contribution of this work
  - standard backbone components such as GRU, GCRU, or graph convolution
- For non-novel components, explain them briefly and clearly without overselling them as contributions.
- When describing the aligned historical baseline, match the actual implementation/definition used in the project rather than a more complex hypothetical construction.

### 6. English style
- Use academic English suitable for a machine learning conference paper.
- Prefer concise, neutral, defensible claims over promotional language.
- Keep section roles clear:
  - `Introduction`: motivation, gap, contribution framing
  - `Related Work`: positioning, not repetition of the introduction
  - `Methodology`: mechanism and notation
  - `Experiments`: evidence only
  - `Conclusion`: summary plus limitations/future work if needed

## Build and Verification
- Preferred compile command:
  - `latexmk -pdf -interaction=nonstopmode neurips_2026.tex`
- After substantial edits, recompile and check that:
  - `neurips_2026.pdf` is generated
  - no new LaTeX errors were introduced
  - warnings are understood before claiming success
- Treat missing citations, broken references, and missing figure files as real issues to fix.

## File Hygiene
- Do not delete source thesis files unless explicitly requested.
- Avoid unnecessary edits to generated build artifacts such as:
  - `*.aux`
  - `*.bbl`
  - `*.blg`
  - `*.fls`
  - `*.fdb_latexmk`
  - `*.log`
  - `*.out`
- These files may be regenerated during compilation and should not be manually curated unless debugging a build issue.

## Change Log Requirement
- Record substantive modifications on a per-day basis.
- Store all change logs in the dedicated `修改记录/` folder at the repository root.
- If a daily log already exists for the date, append to that file instead of creating a second file.
- If no daily log exists yet, create one using the date in the filename.
- Recommended filename pattern:
  - `修改记录_YYYY-MM-DD.md`
- Keep the reusable template in:
  - `修改记录/修改记录_模板.md`
- Pure compilation does not count as a modification and should not be logged.
- Compilation should be logged only when it is part of debugging, such as:
  - locating a LaTeX error
  - tracing a missing figure/reference
  - confirming the cause of a build failure

### Required Log Format
- Use the following structure exactly:

```md
# 修改记录 YYYY-MM-DD

## HH:MM Task Title
- Files: `path1`, `path2`
- Reason: one-sentence reason for the change
- Changes:
  - change 1
  - change 2
- Verification:
  - `latexmk -pdf -interaction=nonstopmode neurips_2026.tex` / Not run
- Notes:
  - optional note
```

- `Task Title` should be short and specific.
- `Files` should list only files actually changed; if only debugging was performed, list the inspected file(s).
- `Verification` must state either the exact command used or `Not run`.
- If the step was debugging-only, make that explicit in `Reason` or `Notes`.

## Preferred Agent Behavior
- Read local context before rewriting sections.
- Preserve user-confirmed technical details.
- If a claim depends on unavailable experiments, revise the wording rather than inventing support.
- When making substantial manuscript changes, compile before reporting completion.
