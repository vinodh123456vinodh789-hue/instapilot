# InstaPilot

**An open-source Claude Skill for Instagram content planning and workflow support.**

InstaPilot helps creators and small teams plan Instagram content, draft Reels scripts and captions, organize publishing calendars, and review performance metrics that they provide.

> **Scope:** InstaPilot is a planning and writing assistant. It does not log in to Instagram, publish posts, scrape accounts, access private data, or guarantee follower growth. Any analytics must be supplied by the user.

## Features

- Account and audience brief
- Profile and bio review using information supplied by the user
- Content pillars and practical content strategy
- Reels concepts, hooks, shot lists, scripts, captions, and cover text
- Carousel and Story outlines
- Weekly and monthly content calendars
- Hashtag and keyword brainstorming with relevance checks
- Interpretation of user-provided Instagram Insights
- Ethical, measurable growth experiments
- Repurposing one idea into multiple content formats

## Project structure

```text
instapilot/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
├── instapilot/
│   └── SKILL.md
├── examples/
│   └── sample-content-plan.md
├── templates/
│   ├── account-brief.md
│   └── content-calendar.csv
└── tests/
    └── evaluation-cases.md
```

## Install in Claude

1. Download the repository ZIP from GitHub, or download `instapilot/SKILL.md`.
2. In Claude, open **Customize** / **Settings** and find **Skills** (the exact labels may vary by app and plan).
3. If Skills are available on your account, choose the option to upload or add a skill.
4. Upload the skill package in the format Claude currently accepts. If it requires a ZIP, create a ZIP containing the `instapilot/` folder with `SKILL.md` inside.
5. Enable the skill and test it with one of the prompts below.

Availability and upload options depend on the Claude product, account, and plan. If your account does not show Skills, you can paste the contents of `instapilot/SKILL.md` into a normal Claude conversation as project instructions.

## Example prompts

- "Review my Instagram bio using the account brief I provide. Do not assume facts that are missing."
- "Create a 7-day Reels plan for a beginner cooking account with three posts per week."
- "Turn this topic into a 30-second Reel script, shot list, caption, and cover text."
- "Analyze these Insights numbers and tell me what they do and do not prove."

## Responsible use

- Follow Instagram's current rules and applicable advertising/disclosure requirements.
- Do not buy followers, likes, comments, or engagement.
- Do not use deceptive engagement tactics, spam, or unsolicited mass messaging.
- Do not copy another creator's work. Use references for inspiration and create original material.
- Do not include passwords, access tokens, private messages, or sensitive personal data in prompts.
- Verify current platform features, trends, and hashtag availability before publishing.

## Limitations

InstaPilot generates suggestions from the information and context available in the conversation. It does not independently verify live trends, access Instagram Insights, post content, schedule posts, or connect to an Instagram account. Treat its recommendations as drafts for human review.
