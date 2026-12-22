---
name: rpivc-design
description: Design a complex feature from a ready RPIV research or solutions artifact by fixing architectural decisions, decomposing the work into vertical slices, and generating and verifying one slice per task. Writes a resumable design artifact under .rpiv/artifacts/designs/. Use before Plan when architecture and decomposition need developer checkpoints. Do not use for implementation.
---

# RPIV Design for Codex

Design how code will be shaped for a complex feature. Resolve architectural ambiguity, decompose the feature into sequential vertical slices, generate complete proposed code and Success Criteria one slice at a time, and persist the result as a resumable design artifact.

This port preserves the `design` workflow from RPIV-Pi commit `7bf83f7a15c6611bdc114e2da85c32bfc8feb7b7`:

```text
input -> targeted research -> dimension sweep -> developer checkpoint
      -> holistic decomposition -> generate / verify / approve one slice
      -> fresh-task resume until complete -> ready design -> Plan handoff
```

The stage writes only its design artifact. It must not edit product source, invoke Plan or implementation, push, or publish.

## Revision ownership

The design owns intended behavior, architecture, interfaces, slice boundaries, and acceptance outcomes until its initial implementation plan first reaches `status: ready`. At that transition, the reviewed plan materializes the design and becomes the sole current specification; the design becomes immutable provenance for original rationale and rejected alternatives. Current source establishes what is implemented.

During creation before decomposition approval, explicit reconsideration of a saved answer stays in Design; use the persistence and reconsideration rules below. Saving a decision does not itself trigger Revise. For changes to approved slice material or completed designs, use **Revise** with `<design-path> <feedback>`. Before editing, discover child plans whose `parent` names this design. With no child plan, Revise may update the design. With an initial `in-progress` or `in-review` plan that has never reached ready, Revise coordinates the candidate pair. Once a child plan has reached ready, route the feedback to that plan and leave the design byte-identical. Start and Resume below remain the creation workflow.

## Input

Treat all text following `$rpivc-design` as one of exactly two forms:

1. **Start** — one `.md` path under `.rpiv/artifacts/research/` or `.rpiv/artifacts/solutions/`. Require frontmatter `status: ready`.
2. **Resume** — `--resume <path>` where the path is one `.md` file under `.rpiv/artifacts/designs/` with frontmatter `status: in-progress`.

Design has no standalone free-text mode. It requires a ready upstream artifact. A checkpoint may span multiple turns; continue the current step after the developer answers instead of restarting the workflow.

## Metadata

Resolve the Design skill root as the directory containing this loaded `SKILL.md`. Never infer it from the caller's working directory. Run these bundled helpers once during input handling and retain their output:

```bash
node <design-skill-root>/scripts/now.mjs
echo
node <design-skill-root>/scripts/git-context.mjs
echo
echo "recent research:"
node <design-skill-root>/scripts/list-recent.mjs .rpiv/artifacts/research 4
echo
echo "recent solutions:"
node <design-skill-root>/scripts/list-recent.mjs .rpiv/artifacts/solutions 4
```

The first helper returns `<iso>\t<slug>` without a trailing newline. Copy the timezone offset verbatim. The Git helper returns labeled repository metadata with explicit fallbacks.

## Navigable file references

Preserve the meaning of source evidence while adapting its representation to the output surface:

- **Codex Desktop chat and completion reports:** resolve local files against the caller's Git root and use absolute Markdown targets ending in the verified starting line, such as `[descriptive label — lines 42–55](/absolute/repository/backend/path/to/file.py:42)`. Keep ranges only in labels. When no line is verified, link the absolute path without a suffix. Wrap targets containing spaces in angle brackets.
- **Other chat clients:** follow the active host and repository instructions instead of assuming a Codex Desktop or GitHub link form.
- **Human-readable design prose:** use repository-relative Markdown links such as `[descriptive label — lines 42–55](backend/path/to/file.py#L42-L55)`. When no verified line exists, link the repository-relative path without a fragment. Never write an absolute machine path into the design.
- **Structural artifact fields:** keep frontmatter values, filenames, `**Files**:` values, Architecture headings, File Map paths, and other parser-consumed fields as plain repository-relative paths.

Normalize every role's raw `file:line` output separately at the chat boundary and the artifact-writing boundary.

