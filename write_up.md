## Design Rationale: Deterministic Reflection Tree

### 1. Introduction

This reflection system is designed as a deterministic decision tree that guides employees through structured end-of-day introspection. Unlike AI-driven conversational tools, this system ensures predictability, auditability, and consistency by encoding psychological insights into a fixed branching structure.

The goal is not to evaluate performance, but to enable self-awareness through carefully designed questions and reflections.

---

### 2. Psychological Foundations

The design is based on three core psychological axes:

#### a) Locus of Control (Rotter, 1954)

The first axis explores whether individuals perceive events as internally influenced (agency) or externally driven (circumstance). Questions are designed to gently surface ownership without assigning blame.

#### b) Orientation (Contribution vs Entitlement)

Drawing from Organizational Citizenship Behavior and entitlement theory, this axis examines whether the individual’s energy was directed toward contributing value or maintaining position.

#### c) Radius of Concern (Self vs Others)

Inspired by self-transcendence and perspective-taking theories, this axis evaluates whether attention was inward (self-focused) or outward (team/system awareness).

These axes are intentionally sequenced, as awareness of agency naturally precedes contribution, which then expands into broader awareness of others.

---

### 3. Tree Structure and Flow

The system consists of 47 nodes, exceeding the minimum requirement. It includes:

* Multi-branch entry into Axis 1
* Deep reflection layers within each axis
* Two bridge transitions ensuring narrative continuity
* A final synthesis via a summary node

Each node type serves a specific purpose:

* **Question nodes** capture user input through fixed options
* **Decision nodes** route deterministically based on answers
* **Reflection nodes** provide contextual insight
* **Bridge nodes** transition between axes
* **Summary node** synthesizes the session

The flow is conversational rather than survey-like, with each question referencing the user’s prior context implicitly.

---

### 4. Branching Logic

Branching is based on:

* Immediate answers (via `next` mapping)
* Accumulated signals (Q1–Q8, D1–D3)

For example:

* Axis 1 branching depends on perceived source of events
* Axis 2 branching depends on motivational drivers
* Axis 3 branching depends on attentional awareness

The design avoids binary judgment and instead captures nuanced states such as “partial agency” or “mixed motivation”.

---

### 5. Signals and State Design

Signals act as lightweight state markers:

* Decision signals (D1, D2, D3) determine dominant axis orientation
* Question signals (Q1–Q8) capture behavioral tendencies
* Special signals like `Qself` identify unmet personal needs

This enables:

* Deterministic summary generation
* Personalized reflection without AI inference

---

### 6. Design Choices and Trade-offs

Key trade-offs include:

* **Depth vs simplicity:** Chose deeper branching for realism over minimal tree size
* **Neutral tone vs directness:** Avoided moralizing to maintain psychological safety
* **Determinism vs flexibility:** Accepted rigidity in exchange for reliability

---

### 7. Areas for Improvement

With more time, improvements could include:

* Adaptive depth based on user engagement
* Multiple summary styles
* Longitudinal tracking across days
* Visualization of personal trends over time

---

### 8. Conclusion

This system demonstrates how psychological insight can be encoded into a deterministic structure. The result is a tool that consistently guides users toward reflection without relying on probabilistic AI systems.

It reflects the principles of knowledge engineering: transforming abstract human behavior into structured, navigable logic.
