# SeniorScoops — UX Design Specification

**Author:** UX Discovery (speckit.af.uxd)
**Date:** 2026-05-06
**Status:** Draft

---

## Design Principles

- **The screen is a reminder, not a gatekeeper:** Staff are the clinicians. The app surfaces facts and context; staff make decisions. Warnings inform — they do not block. Restrictions on flavor selection create informed pauses, not alarms.
- **Informed, not blocked:** When the system cannot fulfill a request (ordering window closed, flavor unavailable), it tells staff what they need to know and sends them away oriented — never at a dead end, never apologetic.
- **Warmth over celebration:** The emotional register is quiet and human, not clinical and not festive. The app serves a care context. Moments of delight should feel like a small exhale — a sense that something that mattered just got done.
- **Personal language over system language:** The app speaks about residents by name, not by record. "Not for Margaret" over "dietary restriction flagged." "Margaret is getting her strawberry today" over "Order confirmed."

---

## Core Experience

**Primary goal:** A CNA or dietary aide can place the correct ice cream order for the right resident in under 30 seconds, without training, on a shared tablet.

**Desired emotional response:** Quiet confidence. The staff member should feel that the right thing just happened — not that they processed a transaction. The moment of confirmation should register as care, not data entry.

**Anti-goals:**
- Anxiety about whether the order actually went through
- Feeling interrogated or second-guessed when overriding a dietary restriction
- Confusion when the ordering window is closed — staff should never feel like the app failed them
- A generic success state that feels identical to any other form submission

---

## Design Inspiration & References

**Inspiration:**
- iOS Contacts / Google Contacts — dense, scannable list with photo thumbnail; human without being precious; proven pattern for fast name lookup under cognitive load
- Duolingo streak completion — emotional warmth in a micro-moment; not confetti-heavy, just a sense that something small and good happened
- Amber warning patterns (iOS Settings parental controls, Google Maps rerouting) — informational interruption that doesn't feel like a red alert; assumes user intelligence

**Avoid:**
- Clinical EHR interfaces — dense, data-heavy, no emotional register; staff already live in these and the contrast should be felt immediately
- Full-screen modal error dialogs for warnings — overestimates the severity of a dietary reminder
- Generic toast notifications for order confirmation — the confirmation moment is the emotional peak of the flow; it deserves its own screen

---

## Design System Choices

**Component library:** To be confirmed. If an existing Android component library is available within the org (Material Design 3 or equivalent), it should be adopted wholesale — especially for WCAG AA compliance, which is already solved work. If greenfield, this is a resourcing dependency that must be resolved before spec sign-off and should not be absorbed quietly into the design estimate.

**Key components:**
- Resident list row — photo thumbnail (if approved; see open questions) + name + room number; contact-list density
- Flavor tile — grid item with flavor name, visual indicator (color/icon), availability state (active / grayed-out + restriction label)
- Dietary conflict sheet — bottom sheet or inline interstitial; amber treatment; conversational copy with confirm and back actions
- Confirmation screen — full-screen moment; resident name + flavor + soft animation; warm, unhurried
- Ordering window closed screen — neutral informational state; next-open time prominent; locked time secondary

**Typography:** Prioritize legibility at arm's length. Minimum 16sp body, 20sp+ for primary labels (resident names, flavor names). Bold weight for scannable primary information.