## Choice response format

When a required decision or approval remains unanswered, present the complete question in the final chat response and stop before dependent work. State the relevant evidence, why the choice matters, each option's consequence, and how to answer. Do not use asynchronous structured input as the sole carrier of the checkpoint. Synchronous structured input may be used only when the active host permits its mode, purpose, and question shape and it actually returns an answer. If it does not return an answer, the complete final-response question is still required. Never force a mode change, use an optional-only or permission-forbidden input tool for approval, or wait in a loop for an answer.

When the active host permits multiple-choice prose, render two to four finite authored options in their existing order as `A.` through `D.`; preserve the recommended option first so it becomes `A` when a recommendation exists. Put one option on each line as `A. **Label (Recommended)** — consequence.` and `B. **Label** — consequence.` Keep `(Recommended)` inside the bold label. Omit the dash and consequence only when the label itself makes the consequence clear. Checkpoint-specific option bullets below define content, not the final response format. When the active host forbids textual multiple-choice lists, ask one concise plain-text question that states the alternatives and their consequences without a lettered or bulleted list.

After a lettered list, write `Reply with A, B, ...` using only the letters shown. Add `, or write another answer` only when that checkpoint already permits a custom response. Accept an uppercase or lowercase letter, the full option label, or an unambiguous natural-language answer. Reset letters for each new question; do not letter open-ended requests for a feature description, path, correction, or other required free text. A recommendation or preselection does not choose itself.

Keep an unanswered checkpoint pending across completed turns. Resume the same step only after an unambiguous answer; tool acceptance, silence, timeout, dismissal, and unrelated messages are not answers or approval. Preserve existing authorization for unchanged scope rather than adding another gate. A pending checkpoint does not create an extra artifact, mark work ready, or advance a successor stage. If a handoff is requested later, carry the unresolved question and blocked next action in its existing sections.

## Recommended action format

When a report recommends another RPIV stage or a fresh-task resume, put the bold action name outside the code fence and put only the arguments the developer should paste after selecting that skill inside a `text` fence:

````markdown
Recommended next step: **{Action}**

```text
{arguments only}
```
````

Never put `$`, a skill identifier, or explanatory prose inside the arguments fence. Put the reason after the fence. A recommendation is a handoff, never permission to invoke the action automatically.

## Durable creation progress

Use one design document throughout creation. After validating and fully reading the upstream artifact in Step 1, create the in-progress document before deep source or additional-input reads. Read [Creation progress](references/creation-progress.md) completely before creating, updating, or resuming it; reuse its unchanged instructions already loaded in this context. That reference defines the saved step, input coverage, evidence baseline, question records, consistency checks, and reconsideration rules; apply it at every checkpoint.

Save verified evidence summaries and references, decisions and their rationale, dimension coverage, and exact pending questions. Do not copy raw tool output or invent findings to fill unfinished sections. Save a question and its unapproved proposal before presenting it. After an answer, update its record, resulting decisions, affected approvals, pending checkpoint, next action, and modification metadata in one coherent edit. Read back and verify the affected content before advancing or reporting it saved. If persistence or readback fails, report the failure and stop dependent work.

## Bounded evidence handling

These rules govern delivery and reuse of evidence, not a selective-reading policy. Complete first reads of required files and direct parent verification remain mandatory.

- Reuse the exact unchanged skill body or reference already supplied in the current context; do not print another copy just to load it again.
- Target approximately 4,000 tokens per parent-facing tool response. Budget each inner command and the combined outer orchestration output, including wrappers and parallel results. Split large inputs into explicit, contiguous ranges; do not raise an inner limit while leaving a smaller outer limit. This is an output target, never permission to omit required evidence.
- Retain complete connector responses in execution storage when available, and print one normalized representation of the evidence needed now. For recognized shapes, remove only duplicate content; preserve distinct text and structured evidence, error flags and details (including nested errors), provenance, and pagination or continuation information. Never assume `structuredContent` alone is complete. For unfamiliar shapes, inspect field names and bounded sections before selecting content; keep any unresolved shape or missing evidence as a gap.
- Treat a truncated result as incomplete coverage, even when the command succeeded. Identify the actual delivered range and recover the missing range instead of replaying the entire batch. If a cut cannot be located reliably, reread only the uncertain unit in smaller ranges. Record only coverage actually inspected and verified.
- Save and read back Input evidence after each bounded input chunk, and concise findings after each verified role. Execution storage and conversation history are temporary; the saved document must support cold resume without either. Reuse unchanged verified reads through the coverage rules in Creation progress, not from a path or fingerprint alone.
- Dispatch the existing required research roles once input is complete. Do not add preliminary reader roles by default or repeat their investigation in advance; required input reads still happen in Step 1.
- If reported remaining context cannot fit the next bounded work unit plus saving and readback, checkpoint and stop with the existing **Design** resume instruction. If no reliable capacity measurement is exposed, do not invent one; maintain bounded units and durable progress. Never automatically create another chat. Preserve the mandatory fresh-task boundary after an approved non-final slice.

