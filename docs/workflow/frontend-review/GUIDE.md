# A field guide to removing AI slop from interfaces

For teams repairing existing websites and apps or directing coding agents through new work. Research reviewed 28 December 2026. Source numbers link to the [reading list](#reading-list).

**Start with the decision the screen makes difficult.** If a dispatcher must open six polished cards to find the next late delivery, changing the typeface leaves the expensive part untouched. Put arrival estimates in one aligned column, show how late each shipment is, and let the dispatcher inspect one without losing the queue. Then tune the numerals, contrast, spacing and transition.

A trope is a clue. It cannot identify the author. Use three kinds of evidence differently.

- **Requirements** come from the brief, product behavior, applicable accessibility standard and platform. A keyboard trap can block release.
- **Usability hypotheses** predict an observable consequence. “People lose their place after opening a result” can be reproduced or tested.
- **Art direction** expresses a choice. “This rental shop should feel like a local field guide” earns its keep through specific work such as trail maps and seasonal photography. A reviewer’s dislike of purple carries little weight.

## 1. Repair an existing frontend

### Capture a baseline before editing

1. Pick a consequential journey using support reports, analytics or a walkthrough. Record what triggered the visit, what the person knows, what they need to decide and how they know they are done. Label assumptions when data is missing.
2. Read the product brief, adjacent screens, shared components, tokens and actual data contracts. List recognizable details worth keeping. Record constraints such as a legacy URL, keyboard shortcut, approved wording or saved view.
3. Run the current build. Capture the same route and fixture at a narrow and wide width, including the moment of difficulty. Record clicks or taps, backtracking, lost input, focus and scroll position. A screenshot cannot show whether Back works.
4. Try a first visit and a return visit. Include a realistic long name, missing image, zero results, slow response and failed save where applicable. Use safe fixtures. Keep private data out of captures.
5. Write findings as **location → observed behavior → consequence → smallest change → check**. Separate observation from inference. “Three equal buttons” is visible. “Users hesitate” requires evidence.

| Priority | Example | First repair |
|---|---|---|
| Blocks completion or risks harm | Keyboard cannot reach Pay, retry charges twice | Restore access or make submission safe, add a regression test |
| Causes repeated work or wrong decisions | Back resets 5 filters, total excludes fees until payment | Preserve state, surface costs before commitment |
| Obscures meaning | Every row is marked Important | Define exceptions and label only those |
| Weakens identity or finish | Generic image competes with a useful sample | Replace with real material or remove it |

Fix the highest consequence first. Prefer one complete journey over a cosmetic sweep. If a shared primitive is responsible, inspect its other consumers before changing it. Compare the same fixtures after each meaningful change. Keep unrelated refactors separate. [1–3, 5]

### Use these quick tests

- **Swap the logo.** Could a bank, writing assistant and meal planner share the opening screen unchanged? Replace one vague promise with the actual object, output or decision.
- **Remove the boxes.** Temporarily disable borders, shadows and fills. Restore only boundaries that clarify ownership, selection, movement or interaction. Preserve visible controls and focus.
- **Read only headings and actions.** Can a visitor predict the next step and its cost? Read every adjacent button aloud. If “Manage” means three things, name those actions.
- **Change the data.** Try one item, forty items, a negative value and an unknown value. Verify that missing revenue never appears as zero.
- **Interrupt the task.** Open a detail, rotate or resize, return, fail once and retry. Check what survives. Repeat without a pointer.

## 2. Replace defaults deliberately

These are synthesis and critique prompts, grounded in [1–4, 6, 8, 10–13]. Use the rightmost column to prevent a new house style from taking over.

| Symptom | Try instead | Keep the pattern when… |
|---|---|---|
| Eyebrow pill, centered slogan, two equal calls to action, floating mockup | Lead with a decision, useful example or live lookup. Give the next step visual priority | A short campaign has one offer and a hero image actually demonstrates it |
| Three equal feature tiles after every heading | Sequence evidence around visitor questions. Put a limitation beside the claim it qualifies | Independent destinations really are peers |
| Every paragraph, metric and control has its own rounded panel | Group by proximity, align shared edges, use a divider between groups | Items can move independently or have distinct actions |
| A grid of cards for prices, plans or transactions | Align comparable attributes in rows with units and stable headers | Browsing by image or recognizing varied content drives selection |
| KPI strip with four unexplained numbers and green arrows | State period, denominator, comparison and the exception someone can act on | A monitoring role actually watches those measures together |
| Inter, Geist or a fashionable display face chosen on autopilot | Test the brand face and system stack using real headings, body, identifiers and other scripts | The existing face reads well and belongs to the product |
| Huge headline, tiny gray supporting text | Size the hierarchy to the reading distance and frequency. Bring decision-critical details up | Editorial scale helps the reader enter the story |
| Purple glow, tinted glass, gradient text or ambient blobs everywhere | Assign color to roles. Derive an accent from the subject and check it on the rendered surface | Light, translucency or gradients are established brand material and contrast holds |
| Every value is a badge, every heading has a sparkle | Use plain text for facts. Reserve shape, icon and color for states that change a decision | A consistent compact status vocabulary improves scanning |
| Placeholder avatars, fake logos, invented adoption numbers | Show a verified sample, real output or a clearly marked demo fixture | Approved evidence exists and helps evaluate the offer |
| Unbroken stack of similarly sized sections | Vary pace with the content. Follow a dense comparison with a short decision or example | Repeated tasks benefit from predictable rhythm |
| Hover lift, staggered entrance and animated counters on load | Make content immediately readable. Animate a change in location, state or ownership | Movement explains a relationship or is part of the requested experience |
| Modal for every edit, toast for every result | Edit short values in context. Use a page for lengthy work and durable inline feedback for consequences | A bounded decision must interrupt the current task |
| One component per wrapper, universal configurable card | Keep one-off composition local. Extract repeated behavior, semantics or a meaningful domain unit | A real shared contract warrants independent tests and ownership |

### Give the product a recognizable voice

Choose **one real artifact** from the domain and decide how it changes the layout. For a type foundry, let visitors enter their own headline and compare the same text across weights. For a repair service, show the model number location and a photo of the part before the booking form. For a finance tool, careful alignment and a transparent calculation may carry the identity.

For new work with latitude, sketch two structurally different openings in words or rough layouts. A class directory could open with “What’s on tonight?” organized by time, or a map organized by travel distance. Pick using the visitor’s constraint. A palette swap does little to test this choice. For an established product, start from the strongest neighboring screen.

**Typography.** Set roles for page title, section, body, label and data. Start with the fewest distinct styles that explain the hierarchy. Test a long translated heading, diacritics, currency, 0/O and 1/l/I. Use tabular figures for changing values and right-align comparable numbers. Try roughly 55–75 characters per line for sustained Latin prose, then read it at actual size. Let text wrap at zoom. Avoid manual line breaks that only work in one screenshot.

**Space and material.** Make the gap within a group smaller than the gap between groups. Align labels and values with the content they describe. Use the existing spacing scale. Check a grayscale capture for emphasis, then verify actual contrast separately. Give elevated objects a reason to sit above content. Check image crops at both extremes, reserve image dimensions and choose useful alt text or empty alt for decoration.

**Motion.** Ask what changed and where attention should go. A row moving into Completed can explain its disappearance. Keep the action responsive, handle rapid reversal, preserve focus and provide a reduced-motion path with the same information. Avoid delaying work for choreography. Test on a slower device.

## 3. Design the journey across screen sizes

Choose the arrangement when the content stops fitting. A narrow desktop window may need the compact layout. A large touchscreen still needs tap access. Preserve the same task, vocabulary, permissions and data across presentations. [5–9, 14]

| Task | Compact / mobile | Wide / desktop |
|---|---|---|
| Navigate | Keep frequent destinations reachable and labeled. Give deeper screens a predictable return path | Keep stable navigation visible if people switch often. Indicate current location and support opening links in new tabs |
| Inspect a queue | List → detail → Back to the selected row and scroll offset | List beside detail when both fit. Update selection in place and keep the row visible |
| Compare | Keep name and deciding fields together. Offer a shortlist or a deliberately scrollable comparison region with clear cues | Align shared attributes, units and headers. Support sorting with an exposed direction and stable ties |
| Filter | Show result count and active filters outside the sheet. Distinguish Apply, Cancel and Clear | Expose common filters alongside results. Preserve shareable, non-sensitive state in the URL |
| Enter data | Use persistent labels, correct keyboard, autofill and a visible action above the software keyboard | Group related fields in reading order. Keep a comfortable form width and predictable Tab order |
| Perform repeated actions | Show a visible alternative to swipe, drag or long press. Keep destructive actions apart | Provide keyboard access, visible selection count, explicit bulk scope and a way to clear it |
| Read and explore | Put the answer early. Let secondary detail expand without losing position | Constrain prose width. Use spare room for outlines, examples or references when useful |

### Mobile walkthrough

- Start one-handed on a small phone. Try the primary action with either hand. Check the top inset, browser controls, bottom gesture area, landscape and enlarged text. A fixed footer must leave the last item reachable.
- Open the keyboard on the last field. Trigger an error, read it, correct it and submit without dismissing the keyboard manually if possible. Allow paste and password managers. Numeric identifiers with leading zeros often need text input with a numeric keyboard.
- Test interruption by switching apps and returning on a slow connection. Preserve safe draft data. Distinguish queued, saving, saved and failed only where supported by the backend.
- Verify native Back or browser Back through nested screens. Dismiss transient layers predictably. Avoid dismissing unsaved work with an accidental swipe.

### Desktop walkthrough

- Run from a deep link in a narrow split window, then maximize. Confirm the selection and draft survive. Keep toolbars close to their objects. Avoid stretching a small form across an ultrawide display.
- Complete the task with Tab, Shift+Tab, Enter and appropriate native control keys. Use arrow keys inside widgets that follow that convention. Escape should close dismissible overlays and focus should return logically. Avoid default focus on a destructive action.
- Check mouse, trackpad and keyboard paths. Hover previews need a focus or click equivalent. Make actions discoverable without hovering. Avoid scroll traps in nested panes.
- Try reload, duplicate tab, Back and Forward. Keep meaningful views linkable. Exclude secrets and sensitive filter text from URLs. If a bulk action spans pages, say exactly how many records it affects.

### Accessibility numbers worth encoding

| Context | Practical check |
|---|---|
| Web WCAG 2.2 AA | Normal text at least 4.5∶1, large text 3∶1. Required control boundaries, state indicators and meaningful graphical objects generally need 3∶1 against adjacent colors. Check the criteria for exceptions |
| Web pointer targets | SC 2.5.8 uses 24 × 24 CSS px or an applicable exception such as sufficient spacing. Aim for generous hit areas around frequent touch controls, often 44 × 44 CSS px or larger |
| Native | Apple lists 44 × 44 pt as the iOS/iPadOS default and 28 × 28 pt as minimum in its accessibility table. Android recommends at least 48 × 48 dp for touch. Keep native units distinct |
| Web resizing | Check text at 200% and reflow at 320 CSS px for vertically scrolling pages. Isolate genuinely two-dimensional content such as a data table. Keep surrounding controls usable |
| Operation | Verify visible focus, no keyboard traps, focus unobscured by sticky UI, labels and accessible names, status announcements, alternatives to dragging and cues beyond color |

See [WCAG 2.2](https://www.w3.org/TR/WCAG22/) criteria 1.4.3, 1.4.4, 1.4.10, 1.4.11, 2.1.1–2, 2.4.7, 2.4.11, 2.5.7–8 and 4.1.3. This shortlist cannot establish conformance. Pair automated checks with keyboard and screen reader testing. [5, 7, 8]

## 4. Write the interface around real consequences

Use the vocabulary people already use for the work. Read the screen as a conversation. What question brought someone here? What answer do they need before acting? What will change afterward? Delete copy that narrates the interface. Be specific only to the extent the system can verify. [1, 10, 11]

| Context | Generic | Better when accurate |
|---|---|---|
| Landing page | Unlock the power of seamless scheduling | Let clients book a time on your calendar |
| Search | Discover your next adventure | Find campsites open this weekend |
| Returning user | Welcome back! Here’s your personalized dashboard | 3 invoices are overdue |
| Empty account | Nothing here yet. Let’s get started! | Create your first invoice or import a CSV |
| Empty search | No data available | No rooms match those dates. Change dates or clear filters |
| Validation | Invalid input | Enter a date after 6 May 2026 |
| Permission | Something went wrong | Only workspace owners can change billing details |
| Failure | Oops! An error occurred | We couldn’t save your changes. Your draft is still here. Try again |
| Destructive dialog | Are you sure? / Yes | Delete “Spring catalog”? This removes all 12 pages. / Delete catalog |
| Background job | Success! | Export started. We’ll email you when it’s ready |

**State contract.** For each important action, record the trigger, visible change, pending behavior, success evidence, failure recovery and next focus. Include only applicable states. Keep the same nouns in the label, error and confirmation.

- **Loading:** reserve space for predictable content. Keep existing results visible during refresh when safe and indicate staleness. Avoid fake progress.
- **Empty:** distinguish first use, filtered-out results, unavailable data and insufficient permission. Each has a different next step.
- **Invalid:** retain entered values, associate the error with the field and tell people how to fix it. For long forms, link an error summary to affected fields and move focus deliberately.
- **Uncertain:** a timeout after payment can mean the server succeeded. Check status before inviting a retry. Coordinate duplicate protection with the service.
- **Complete:** show the changed record or receipt. Offer undo only if reversal really works. Keep consequential results available after a fleeting announcement disappears.

## 5. Two worked redesigns

These illustrative briefs use fictional fixtures. The proposed improvements are testable hypotheses.

### A neighborhood ceramics studio

**Before.** “Unleash your creativity” above a stock image, three benefit cards and a Book button leading to a general contact form. A first-time visitor needs to know whether they can attend on Saturday and what it costs.

**Change.** Open with “Saturday wheel classes for beginners.” Pair a real photo of the studio’s wheels with the next available session, duration, total price and what firing includes. Use the studio’s stamped maker’s mark on the class ticket. Keep date, accessibility information and cancellation terms in text. Drop the benefit cards.

**Phone.** Date → available times → review → reserve. Keep price and date together. If a place goes while the visitor is booking, offer the nearest available times and retain safe details.

**Desktop.** Show the schedule beside the selected class. Keep the booking summary in view while choosing times. Support keyboard selection and a link to the chosen session.

**Check.** Ask a newcomer to find the total cost for two beginners and book a Saturday. Record whether they can state the total before payment, where they hesitate and whether they recover from a sold-out slot.

### An operations queue

**Before.** Four summary tiles, a decorative trend chart and individual shipment cards. Every detail opens a modal. Closing it resets the queue. The dispatcher’s first decision is which delivery to call about.

**Change.** Start with “Overdue deliveries” and a last-updated time. Order by minutes late. Show destination, promised time with zone, delay and owner. Keep “No estimate” distinct from “On time.” Use numerals that align and reserve strong emphasis for exceptions. Retain the chart on a reporting view if that task exists.

**Phone.** Put destination and delay on the first line, owner and promised time on the second. Open a full detail route. Return to the same filtered row. Provide a visible Assign action.

**Desktop.** Pair a sortable table with a detail pane. Keep focus on the triggering row during preview. Give keyboard users a direct path into detail. If live updates change order, avoid moving a row under the pointer.

**Check.** Find the oldest unassigned delay, assign it, inspect another and return. Test a concurrent assignment by someone else. Show the current owner and let the dispatcher reconsider before overwriting.

## 6. Make review repeatable

1. **Once per repo.** Use the frontend instructions in the project entrypoints. Follow local verification restrictions throughout this guide. Put durable visual decisions in [DESIGN.md](DESIGN.template.md) and product constraints in the existing brief. Link to canonical tokens instead of maintaining duplicate values. Keep one-off findings in the change review.
2. **For each change.** Use the [skill](SKILL.md) for audits, redesigns and substantial new UI. Limit a local fix to its affected states. A small copy correction rarely warrants two design concepts.
3. **Before merging.** Walk the main path and one likely failure on each relevant layout. Test just below and above the actual breakpoint. Example web probes include 320, 390, 768, 1280 and 1600 CSS px. These are test sizes. Select breakpoints from observed layout failures.
4. **Gather evidence.** Use stable fixtures for visual comparisons, interaction tests for lost state and accessibility checks for semantics. Test mobile keyboards and gestures on a device where possible. Label emulation, missing assets and untested assistive technology. If the interface cannot run, report code observations as provisional.
5. **Evaluate with people.** Give someone a goal without naming controls. Observe completion, first wrong turn, repeated entry and recovery. Compare equivalent tasks under similar conditions. Small sessions reveal problems but cannot prove conversion uplift. Preserve discoveries in regression tests when reproducible.

### Copy into a change review

~~~md
## Interface review
- User, task and completion signal
- Existing behavior or identity preserved
- Observed friction and evidence
- Change and tradeoff
- Compact path and recovery
- Wide path and keyboard behavior
- Before/after captures using the same fixture
- Checks run, results and checks still pending
- Remaining risk and how to assess it
~~~

### Prompts for different passes

**Audit only.** “Run the existing booking journey at compact and wide widths. Return the three highest-impact findings with reproducible evidence, a proposed fix and a verification step. Identify two things to preserve. Make no edits.”

**Implementation.** “Repair the lost selection on Back. Keep the current visual system. Cover list, detail, resize and direct entry. Verify with a long filtered list. Report any behavior you could only infer.”

**Art direction.** “Use the product brief and real assets to propose two different ways to organize the first screen. Explain what the visitor can decide from each. Choose one that fits the brief, implement it and critique the rendered result.”

## Reading list

A curated review of public primary documents, author-maintained repositories and published usability guidance. I selected for direct applicability, specificity, source authority and currency. Repository links track their main branches and can change. Pin a reviewed revision before adopting external instructions. I reviewed the materials linked here without benchmarking the packages against each other. No source establishes a reliable detector of AI authorship.

### Best starting points for a skill author

1. [Anthropic · Frontend Design SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) — **Start here for art direction.** Ground the design in real subject matter, review the brief, then critique what was built. Its studio-style creative premise fits a new site better than a contained maintenance task.
2. [Paul Bakaus · Impeccable](https://github.com/pbakaus/impeccable) — **Best fit for an existing-project review workflow.** Separate design critique from technical audit and keep product and design context available across sessions. Treat detector warnings as leads. The project itself supports exceptions for brand fonts.
3. [Vercel · Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines/blob/main/command.md) — **Best compact implementation checklist.** Useful for focus, forms, URL state, motion, content overflow and safe areas. Adapt framework-specific rules and avoid serializing private state.
4. [Google Labs · DESIGN.md](https://github.com/google-labs-code/design.md) — **Best companion for persistent visual context.** Connect human-readable intent to reusable design decisions. The included template is lightweight Markdown. Consult the specification for machine-readable interoperability.

### Standards and platform guidance

5. [W3C · WCAG 2.2](https://www.w3.org/TR/WCAG22/) — Recommendation dated December 2024. Use normative criteria and exceptions for web accessibility decisions. A pretty screenshot or a passing automated scan cannot replace evaluation.
6. [Android Developers · Canonical layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts) — Updated December 2026. Especially useful for list-detail, feeds and supporting panes. Transfer the interaction logic across platforms with care.
7. [Apple · Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) ([documentation data](https://developer.apple.com/tutorials/data/design/human-interface-guidelines/accessibility.json)) — Platform-specific default and minimum control sizes. Check the table before repeating a universal target-size rule.
8. [Android Developers · Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps) — Updated December 2026. Practical touch targets and descriptions. Native dp values apply to Android.
9. [Microsoft · Keyboard interactions](https://learn.microsoft.com/en-us/windows/apps/design/input/keyboard-interactions) — Updated November 2026. Useful for initial focus, movement between controls and keyboard conventions. WinUI details are platform-specific.

### Research and applied guidance

10. [Baymard · Checkout UX 2026](https://baymard.com/blog/current-state-of-checkout-ux) — Updated November 2026. Checkout research across desktop, mobile and apps. Read the examples on optional fields and account creation. Avoid extrapolating checkout findings to every workflow.
11. [GOV.UK Design System · Error message](https://design-system.service.gov.uk/components/error-message/) — Applied guidance including a 2024 update on preserving input. Particularly strong on matching the question’s language and distinguishing correctable errors from service problems.
12. [Nielsen Norman Group · Cards](https://www.nngroup.com/articles/cards-component/) — 2016. Retained for its unusually clear explanation of browsing versus comparing. Use the task distinction independently of the dated visual examples.
13. [Taste Skill](https://github.com/Leonxlnx/taste-skill) and [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — Community references for browser-first redesign and exploring style choices respectively. Use as a prompt library. Industry presets and taste judgments need validation against actual users and brand material.
14. [web.dev · Responsive web design basics](https://web.dev/articles/responsive-web-design-basics) — Foundational 2019 reference for content-driven breakpoints and mixed input. Pair with the newer adaptive layout guidance above.

**When guidance conflicts**, meet applicable accessibility and safety requirements, preserve the product contract, then weigh observed task performance and brand intent. For example, keep the established font even when a detector flags it. Fix unreadable numerals locally. Keep cards for browsing pottery, then align price and capacity when customers compare classes.
