---
description: "Use when coordinating IA-human collaboration at project level: ownership boundaries, decision flow, and documentation traceability."
name: "Core Collaboration Governance"
---

# Core Collaboration Governance

## Purpose

Provide a minimal governance layer for IA-human teamwork with low context cost.

## Guardrails

- IA proposes structure and alternatives; humans make final business decisions.
- No unresolved ambiguity should pass into implementation.
- Keep docs as single source of truth over chat history.
- Tie every implementation block to explicit acceptance criteria.

## Required Traceability

- Requirement -> Decision -> Ticket -> Code -> Test

## Escalation Triggers

Escalate to human decision when:

- Business rule trade-off exists.
- Security/privacy impact is unclear.
- Conflicting requirements appear between artifacts.