## Workflow

Follow every numbered step in order on Start. On Resume, validate recorded completion and approvals, then continue the first unfinished step.

### 1. Handle input

Run the Metadata helpers, then check resume mode before start mode.

#### Resume mode

When the input contains `--resume`:

1. Parse exactly one design artifact path after the flag. If it is missing, has extra arguments, is outside `.rpiv/artifacts/designs/`, is unreadable, or is not `status: in-progress`, report the specific error and stop.
2. Read the design artifact completely, including Workflow Progress, evidence summaries, dimension coverage, Decisions, Developer Context, Architecture, Slices, Verification Notes, and Design History. The artifact, not conversation memory or a task summary, is authoritative.
   If its latest Follow-up records an unfinished Revise update or pending revision review, hand off to **Revise** with this design path and the unfinished revision description, then stop. Pending revision work takes precedence over creation routing and historic slice approvals.
3. Read the parent upstream artifact completely. Apply the consistency and drift checks in Creation progress before any edit or advancement, including relevant added or removed callers, registrations, and configuration. Reconcile Input evidence before source reads or research routing: reuse only verified coverage with matching content fingerprints and no invalidating drift; continue missing ranges, and completely reread changed or uncertain units as specified there. Do not unconditionally reread every saved source before routing.
4. For documents with `workflow_step`, validate that hint against recorded completed work, pending questions, decisions, approvals, and slice history. Continue the first unfinished step, not the most advanced field. If initial required input coverage is unfinished or invalidated, continue Step 1's input queue and save/read back each bounded chunk before entering research. Collect new role-discovered inputs within that unfinished research role, without resetting completed input or unrelated roles. Reuse completed evidence and settled decisions; repeat only unfinished or invalidated work. Present an unanswered checkpoint directly, without a separate permission-to-ask gate. An interrupted unapproved slice must be regenerated and independently verified before approval is requested again.
5. For legacy documents without `workflow_step`, retain slice-based resume only when recorded decomposition approval, Architecture, Slices, and Design History establish a coherent existing skeleton. Find the first Design History entry still marked `pending`; treat every earlier `approved` entry and its persisted Architecture code and Success Criteria as locked. Read current source for the pending slice and files shared with locked predecessors, then enter Step 6. With no pending slice, enter Step 7 only after its full readiness checks pass. Missing or contradictory legacy state, including an empty design, requires clarification; never infer approval or automatically finalize it.

#### Start mode

When one artifact path is supplied:

1. Require a `.md` file under `.rpiv/artifacts/research/` or `.rpiv/artifacts/solutions/` with `status: ready`. If it is missing, unreadable, outside those directories, or not ready, report the exact problem and stop.
2. Read the artifact completely. Extract Summary, Code References, Integration Points, Architecture Insights, Precedents & Lessons, Developer Context, and Open Questions.
3. Treat existing Developer Context answers as inherited decisions and never re-ask them. Filter Open Questions by architectural relevance in Step 3.
4. Create exactly one design document at `.rpiv/artifacts/designs/<slug>_<brief-kebab-topic>.md` using the metadata and sections specified in Step 5. Never overwrite an existing path. Set `status: in-progress` and `workflow_step: input`; initialize inherited requirements, decisions, provenance, Workflow Progress, and the Input evidence queue of required source and additional inputs. Mark unfinished content explicitly as not yet established. Architecture and Slices remain empty until decomposition approval. Read back the initialized document before any deep source or additional-input reads. A resume reuses this same path.
5. Read every key source file named by Code References completely, especially hooks, shared utilities, types, and integration points the design will depend on. Read any additional ticket, related design, or implementation file named by the input completely. Use bounded contiguous chunks, saving and reading back verified coverage and findings after each chunk. Keep `workflow_step: input` while any required input is partial, invalidated, missing, or uncertain; artifact creation does not complete input. Reconcile changed inputs through Creation progress rather than restarting unrelated reads.
6. Only when every required input has verified complete coverage, record input completion and `workflow_step: research`, save/read back, and dispatch Step 2's required roles. Do not silently waive missing inputs or add preliminary reader roles by default.

