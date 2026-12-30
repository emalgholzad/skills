# Skills

Reusable agent skills for [Claude Code](https://claude.com/claude-code) and
[Codex](https://developers.openai.com/codex). Each skill is a folder with a
`SKILL.md` file under [`skills/`](skills).

## Install

Install everything into the current project:

```bash
npx skills add emalgholzad/skills
```

Install one skill, or install globally for all your projects:

```bash
npx skills add emalgholzad/skills --skill to-pr
npx skills add emalgholzad/skills -g
```

Get the latest versions:

```bash
npx skills update
```

## Requirements

All skills need:

- [Claude Code](https://claude.com/claude-code) or [Codex](https://developers.openai.com/codex).
- [Node.js](https://nodejs.org), for the `npx skills` installer.
- [`git`](https://git-scm.com), with a repository that has a GitHub remote.
- The [GitHub CLI](https://cli.github.com) (`gh`), signed in with `gh auth login`.
  Skills that open PRs or issues need `repo` access.

Per skill:

| Skill | Also needs |
| --- | --- |
| [`spec-issue`](skills/spec-issue/SKILL.md) | The `grill-with-docs`, `grilling`, `domain-modeling`, `to-spec`, and `to-tickets` skills from [Matt Pocock's skills](https://github.com/mattpocock/skills), GitHub Issues with sub-issues, and a `ready-for-agent` label. A single `GLOSSARY.md` and `docs/adr/` layout. Running several issues at once needs subagents. |
| [`product-discovery`](skills/product-discovery/SKILL.md) | The `research` skill from [Matt Pocock's skills](https://github.com/mattpocock/skills), and web search access. Without `research`, the skill falls back to plain web search. |
| [`suggest-features`](skills/suggest-features/SKILL.md) | A project with docs or code to read. No other skill needed. |
| [`grill-one-by-one`](skills/grill-one-by-one/SKILL.md) | The `AskUserQuestion` tool (Claude Code). |
| [`pr-babysit`](skills/pr-babysit/SKILL.md) | A PR with CI checks on GitHub. |
| [`pr-preview-test`](skills/pr-preview-test/SKILL.md) | A PR with a Vercel preview, and a browser the agent can control, such as the browser pane in the Claude desktop app. The [Vercel CLI](https://vercel.com/docs/cli) is optional: it helps to check whether the preview uses production data. |
| [`to-pr`](skills/to-pr/SKILL.md), [`describe-feature`](skills/describe-feature/SKILL.md), [`comment-cleaner`](skills/comment-cleaner/SKILL.md) | Nothing beyond the list above. |

Several skills also use `AskUserQuestion` for choices when it is available, and
fall back to plain chat questions when it is not.

### Matt Pocock's skills

Install them before using `spec-issue` or `product-discovery`:

```bash
npx skills add mattpocock/skills
```

For `product-discovery` alone, install only the one it uses:

```bash
npx skills add mattpocock/skills --skill research
```

`spec-issue` works without further setup. Run `/setup-matt-pocock-skills` in a
repository if it uses its own label names or rules for labelling tickets.

## Skills

| Skill | What it does |
| --- | --- |
| [`spec-issue`](skills/spec-issue/SKILL.md) | Autonomously turn GitHub issues into specs and linked implementation tickets. Requires Matt Pocock's planning skills. |
| [`to-pr`](skills/to-pr/SKILL.md) | Commit the current diff on a new branch, push, and open a PR. |
| [`pr-babysit`](skills/pr-babysit/SKILL.md) | Watch a PR until CI is green and conflict-free, fixing failures on the way. |
| [`pr-preview-test`](skills/pr-preview-test/SKILL.md) | Click through a PR's Vercel preview in the browser, check that the change works, and report what passed and failed. |
| [`describe-feature`](skills/describe-feature/SKILL.md) | Turn a feature idea into a short GitHub issue draft. |
| [`suggest-features`](skills/suggest-features/SKILL.md) | Propose the most valuable next features for a project and file the ones you pick as GitHub issues. |
| [`product-discovery`](skills/product-discovery/SKILL.md) | Research competitors' similar tools, compare them with your project, and propose the most valuable gaps as GitHub issues you pick. |
| [`comment-cleaner`](skills/comment-cleaner/SKILL.md) | Audit comments, refactor away the workarounds they hide, and move real knowledge into tests or ADRs. |
| [`grill-one-by-one`](skills/grill-one-by-one/SKILL.md) | Interview you one question at a time, in Simplified Technical English. |

## License

[MIT](LICENSE)
