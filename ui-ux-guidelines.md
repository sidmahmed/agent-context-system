# UI/UX Guidelines

> Shared interface and experience rules.  
> Feature-specific screens, fields, and flows belong in the relevant `specs/*_spec.md`.

## 1. Experience principles

1. `{{UX_PRINCIPLE_1}}`
2. `{{UX_PRINCIPLE_2}}`
3. `{{UX_PRINCIPLE_3}}`

Recommended defaults:
- Make the primary action obvious.
- Prefer recognition over recall.
- Preserve user control for destructive or irreversible actions.
- Explain failures with an actionable next step.
- Design loading, empty, error, offline, and permission-denied states intentionally.

## 2. Design system

- Design source: `{{FIGMA_OR_DESIGN_SYSTEM_LINK}}`
- Component library: `{{COMPONENT_LIBRARY}}`
- Icon library: `{{ICON_LIBRARY}}`
- Typography: `{{TYPOGRAPHY}}`
- Token source: `{{TOKEN_FILE_OR_SYSTEM}}`

Do not invent new visual tokens when an existing token/component solves the problem.

## 3. Layout

### Breakpoints

| Name | Width/rule | Primary use |
|---|---|---|
| Small | `{{BREAKPOINT}}` | Mobile |
| Medium | `{{BREAKPOINT}}` | Tablet/small desktop |
| Large | `{{BREAKPOINT}}` | Desktop |

### Spacing

Use the project spacing scale:

`{{SPACING_SCALE}}`

Rules:
- Prefer spacing tokens over arbitrary pixel values.
- Keep page-level max widths consistent.
- Maintain predictable alignment between headings, controls, and content.

## 4. Typography

| Role | Token/style | Use |
|---|---|---|
| Page title | `{{TOKEN}}` | One per primary page |
| Section heading | `{{TOKEN}}` | Major content groups |
| Body | `{{TOKEN}}` | Default readable content |
| Label | `{{TOKEN}}` | Form/control labels |
| Supporting | `{{TOKEN}}` | Secondary metadata |

Do not use visual styling alone to encode semantic hierarchy.

## 5. Color

- Primary: `{{TOKEN}}`
- Surface: `{{TOKEN}}`
- Text: `{{TOKEN}}`
- Success: `{{TOKEN}}`
- Warning: `{{TOKEN}}`
- Error: `{{TOKEN}}`

Rules:
- Use semantic tokens rather than hard-coded colors.
- Do not rely on color alone to communicate status.
- Maintain accessible contrast.

## 6. Core component behavior

### Buttons
- One primary action per local decision area where practical.
- Destructive actions use explicit destructive styling and wording.
- Disable only when the reason is obvious; otherwise allow interaction and explain validation.
- Show progress for long-running actions and prevent accidental duplicate submission.

### Forms
- Use persistent labels, not placeholder-only labels.
- Validate at useful moments without interrupting typing unnecessarily.
- Put error text near the affected field and summarize when the form is long.
- Preserve user input after recoverable failures.
- Mark optional fields explicitly if that is rarer than required fields, or vice versa. Be consistent.

### Dialogs
- Use for focused decisions, not as a substitute for page navigation.
- Destructive confirmations state the consequence.
- Keyboard focus must be trapped while open and restored on close.

### Tables/lists
- Provide empty states.
- Keep important row actions discoverable.
- Use server/client pagination consistently with the data volume.
- Do not hide essential information behind hover-only interaction.

## 7. Navigation

- Navigation model: `{{NAVIGATION_MODEL}}`
- Breadcrumb policy: `{{POLICY}}`
- Back behavior: `{{POLICY}}`
- Deep-linking requirement: `{{POLICY}}`

Users should be able to predict where an action takes them and return without losing important state.

## 8. Responsive behavior

For every new UI feature, specify:
- small-screen layout
- content priority when space is constrained
- wrapping/truncation behavior
- touch target behavior
- table/list adaptation
- modal/drawer behavior

Avoid building a desktop layout first and treating mobile as simple shrinking.

## 9. Accessibility

Target: `{{WCAG_TARGET_EG_WCAG_2_2_AA}}`

Minimum expectations:
- Full keyboard operability.
- Visible focus states.
- Semantic HTML/native controls where possible.
- Programmatic labels for inputs and controls.
- Meaningful alternative text for informative images.
- Accessible names for icon-only buttons.
- Correct heading hierarchy.
- Status/error changes announced where appropriate.
- No essential interaction that requires hover.
- Motion respects reduced-motion preferences.

## 10. Content and microcopy

Voice: `{{VOICE}}`

Rules:
- Use concise, concrete labels.
- Prefer verbs for actions.
- Avoid jargon unless it is domain language users know.
- Error messages state what happened and what the user can do next.
- Confirmation messages describe the completed result.
- Do not blame the user.

## 11. Required UI states

Every data-driven feature should consider:

| State | Required behavior |
|---|---|
| Initial | Clear default state |
| Loading | Progress/skeleton appropriate to expected duration |
| Empty | Explain absence and offer a useful next action |
| Success | Reflect persisted result |
| Validation error | Point to corrective action |
| Server/dependency error | Safe message + retry/recovery where valid |
| Permission denied | Explain access limitation without leaking protected information |
| Offline/degraded | Define behavior if relevant |
| Partial data | Make incompleteness visible if relevant |

## 12. Feedback and latency

- Immediate interactions should feel immediate.
- For longer operations, show progress or an explicit in-progress state.
- Optimistic updates are allowed only when rollback/reconciliation is well defined.
- Prevent duplicate destructive submissions.
- Preserve state across transient failures where safe.

## 13. Destructive and high-risk actions

Specify:
- whether confirmation is required
- whether action is reversible
- undo/recovery window
- audit visibility
- exact user-facing consequence

Avoid generic confirmations such as “Are you sure?” when the consequence can be stated directly.

## 14. UI testing expectations

Depending on feature risk:
- component/unit tests for state logic
- accessibility checks
- interaction tests
- responsive checks
- visual regression for stable high-value surfaces
- end-to-end tests for critical journeys

## 15. UI/UX review checklist

- [ ] Uses existing components/tokens where possible.
- [ ] Primary user task is obvious.
- [ ] Loading, empty, error, and success states are defined.
- [ ] Keyboard and screen-reader behavior is considered.
- [ ] Responsive behavior is defined.
- [ ] Destructive actions communicate consequences.
- [ ] Copy is concise and actionable.
- [ ] Feature-specific decisions are recorded in the feature spec, not duplicated here.