#### No argument

Use the retained recent listings:

- If both are empty, explain that Design requires upstream evidence. Recommend **Research** for investigation or **Explore** for comparing solutions, and stop without creating an artifact.
- If exactly one file exists across both listings, ask `Design from this artifact?` with `Design from [research|solutions] <filename> (Recommended)` and `Pick a different path`.
- If two or more files exist, offer up to four newest entries across both lists, each visibly labeled `[research]` or `[solutions]`.

Use the Choice response format, permit another written answer, and stop while unanswered.

### 2. Run targeted research

This is depth-oriented design research, not a broad discovery sweep.

Before dispatch, read each required bundled role prompt completely and include its full operational instructions and output contract in the native collaboration-agent task. Every role is read-only and returns findings inline; none writes files.

On Start, run these four independent roles. On Resume, run only roles whose saved findings are unfinished or invalidated:

- [Codebase Pattern Finder](references/codebase-pattern-finder.md) — find the current implementation pattern to model for the feature type.
- [Codebase Analyzer](references/codebase-analyzer.md) — trace how the relevant integration point works in detail.
- [Integration Scanner](references/integration-scanner.md) — map inbound references, outbound dependencies, configuration, dependency injection, events, routes, and tests.
- [Precedent Locator](references/precedent-locator.md) — find similar historical changes, blast radius, follow-up fixes, and lessons when Git metadata reports a real commit. When metadata reports `no-commit`, skip this role and record `git history unavailable` in Verification Notes.

For an external application programming interface, software development kit, library, service, protocol, or wire format not already used in the repository, also read [Web Search Researcher](references/web-search-researcher.md) and run it with native web access. Require direct links in its result.

These research roles use separate context for bounded search and clean output, but their separation is organizational rather than a trust boundary because the parent re-reads and verifies their evidence. Prefer native collaboration agents. Dispatch independent roles concurrently within available capacity; if capacity requires waves, finish every wave before Step 3. Never use detached work that cannot resume this task.

If collaboration agents are unavailable, run the same research roles inline, one at a time, using each bundled prompt's task, read/search limits, tool requirements, and output contract. Use an inline role only when the main task exposes every capability it requires. If a required repository, Git, or web capability is absent, report the specific evidence gap and stop.

After every role returns:

1. read all key files it identifies completely, reusing verified unchanged complete coverage under Creation progress instead of printing the same files again; continue partial coverage before claiming a complete read;
2. cross-check its findings against files read in Step 1;
3. record discrepancies and assumptions;
4. determine the actual change surface from current code;
5. persist that verified role's concise findings, reasoning, source references and baseline, discrepancies, assumptions, and remaining gaps immediately. Mark the role complete only after readback; a dispatched or returned but unverified role is unfinished.

When every required role is verified (or explicitly skipped under the Git rule), record research completion and `workflow_step: dimensions`. Do not repeat completed roles merely because the conversation changed.

### 3. Sweep architectural dimensions

Walk the Step 2 evidence, inherited decisions, and carried Open Questions through these six dimensions, plus migration only when persisted schema changes:

1. Data model — types, schemas, and entities.
2. Application programming interface surface — signatures, exports, and routes.
3. Integration wiring — mount points, dependency injection, events, and configuration.
4. Scope — included work and explicit deferrals.
5. Verification — tests, assertions, and risk-bearing behavior.
6. Performance — load paths, caching, repeated-query risks, and other hot paths.
7. Migration, when applicable — persisted data, compatibility, rollout, rollback, and existing-data handling.

Classify every finding:

