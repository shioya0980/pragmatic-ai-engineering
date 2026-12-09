# Pragmatic AI Engineering Playbook

Field-tested checklists, review frameworks, and guardrails for software engineers, tech leads, and IT consultants working with AI-generated deliverables.

**No AI hype. Just practical rules from real-world system enhancement and code/document review trenches in Tokyo.**

---

## Why This Repository Exists

Generative AI makes it effortless to produce code, design documents, and investigation reports that look **80% complete at first glance**—while hiding subtle hallucinations, unauthorized rewrites, and broken edge cases underneath.

When junior developers or team members submit unverified AI outputs, the review burden shifts entirely onto senior engineers and leads. This repository provides lightweight, actionable checklists to catch "surface-level AI deliverables" early and establish clear human-AI boundaries.

---

## What's Inside

| File | Description | Status |
| :--- | :--- | :--- |
| [`checklists/ai-deliverable-review-checklist.md`](./checklists/ai-deliverable-review-checklist.md) | **AI Deliverable Review Checklist:** A 4-stage gatekeeper checklist for reviewing AI-assisted code, specs, and investigation reports before merge or client submission. | Available |
| `prompts/anti-rewrite-constraints.md` | **Anti-Rewrite Prompt Guardrails:** Prompt patterns to stop LLMs from silently altering untouched logic or wording. | Coming Soon |
| `guides/legacy-maintenance-boundaries.md` | **Maintenance Boundaries in Legacy Systems:** Decision matrix for deciding what AI can touch vs. what humans must own. | Coming Soon |

---

## Deep Dives & Weekly Field Notes

I write weekly essays and real-world case studies on engineering review workflows, legacy system constraints, and practical AI adoption on Substack:

- **Newsletter:** [CheekCats — Pragmatic AI & Engineering Field Notes](https://cheekcats.substack.com)
- **X (Twitter):** [@cheekcats](https://x.com/cheekcats) *(Update with your English X handle)*

---

## How to Use

1. Copy the Markdown checklists directly into your team's Pull Request templates, Notion pages, or internal review guidelines.
2. Adapt the severity levels to match your project's risk profile (e.g., greenfield vs. mission-critical legacy maintenance).
3. Contributions, issue discussions, and real-world feedback from fellow practitioners are welcome.

## License

MIT License — Feel free to use, adapt, and share within your engineering team.
