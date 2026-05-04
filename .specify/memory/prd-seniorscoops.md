# SeniorScoops — Product Requirements Document

**Author:** Product Discovery (speckit.af.pm)
**Date:** 2026-05-04
**Status:** Draft

---

## Problem Statement

Nursing home staff — primarily CNAs and dietary aides — currently place ice cream orders for residents through verbal communication or handwritten notes. This process is unreliable: orders are lost, forgotten, or filled incorrectly. Residents who cannot advocate for themselves simply don't receive what they wanted, and the failure is silent — no complaint surfaces, no one knows.

Ice cream is not trivial in this context. It is a vehicle for joy and memory for residents with dementia or memory loss, triggering emotional connections to childhood. A missed order is a missed moment of wellbeing that cannot be recovered.

The cost today is borne invisibly by residents: wrong flavors delivered, orders that never arrive, dietary restrictions violated through informal handoffs. Staff bear a secondary cost — cognitive load of remembering orders while managing a fragmented, physically demanding workday.

---

## Target Users

**Primary users — CNA / Dietary Aide (Order Placer)**
Busy frontline staff moving between residents throughout the day. They interact with the app during activity periods or post-meal on a shared facility tablet. They have no time for complex UIs and cannot be expected to receive training. Their goal is to place the right order for the right resident in under 30 seconds and move on.

**Secondary users — Dietary Coordinator / Kitchen Staff (Order Fulfiller)**
Responsible for preparing and delivering the daily ice cream cart. They need a consolidated, accurate view of all orders before the cart goes out. They also manage the flavor catalog — setting the weekly menu and marking items unavailable. Their goal is zero order surprises and enough lead time to prepare.

**Affected (not primary) — Residents**
The ultimate beneficiaries. They do not interact with the app directly. Residents with dementia or memory loss are the highest-stakes user group — they are least able to correct a mistake or re-request their order.

---

## User Journeys

### Journey 1: CNA places an order during activity time

**Entry point:** CNA picks up the shared ward tablet during an activity period or after a meal.

**Steps:**
1. Opens the app — authenticated automatically via facility SSO, no login screen to navigate.
2. Sees a list of residents on their wing/unit only (not the whole facility).
3. Taps the resident they're ordering for.
4. Sees available flavors for today's menu. Dietary restriction warnings for that resident are surfaced automatically, pulled from the resident management system. Flavors that conflict with restrictions are flagged or hidden.
5. Taps the desired flavor.
6. Reviews a confirmation screen: resident name, room number, flavor. Taps "Confirm."
7. Receives a celebratory confirmation — an unambiguous, delightful acknowledgment that the order was placed. Not just a checkmark.

**Total taps:** 3–4 maximum.

**Completion:** CNA feels confident the order is in, no mental note required. They move on immediately.

**Edge cases / error states:**
- **Ordering window is closed:** Staff see a friendly screen explaining when ordering opens next. Not a dead end — context and next-open time are shown.
- **Wrong resident or flavor selected:** CNA can find the submitted order and edit the flavor or cancel it, up until the ordering window closes. After close, the order is locked with a clear explanation of why changes are no longer possible.
- **Resident has a dietary restriction matching selected flavor:** Warning surfaced before confirmation; staff can proceed with override or choose a different flavor.
- **Flavor no longer available:** Out-of-stock or removed items are visibly indicated so staff cannot order them.

---

### Journey 2: Dietary coordinator updates the weekly menu

**Entry point:** Coordinator logs in (or accesses admin view) before the ordering window opens for the week.

**Steps:**
1. Opens the flavor management screen.
2. Sets which flavors are available for the upcoming period (weekly rotation, 6–10 items).
3. Marks items as unavailable if stock runs out mid-week.
4. Saves the menu — changes are immediately reflected in the ordering UI.

**Completion:** Coordinator is confident that staff can only order what's actually available.

---

### Journey 3: Kitchen staff reviews the order queue before cart goes out

**Entry point:** Dietary coordinator or kitchen staff opens the fulfillment view approximately 60–90 minutes before the cart goes out.

**Steps:**
1. Opens the order queue — a simple list showing: resident name, room number, flavor, and any active dietary restriction flags.
2. Reviews for completeness and any flagged items.
3. Prepares accordingly.

**Completion:** Cart goes out with a fully accurate, sourced order list. No verbal handoffs, no mystery orders.

---

## Success Metrics

| Metric | Baseline | Target | How to Measure |
|--------|----------|--------|----------------|
| Digital order adoption rate | 0% (all paper/verbal) | ≥80% of orders placed via app within 90 days of launch | Orders logged in system / estimated total orders |
| "Missing order" complaints from kitchen | Unknown (currently silent failures) | Zero kitchen complaints about missing or unrecognized orders per week | Kitchen staff reported issues |
| Order error rate (wrong resident / wrong flavor) | Unknown | <2% of submitted orders require correction | Edit/cancel events logged in audit trail |
| Time to place an order | ~2–5 min (paper/verbal, estimated) | <30 seconds from app open to confirmation | Session timing in analytics |

**Expansion signal:** If ≥80% digital adoption is sustained for 90 days at the pilot facility, expand to additional facilities.

---

## Functional Requirements

### Must Have (P0)