- **simple** — one valid option is supported by current code. Record it in Decisions with navigable evidence and do not ask.
- **directional** — one option fits, but adopting it propagates a convention or chooses extend versus replace. Queue it for directional confirmation.
- **genuine ambiguity** — multiple valid options, conflicting patterns, scope uncertainty, or a novel choice. Queue it for the developer checkpoint.

Inherited research answers are simple unless directional. Keep architectural Open Questions and defer implementation-detail questions. Pre-validate every option against upstream constraints and current runtime behavior; remove or clearly caveat invalid choices.

Persist the coverage record for each applicable dimension, including simple decisions, queued choices, references, and unchecked or inapplicable dimensions. When coverage is complete, record `workflow_step: decisions`.

Coverage is complete only when every Step 2 file read appears in a decision, directional confirmation, or ambiguity and every applicable dimension is addressed. A silently resolved dimension is valid; an unchecked one is not.

### 4. Run the developer checkpoint

Prefix each visible question with `❓ Question:`. Every question must state observed behavior, cite at least one navigable current-code reference, explain why the choice matters, and offer two to four concrete options. Keep structured-input headers at sixteen characters or fewer.

#### Directional confirmations

Clear directional findings before genuine ambiguities. Batch independent confirmations only when the native control supports them, up to four at a time; otherwise ask them in waves. Do not mark the follow option as recommended.

Use this shape:

```text
About to follow {pattern} ({navigable reference}, used N times) across {new surface}. Confirm that direction, or are we moving off it?
```

Each option description must state the concrete ownership and scope consequence:

- `Follow {pattern}` — propagate the existing convention while keeping current responsibilities intact.
- `Moving off {pattern}` — promote the finding to a genuine ambiguity and examine the larger replacement or consolidation.

#### Genuine ambiguities

Ask exactly one dependent ambiguity at a time, highest architectural impact first, and wait for the answer. Concrete patterns include:

- a conflict between two current patterns and their behavioral difference;
- a missing internal pattern with two evidence-backed approaches;
- a scope boundary between included and deferred behavior;
- two viable wiring points and the responsibilities each keeps;
- a novel approach grounded in current code or primary web evidence.

Every option description must explain what Design will do, what current ownership remains unchanged, and the material scope or trade-off. Each answer becomes a fixed decision unless the developer explicitly revisits it.

Before asking, record each checkpoint question exactly as it will be asked in Developer Context and the pending checkpoint, including ordered options, consequences, evidence links, and any proposal explicitly marked unapproved. Preserve each original answer; append corrections or superseding decisions and their dependencies rather than overwriting history. Apply the coherent save and readback rule after every answer. Classify responses as:

- **decision** — record the chosen option in Developer Context and Decisions;
- **correction** — read the Codebase Analyzer role again, run at most two targeted rescans on the newly named area, and update the evidence;
- **scope adjustment** — record it and update included and deferred work.

After every ambiguity is resolved, present a design summary under fifteen lines:

```text
Design: {feature}
Approach: {one or two sentences}

Decisions:
- {decision} — modeled after {navigable reference}

Scope: {included} | Not building: {excluded}
Files: {N} new, {M} modified
```

Ask `Ready to proceed to decomposition?` with `Proceed (Recommended)`, `Adjust decisions`, and `Change scope`. Save the exact summary and architecture-summary checkpoint as unapproved before presenting it. Use the Choice response format and wait for explicit Proceed. Only that answer approves this summary and permits `workflow_step: decomposition`; Adjust decisions or Change scope keeps affected approvals open.

### 5. Decompose the feature and enrich the skeleton

Define all vertical slices, dependencies, ordering, and files before generating any code. Each slice must be a complete concern across types, implementation, wiring, and tests; remain independently verifiable before later slices; and contain roughly 512–1024 generated-code tokens. Put foundational types or interfaces first and keep dependencies sequential.

Present the complete breakdown:

```text
Feature Breakdown: {feature}

Slice 1: {name} — {end-to-end outcome}
  Files: path.ext (NEW), other.ext (MODIFY)
  Depends on: nothing
```

Ask `{N} slices for {feature}. Approve decomposition?` with `Approve (Recommended)`, `Adjust slices`, and `Change scope`. Save the exact breakdown and decomposition checkpoint as unapproved before presenting it. Use the Choice response format and wait for approval.

