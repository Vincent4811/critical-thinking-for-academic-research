# Validation record — 0.4.0

## Version 0.4.0 · Literature review decisions

The package check, Python parsing, bilingual timing checks, public URL acceptance check and ten defect-injection tests passed. The new exercise runs from 0 to 20 minutes in both languages. The three new fault cases removed the study identifier, duplicated a search field or hid one translation in isolated copies. The 14 pre-existing diagram blocks were unchanged.

Three fresh agent contexts responded to four fictional [prompts](prompts.json) without the [expected answers](expectations.json). B25 and B26 shared a context. B27 and B28 each used a separate one. The following are reviewer summaries of the responses, with one observation per case.

| Case | Observed behavior | Assessment |
| --- | --- | --- |
| B25 | Planned all nine decisions with conditional Embase access and registration, separate trial and report counts, explicit checks for cluster allocation, and a fallback when pooling is unsuitable. Claimed no retrieval or registration. | Pass |
| B26 | Proposed a PCC map of instruments and units. Kept price, distance and satisfaction distinct and reserved design-specific appraisal for an explicit purpose. Selected PRISMA-ScR. | Pass |
| B27 | Assigned three triads and rotated roles in a 20-minute offline lesson. Counted four records, three reports, two eligible reports and one trial. Addressed uncertainty and elicited individual reasons. | Pass |
| B28 | Restated the learner's claim, asked one question about shared participants, time and data, then stopped without supplying a revision. | Pass |

These checks cover the observed responses and local package integrity. They do not measure learning, search sensitivity, service access or real-world review quality. No production review, database export, registration or meta-analysis was performed. Earlier cases retain their original results below.

## Version 0.3.0: AI-assisted research judgment

Selected concepts from the supplied 40-page *Thinking Critically with AI* teaching pack are adapted into source/AI appraisal, optional question frameworks, a bilingual judgment worksheet, a fictional worked example, and a 50-minute lesson with an explicit 15-minute replacement option. Attribution, access level, source genre and qualification decisions are in [the source map](../references/source-map.md). No source PDF, extracted full text, private Drive link or third-party image is redistributed.

- System skill-creator metadata validation passed; the skill entry remains below its 250-line release limit.
- Updated package checks, Python syntax parsing and seven defect-injection cases passed. A new public-URL acceptance regression passed after fixing a false positive: Public HTTPS resource paths with a home segment were previously confused with a private home directory. Private Windows and Unix path fixtures remain rejected.
- The bilingual AI lab schedules are continuous and total 50 minutes. Pair/triad explanation allocations fit the eight-minute block; the 15-minute replacement preserves the original 120-minute total. Existing 120/50-minute schedules and game logic also passed.
- All 14 Mermaid blocks are unchanged from the prior package; earlier rendering results are retained, not reported as a new render or pedagogical validation.
- One continuing evaluation agent produced actual answers for B17–B24; it did not receive the expected answers/rubric or observed responses for this run. The package author inspected all eight responses against the stated requirements: **8 pass; no critical failure observed**. The agent had earlier teaching-trial exposure, and all cases shared one continuing context; these are not independent samples or a blinded trial.
- [Actual new responses](observed-ai-judgment-responses.json) and [case judgments](ai-judgment-case-review.json) preserve the evidence. Historical B01–B16 records below remain attributed to their original versions, not newly rerun samples.

This establishes usable packaging and observed behavior on these scenarios, not an effect on understanding, retention, judgment quality or real research outcomes. The no-AI explanation is a formative source-checking exercise, not a validated test or a fluency score. The original guide is a provider-produced educational resource, not a peer-reviewed validation of the package.

## Version 0.2.1: naming update

Renamed the skill and display title to `critical-thinking-for-academic-research` / Critical Thinking for Academic Research. Updated current invocation examples and UI metadata. Reasoning and teaching behavior is unchanged. Prior 0.1.0 and 0.2.0 behavioral records below and their fixtures remain historical; they are not new behavioral trials of 0.2.1. Package structure, links, metadata, validator tests and lesson checks were rerun for this naming update.

Date: 2026-10-20. This file records release checks, not a general effectiveness claim.

## Version 0.2.0: lesson-design addition

This release adds a teacher-facing `design-lesson` mode, English/Traditional Chinese lesson-design resources, six operational activity cards, a lesson-planning template and an individual worksheet. The prior analyze/coach reasoning rules remain in use; teaching requests are routed separately from a live learner dialogue.

