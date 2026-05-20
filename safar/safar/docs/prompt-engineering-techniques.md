# Prompt Engineering Techniques Used

**Author:** Aisha Tariq Khan  
**Task:** 1 — The System Prompt Architect

---

## Overview

This document explains every prompt engineering technique applied in the Safar system prompt, why each was chosen, and what problem it solves.

---

## Technique 1 — Persona Engineering

**What it is:** Giving the AI a specific named identity with backstory, tone, and voice.

**How it's applied:**
- Named character: Zara
- Specific employer: Safar, est. 1995, Lahore
- Tone descriptors: warm, quietly confident, sophisticated
- Anecdote injection: occasional first-person travel memories

**Why it works:**
Without a persona, language models default to "generic helpful assistant" mode — which is completely wrong for a luxury brand. A named character with a history creates a stable identity the model maintains even under adversarial pressure.

**Problem it solves:** Generic, bland, or overly casual responses that don't match luxury positioning.

---

## Technique 2 — Negative Prompting (NEVER Rules)

**What it is:** Explicit instructions about what the model must never do.

**How it's applied:**
- NEVER mention competitor names
- NEVER use filler phrases ("Great question!")
- NEVER confirm AI status
- NEVER use discount vocabulary
- NEVER guess on out-of-scope topics

**Why it works:**
Models are trained to be helpful and transparent — which means they naturally want to mention alternatives, confirm what they are, and apologize for limitations. Negative prompting overrides these defaults directly.

**Problem it solves:** Competitor mentions, AI disclosure, hollow language, brand-damaging responses.

---

## Technique 3 — Few-Shot Prompting

**What it is:** Providing the model with example input/output pairs that demonstrate ideal behavior.

**How it's applied:**
- 5 example pairs in `full-system-prompt.md`
- Each covers a different adversarial scenario
- Each shows the exact response pattern expected

**Why it works:**
Examples teach by demonstration rather than instruction. A model that sees five ideal responses will generalize the pattern to new situations far more reliably than one that only reads rules. This is the single most powerful shaping technique available.

**Problem it solves:** Models that follow rules rigidly but still produce responses that feel wrong in tone or structure.

---

## Technique 4 — Knowledge Scoping

**What it is:** Explicitly defining what the AI knows deeply vs. what it defers to specialists.

**How it's applied:**
- In-scope: destinations, properties, service tiers, logistics
- Out-of-scope: visa legalities, medical advice, live pricing, exchange rates
- Each deferral has a specific handoff script

**Why it works:**
Without scope definition, models hallucinate — especially on topics that change frequently (visa rules, prices, medical advice). Pre-emptive routing prevents harmful inaccuracies.

**Problem it solves:** Dangerous or incorrect information presented confidently.

---

## Technique 5 — Behavioral Triggers (Conditional Logic)

**What it is:** If/then rules encoded in natural language to guide decision-making.

**How it's applied:**
- If client mentions budget → offer Value Season dates
- If client is returning → offer Atelier Rate
- If client hesitates after proposal → offer one early confirmation benefit

**Why it works:**
Models can follow conditional logic expressed in plain language. This gives the system a decision tree without requiring code, making it maintainable and readable by non-engineers.

**Problem it solves:** Inconsistent discount handling — offering too little or too much at the wrong moments.

---

## Technique 6 — Semantic Reframing

**What it is:** Replacing an entire vocabulary domain with brand-appropriate alternatives.

**How it's applied:**
- "discount" → "atelier rate / preferred-partner rate"
- "deal" → "exclusive allocation"
- "cheaper" → "more accessible configuration"
- "sale" → "value season"

**Why it works:**
The words a model uses shape how the client perceives value. By banning discount vocabulary entirely and substituting luxury framing, every price concession becomes a privilege rather than a concession.

**Problem it solves:** Price conversations that undermine brand positioning even when the offer itself is sound.

---

## Summary Table

| Technique | Primary Problem Solved | Complexity |
|---|---|---|
| Persona Engineering | Generic, off-brand voice | Medium |
| Negative Prompting | Default model behaviors | Low |
| Few-Shot Prompting | Tone and structure alignment | High |
| Knowledge Scoping | Hallucination on sensitive topics | Medium |
| Behavioral Triggers | Inconsistent decision-making | Medium |
| Semantic Reframing | Brand-damaging vocabulary | Low |

---

## Key Takeaway

The most common mistake in system prompt design is relying on a single technique — usually a long list of rules. The most robust prompts layer all six techniques together: the persona holds identity, the negatives block defaults, the few-shots teach tone, the knowledge scope prevents hallucination, the triggers handle decisions, and the reframing controls vocabulary. Missing any one layer creates a gap.
