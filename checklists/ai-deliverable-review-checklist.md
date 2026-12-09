# AI Deliverable Review Checklist

A practical gatekeeper checklist for Tech Leads, Senior Engineers, and IT Consultants reviewing AI-assisted deliverables (code, system investigation reports, design specs, and client documentation).

> **Core Principle:** AI accelerates drafting, not accountability. If the author cannot explain a line of code or a conclusion in a report, it is not ready for review.

---

## Stage 1: Ownership & Context Alignment (Before Deep Reading)

Check these first. If any item fails, return the deliverable to the author before spending time on detailed review.

- [ ] **Author Accountability:** The submitter has personally read, verified, and can explain the logic behind every section (no blind copy-paste).
- [ ] **Existing System Constraints:** The proposed changes respect existing architecture, naming conventions, and legacy system constraints rather than introducing generic "textbook" patterns.
- [ ] **Scope Adherence:** The deliverable directly answers the original investigation scope or ticket requirements without drifting into unrelated optimizations.

## Stage 2: Hallucination & Unauthorized Rewrite Check

LLMs frequently invent plausible details or silently alter parts they were never asked to touch.

- [ ] **Zero Fabricated References:** All APIs, library versions, configuration flags, database columns, and internal spec references have been verified against actual source code or official docs.
- [ ] **No Silent Rewrites:** Diffs have been inspected to confirm the AI did not silently modify existing business logic, error handling, or wording outside the target scope.
- [ ] **Accurate Terminology:** Domain-specific terms and project vocabulary match the team's ubiquitous language (not auto-translated or generalized synonyms).

## Stage 3: Edge Cases & Maintenance Boundaries

AI optimizes for the "happy path," making deliverables look 80% complete while missing failure modes.

- [ ] **Failure Modes & Error Handling:** Boundary values, null/empty states, timeouts, and rollback paths are explicitly addressed—not just the happy path.
- [ ] **Regression & Impact Scope:** Side effects on adjacent modules, batch jobs, or downstream interfaces are identified and documented.
- [ ] **Maintainability for Humans:** Another team member can debug or modify this output six months from now without needing the original AI prompt.

## Stage 4: Verification Evidence

Never accept "the AI said this works" as verification.

- [ ] **Execution / Test Proof:** Actual execution logs, unit/integration test results, or query outputs are attached (not AI-simulated sample outputs).
- [ ] **Clean Diffs:** Temporary AI comments, placeholder text (e.g., `// TODO: implement`), and redundant boilerplate have been stripped.

---

## Recommended Workflow for Submitters

1. **Draft with constraints:** Explicitly instruct the AI what *not* to change.
2. **Self-review with a diff tool:** Compare the AI output line-by-line against the original file.
3. **Run the 4-stage checklist above** before requesting a peer or lead review.

---

### Want the Full Playbook?

For real-world case studies on how to enforce these rules with junior developers, copy-paste **anti-rewrite prompt templates**, and feedback scripts, subscribe to **[CheekCats on Substack](https://cheekcats.substack.com)**.
