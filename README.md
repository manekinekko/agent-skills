# Agent Skills

_A curated collection of personal [Agent Skills](https://agentskills.io) I use in my daily workflows._

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./LICENSE)

[Skills](#skills) • [Installation](#installation) • [Usage](#usage)

This repository hosts a set of reusable skills for AI coding agents (Claude Code, Codex, GitHub Copilot, Cursor, OpenCode, and many others). Each skill packages procedural knowledge, references, and sometimes scripts to help an agent perform a specific task reliably and consistently.

## Skills

| Skill | Description |
|-------|-------------|
| [`screen-capture`](./.agents/skills/screen-capture/SKILL.md) | Produce reviewer-ready UX walkthrough videos and per-screen screenshots for a running web app |
| [`docker-to-podman`](./.agents/skills/docker-to-podman/SKILL.md) | Migrate a macOS (Apple Silicon) machine from Docker Desktop to Podman while keeping `docker`/`docker compose` working, with fixes for the common cutover failures |
| [`pr-review`](./.agents/skills/pr-review/SKILL.md) | Review a pull request safely and thoroughly — security, UX, data-model, infra, API compatibility, migrations, testing, and docs lenses — recording findings as inline PR comments and tracking issues (read-only on the code) |
| [`oss-pr-review`](./.agents/skills/oss-pr-review/SKILL.md) | Maintainer-grade review of open-source PRs and PR stacks: read-only by default, pinned to exact SHAs, evidence-backed findings with severity and confidence, local reports, video walkthroughs for UI changes, and kind review comments published only with your approval |

## Installation

These skills are designed to be installed with the [`skills`](https://github.com/vercel-labs/skills) CLI, which works with [50+ agents](https://github.com/vercel-labs/skills#supported-agents) including Claude Code, Codex, GitHub Copilot, Cursor, and OpenCode.

### Install everything

Install all skills from this repository into the current project:

```bash
npx skills add manekinekko/agent-skills
```

Or install them globally (available across all your projects):

```bash
npx skills add manekinekko/agent-skills -g
```

### Install a single skill

Pick only the ones you need:

```bash
npx skills add manekinekko/agent-skills --skill screen-capture
```

### Install the `oss-pr-review` skill

Install it globally so it applies to every repository you review:

```bash
npx skills add manekinekko/agent-skills --skill oss-pr-review -g
```

For UI and UX changes, `oss-pr-review` records a short walkthrough video with the [`screen-capture`](./.agents/skills/screen-capture/SKILL.md) skill, so install both:

```bash
npx skills add manekinekko/agent-skills --skill oss-pr-review --skill screen-capture -g
```

To install it for a single repository only, run the same command without `-g` from that repository's root.

<details>
<summary>Manual installation (without the <code>skills</code> CLI)</summary>

Copy the skill directory into the location your agent reads skills from, for example:

```bash
git clone --depth 1 https://github.com/manekinekko/agent-skills.git /tmp/agent-skills
cp -R /tmp/agent-skills/.agents/skills/oss-pr-review ~/.copilot/skills/   # GitHub Copilot CLI
cp -R /tmp/agent-skills/.agents/skills/oss-pr-review ~/.claude/skills/    # Claude Code
cp -R /tmp/agent-skills/.agents/skills/oss-pr-review ~/.agents/skills/    # agents using the .agents convention
```

Copy `screen-capture` the same way if you want UI walkthroughs. Restart your agent session afterwards so it discovers the new skill.

</details>

**Choosing between `pr-review` and `oss-pr-review`:** both trigger on requests like _"review this PR"_. `pr-review` is a lighter, lens-based review that records findings as inline comments and tracking issues. `oss-pr-review` is the stricter maintainer workflow: nothing is published without your approval, every finding carries evidence and a confidence score, stacks are reviewed layer by layer, and UI changes get a local preview and video. If you install both, tell your agent which one to use, or install only one.

**Per-repository profiles:** for repositories you review often, add `references/repos/<owner>-<repo>.md` to your installed copy of `oss-pr-review`, starting from [`repo-profile-template.md`](./.agents/skills/oss-pr-review/references/repo-profile-template.md). The skill loads it automatically for PRs in that repository.

### Browse before installing

```bash
npx skills add manekinekko/agent-skills --list
```

> **Note:** The `skills` CLI installs skills into the convention expected by each target agent (e.g. `.claude/skills/` for Claude Code, `~/.copilot/skills/` for Copilot CLI). See the [CLI README](https://github.com/vercel-labs/skills#installation-scope) for the full list of locations.

## Usage

Once installed, your agent will automatically discover the skills and trigger them when the conversation matches a skill's `description`. You don't need to invoke them manually — just describe what you want and the agent will pick the right skill.

A few examples:

- _"Record a walkthrough of the new UI"_ → triggers [`screen-capture`](./.agents/skills/screen-capture/SKILL.md)
- _"Capture screenshots for the PR"_ → triggers [`screen-capture`](./.agents/skills/screen-capture/SKILL.md)
- _"Make a demo video of the app"_ → triggers [`screen-capture`](./.agents/skills/screen-capture/SKILL.md)
- _"Uninstall Docker Desktop and move me to Podman"_ → triggers [`docker-to-podman`](./.agents/skills/docker-to-podman/SKILL.md)
- _"My compose build fails with exit status 137 on Podman"_ → triggers [`docker-to-podman`](./.agents/skills/docker-to-podman/SKILL.md)
- _"Review PR #42 and give me a report, don't publish anything"_ → triggers [`oss-pr-review`](./.agents/skills/oss-pr-review/SKILL.md)
- _"Review this PR stack and check for security issues and CVEs"_ → triggers [`oss-pr-review`](./.agents/skills/oss-pr-review/SKILL.md)
- _"Which contributor PRs need a reply?"_ → triggers [`oss-pr-review`](./.agents/skills/oss-pr-review/SKILL.md)
- _"Review this PR"_ / _"Do a security audit of this PR"_ → triggers [`pr-review`](./.agents/skills/pr-review/SKILL.md)
- _"Flag these findings as inline comments and open a tracking issue"_ → triggers [`pr-review`](./.agents/skills/pr-review/SKILL.md)

> **Tip:** Most coding agents also support invoking skills with slash commands (e.g. `/screen-capture`).

## License

All skills in this repository are licensed under the [MIT License](./LICENSE).
