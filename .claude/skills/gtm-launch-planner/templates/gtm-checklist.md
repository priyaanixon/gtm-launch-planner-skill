# GTM Readiness Checklist: [Feature / Launch Name]

- **Launch tier:** [Tier 1 / Tier 2 / Tier 3] — *basis:* [stated in spec / recommended / override recorded]
- **Target ship date:** [Date or `[CONFIRM WITH PM: target date]`]
- **Primary goal / success metric:** [e.g., 25% of Growth workspaces activate within 14 days — or `[CONFIRM WITH PM: target]`]
- **Support channel for week-one questions:** [e.g., `#support-escalations`]
- **Rollback plan:** [Feature flag name / how to disable / who decides — or "not applicable" if no flag]

> **Tier rule:** tasks marked **[T1/T2]** ship at those tiers only. Tasks with no marker are required at **every** tier, including Tier 3. A checklist missing an unmarked task is incomplete regardless of scope.

## Pre-launch (T-minus)

| Task | Tier | Owner | Status | Notes |
|---|---|---|---|---|
| Confirm plan gating & permissions | All | PM / PMM | [ ] | [Exact plan language from spec] |
| Confirm support has answers to top 3 week-one questions | All | Support / PMM | [ ] | [List the 3 questions] |
| Publish help center doc & GIF | All | Support / PMM | [ ] | [Link slot] |
| Draft changelog entry | All | PMM | [ ] | [Review before ship] |
| Confirm rollback / kill-switch works | All | Eng | [ ] | [Flag name, who flips it] |
| Share internal brief in `#sales-enablement` | All | PMM | [ ] | [Async Loom or live walkthrough] |
| QA in-app announcement / changelog draft | All | PMM | [ ] | [Check copy, links, plan gating] |
| Hold live sales/CS training | **[T1]** | PMM / Sales | [ ] | [Date, recording link] |
| Build dedicated landing page / blog post | **[T1]** | PMM | [ ] | [URL slot] |
| Draft social campaign (3 posts) | **[T1]** | Social / PMM | [ ] | [Copy bank link] |

## Launch day

| Task | Tier | Owner | Status | Notes |
|---|---|---|---|---|
| Publish changelog entry | All | PMM | [ ] | [Live on ship] |
| Post Slack update in `#product-updates` | All | PMM | [ ] | [One-liner + link] |
| Send customer comms | **[T1/T2]** | PMM / Lifecycle | [ ] | [Segment: active admins / target persona] |
| Post external announcement | **[T1/T2]** | Social / PMM | [ ] | [Channel — 3 posts T1, 1–2 T2] |
| Confirm feature flag at intended rollout % | All | Eng | [ ] | [e.g., 10% → 100%] |
| Publish in-app tooltip / modal | **[T1/T2]** | Eng / PMM | [ ] | [Tooltip copy link] |

## Post-launch (Day +14)

| Check | Owner | Notes |
|---|---|---|
| **Adoption check:** [metric to pull] | PMM | [Target vs. actual — `[CONFIRM WITH PM: target]`] |
| **Support ticket volume:** top 3 ticket themes | Support | [Compare to baseline; flag anything unexpected] |
| **Sales/CS feedback:** [1 question to ask reps] | PMM | [e.g., "What are prospects asking about this that the brief didn't cover?"] |
| **Rollback review:** did we need to disable or throttle? | Eng | [Yes/no + why] |

## Open items
Every `[CONFIRM WITH PM]` in this plan, listed with the specific question. This section is not optional — if it's empty, confirm the plan is fully sourced.

- `[CONFIRM WITH PM: ...]`
- `[CONFIRM WITH PM: ...]`
