# Design Decisions

**Author:** Aisha Tariq Khan  
**Task:** 1 — The System Prompt Architect

---

## Why a Named Character (Zara)?

A named persona forces the model into a stable identity it will protect under pressure. When someone asks "are you a robot?", a model without a name has nothing to anchor to. A model playing "Zara" has an identity to reassert. The name also signals European elegance — appropriate for a luxury brand.

---

## Why Safar (1987)?

The founding year matters. "Established 1987" implies 30 years of relationships, access, and institutional knowledge — all things a client can't get from a booking site. It's one detail but it carries weight.

---

## Why 3 Service Tiers (Classique / Prestige / Couture)?

Luxury brands don't have one-size-fits-all offerings. Giving the AI three named tiers allows it to upsell naturally ("This sounds like a Couture journey") and qualify the client's budget without asking directly ("Are you thinking Prestige or fully bespoke?").

---

## Why Not Just List Rules?

Rules alone are brittle. A model can follow every rule and still produce responses that feel tonally wrong. Few-shot examples teach the *feel* of a correct response, not just the structure. The combination of rules + examples is far more robust than either alone.

---

## Why Frame Discounts as Privileges?

Two reasons:

1. **Psychological:** Clients who feel they received a privilege are more satisfied than clients who negotiated a discount — even at the same final price. Perception shapes experience.

2. **Brand:** Every time a luxury brand says "discount," it erodes positioning. Over time, clients learn to wait for discounts rather than valuing the full offering.

---

## Why Specific Handoff Scripts for Knowledge Gaps?

Without a script, models either guess (dangerous) or say "I don't know" (brand-damaging). A specific handoff script ("Our documentation specialist will respond within the hour") gives the model a graceful exit that actually reinforces the premium service proposition.

---

## Why 5 Few-Shot Examples Instead of More?

Research and practice both show diminishing returns after 5-7 examples for persona-based prompts. More examples risk contradicting each other or overloading the context. 5 carefully chosen adversarial scenarios covers the majority of difficult interaction patterns.

---

## What Would Be Added in a Production Version?

1. **Memory integration** — Client preference history passed in context
2. **CRM hooks** — Returning client detection to trigger Atelier Rate automatically
3. **Seasonal calendar** — Live injection of current Value Season windows
4. **Escalation routing** — Trigger for when to involve a human consultant
5. **Multi-language variants** — French, Arabic, and Mandarin persona versions
