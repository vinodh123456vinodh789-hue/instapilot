# InstaPilot — Instagram Manager Skill for Claude

InstaPilot is an open-source **Claude Skill** that helps creators and small teams plan and manage Instagram content workflows.

## What it does

- Profile and bio audit from information you provide
- Content pillars and practical growth strategy
- Reels scripts, shot lists, hooks, captions, and cover text
- Story and carousel ideas
- Weekly/monthly content calendars
- Hashtag and keyword suggestions
- Instagram Insights interpretation from user-provided metrics
- Ethical, measurable growth experiments

## What it does not do

This repository contains a standalone Skill, not an Instagram automation app or API integration. It does not log in to Instagram, publish or schedule posts, access private analytics, send DMs, or modify account settings. Those actions require separate authorized integrations and explicit user approval.

It does not promise followers, reach, virality, or income.

## Install in Claude

1. Download this repository as a ZIP from GitHub, or download the ZIP release.
2. For Claude.ai custom Skills, package the `instapilot/` folder as a ZIP so that `SKILL.md` is at the top level inside that folder.
3. In Claude, open **Settings → Capabilities** (the exact menu label can vary), find Skills, and upload/enable the ZIP if your plan and workspace support custom Skills.
4. Start a new chat and try: `Create a 7-day Instagram content plan for my account.`

For Claude Code, place the `instapilot/` folder in the appropriate Skills directory as described in Anthropic's documentation.

## Repository structure

```text
instapilot/
├── instapilot/
│   └── SKILL.md
├── examples/
│   └── sample-content-plan.md
├── templates/
│   ├── content-calendar.csv
│   └── account-brief.md
├── tests/
│   └── evaluation-cases.md
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

## Quick test

Ask Claude:
> My account is about Telugu beginner-friendly coding. Build a 7-day plan with 3 Reels, 2 carousels, and daily Stories. Keep production realistic for one person.

Check that the result is specific, realistic, and does not claim to publish anything automatically.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please report issues with clear examples and avoid sharing private account credentials or personal analytics without removing sensitive information.

## License

MIT. See [LICENSE](LICENSE).

## Official references

- [Anthropic Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Anthropic Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
