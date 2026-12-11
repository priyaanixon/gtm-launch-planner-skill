---
name: gtm-launch-planner
description: Turn a feature spec and launch tier (Tier 1, 2, or 3) into a scaled GTM checklist, internal sales brief, changelog note, and customer announcement plan.
---

# Tiered GTM Launch Planner & Readiness Kit

## Step 1: Load tier rules and audit the spec
1. Read `context/launch-tiers.md` and `context/product-context.md` if available. If either is missing, proceed but flag it in the readiness check.
2. Read the feature spec.
   - **Ask up to 2 short questions first if:** the spec is missing **who gets access** (plan tier / role), **what problem it solves**, or **the launch date / availability**.
   - **Do not ask** if the spec is sufficient — make a reasonable call and note it.
3. **Confirm or recommend the tier** using `context/launch-tiers.md`. Record the decision and its basis:
   - **Stated tier in spec** → use it. Don't upgrade it quietly.
   - **No tier stated** → ask. Do not infer one from how exciting the feature sounds.
   - **Mismatch** (e.g., Tier 1 requested for a minor UI tweak) → flag it in one or two sentences, explain why Tier 2 or 3 fits better, and **proceed with the user's stated tier unless they change it**. Never downgrade silently.
4. Extract and record before building:
   - **Eligible plans / roles** — exactly who gets access, stated in the spec.
   - **The problem it solves** — one sentence, from the spec.
   - **Availability date(s)** — beta vs. GA if both exist. Tag anything not explicitly stated.
   - **Known limitations, plan gating, and support edge cases** — from the spec. If none stated, say so; don't infer an absence of limitations.
   - **Proof present** — metrics or outcomes stated in the spec. If none, say "no proof in spec."

## Step 2: Build the 3 deliverables (scaled to tier)
Follow the matching template for each section. **Tier determines scope — do not add Tier 1 assets to a Tier 2 plan**, even if they seem cheap.

1. **GTM Readiness Checklist** (`templates/gtm-checklist.md`): owners, pre-launch enablement, launch-day actions, and a 14-day post-launch adoption metric.
   - Every action line needs an owner or `[CONFIRM WITH PM]`.
   - Every date must come from the spec; if not stated, `[CONFIRM WITH PM: target date]`.

2. **Internal Sales & CS Brief** (`templates/sales-brief.md`): 30-second pitch, eligible plans, setup effort, known limitations, and customer Q&A.
   - **Known limitations section is mandatory.** If the spec states none, write "None stated in spec — verify with PM before publishing" rather than omitting it.
   - Plan gating must be stated exactly as the spec defines it. Never soften "Enterprise-only" into "available to larger plans."
   - Customer Q&A should answer the top three questions support will get in week one, with `[CONFIRM WITH PM]` where the spec is silent.

3. **Customer Comms & Changelog** (`templates/customer-comms.md`): scaled by tier.
   - **Tier 3:** changelog entry + in-app tooltip copy only.
   - **Tier 2:** changelog entry + segmented customer email + 1 social post.
   - **Tier 1:** changelog entry + customer email + blog/landing page hook + 3-post social rollout.
   - **No forward-looking commitments.** Never write "will ship," "is launching," or "available on X" for anything not confirmed in the spec.
   - **Plan gating appears in every asset that mentions the feature.** A benefit statement that implies universal availability is a support problem waiting to happen.

## Step 3: Output
- **In Claude web / Projects:** Return all 3 deliverables plus the readiness check in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[launch-slug]/`:
  - `01-gtm-checklist.md`
  - `02-sales-brief.md`
  - `03-customer-comms.md`
  - `00-readiness-check.md` (the Step 4 check, written to file)

## Step 4: PMM readiness check
Before finishing, verify and record:
- **Tier decision:** state the tier, its basis (stated / recommended / flagged mismatch), and any override.
- **Plan gating and permissions:** every asset states who gets access. Quote any place where access language is ambiguous.
- **Limitations:** the sales brief has a limitations section, and it isn't empty or vague. List what's in it.
- **Missing details:** count and list every `[CONFIRM WITH PM]` tag — engineering dates, pricing, beta/GA scope.
- **Forward-looking language:** scan for "will ship," "is launching," "available on." Quote any and rewrite as `[CONFIRM WITH PM]`.
- **Tag counts:** sourced vs. `[CONFIRM WITH PM]` vs. assumed. If more than half the operational details are unconfirmed, the plan is a draft, not a launch plan — say so.
- **The 2 recommendations:**
  1. **Highest-leverage enablement action before launch day** — and why it's the one that matters most.
  2. **The #1 metric to review two weeks post-launch** — with a target or `[CONFIRM WITH PM: target]`.

## Rules
- **Respect the launch tier.** No Tier 1 assets for Tier 2 or Tier 3 releases unless explicitly overridden — and record the override.
- **No invented proof or dates.** Use only what the spec states. Mark gaps `[CONFIRM WITH PM: specific question]`.
- **Keep internal briefs candid.** Limitations, plan gating, and support edge cases are mandatory, not optional.
- **Flag, don't fill.** When a detail is uncertain, tag it — don't write something plausible.