**Color:**
- Primary: warm neutral palette (avoids clinical blue/white sterility)
- Accent: single warm accent for CTAs and confirmation states
- Semantic: amber (#F59E0B range) for dietary warnings — never red for a reminder-level concern; red reserved for genuine errors (submission failure, connectivity loss)
- Grayed-out state: reduced opacity (40–50%) + muted label for restricted/unavailable flavors; must still meet 3:1 contrast against background per WCAG non-text contrast

**Spacing:** Minimum 48×48dp tap targets throughout. Generous padding on list rows and flavor tiles — this is a tablet UI operated by hands that may be gloved or moving quickly.

---

## Key User Journeys

### Journey 1: CNA places an order

**Entry point:** Staff picks up the shared ward tablet and opens the app. SSO authenticates automatically — no login screen.

**Flow:**

1. **Resident list screen** — Staff sees only residents on their assigned wing/unit. List is sorted by room number (default — most intuitive for physical navigation of a floor). Each row: photo thumbnail (if approved) + resident name (large, bold) + room number. Search/filter not required for ≤30 residents; may be considered for larger units. Staff taps the target resident.

2. **Flavor selection screen** — Grid of 6–10 flavor tiles for today's menu. Each tile: flavor name + visual differentiator (color block or flavor illustration). Tiles for flavors conflicting with this resident's dietary restrictions are grayed out (40–50% opacity) with a short inline label: "Not for [Name]." Tiles for out-of-stock or coordinator-removed flavors are grayed out with "Not available today." Staff cannot tap unavailable tiles. Staff can tap restricted-but-not-unavailable tiles (triggers warning flow). Staff taps desired flavor.

3. **[Conditional] Dietary conflict warning** — If selected flavor conflicts with a restriction: the screen transitions to an amber-toned interstitial (not a modal dialog; not a red alert). Copy: "This flavor conflicts with [Name]'s dietary notes. Still want to add it?" Two actions: "Choose a different flavor" (back, prominent) and "Add it anyway" (secondary, smaller — deliberate friction without blocking). Staff who proceed are acknowledging the override; this action is logged in the audit trail.

4. **Confirmation / review screen** — Resident name, room number, selected flavor. Single CTA: "Confirm order." This is the last chance to catch a wrong selection before submission. Design should be clean and readable — not a dense form.

5. **Order confirmed screen** — Full-screen. Warm background treatment. Large, personal confirmation copy: "[Name] is getting [flavor] today." Soft, brief animation (subtle scale or fade — not confetti, not a success fanfare). Auto-advances after 2–3 seconds or staff taps to dismiss. Staff is done; they set the tablet down.

**Loading/feedback states:**
- Resident list load: skeleton rows while data fetches; must complete within 2 seconds on mid-range Android / facility Wi-Fi
- Order submission: brief inline spinner on the Confirm button; do not navigate away until server confirms; on success → confirmation screen; on failure → inline error with retry option (do not lose the order state)
- Flavor availability: loaded with the resident selection; no secondary load step

**Empty state:** If a unit has no residents loaded (data sync issue), show an explanatory message with a retry action — not a blank list.

---

### Journey 2: Staff encounters a closed ordering window

**Entry point:** Staff opens the app outside the configured ordering window.

**Flow:**

1. App loads, SSO authenticates.
2. Staff lands on the ordering window closed screen — they do not reach the resident list.
3. Screen displays: "Ordering opens again at [time]." Secondary line: "Orders for today were locked at [time]." No apology. No explanation of the business reason. Neutral, warm, informative.
4. No further action available. Staff closes the app.

**Design note:** This screen should feel like a friendly sign on a closed door, not an error page. Typography and color consistent with the rest of the app — not a degraded or warning state.

---

### Journey 3: Staff edits or cancels an existing order

**Entry point:** Staff returns to the app after placing an order, within the ordering window.

**Flow:**

1. Resident list screen includes a visible indicator on residents who already have an order placed today (e.g., a small checkmark or flavor label on the row — unobtrusive but scannable).
2. Staff taps the resident with an existing order.
3. Flavor selection screen shows the current selection highlighted. Staff can tap a different flavor to change, or access a cancel option.
4. Change follows the same confirm → confirmation screen flow. Cancellation confirms with a simple dialog: "Cancel [Name]'s order?" with confirm and back.
5. After the window closes, tapping a resident with a locked order shows a brief explanation: "This order is locked. The ordering window closed at [time]." Warm, not punitive.

---

### Journey 4: Kitchen staff reviews the fulfillment queue

**Entry point:** Dietary coordinator or kitchen staff opens the fulfillment view before the cart goes out.

**Flow:**

1. Simple ordered list: resident name, room number, flavor, active dietary restriction flags (if any).
2. Sorted by room number for physical cart navigation.
3. Dietary flags are surfaced inline — not hidden, not alarming; informational.

**Design note — open question:** Whether this view is optimized for screen (live, scrollable) or print (static, formatted) depends on actual kitchen workflow. This decision requires field observation before layout is committed. Both paths should be considered in implementation planning. See Open Questions.

---

## Component Strategy

**New components needed:**
- **ResidentListRow** — Photo thumbnail slot (conditional on HIPAA approval) + name + room number + order status indicator. Reusable if resident lists appear elsewhere in future features.
- **FlavorTile** — Grid tile with flavor name, visual differentiator, three states: active / restricted (grayed + label) / unavailable (grayed + label). Reusable for coordinator flavor management screen.
- **DietaryConflictInterstitial** — Amber-toned warning screen with conversational copy, two-action layout. Pattern reusable for any "proceed with acknowledgment" flow.
- **OrderConfirmationScreen** — Full-screen warm confirmation with personalized copy and soft animation. Feature-specific; not a generic success component.
- **OrderingWindowClosedScreen** — Informational dead-end screen with next-open time. Reusable pattern for any time-gated feature.

**Reused components:**
- Standard button component — primary and secondary variants
- Bottom navigation or header bar — per design system conventions
- Skeleton loaders — per design system conventions
- Inline error treatment — per design system conventions

**Interaction patterns:**
- Tap-to-select (not swipe) — primary interaction model throughout; gloved hands, shared device, no swipe dependency
- Full-screen transitions between steps — maintains orientation in a linear flow; avoids modal stacking

---

## UX Patterns

**Forms:** No traditional form inputs in the ordering flow. Selection is tap-based (resident → flavor → confirm). Dietary override acknowledgment is the closest to a form decision — treated as a two-option interstitial, not a checkbox or text field.

**Lists:** Resident list is a scrollable vertical list, sorted by room number. No pagination for ≤30 residents. No infinite scroll. If unit sizes exceed 40–50 residents, fast-scroll index (alphabetical or room number range) should be considered. Empty state required.

**Modals/Overlays:** Avoid full-screen modal dialogs for warnings — they overstate severity. Use full-screen interstitial transitions (feels like a step in the flow, not an interruption) for the dietary conflict warning.

**Navigation:** Linear forward-only flow for ordering (resident → flavor → confirm → confirmation). Back navigation available at each step until Confirm is tapped. Post-confirmation, back returns to resident list (not the confirmation screen). No deep linking required in V1.

**Notifications/Feedback:**
- Order submission: inline spinner on confirm button; no toast
- Order confirmed: full-screen confirmation screen (not a toast)
- Dietary warning: full-screen amber interstitial (not a toast, not a dialog)
- Ordering window closed: full-screen informational screen
- Error states: inline, with retry; never silent

---

## Responsive Design & Accessibility

**Screen sizes:** Primary target is a shared Android tablet in portrait orientation. Portrait is the default — matches how tablets are naturally picked up and handed off, and keeps tap targets stacked in the thumb-friendly vertical zone. Landscape orientation should not break the layout but is not the optimized orientation.

**Device constraints:** Android 8+, potentially older mid-range hardware. No native app install — web-based or PWA. Test on lower-end devices; do not assume fast JS execution or smooth animations on entry-level hardware.

**Mobile-specific interactions:**
- All tap targets minimum 48×48dp
- No hover states — touch-only interaction model
- No swipe-to-dismiss or swipe-to-navigate — not reliable on shared tablets with varied grip
- Flavor grid should be reachable without repositioning grip in portrait mode — keep grid within top 75% of screen height

**Keyboard navigation:** Not a primary concern for tablet touch UI, but must not be broken. Tab order should follow visual reading order. All interactive elements focusable.

**Screen reader:** ARIA labels on all interactive elements. Flavor tiles with restriction labels must expose the full label text to assistive technology (not just the visual truncation). Order confirmation screen should announce the confirmation copy to screen readers without requiring interaction.

**WCAG compliance:** WCAG 2.1 AA minimum. Key requirements:
- 4.5:1 contrast ratio for all text
- 3:1 contrast for non-text UI elements (tile borders, icons, status indicators)
- Grayed-out restricted/unavailable flavor tiles: decorative graying is acceptable (items are non-interactive) but restriction labels must meet contrast requirements
- Amber warning color (#F59E0B range) must be paired with text and icon — color alone cannot convey the warning state

---

## Open Questions

| Question | Owner | Due | Resolution |
|----------|-------|-----|------------|
| Can resident photos be stored and served in a HIPAA-compliant way for V1? If not, the ResidentListRow falls back to initials avatar or room-number-first layout. | Engineering + Legal/Compliance | Before design handoff | Unresolved |
| Is there an existing Android / web component library in the org to adopt? If not, this is a resourcing dependency that must be scoped before implementation begins — not absorbed into design. | Design + Engineering lead | Before spec sign-off | Unresolved |
| Does the fulfillment queue need to support printing in V1, or is screen-only sufficient? This changes the layout approach significantly. Requires field observation with kitchen staff before committing. | PM + Pilot Facility | Before fulfillment view design | Unresolved |
