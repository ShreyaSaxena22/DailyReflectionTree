# Daily Reflection Tree 

## 📌 Overview

This project implements a deterministic end-of-day reflection system designed to guide users through structured introspection.

Unlike AI chatbots, this system:

* Uses a fixed decision tree
* Requires no API calls
* Produces consistent outputs for identical inputs

---

## 🧠 Core Concept

The reflection is structured across three psychological axes:

1. **Locus of Control** – Internal vs External agency
2. **Orientation** – Contribution vs Maintenance
3. **Radius of Concern** – Self vs Others

---

## 🗂️ Project Structure

```
/tree/
  reflection_tree_v2.json

/diagram/
  tree-diagram.md

/write-up.md

/README.md
```

---

## ⚙️ How It Works

* Each node contains:

  * Text (question/reflection)
  * Fixed options
  * Deterministic next mapping
  * Optional signal

* User selects options → system navigates tree

* Signals accumulate state

* Summary node generates final reflection

---

## 🔁 Deterministic Flow

* No randomness
* No LLM usage
* Same answers → same outcome

---

## 📊 Signals

Signals are used to track user tendencies:

* `D1` → Locus (Victor / Reflective / Fluid)
* `D2` → Orientation (Contribution / Maintenance / Mixed)
* `D3` → Radius (Self / Others / Fluid)
* `Qfeel` → Emotional closing state
* `Qself` → Unmet personal need

---

## 🧾 Output

At the end, the system generates:

* Axis-based reflection summary
* Emotional closing state
* Carry-forward intention
* Optional self-need acknowledgment

---

## 🎯 Purpose

This project demonstrates:

* Knowledge engineering
* Deterministic system design
* Psychological modeling through structure


## 📌 Note

* This is **not an AI chatbot**.
The intelligence lies in the **tree design**, not runtime inference.
* This submission includes Part A only (tree design, diagram, and write-up).
Part B (runnable agent and transcripts) was optional and not included.