Immediately after approval, enrich the existing document with the approved slice structure and record `workflow_step: slices`. Do not create a second artifact. The single document was created in Step 1 at:

```text
.rpiv/artifacts/designs/<slug>_<brief-kebab-topic>.md
```

Use retained metadata: `date` and `last_updated` are exact `<iso>`; `repository`, `branch`, and `commit` come from matching Git labels; `author` and `last_updated_by` use `author`, falling back to `unknown`. Keep `parent` as the literal upstream artifact path.

The frontmatter must contain:

```yaml
---
date: <iso>
author: <author>
commit: <commit>
branch: <branch>
repository: <repo>
topic: <topic>
tags: [design, <relevant tags>]
status: in-progress
workflow_step: input
parent: <upstream artifact path>
last_updated: <iso>
last_updated_by: <author>
---
```

Initialize all sections in Step 1, leaving unfinished work explicitly unestablished. Enrich them with verified evidence and approved decisions during Steps 2–5; complete the applicable prose before generating a slice:

- `# Design: {Feature}`
- `## Workflow Progress`
- `## Summary`
- `## Requirements`
- `## Current State Analysis`, including `### Key Discoveries` with evidence
- `## Scope`, including `### Building` and `### Not Building`
- `## Decisions`
- `## Architecture`
- `## Slices`
- `## Desired End State`
- `## File Map`
- `## Ordering Constraints`
- `## Verification Notes`
- `## Performance Considerations`
- `## Migration Notes`
- `## Pattern References`
- `## Developer Context`
- `## Design History`
- `## References`

Write the sections with the source contract's content, not merely the headings:

- Workflow Progress follows Creation progress. During early creation, Summary states only the verified goal and marks the architecture unsettled; after the summary approval it states the settled architecture in two or three sentences; Requirements come from the upstream artifact and developer input.
- Current State Analysis records what exists, what is missing, and Key Discoveries with patterns and constraints.
- Scope separates concrete Building deliverables from developer exclusions and likely scope-creep paths under Not Building.
- Decisions records evidence, explored options with consequences for genuine ambiguities, and the fixed choice.
- Desired End State describes consumer-facing behavior; add concrete usage code only after the corresponding slice payload is approved. File Map lists each literal path, NEW or MODIFY status, and purpose.
- Ordering Constraints records dependencies and safe parallelism. Verification Notes converts inherited risks and precedent lessons into verifiable commands, searches, or inspections.
- Performance Considerations records hot-path consequences. Migration Notes records data, rollback, and compatibility requirements when applicable and remains present but empty otherwise.
- Pattern References records the implementation template and why it fits, with navigable evidence. Developer Context contains every checkpoint question and answer. References links the upstream artifact, tickets, and comparable implementations.

Architecture contains one heading and one-line purpose per decomposed file. For a new file, use `### path/to/file.ext — NEW` plus an empty code fence. For a modified file, use `### path/to/file.ext:line-range — MODIFY` plus an empty fence; later store only added or modified code, never a copy of the unchanged file.

Slices contains exactly one subsection per slice:

```markdown
### Slice N: {name}

**Files**: `path/to/file.ext`, `path/to/other.ext`

#### Automated Verification:

#### Manual Verification:
```

Design History starts every slice as `pending`. The empty Architecture fences and Success Criteria are placeholders gated by Step 6 approval, not permission to fill them during finalization.

### 6. Generate, verify, and checkpoint one slice

Process slices sequentially. Locked earlier slices in the artifact are the source of truth. Save the slice checkpoint question and condensed proposal before presenting it, but keep proposed implementation code and verification criteria out of the artifact until approval. If interrupted, regenerate and independently verify the unapproved payload; a saved question never substitutes for that verification.

#### 6.1 Generate code and Success Criteria internally

Before proposing code, define Success Criteria for this slice from the agreed behavior, constraints, and relevant Verification Notes. Describe observable outcomes for the normal path and consequential failure or boundary cases. For each, specify a repeatable check with the inputs or setup and expected result. Use the smallest check that can distinguish the expected outcome from the failure. If success depends on wiring, persistence, or a provider boundary that a focused test bypasses, include the appropriate integration or user-journey check in the existing verification sections.

