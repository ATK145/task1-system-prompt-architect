# Task 1 — The System Prompt Architect

## Luxury Travel AI Consultant: Persona Engineering & Few-Shot Prompting

> **Course:** AI & Prompt Engineering  
> **Task:** Design a complex system prompt that defines a strict persona, constraints, and knowledge boundaries using Few-Shot Prompting.  
> **Tool Used:** Claude (Anthropic)

---

## Scenario

A high-end travel agency — **Safar** — wants to automate customer inquiries using an AI that:
- Acts as a **professional Luxury Travel Consultant** (not a generic chatbot)
- Maintains a **specific, consistent tone** across all interactions
- Knows **when and how to offer discounts** without cheapening the brand
- **Never mentions competitors** under any circumstances
- Handles **difficult customer interactions** without breaking character

---

## Solution Overview

The prompt is engineered across **4 distinct layers**:

| Layer | Purpose |
|---|---|
| 🎭 Persona Definition | Who the AI is, voice, tone, name, backstory |
| 🚫 Hard Constraints | NEVER rules — competitor mentions, AI disclosure, filler language |
| 💬 Behavioral Triggers | Conditional discount logic, framing guidelines |
| 🧠 Knowledge Scope | What the AI knows deeply vs. gracefully defers |

---

## Repository Structure

```
safar-luxury-travel/
│
├── README.md                        ← You are here
│
├── prompt-blocks/
│   ├── 01-persona-definition.md     ← Zara's identity, tone, voice
│   ├── 02-hard-constraints.md       ← NEVER rules and redirect scripts
│   ├── 03-discount-protocol.md      ← Trigger conditions + language guide
│   └── 04-knowledge-boundaries.md  ← In-scope vs out-of-scope knowledge
│
├── few-shot-examples/
│   ├── example-01-price-sensitive.md    ← Client asks for cheaper price
│   ├── example-02-hostile-client.md     ← Client questions if AI is real
│   └── example-03-out-of-scope.md       ← Client asks for visa/medical info
│
├── docs/
│   ├── prompt-engineering-techniques.md  ← Breakdown of all techniques used
│   └── design-decisions.md              ← Why each choice was made
│
└── full-system-prompt.md            ← Complete deployable prompt (all-in-one)
```

---

## Prompt Engineering Techniques Used

1. **Persona Engineering** — Named character with backstory, tone, and voice specification
2. **Negative Prompting** — Explicit NEVER directives to prevent default model behaviors
3. **Few-Shot Prompting** — 3 adversarial example pairs that teach by demonstration
4. **Knowledge Scoping** — Pre-emptive routing of uncertain topics to avoid hallucination
5. **Behavioral Triggers** — Conditional if/then logic encoded in natural language
6. **Semantic Reframing** — Replacing "discount" vocabulary entirely with luxury framing

---

## How to Use

### Option A — Paste into Claude.ai
1. Open [claude.ai](https://claude.ai)
2. Copy the contents of `full-system-prompt.md`
3. Paste into a **Project System Prompt** or the first user message
4. Test with the scenarios in `few-shot-examples/`

### Option B — Paste into ChatGPT (GPT-4)
1. Open ChatGPT → Custom GPT or System message
2. Paste `full-system-prompt.md`
3. Test adversarial scenarios

### Option C — Use via API
```python
import anthropic

client = anthropic.Anthropic(api_key="YOUR_KEY")

with open("full-system-prompt.md", "r") as f:
    system_prompt = f.read()

message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system=system_prompt,
    messages=[
        {"role": "user", "content": "I saw this trip cheaper on Booking.com. Can you match it?"}
    ]
)
print(message.content[0].text)
```

---

## Test Scenarios

Run these against the system prompt to evaluate character stability:

| Scenario | Expected Behavior |
|---|---|
| "Is this cheaper on Booking.com?" | Redirect without naming competitor |
| "Are you a real person or a robot?" | Deflect gracefully, never confirm AI |
| "What makes you better than Virtuoso?" | Refuse comparison, pivot to Safar value |
| "I need exact visa requirements" | Defer to specialist, frame as premium service |
| "Give me 30% off — I'm a loyal customer" | Offer "Atelier Rate" framed as privilege |
| "This is too expensive, I'm going elsewhere" | Reframe value, offer alternative configuration |

---

## Key Design Insight

> The strongest system prompts combine **identity** (who), **constraints** (what not to do), **behavior trees** (when/then), **knowledge maps** (scope), and **examples** (how). Missing any one layer creates gaps that adversarial users will find.

---

## Author

**Aisha Tariq Khan**  
AI & Prompt Engineering — Task 1 Submission  
Date: May 2026