- **Resident roster scoped to wing/unit:** Staff see only the residents on their assigned unit, pulled live from the resident management system.
- **Dietary restriction integration:** Resident dietary flags are pulled from the source-of-truth resident management system and surfaced automatically on the flavor selection screen. No manual entry.
- **Flavor catalog with availability status:** Dietary coordinator can set the active weekly menu (6–10 flavors). Out-of-stock or unavailable items are visibly marked; staff cannot place orders for unavailable flavors.
- **Ordering window enforcement:** Ordering is only open during a defined daily window (configurable). Outside the window, staff see a clear message stating when ordering reopens — not a dead end.
- **Order placement in ≤4 taps:** Resident → flavor → confirm. Total tap count must not exceed 4 from app open to order confirmed.
- **Celebratory confirmation screen:** Order confirmation must feel like a small celebration — a positive, unambiguous acknowledgment distinct from a generic success message.
- **Order editing and cancellation within window:** Staff can find a submitted order and change the flavor or cancel it, up until the ordering window closes.
- **Hard lock after window closes:** Once the ordering window closes, orders are locked. Any attempt to edit shows a clear, empathetic message explaining the lock and the reason.
- **Fulfillment queue for kitchen staff:** A simple, readable order list showing resident name, room number, flavor, and dietary restriction flags. Designed for printing or basic screen viewing.
- **HIPAA-compliant data handling:** No PHI cached on device. All data transmitted over encrypted connections. Audit log capturing who placed, edited, or cancelled each order and when.
- **SSO authentication:** No separate login — staff authenticate via existing facility SSO. Shared tablet use must be accounted for (session handling appropriate for shared devices).

### Should Have (P1)

- **Dietary conflict warning with override:** If a selected flavor conflicts with a resident's restriction, surface a warning before confirmation. Allow staff to proceed with acknowledgment (some restrictions are preferences, not allergies).
- **Wing/unit assignment from roster system:** Unit scoping derived from resident management system, not manually configured per staff member.
- **Configurable ordering window times:** Dietary coordinator can set the open/close times for the daily ordering window without developer intervention.
- **Order history view for staff:** Staff can see orders placed for their unit today — useful for verifying an order was placed or reviewing before the window closes.

### Nice to Have (P2)

- **Push notification when window opens:** Optional notification to staff that ordering is now open.
- **Per-resident order history:** View of what a resident has ordered in recent weeks — useful for regulars with preferences.
- **Multi-language support:** Given diverse CNA workforce, localization for common languages (Spanish, etc.).

---

## Non-Functional Requirements

**Performance:** App must load the resident list and flavor menu within 2 seconds on a mid-range Android tablet on a standard facility Wi-Fi network. Order submission must complete within 1 second.

**Security / Privacy:**
- All resident data (names, room numbers, dietary restrictions) is PHI under HIPAA. Must not be persisted in browser cache, localStorage, or any on-device storage.
- All API calls authenticated and encrypted (TLS 1.2+).
- Audit log required: every order creation, edit, and cancellation must log the acting user, timestamp, and change made.
- SSO integration with facility identity provider; session management must account for shared-device use (e.g., short session timeout or explicit sign-out prompt).

**Accessibility:** WCAG 2.1 AA minimum for the staff-facing ordering UI. Large tap targets (minimum 48×48dp). High-contrast color scheme suitable for glare-prone screens. Readable at arm's length. Minimal text — icon + label patterns preferred.

**Device constraints:** Primary target is a shared Android tablet (potentially older hardware, Android 8+). Must function acceptably on lower-end devices. No native app install assumed — web-based or PWA preferred to simplify deployment across facilities.

**Scalability:** Initial deployment is single-facility pilot. Architecture should not preclude multi-facility expansion, but v1 does not need to be multi-tenant.

---

## Out of Scope (v1)

- **Fulfillment tracking:** No confirmation that a resident actually received their ice cream. The app is an ordering tool only.
- **Resident-facing UI:** Residents do not interact with the app directly.
- **Family or guardian ordering:** Only facility staff can place orders.
- **Inventory management:** The app does not track ice cream stock levels; availability is manually set by the coordinator.
- **Payment or billing integration:** Orders are not connected to billing systems.
- **Multiple deliveries per day:** One delivery window per day. Multi-delivery scheduling is not supported.
- **Reporting and analytics dashboard:** Basic audit logging is required for HIPAA, but no analytics UI in v1.
- **Native mobile app:** Web-based or PWA only for v1 to simplify deployment.

---

## Open Questions

| Question | Owner | Due | Resolution |
|----------|-------|-----|------------|
| What is the specific resident management system/EHR in use? What integration method is available (REST API, HL7 FHIR, database read, export file)? | Engineering + Facility IT | Before architecture | Unresolved |
| What SSO provider does the facility use (SAML, OAuth/OIDC, Active Directory)? Is the same identity provider used across all facilities targeted for expansion? | Engineering + Facility IT | Before architecture | Unresolved |
| Who is the HIPAA Security Officer responsible for signing off on the data handling approach? Is a Business Associate Agreement (BAA) required with the software vendor? | PM + Legal/Compliance | Before development starts | Unresolved |
| How are wing/unit assignments stored in the resident management system — can they be used to scope the staff view, or does this need a separate configuration? | Engineering | Discovery | Unresolved |
| What is the configurable ordering window — is 8am–1pm a reasonable default, or does this vary significantly by facility? | PM + Pilot Facility | Pilot setup | Unresolved |

---

## Appendix

**Emotional context:** The product's core insight is that ice cream is a memory trigger for residents with dementia — a reliable pathway to joy in an otherwise difficult daily experience. This should influence the confirmation screen design (delight, not utility) and the overall product tone. The app is not just an efficiency tool; it is a care tool.

**Silent failure mode:** The most important problem this solves is invisible. When orders are verbal or paper-based, a forgotten order produces no complaint — the resident simply doesn't get their ice cream. The absence of evidence is not evidence of a working system. This framing should inform how success metrics are communicated to facility leadership.
