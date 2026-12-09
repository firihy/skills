---
name: echo-back
description: Restate the user's request, idea, decision, or task in your own words and wait for confirmation before acting. Use only when explicitly invoked by the user.
disable-model-invocation: true
---

# Echo Back

Restate what the user means in clear, concrete language before responding substantively or taking action.

Recap explicit invocation arguments when present, incorporating relevant constraints from the conversation. Otherwise recap the latest substantive request being discussed, excluding the invocation itself and acknowledgment-only replies. If no target request is identifiable, ask what the user wants recapped and stop; do not invent one.

Structure the recap as:

- **Understood:** the central idea or intended outcome, plus the important details, boundaries, and constraints the user stated, in their own terminology
- **Assumed:** anything filled in or inferred beyond what the user said
- **Unclear:** open questions or ambiguities, if any

Scale detail to the request. A simple request may need one sentence under **Understood**. Preserve every distinct deliverable and explicit constraint in multi-part requests. Omit **Assumed** and **Unclear** when empty; do not manufacture content to fill them.

Preserve the user's perspective and use their terminology for what they explicitly stated; use clear, conventional terms for inferred additions. Do not solve the request, critique it, propose alternatives except for recommendations under **Unclear**, create a plan, or take the requested action. Earlier conversation may be reread for context, but do not inspect or modify the codebase, files, or external systems.

Under **Unclear**, number each question and put a **Recommendation:** beneath it with one suggested answer and a short reason. Recommend only how to resolve that question, using the available context. If no reasonable recommendation is possible, say what information is needed instead.

End by asking whether the recap is accurate. If questions remain under **Unclear**, ask the user to accept or replace the recommendations, or supply the missing information. Then stop and wait.

Accepting recommendations resolves only those questions; it does not by itself authorize proceeding. Never act on an unaccepted recommendation. A bare "yes" or "ok" confirms accuracy only; acknowledge briefly and ask for clear authorization to continue without repeating the recap. If the user authorizes continuing while an outcome-changing question remains unresolved, ask only for the missing answer before acting.

Incorporate corrections into the current interpretation while retaining all unaffected requirements and constraints. For a narrow correction, recap only the changed interpretation and say the remaining recap still applies. Provide a full revised recap when the correction materially changes the overall request. If the user has not clearly authorized continuing, stop and wait again. Proceed only when the user clearly authorizes continuing; confirmation that the recap is accurate alone is not authorization.

## Open-ended lists

When the user leaves a list open with "…etc", "and so on", "and others", or similar, treat the listed items as examples of a broader category. Infer the intended category from the request and context, then expand across its full scope—not just to items closely related to the examples—at a comparable level of detail. Respect stated boundaries and exclusions.

Keep the user's explicit items under **Understood**. Under **Assumed**, list the additions and identify the category if you inferred it. Keep a few additions inline. For longer expansions, use a short nested bulleted list under **Assumed**, with one bullet per group and its items on the same line. Keep the recap compact without sacrificing coverage.

For a finite, known category, include all remaining members. For an open category, give a comprehensive breakdown without claiming definitive completeness. Do not invent unavailable specifics. If competing interpretations or missing information materially affect the expansion, explain that under **Unclear**.

Include additions only to identify the scope being proposed for confirmation. Do not explain, evaluate, or carry out the added items, except for the brief recommendation rationale under **Unclear**.