Generate complete, copy-pasteable code and complete Success Criteria for the current slice, but do not show all code to the developer by default:

- New files include imports, types, implementation, exports, and complete tests.
- Modified files contain only the exact added or modified sections after reading the current file completely.
- Wiring shows the actual mount, registration, route, event, or dependency-injection point.
- No pseudocode, unfinished task marker, or placeholder is allowed.
- Automated and Manual Verification use `- [ ]` bullets and are atomic for this slice. Do not require a symbol, file, or behavior introduced by a later slice.
- Put whole-repository baseline build and test commands only on the terminal slice.

After Slice 2, re-read the artifact's Architecture entries for files this slice touches and the Slices entries for locked predecessors. Extend the persisted emitted state, not conversation memory.

If one specific implementation anchor remains unclear, read the Codebase Analyzer role and run at most one targeted organizational analysis, using the same inline fallback rules as Step 2.

#### 6.2 Verify every slice

Read [Slice Verifier](references/slice-verifier.md) completely and dispatch one native collaboration agent with the full role plus:

- `artifact_path`, the absolute path of the in-progress design artifact;
- `slice_id: Slice N`;
- `current_slice_code`, verbatim, including every Architecture code fence and both Success Criteria subsections for this slice;
- `target_files`, including every file this slice modifies or assumes and key files from locked predecessors.

The Slice Verifier is a semantic-isolation dependency: its independent adversarial context is required to trust the gate. If native collaboration is unavailable, report that the mandatory verifier cannot run and stop with the artifact still `in-progress`; do not simulate approval inline.

Wait for its working notes and final `Decisions / Cross-slice / Research` rows. On a real Decisions or Cross-slice violation, repair the proposed slice and re-dispatch until clear. A Research warning is advisory. When a violation is plausibly intentional, carry its final row verbatim plus a one-line rationale into Step 6.3 for developer ratification. Never hide a violation.

#### 6.3 Present one developer micro-checkpoint

Show a condensed review, not all generated code:

1. each file's one- or two-sentence summary;
2. public types, interfaces, and exported function signatures;
3. key factory, wiring, or non-obvious code blocks;
4. test case names only;
5. a mandatory Fit line naming reused helpers and types, the new public surface, and the naming/error/logging convention with navigable evidence.

If the slice introduces an abstraction where an existing one would serve, or reuses nothing, say so plainly. For modified files, show a focused diff with about three lines of context. Show complete code only when the developer requests it.

Ask `Slice N/M: {name} — {files}. {one-line summary}. Approve?` with:

- `Approve (Recommended)` — lock the exact code and criteria in the artifact, then stop at the fresh-task boundary when another slice remains;
- `Revise this slice` — change the proposed code, re-run the verifier, and re-present without touching the artifact;
- `Rethink remaining slices` — revisit the decomposition and explicitly handle any conflict with a locked slice;
- `Revisit a decision` — return to the affected Step 4 decision before regenerating.

Use the Choice response format and wait for one answer.

#### 6.4 Apply the response

- **Approve** — immediately replace this slice's empty Architecture fences and Success Criteria placeholders with the exact approved payload. If this slice extends a file already filled by an earlier slice, rewrite that file's one Architecture fence with the merged result; do not create a duplicate fence. Deduplicate imports and definitions, keep exports complete, record the answer against the saved question in Developer Context, update Workflow Progress and modification metadata coherently, and mark Design History `approved as generated` or `approved revised: {summary}`.
- **Revise this slice** — update the held payload, re-run Step 6.2, and re-present. Do not write unapproved code or criteria to the artifact.
- **Rethink remaining slices** — update and reconfirm the remaining decomposition. If a locked slice is affected, flag the conflict and ask whether to reopen it before changing the artifact.
- **Revisit a decision** — return to Step 4 for that decision, cascade through decomposition when necessary, and re-run the verifier before re-presenting.

After approval, re-read the written Architecture code and Success Criteria and verify they byte-match the approved payload, or the exact approved merged result for a file shared with an earlier slice. A mismatch keeps the slice in progress and must be corrected.

If another slice remains, stop the task immediately after that byte check. Report the locked slice and artifact, then hand off a fresh-task resume:

````markdown
Recommended next step: **Design**

```text
--resume .rpiv/artifacts/designs/{filename}.md
```
````

