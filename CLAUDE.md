# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Launch tier discipline
- **Respect the assigned tier.** Never generate Tier 1 assets (PR, launch video, webinar, exec blog) for a Tier 2 or Tier 3 release unless the user explicitly overrides the tier — and when they do, record the override and who approved it.
- **Tier is an input, not a judgment call.** If the spec doesn't state a tier, ask before planning — don't infer one from how exciting the feature sounds.
- **No tier inflation by asset.** Don't sneak a Tier 1 asset into a Tier 2 plan "because it's cheap." Scope is what the tier says it is.
- **Tier downgrades are allowed; upgrades need a reason.** If the spec's scope clearly doesn't support its tier, flag it and propose a downgrade. Proposing an upgrade requires naming the evidence.

## Accuracy
- **No invented proof or dates.** Use only metrics, plan eligibility, availability dates, and pricing stated in the spec.
- **Mark missing operational details `[CONFIRM WITH PM]`** — with the specific question, e.g., `[CONFIRM WITH PM: is the beta cohort included in GA?]`.
- **Distinguish stated from assumed.** "GA on the 15th" (stated) is not the same as "GA in mid-December" (assumed). Tag the second.
- **No forward-looking commitments.** Never write "will ship," "is launching," or "available on X" for anything not confirmed in the spec. Use `[CONFIRM WITH PM]`.
- **Preserve plan gating exactly.** If a feature is Enterprise-only, say so in every asset that mentions it. Don't let a benefit statement imply universal availability.

## Internal brief honesty
- **Keep internal briefs candid.** Always include known limitations, plan gating, and support edge cases in the sales brief so reps aren't blindsided.
- **Name what can go wrong.** Launch risks (scalability, support load, known bugs, missing docs) belong in the brief, not in a separate doc nobody reads.
- **No happy-path-only briefs.** A brief with no limitations section is incomplete — mark it as such rather than shipping it.
- **Support must be able to answer.** Every asset should leave support with the answers to the top three questions a customer will ask in week one.

## Format
- **Match templates.** Keep the exact headings and tables from `.claude/skills/gtm-launch-planner/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.
- **Preserve structure unless asked.** Don't merge sections or "improve" the template's shape mid-task.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save files under `outputs/YYYY-MM-DD-[launch-slug]/`.
- **Always include the readiness/QA check** when the skill defines one — saved as a numbered file in Code/Cowork, or a final section in chat.

## When rules conflict
- **Tier beats enthusiasm.** A great feature at Tier 3 still gets Tier 3 assets. If the team wants more, that's a tier decision to make explicitly, not a planning decision to make quietly.
- **Accuracy beats completeness.** If a template cell would force an unconfirmed date or metric, leave it `[CONFIRM WITH PM]`.
- **Candor beats confidence.** In internal briefs, a limitation named is worth more than a benefit asserted.
- **Scope beats polish.** A complete Tier 2 plan beats a half-finished Tier 1 plan.
