# Customer Comms & Changelog: [Feature / Launch Name]

**Tier:** [Tier 1 / Tier 2 / Tier 3] — *basis:* [stated in spec / override recorded]
**Eligible plans:** [Exact plan language from spec — appears in every asset below]
**Ship date:** [Date or `[CONFIRM WITH PM: target date]`]
**Help doc:** [URL or `[CONFIRM WITH PM: link]`]

> **Rules for every asset on this page:**
> - **Plan gating appears in every asset that mentions the feature.** Never imply universal availability for a gated feature.
> - **No forward-looking commitments.** Never write "will ship," "is launching," or "available on X" for anything not confirmed in the spec.
> - **No banned words.** See `context/brand-voice.md`. No "revolutionary," "game-changing," "seamless."
> - **Assets not listed for this tier do not ship.** See the tier matrix in `context/launch-tiers.md`.

---

## 1. Public changelog entry (all tiers)
- **Title:** [Action-oriented title under 60 chars]
- **Tag:** [New / Improved / Integration]
- **Plan gating line:** [e.g., "Available on Growth and Enterprise plans" — required if gated]
- **Body (60–90 words):**
  [1 sentence on the problem fixed → 2 bullets on what you can do now → 1 sentence on how to turn it on + help doc link.]
- **Read-aloud test:** does it sound like a person wrote it, or a release note generator?

## 2. In-app tooltip / banner copy
*Required at Tier 1 (modal). Optional at Tiers 2–3.*

- **Headline (max 45 chars):** [Short hook]
- **Body (max 110 chars):** [What it does + where to click]
- **CTA button:** [e.g., Try it now]
- **Plan gating note:** [If the tooltip only shows to eligible plans, say so — or confirm it's suppressed for ineligible users]
- **Dismiss behavior:** [Can users dismiss it? Does it return? — `[CONFIRM WITH PM]` if unknown]

## 3. Customer announcement email (Tier 1 & Tier 2 only)
*Tier 3: skip this section entirely — write "Skipped per Tier 3 rules."*

- **Target segment:** [Who receives this — never "all contacts" by default]
  - *Why this segment:* [e.g., "Active admins on Growth+ plans who've used the related workflow in the last 30 days"]
  - *Exclusions:* [e.g., churned accounts, ineligible plans, recent support escalations]
- **Subject line:** [Under 45 chars, plain and specific]
- **Preview text:** [Under 80 chars — extends the subject, doesn't repeat it]
- **Body:**
  [Short personal note: what changed, 2 concrete use cases, screenshot/GIF placeholder, single CTA to try it or read the guide.]
- **Plan gating:** [Stated explicitly in the body — not buried in a footnote]
- **CTA:** [One CTA only — same wording as the in-app button where possible]
- **Send timing:** [e.g., ship day, T+2 hours, next digest — and why]

## 4. External rollout plan (scaled to tier)
- **Tier 3:** Skipped per Tier 3 rules.
- **Tier 2:** 1 LinkedIn/X post focused on the user workflow.
  - **Draft:** [Hook + one workflow + link]
  - **Plan gating:** [Mentioned in the post or the reply — say which]
- **Tier 1:** Blog hook + 3-post social sequence across launch week.
  - **Blog hook:** [Headline + 2-sentence promise]
  - **Post 1:** [Hook + core benefit]
  - **Post 2:** [Use case or proof]
  - **Post 3:** [CTA + link]
  - **Plan gating:** [Where it appears — blog, each post, or a linked reply]

---

## Comms QA checklist
Before this page ships, confirm:
- [ ] Plan gating appears in every asset that mentions the feature (changelog, tooltip, email, social)
- [ ] No "will ship," "is launching," or "available on" for anything not confirmed in the spec
- [ ] No banned words from `context/brand-voice.md`
- [ ] Email segment is named and has exclusions (not "all contacts")
- [ ] Email CTA wording matches the in-app button
- [ ] Help doc link resolves (or is tagged `[CONFIRM WITH PM]`)
- [ ] Every asset listed here matches the tier matrix — nothing extra, nothing missing
- [ ] `[CONFIRM WITH PM]` items collected in one list below

## Open items
- `[CONFIRM WITH PM: ...]`
- `[CONFIRM WITH PM: ...]`
