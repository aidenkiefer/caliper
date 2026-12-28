---
name: frontend-review
description: Audit or improve generic frontend design, UI copy and interaction flows on mobile and desktop. Use for redesigns, visual critique, removing AI slop and substantial new interfaces.
---

# Frontend review

Respect the requested scope. For critique-only work, return findings without edits. For implementation, complete and verify the change. For substantial design or review work, read relevant sections of [GUIDE.md](GUIDE.md) alongside the project design guide. For small fixes use only applicable steps. If design guidance is missing, use [DESIGN.template.md](DESIGN.template.md) as prompts. Create a project DESIGN.md only when in scope. Respect ticket budgets, allowed files and project constraints. The guide describes checks for human verification too. Never start build, dev, test or compile runs for verification.

1. **Ground the work.** Read local instructions, product context, design decisions, adjacent routes and shared primitives. State the user’s immediate decision, success signal and constraints. Distinguish facts from assumptions.
2. **Observe.** For existing UI, inspect available evidence of the journey with safe representative data at compact and wide sizes. Capture the moment of friction and identify what to keep. If execution is blocked, label static findings and skip claims about rendered behavior.
3. **Diagnose.** Rank by harm, completion, repeated effort, comprehension and polish. For each material issue give location, evidence, consequence, smallest repair and check. Treat repeated cards, overused fonts, decorative motion and generic copy as prompts for investigation. Keep choices that serve the product.
4. **Choose a structure.** For new designs with creative latitude, consider two arrangements based on real content. Choose by task and brand. Align comparisons, give browsing useful previews, preserve context for repeated inspection. Use one subject-specific detail where it helps. Reuse established tokens and components.
5. **Walk both paths.** On compact layouts check reach, keyboard obstruction, wrapping, safe areas, interruption and Back. On wide layouts check density, focus order, keyboard operation, deep links and resizable windows. Preserve selection and safe drafts across layout changes. Provide alternatives to hover, swipe and drag.
6. **Finish the interaction.** Name actions by outcome. Show cost and consequences before commitment. Handle applicable pending, empty, denied, failed, uncertain and completed states. Retain valid input. Avoid unsupported claims about saving, delivery or undo.
7. **Verify.** Compare rendered fixtures, including long content and boundary widths. Trace the main path and one recovery from available evidence. Check accessible names, keyboard, visible focus, contrast, text enlargement, reflow, touch targets and reduced motion as applicable. List pending checks for the user. Fix regressions in scope.
8. **Report.** Summarize the user-visible change, what was preserved, evidence, tradeoffs and outstanding checks. Distinguish emulation from physical device testing. Avoid numerical taste scores and claims of proven UX improvement without user evidence.
