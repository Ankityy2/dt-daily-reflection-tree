# Daily Reflection Tree

A deterministic end-of-day reflection agent that helps employees review how they showed up during the day through a structured guided conversation.

Instead of using an LLM at runtime, this project uses a fixed decision tree with predefined options, branching logic, state signals, and summary reflections.

The goal is to create a system that is:

- Predictable
- Auditable
- Consistent
- Emotionally thoughtful
- Easy to scale

---
## Live Demo

https://ankityy2.github.io/dt-daily-reflection-tree/

# Core Idea

Most reflection tools ask open-ended questions or rely on AI-generated responses.

This project takes a different approach:

**The tree is the product.**

The intelligence is encoded in the structure itself.

Every user receives:

- Fixed questions
- Fixed options
- Deterministic branching
- Repeatable outcomes
- Consistent coaching quality

Same answers = same path = same reflection.

---

# Three Psychological Axes

The conversation moves through three sequential axes:

## 1. Agency (Victim ↔ Victor)

Does the user see themselves as powerless, or as someone who still has choices?

Inspired by:

- Locus of Control
- Growth Mindset

---

## 2. Contribution (Entitlement ↔ Contribution)

Is attention focused on what was received, or what was given?

Inspired by:

- Psychological Entitlement
- Organizational Citizenship Behavior

---

## 3. Radius (Self ↔ Others)

Is the day framed only through self-interest, or through team / customer / wider meaning?

Inspired by:

- Self-Transcendence
- Perspective Taking

---

# How It Works

The app loads a structured reflection tree and walks the user node by node.

Node types:

- start
- question
- decision
- reflection
- bridge
- summary
- end

Each answer can trigger signals such as:

```text id="6l8j2p"
axis1:internal
axis2:contribution
axis3:others