---
name: suggest-features
description: Propose the most valuable new features for the current project, ranked and spread across its product areas, then offer to file the chosen ones as GitHub issues. Use when the user says "suggest features", "what should we build next", "feature ideas", or /suggest-features.
---

# Suggest features

Produce a ranked list of feature ideas for this project, grounded in what it
does today, then let the user pick which ones become GitHub issues. Issues are
created only for the features the user picks.

Args (optional, `$ARGUMENTS`): a count and/or a focus (e.g. `5`, `revenue`,
`mobile`, `5 low effort`, `admin only`). The default count is 10. A focus
narrows the ideas; an area named in the focus overrides the even spread.

## Steps

1. **Ground yourself in the project.** Read the glossary and product docs that
   exist (for example `CONTEXT.md`, `GLOSSARY.md`, `README.md`, `AGENTS.md`)
   and skim the titles in `docs/adr/`. Then read the code to see what is
   already built. Done when you can name:
   - the project's own terms, which every title and description uses;
   - its **areas**: the distinct user-facing parts of the product (for example
     a public site, an admin or staff app, an API, a mobile app). One area is
     fine;
   - its **goals**: the outcomes the docs say the product exists for (more
     sales, less manual work, ...). If the docs state none, use these: clear
     user benefit, less manual work, revenue or retention, reuse of existing
     data;
   - its **constraints**: rules from the glossary and ADRs that an idea must
     respect.

2. **Collect existing issues.** Run
   `gh issue list --state all --limit 200 --json number,title,state`.
   Every idea an open or closed issue already covers is dropped; for a
   near-duplicate, mention its number instead of re-proposing it.

3. **Pick the features, ranked by value** against the goals. Spread them evenly
   across the areas unless the focus says otherwise. Prefer ideas that reuse
   existing data and patterns. Each idea is something the code does not do
   yet; check the code when unsure. When an idea conflicts with a constraint,
   note the conflict for step 4.

4. **Present the list in chat as one markdown table**, a row per feature in
   rank order, with these columns:

   | # | Feature | Area | Why it matters | Effort | Builds on |
   | --- | --- | --- | --- | --- | --- |

   - **Feature**: issue-ready title in the project's terms, written as
     `<Feature area>: <imperative title>`. The prefix names the product
     feature the idea touches, in the project's own words (for example
     `Portal Invitation: Offer a QR code for the guest link`). It is narrower
     than the Area column, which names the user-facing part of the product.
   - **Why it matters**: one short sentence tied to a goal
   - **Effort**: low / medium / high
   - **Builds on**: the existing feature, data or file it reuses

   Keep every cell to one line so the table stays scannable. Put duplicate
   notes and constraint conflicts in a short list under the table.

5. **Ask which features to file**, then wait for the answer.
   - With `AskUserQuestion` available: split the features across at most 4
     questions with `multiSelect: true`, at most 4 options each, in list order
     (10 features → 4 + 3 + 3). Each option's `label` is the number plus a
     short title (`3. Possible matches tab`, about 5 words); its `description`
     is `<area>, <effort>: <why it matters>`. `header` is a chip like
     `Features 1-4`; the question reads "Which of features 1-4 should become
     GitHub issues?". Empty answers across every question mean none, and the
     built-in "Other" lets the user type "all". The selections across all
     questions are the chosen subset.
   - Without it: ask in chat for the numbers to file (`all`, `1,3,7` or
     `none`).

6. **File the chosen issues.** With none chosen, say so and stop. If the
   project's issue-tracker doc (for example `docs/agents/issue-tracker.md`)
   names a tracker other than GitHub, say this skill files only on GitHub and
   stop; the list in chat stands. Otherwise:
   - **Labels**: run `gh label list` and use only labels it shows. If the
     project maps triage roles to labels (for example
     `docs/agents/triage-labels.md`), apply its `needs-triage` label and
     follow its issue-tracker doc. Add `enhancement` and an area label when
     they exist. Triage outcomes such as `ready-for-agent` or
     `ready-for-human` stay with the maintainer.
   - **Title**: the Feature title from the table, keeping its
     `<Feature area>: ` prefix.
   - **Body**: the template below, passed with
     `gh issue create --title "..." --body "$(cat <<'EOF' ... EOF)"`.
   - Create one issue per chosen feature. Done when every chosen feature has
     an issue; reply with each issue's number and link.

## Issue template

```markdown
## Description

<Who needs this, what they need, and why it matters. One short paragraph,
ending with the area, the rough effort, and what it builds on.>

## Acceptance Criteria

- [ ] <Expected user-visible behavior>
- [ ] <Expected user-visible behavior>
- [ ] <Important edge case or permission, if relevant>

## Out of Scope

- <Related work deliberately left out>

## Open Questions

- <Missing decision that would change the feature, including any constraint
  conflict from step 3>
```

Every acceptance criterion is a behavior someone could observe and test. Omit
Out of Scope or Open Questions when it would be empty.

## Guardrails

- Creating issues is outward-facing: file only after the user's selection (or
  an explicit yes in chat), and only the features chosen.
- Existing issues stay untouched: no closing, editing or commenting.
- This skill only proposes and files issues; code, commits and pushes are out
  of its scope.
