# Caliper (quant)

Quantitative ML trading platform with backtesting, risk management, and a Next.js dashboard — focused on learning, correctness, and safety (paper trading first). An optional **Polymarket** market-making service (`services/polymarket/`) runs outside the equity OMS; use `docs/runbooks/polymarket-operations.md` when touching it.

## How to work

- **Bounded runs:** Every task is a ticket. Edit only Allowed Files listed in the ticket.
- **Targeted reads:** Max 8 file reads, 6 grep/glob, 12 tool calls per ticket. Stop and ask if you need more.
- **No verification runs:** Do not run build, dev, test, or compile to confirm changes.
- **Specs once:** Read spec once per session → Spec Summary → run tickets from summary.
- **Lazy-load skills:** Ticket names the skill pack. Do not load the full skill registry.

## Hard constraints

- Always route **equity** order creation through risk controls; do not bypass kill switch / circuit breaker checks. Polymarket uses its own safety layer in `services/polymarket/` (not `services/risk` for CLOB orders).
- Paper trading first; do not imply live trading unless explicitly requested.
- Never commit secrets; use `.env.example` patterns only.

## Where to look

- **Docs index:** `docs/INDEX.md`
- **User guide (humans):** `docs/user-guide.md`
- **Workflow:** `docs/workflow/workflow.md`
- **Specs:** `docs/plans/specs/`
- **Tickets:** `docs/plans/tickets/`
- **Progress:** `docs/plans/PROGRESS.md`
- **Detailed sprint checklists:** `docs/plans/DETAILED-SPRINT-PROGRESS.md`
- **Architecture:** `docs/architecture.md`
- **API contracts:** `docs/api-contracts.md`
- **Data contracts:** `docs/data-contracts.md`
- **Risk policy:** `docs/risk-policy.md`

## Frontend design and UX

- For UI work, read the product brief, DESIGN.md if present, and neighboring screens. Identify the user, next decision and completion signal. Preserve working behavior, brand assets and established conventions.
- **Frontend work:** For UI design, implementation, copy, accessibility or UX review, automatically include `frontend-review` in the ticket and read `docs/workflow/frontend-review/SKILL.md` before work, even if omitted. Count it as one domain skill. Replace optional design packs as needed to stay within budget. Capture the current journey before redesigning. Keep local fixes local.
- Build around real content and actions. Never fabricate testimonials, metrics, availability or system guarantees. Label sample data.
- Choose layout by task. Align comparable data, group related content and reserve emphasis for decisions. Justify new visual patterns through content, interaction or brand. Avoid automatic hero sections, card grids, badges and decorative effects.
- Reuse existing tokens and accessible primitives. Extract shared behavior when the contract is clear. Avoid speculative variants and dependencies.
- Write concrete labels and recovery instructions. Cover relevant loading, empty, error, success and permission states. Preserve safe input and navigation context.
- Plan compact touch and wide keyboard paths. Adapt to available space. Keep actions accessible without hover or gesture alone.
- Target WCAG 2.2 AA on web and follow native platform guidance. Check semantics, focus, contrast, zoom, reflow, targets and reduced motion.
- Use available renders and interaction evidence to assess the main task and recovery. Leave verification runs to the user. Report evidence, meaningful tradeoffs and untested behavior. Never imply a visual or device check ran when it did not.
