
# Tiered GTM Launch Planner & Readiness Kit (Claude)

Turn a raw product spec and launch tier (Tier 1, Tier 2, or Tier 3) into a right-sized GTM checklist, internal sales/CS brief, changelog entry, and customer announcement plan.

## What you get
- **GTM readiness checklist** — tier-scaled tasks with owners, launch-day actions, a rollback step, and a 14-day post-launch check.
- **Internal sales & CS brief** — 30-second pitch, exact plan gating, mandatory limitations section, top objections, and week-one support Q&A.
- **Customer comms & changelog** — tier-appropriate changelog entry, in-app copy, segmented email, and social rollout — with plan gating in every asset.
- **A readiness check** — tier assessment, forward-looking-language scan, tag counts, and two recommendations, saved as `00-readiness-check.md`.
- **Tier discipline** — a Tier 3 launch gets Tier 3 assets, even if the feature is internally exciting. Upgrades require an explicit, recorded override.

## What this showcases (Product Marketing)
- **Launch tier discipline:** Scales effort to business impact so minor updates don't trigger heavyweight launch theater — and flags when a spec's tier doesn't match its scope.
- **Cross-functional alignment:** Gives Sales, CS, and Support clear talk tracks and edge cases before customers see the feature — including a mandatory limitations section so reps aren't blindsided.
- **Outcome-led release comms:** Translates engineering specs into clear buyer value and adoption steps, with no forward-looking promises the spec can't back.
- **Operational honesty:** Every unconfirmed detail is tagged `[CONFIRM WITH PM]` rather than guessed, and the plan's open items are collected in one list.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/launch-tiers.md` and `context/product-context.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Tiered GTM Launch Planner`.
2. Open `.claude/skills/gtm-launch-planner/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/launch-tiers.md`
   - `context/product-context.md`
   - All 3 files inside `.claude/skills/gtm-launch-planner/templates/`
4. Start a chat in that project and paste a feature spec + target tier (or test with `inputs/example-feature-spec.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the three templates into a normal chat along with your spec — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/gtm-launch-planner-skill.git
   cd gtm-launch-planner-skill
