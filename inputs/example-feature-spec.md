# Feature Spec: Role-Based Approval Rules for Security Questionnaires

**Requested launch tier:** Tier 2
**Target release date:** 2026-12-18
**Availability:** Growth and Enterprise plans (not Starter)
**PM owner:** Priya K.
**Spec status:** [Draft / Ready for planning — confirm with PM]

## What we built
Previously, any workspace member could mark a security questionnaire answer as "Verified," which led to unreviewed answers slipping into enterprise prospect exports.

With Role-Based Approval Rules:
1. **Required sign-off:** Workspace Admins can require sign-off from specific owners (e.g., Security Lead for SOC 2 questions, VP Eng for architecture questions) before a questionnaire can be exported.
2. **Slack DM approvals:** Reviewers get an automatic Slack DM with a direct link to approve or edit flagged answers without opening the full dashboard.
3. **Audit log tab:** Exported spreadsheets now include an audit log tab showing who approved each section and when.

## Availability detail
- **Plans:** Growth and Enterprise. Not available on Starter.
- **Roles required:** [Which roles can configure approval rules? Admin only, or Admin + custom?] — `[CONFIRM WITH PM: role permissions matrix]`
- **Default state:** [On by default, or opt-in per workspace?] — `[CONFIRM WITH PM: default on/off]`
- **Existing workspaces:** [Does this apply retroactively, or only to new questionnaires?] — `[CONFIRM WITH PM: migration behavior]`
- **Beta cohort:** [Is there a beta group, and are they included in GA?] — `[CONFIRM WITH PM]`

## Known limitations
- **Slack dependency:** Slack DM approvals require the workspace Slack app to be connected; email-only notifications are not supported in v1.
  - *Rep-facing line:* "Approvals run through Slack in v1 — if your team isn't on Slack, you'll approve in the dashboard instead."
- **No custom chains in v1:** Custom approval chains per customer industry are planned for Q1.
  - *Rep-facing line:* "Custom approval chains are coming, but v1 uses a single approval rule per answer type."
  - *Do not promise Q1 in customer comms* — it's a plan, not a commitment.
- **Not stated in spec (verify before pitching):** behavior when a required approver leaves the workspace; what happens to in-flight questionnaires when a rule changes; audit log retention period. — `[CONFIRM WITH PM]`

## Why it matters (from support & sales calls)
Enterprise prospects on Growth/Enterprise plans told AEs their legal and InfoSec teams wouldn't trust auto-filled answers without a clear approval trail.

**Proof present in spec:**
- **Qualitative:** "Legal and InfoSec teams wouldn't trust auto-filled answers without a clear approval trail" — stated by prospects, source is AEs. *No number attached.*
- **Not in spec:** any metric on unreviewed answers slipping through, export volume, deal size, or time saved. → `[PROOF NEEDED]`

## Success metric
- **Primary metric:** [e.g., % of Growth/Enterprise workspaces that enable approval rules within 14 days] — `[CONFIRM WITH PM: target]`
- **Secondary signal:** [e.g., reduction in support tickets about unreviewed answers] — `[CONFIRM WITH PM: baseline]`

## Launch risks
- **Support load:** Every export with a pending approval could generate a "why can't I export?" ticket. Support needs an answer for this before ship.
- **Slack dependency:** Customers without the Slack app get a degraded experience. This needs to be clear in the changelog and email, not just the brief.
- **Rule misconfiguration:** If an admin sets up a rule with no approver assigned, questionnaires could stall. `[CONFIRM WITH PM: what happens here?]`
- **Audit log accuracy:** An audit log that's wrong is worse than none. `[CONFIRM WITH PM: has this been tested with edge cases — approver changes, re-exports?]`

## Tier assessment
**Requested: Tier 2.** Assessment against `context/launch-tiers.md`:
- Solves a top customer request (enterprise legal/InfoSec trust) — ✅ Tier 2 criterion met.
- Deepens adoption for a key persona (Security Lead, VP Eng) — ✅
- Does **not** change overall product positioning or open a new revenue stream — ✅ not Tier 1.
- **Recommendation: Tier 2 is correct.** No override needed.

## Open items for PM
Every `[CONFIRM WITH PM]` above, collected:
- Role permissions matrix — who can configure rules?
- Default on/off for existing workspaces?
- Migration behavior for in-flight questionnaires?
- Beta cohort included in GA?
- Behavior when a required approver leaves?
- Audit log retention period?
- What happens when a rule has no approver assigned?
- Success metric target and baseline?