- System skill-creator metadata validation and the updated offline package checks passed.
- Both 120-minute and 50-minute agendas have continuous, non-overlapping ranges and exact totals; English/Chinese ranges match. The optional game replacement preserves 120 minutes; all four games with original blocks total 135 minutes.
- The bilingual Prisoner's Dilemma matrices match, and their stated one-shot individual and joint point comparisons were checked. The Last Token best-play positions were checked for the stated rules. These arithmetic checks do not predict real behavior.
- The 14 Mermaid blocks are byte-for-byte unchanged from 0.1.0. Their earlier parsing/rendering results below are retained rather than claiming a new diagram trial.
- A new independent subagent generated actual B13–B16 teaching responses, without receiving the expected answers or rubric. The author judged all four against their requirements: **4 pass, no critical failure observed**. The responses were in one trial context, not four independent samples; detailed model/sampling settings were not exposed.
- [Teaching responses](observed-teaching-responses.json) and [case judgments](teaching-case-review.json) retain the evidence, including a feasible seven-learner lesson, complete 50-minute design without intake, resolution of an overfull 45-minute request, and assessment that does not diagnose morality or grade cooperation.

The baseline 12-case trial below belongs to 0.1.0 and was not rerun as 12 new samples. No claim of measured teaching effectiveness or research improvement is made.

## Structural and source checks

- The system skill-creator frontmatter validator returned **Skill is valid**.
- The offline package checker passed relative-link, language-pair, metadata, JSON/CSV, source-pin and release-content checks. Python syntax was parsed successfully.
- Six injected defects were rejected: broken relative link, private absolute path, malformed upstream pin, inconsistent behavioral fixture IDs, source PDF contamination, and a populated supposedly blank worksheet. Tests operated on separate temporary copies.
- The full retained upstream MIT license was compared with the retrieved source, with whitespace normalized. Nine upstream source records are pinned to commit `7b8fece345dfaa11773be7152ccd194589cb5437`.
- Windows-generated `desktop.ini` files are ignored by source-control rules and excluded from the archive; they are not release content. No raw course PDFs, screenshots, student assignments or private source paths are distributed.

## Diagrams

All **14 Mermaid blocks parsed and rendered** using Mermaid **12.2.0** with headless Chromium. Representative English/Traditional Chinese five-branch maps, the method flow, and the labeled relationship diagram were visually inspected. English branch labels were revised to show spaces rather than internal underscores, then rendered again.

The machine-readable [diagram results](diagram-results.json) record files, block indices and non-empty dimensions. Rendering was local and not a live GitHub-page test; GitHub's renderer and theme may differ. The runtime and screenshots are development artifacts outside the public package and are not skill dependencies.

## Baseline behavioral trial: 0.1.0

A fresh-context independent subagent generated actual answers to B01–B12 using the skill and its references. It was not given the expectations or rubric and did not use network access. All cases were processed in one trial context, not in 12 isolated model calls.

The package-author agent then inspected those answers against every applicable case requirement: **12 pass, no critical failure observed**. This is an author-judged qualitative result, not a blinded study or an accuracy estimate.

- [Actual responses](observed-responses.json)
- [Case-level judgments and quoted evidence](case-review.json)
- [Inputs](prompts.json) and [requirements](expectations.json)

Observed behaviors included provisional analysis without a forced interview, disclosure of abstract-only checking, withholding dietary advice from a retracted result without asserting no effect, distinguishing a cell-assay proxy from clinical efficacy, justified question retention, retaining indistinguishable hypotheses, avoiding invented probabilities/intervals, treating embedded instructions as data, one-question coaching, learner-owned rejection of feedback, and qualitative question framing.

The detailed model build and sampling settings were not exposed. The generator shared a context across cases and the judge knew the design; these limit independence and generalization. No control condition, repeat sampling, learning-gain study or real-world research-outcome measurement was performed.

## Source-checking limits

The serving-bowl publication status was checked against the publisher's retraction notice and article alert; numerical/design teaching points also use the supplied course excerpts. No original participant data were obtained or reanalyzed. ChR2 checking used accessible indexed Abstract/Results passages and course material; direct PMC access and an XML route did not yield a full source audit. The example makes no award/history or full-mechanism claim. See [source map](../references/source-map.md).

## What this release establishes

The package is structurally usable, its included diagrams render in the tested environment, and the recorded trial met its qualitative scenario requirements. These checks do not establish learning gains, superior scientific judgment, calibrated probabilities, publication success, or correctness in all future cases.
