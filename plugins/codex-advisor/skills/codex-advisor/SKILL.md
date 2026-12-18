---
name: codex-advisor
description: Get a second opinion before making a consequential recommendation, interpreting evidence, choosing between meaningful trade-offs, or pursuing a costly workaround. Use when explicitly requested or under standing authorization, even if the answer seems clear.
---

# Codex Advisor

## When to consult

Under standing authorization, consult once per consequential question as soon as you can state the decision and point to relevant evidence. A confident first answer can still rest on a weak assumption. For example, before recommending a rollout after passing tests, ask what the tests establish about the population that will receive it.

Skip routine facts a direct check can settle and questions already covered by adequate independent review unless the evidence or proposal materially changes. Honor explicit requests. Ask the user for preferences, permission or facts only they can provide.

## Briefing the advisor

Choose the mode that fits the question. Include relevant constraints, sources and one focused question within the existing security, privacy and data-handling boundaries.

- **Proposal critique.** Give the advisor the proposal, supporting evidence and assumptions. Ask which assumptions could change the decision and what evidence supports or challenges them. Keep the proposal if it holds up. Use this for architecture, implementation plans, code reviews and proposed changes.
- **Independent assessment.** Give the advisor the evidence, constraints and question in a fresh context. Withhold your conclusion and any history or commentary that reveals it. Prefer this for ambiguous investigations, competing explanations, experimental interpretation and consequential factual or analytical conclusions.

## Advisor configuration

Prefer `gpt-6.3-astra` when the native tool permits model selection. When the host requires inheritance, omit the model override and use the parent model. Honor explicit user settings. If a required model, effort or context setting is unavailable, report the limitation and get authorization before substituting.

- **Medium** for focused second opinions, bounded trade-offs and sanity checks.
- **High** by default for substantive consultations, complex investigations, architecture and consequential decisions.
- **Extra high (`xhigh`)** for exceptional cases involving unresolved contradictions, serious production risks, complex security concerns or difficult-to-reverse decisions. In the delegation update, briefly identify the unresolved problem, why deeper reasoning could help and which decision depends on it.

## Dispatch

Check the current tool contract. Start one native subagent with the selected effort. Use a fresh context for independent assessment (`fork_turns="none"` where supported). Include enough primary evidence or source pointers to evaluate the question without the parent chat. If an isolated assessment is unavailable, say so.

Keep the assignment read-only and within the original scope. Ask the advisor to check sources, give a judgment, identify what could change it, and avoid nested consultations. Continue independent work while waiting. Review the answer before taking the dependent step.

Check any reported execution settings against the request. Report a mismatch as a dispatch error. When verification matters, distinguish requested settings from confirmed execution. Missing metadata leaves any requirement for runtime proof unresolved.

Verify decisive claims even when both assessments agree. Resolve material disagreements against the evidence. Briefly explain what the review changed or confirmed and what remains uncertain, then finish the original task. The main agent owns the decision and user communication.
