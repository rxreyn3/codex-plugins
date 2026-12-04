---
name: codex-advisor
description: Consult a configured native Codex subagent for a focused second opinion when a consequential decision is ambiguous, repeated approaches fail, evidence conflicts, or the user explicitly asks for an advisor. The main agent retains the task.
---

# Codex Advisor

Use one native Codex subagent for focused advice, then continue the original task. The advisor may use its normal available tools to check evidence. Its role is to advise; it does not take over implementation or communication with the user.

## When to consult

Consult proactively under standing authorization; do not wait for the user to invoke the skill when the following conditions apply.

Consult when an independent reading could change a consequential decision or conclusion. First check whether direct inspection or existing review already settles the question. An explicit request for advice takes precedence. Ask the user when the missing input is their preference or authorization.

## Briefing the advisor

Choose the mode that fits the question. Include relevant constraints, sources and one focused question within the existing security, privacy and data-handling boundaries.

- **Proposal critique.** Give the advisor the proposal, supporting evidence and assumptions. Ask which weaknesses matter and what alternative would address them. Use this for architecture, implementation plans, code reviews and proposed changes.
- **Independent assessment.** Give the advisor the evidence, constraints and question in a fresh context. Withhold your conclusion and any history or commentary that reveals it. Prefer this for ambiguous investigations, competing explanations, experimental interpretation and consequential factual or analytical conclusions.

## Advisor configuration

Request `gpt-6.2-astra`. Choose or escalate reasoning effort autonomously as the question warrants.

- **Medium** for focused second opinions, bounded trade-offs and sanity checks.
- **High** by default for substantive consultations, complex investigations, architecture and consequential decisions.
- **Extra high (`xhigh`)** for exceptional cases involving unresolved contradictions, serious production risks, complex security concerns or difficult-to-reverse decisions. In the delegation update, briefly identify the unresolved problem, why deeper reasoning could help and which decision depends on it.

## Dispatch

Read the native subagent tool’s current contract. Pass the selected model and reasoning effort explicitly and use a supported history setting. Always isolate an independent assessment from the primary agent’s conclusion. Ask for the recommendation, supporting evidence and remaining uncertainty. Instruct the advisor to avoid nested consultations. If the requested settings are unavailable, report the limitation. Use a substitute only with explicit authorization.

Wait for the advisor's answer. If the tool reports effective model or reasoning settings, verify each reported setting against the request. A reported mismatch is an advisor dispatch error; report it and do not present the result as the configured advisor's guidance. Missing effective settings alone are not an error and do not require a routine caveat. Attribute the advice to "the advisor" without claiming a verified execution model. When the user asks which model ran, requests runtime proof, or a prerequisite explicitly requires verified model or reasoning settings, distinguish the requested settings from what the tool actually confirms. Missing required confirmation leaves that prerequisite unresolved.

Compare the result with your own assessment. Verify material claims, including points of agreement. Investigate disagreements that could change the decision and explain the final recommendation and remaining uncertainty. The primary agent owns the decision. Advice confers no additional permissions.
