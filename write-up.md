# Write-up: Daily Reflection Tree Design Rationale

## Overview

This project is a deterministic end-of-day reflection tool designed to help employees think more clearly about how they responded to their day.

Instead of using an LLM to generate reflection prompts or advice, the product encodes psychological insight into a structured decision tree. Users answer fixed-option questions, the system routes them through predefined branches, records behavioral signals, and produces a final summary.

The objective was to build a tool that feels reflective and human while remaining predictable, auditable, and consistent.

---

# Why I Chose These Three Axes

The three axes create a natural progression of personal growth.

## 1. Agency (Victim ↔ Victor)

The first axis focuses on whether the user sees themselves as passive or active in relation to events.

This was chosen first because reflection usually fails when people feel powerless. Before someone can improve contribution or perspective, they need to reconnect with their own ability to act.

Inspired by:

- Julian Rotter – Locus of Control
- Carol Dweck – Growth Mindset

---

## 2. Contribution (Entitlement ↔ Contribution)

Once a person recognizes their own choices, the next question becomes:

**What did I give today?**

This axis helps shift attention from fairness, credit, and recognition toward value creation and voluntary contribution.

Inspired by:

- Psychological Entitlement research
- Organizational Citizenship Behavior

---

## 3. Radius (Self ↔ Others)

The final axis widens perspective.

Many stressful workdays become psychologically heavier when interpreted only through personal inconvenience. This section helps the user consider teammates, colleagues, or customers.

Inspired by:

- Maslow’s Self-Transcendence
- Perspective Taking research

---

# Why I Designed Fixed-Option Questions

The assignment specifically required deterministic behavior with no free text.

Fixed options were valuable because they force clarity in design.

Rather than asking vague questions, each option had to represent a believable mindset or behavioral stance.

For example:

- Think what I could control
- Feel blocked by others
- Adapt and try another way
- Wait for someone else to fix it

These options reveal orientation without directly labeling the user.

This creates reflection without shame.

---

# How I Designed the Branching Logic

The branching logic was designed to feel like a conversation, not a survey.

Example:

If the user selects options associated with internal agency, they receive reflections reinforcing ownership and adaptive behavior.

If they select externalized options, the reflection gently redirects attention toward small available choices.

The same pattern is repeated across all three axes:

- recognize current orientation
- validate experience
- widen perspective
- invite growth

This avoids moralizing while still creating movement.

---

# State and Signals

Each answer contributes signals such as:

```text id="kjxx7v"
axis1:internal
axis1:external
axis2:contribution
axis2:entitlement
axis3:self
axis3:others