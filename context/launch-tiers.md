# Launch Tier Definitions

Read on every run by the gtm-launch-planner skill. **Tier is an input, not a judgment call** — if the spec doesn't state one, ask. Never infer a tier from how exciting the feature sounds.

## How to classify
Work top-down. The first tier whose criteria fully match wins.

1. **Does it open a new revenue stream, unlock an enterprise requirement, or change daily value for 50%+ of users?** → **Tier 1**
2. **Does it solve a top-5 customer request or deepen adoption for a key persona, without changing overall positioning?** → **Tier 2**
3. **Does it reduce friction for existing users, with no new pricing or sales pitch?** → **Tier 3**

**If it matches none**, the feature isn't ready to plan — flag it and ask what problem it solves.

**If it matches two tiers**, take the lower one and record why. Tier inflation is the most common planning failure; when in doubt, tier down and let the user upgrade explicitly.

## Tier 1: Major Launch (new product, new ICP, or core workflow shift)
- **Criteria:** Opens a new revenue stream, unlocks an enterprise requirement, or changes daily value for 50%+ of users.
- **Timeline:** 3–4 weeks prep.
- **Channels:**
  - Dedicated landing page / blog post
  - Customer email blast
  - In-app modal
  - Live sales/CS training
  - Social campaign
  - Optional: webinar or PR
- **Sales & CS:** Live training, updated battlecard, new objection handlers, Q&A doc.
- **Success metric:** [Adoption/activation target] — `[CONFIRM WITH PM: target]`
- **What can go wrong:** Support load spike, onboarding backlog, scaling issues under launch traffic.
- **Override rule:** Requires an explicit, recorded override to run at Tier 2 scope.

## Tier 2: Feature Launch (meaningful expansion for a specific segment)
- **Criteria:** Solves a top-5 customer request or deepens adoption for a key persona, without changing overall product positioning.
- **Timeline:** 1–2 weeks prep.
- **Channels:**
  - Changelog entry
  - Segmented email to affected users
  - Async Loom/Slack brief for Sales & CS
  - 1–2 social posts
  - Help doc update
- **Sales & CS:** Async brief only. No live training unless requested.
- **Success metric:** [Segment adoption target] — `[CONFIRM WITH PM: target]`
- **What can go wrong:** Segmented email goes to the wrong segment; help doc ships late; reps don't see the async brief.
- **Override rule:** A Tier 2 request for Tier 1 assets (e.g., a landing page) is a scope change — flag it, don't add it quietly.

## Tier 3: Minor Release (quality-of-life improvement, UI polish, small integration)
- **Criteria:** Reduces friction for existing users; no new pricing or sales pitch needed.
- **Timeline:** 2–3 days prep.
- **Channels:**
  - Public changelog entry
  - Short Slack update in `#product-updates`
  - Optional in-app tooltip
  - **No email blast, no social campaign.**
- **Sales & CS:** None required. Changelog is the brief.
- **Success metric:** [Friction metric or support-ticket volume] — `[CONFIRM WITH PM: target]`
- **What can go wrong:** A "minor" release that breaks a workflow; a changelog entry that omits plan gating.
- **Override rule:** A Tier 3 request for a customer email is Tier 2 scope — flag it.

## Asset matrix
What each tier gets. If an asset isn't listed for the tier, it doesn't ship at that tier.

| Asset | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Changelog entry | ✅ | ✅ | ✅ |
| In-app tooltip / modal | ✅ (modal) | Optional | Optional |
| Customer email | ✅ (blast) | ✅ (segmented) | ❌ |
| Landing page / blog | ✅ | ❌ | ❌ |
| Social posts | ✅ (3-post rollout) | 1–2 | ❌ |
| Live sales/CS training | ✅ | ❌ | ❌ |
| Async sales/CS brief | ✅ | ✅ | ❌ |
| Help doc update | ✅ | ✅ | Optional |
| Webinar / PR | Optional | ❌ | ❌ |

## What does *not* change by tier
These are required at every tier, including Tier 3. A launch plan missing any of them is incomplete regardless of scope.

- **Plan gating and eligibility stated explicitly.** Who gets access, on which plan.
- **Known limitations named in the internal brief.** Silence is not "no limitations."
- **Rollback or kill-switch plan** if the feature needs to be disabled.
- **Support has the answers to the top three week-one questions.**
- **No forward-looking commitments** not confirmed in the spec.

## Common misclassifications
- **"It's a big deal internally" ≠ Tier 1.** Internal excitement isn't a criterion. New revenue, enterprise requirement, or 50%+ daily-value change is.
- **"It's small but strategic" ≠ automatically Tier 2.** If it doesn't solve a top-5 request or deepen a key persona's adoption, it's Tier 3 with a note.
- **"Sales will want to talk about it" ≠ Tier 1.** Every feature has a sales angle. That's not the test.
- **"We already built the landing page" ≠ Tier 1.** Sunk work doesn't upgrade the tier.