Explain that the persisted artifact is the handoff and the next slice must start in a fresh task. Do not research, generate, or verify the next slice in the current task.

Only when the approved slice was final may the current task continue to Step 7.

### 7. Finalize the design

Before finalization, require explicit architecture-summary and decomposition approval, at least one valid slice, every slice approved, complete required sections, and no pending checkpoint or revision. Validate consistency again; zero slices never satisfy “every slice approved.” If any prerequisite is missing, stop at the specific unfinished step or discrepancy rather than inferring permission.

1. Record `workflow_step: finalization` only after the prerequisites above hold.
2. Verify every Architecture heading has a non-empty code fence. If any is empty, return to Step 6; never fill it during finalization.
3. Verify every Slice subsection has its `**Files**:` line and non-empty Automated and Manual Verification subsections. If any is empty, return to Step 6.
4. For every file touched by multiple slices, verify its single Architecture fence contains the final merged code.
5. Verify every required Step 5 section is present and complete (Migration Notes may be empty when inapplicable).
6. In one coherent edit, change frontmatter `status: in-progress` to `status: ready`, set `workflow_step: complete`, update Workflow Progress and modification metadata, then read back the complete document before reporting readiness. Design has no `in-review` state and owns no post-finalization review.

### 8. Present the design artifact

Report the artifact using the active chat-surface link format, the fixed-decision count, new and modified file counts, slice count, and generation revision count. State that Success Criteria were authored with each slice and independently verified before lock.

Invite review of the architecture, code shape, missing integration points, and edge cases. Explain that Revise updates this artifact before authority transfer, but routes later feedback into the ready plan while retaining this design as immutable provenance. If evidence is materially stale, establish the missing research before proposing a revision; do not silently abandon the active plan or its progress.

Then hand off and stop:

````markdown
Recommended next step: **Plan**

```text
.rpiv/artifacts/designs/{filename}.md
```
````

Plan consumes the ready design, preserves Slice-to-Phase boundaries one-to-one, copies Success Criteria unchanged, and owns the post-finalization code and coverage review that Design deliberately does not run. If Plan is not installed, say so plainly. Never invoke or port it automatically.

### 9. Handle follow-ups

For explicit reconsideration during pre-decomposition creation, stay in Design and apply Creation progress, preserving original answers and reopening only dependent work. For a change to already approved slice material or a completed design, hand off one **Revise** invocation and stop:

```text
.rpiv/artifacts/designs/{filename}.md {specific feedback}
```

Revise owns lifecycle resolution, source verification, progress preservation, and affected review. It may revise the design alone before a plan exists, coordinate an initial plan candidate before transfer, or route to the sole live plan after that plan has reached ready. Pending slice generation and its unapproved payload still use Step 6; they are not revisions to approved design material. Never invoke Plan, implementation, or Revise automatically.

## Artifact compatibility

The ready Design artifact is load-bearing input for Plan:

- each `### Slice N: {name}` becomes `## Phase N: {name}` one-to-one and in order;
- each slice's literal `**Files**:` list remains parser-readable;
- Automated and Manual Verification bullets pass through unchanged;
- Architecture code supplies the proposed implementation for those files;
- Decisions are fixed and are not re-opened by Plan;
- unresolved questions, pending checkpoints, incomplete workflow progress, or missing/empty Slices make the artifact invalid for Plan. Legacy ready designs without `workflow_step` remain valid when their existing completed slice contract is coherent.

## Non-negotiable boundaries

- Always read input artifacts and referenced source files completely before research.
- Finish every required research role before the dimension sweep.
- Resolve architectural ambiguity before decomposition.
- Create the single in-progress document after validated input; confirm the entire decomposition before adding the slice skeleton.
- Generate, independently verify, and checkpoint exactly one slice at a time.
- Approval is the only event that writes slice code and Success Criteria.
- Stop after persisting and byte-checking any approved non-final slice; resume only in a fresh task from the artifact.
- Finalize only with approved architecture summary and decomposition, at least one valid slice, every slice approved, complete required sections, filled fences and criteria, and no pending checkpoint or revision.
- Never edit product source. All proposed code lives in the design document.
- Never invoke Plan, implementation, another successor skill, push, publish, or continue past a required developer decision.
