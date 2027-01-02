# Monetize AI games with a coding agent

Start with a [choice of modes](skills/lootlet/SKILL.md#help-the-creator-choose). One SDK supports free cross-promotion, optional creator-owned tips and rewarded ads (preview only). Try this prompt after installing the skill.

> Use $lootlet to help me choose an end card. Ask my goal and whether I already know my typical daily player count. Explain what can work now, what needs approval and how to choose none. Keep replay free. Stop before installing, submitting or saving anything.

The creator [saves choices privately](https://lootlet.beartw.com/modes) after verification and enrollment. Never give an agent the creator key.

**Creator terms.** Creators keep **80% of net ad revenue**. The **$25 minimum payout** applies to confirmed unpaid earnings in USD. No traffic minimum to apply. Approval, written terms, eligible players, demand and activation are required. Test ads and self-play earn nothing. Timing, payment method and country support are confirmed before activation.

[Pricing](https://lootlet.beartw.com/pricing) · [Payouts](https://lootlet.beartw.com/payouts) · [Eligibility](https://lootlet.beartw.com/eligibility) · [Terms](https://lootlet.beartw.com/terms) · [Compare options](https://lootlet.beartw.com/compare) · [Sample report](https://lootlet.beartw.com/earnings)

The public SDK, examples and agent skill use the [MIT license](https://github.com/beartw-hq/lootlet-sdk/blob/main/LICENSE). Paid delivery is a separate service.

## Install for a single project

[Read the skill](skills/lootlet/SKILL.md) first. From your game repository, list the available skills, then choose Lootlet for the agent you use. This example installs a project copy for Codex. For Cursor or Claude Code, replace `codex` with `cursor` or `claude-code`.

Review any existing project skill before replacing it. The skills CLI sends anonymous usage data by default. To opt out, set `DISABLE_TELEMETRY=1` in your shell before either command. This also disables the CLI’s security-audit requests.

```sh
npx --yes skills@1.13.1 add beartw-hq/lootlet-agent-skills --list
npx --yes skills@1.13.1 add beartw-hq/lootlet-agent-skills --skill lootlet --agent codex --copy
```

### Copy the skill manually

Instead of running the CLI, copy the entire [`skills/lootlet`](skills/lootlet) folder into one project location below. Check the final path from your game repository root. Reuse an existing copy where paths overlap.

| Agent | Final file |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/lootlet/SKILL.md` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/lootlet/SKILL.md` |
| [Cursor](https://cursor.com/docs/context/skills) or [Grok Build Agents Window](https://docs.grok.com/build/agents-window/skills) | `.agents/skills/lootlet/SKILL.md` or `.cursor/skills/lootlet/SKILL.md` |
| [Grok Build terminal](https://docs.grok.com/build/features/skills-plugins-marketplaces) | `.grok/skills/lootlet/SKILL.md` |

These instructions use a known repository. Catalog discovery and automatic selection are not guaranteed. Grok documents these paths, but we haven’t tested Lootlet in Grok Build.

### Test one optional retry

A `grok.me` link or custom domain alone does not establish permission to run ads. If hosting terms are unclear, keep ads off. To move a Grok game, confirm a private repository and get the creator’s permission before [exporting the whole project to GitHub](https://grok.com/news/grok-build-for-everyone). Preview locally first. For live integration, choose an independent host and plan that permit third-party ads.

Start a new agent session in the project if needed. Select `lootlet` explicitly. Installing these instructions leaves SDK setup, signup, review and deployment to you. No game yet? Try the [Three.js starter](https://github.com/beartw-hq/lootlet-examples/tree/main/three-starter).

> Use the Lootlet skill. Confirm I own the game or have permission to modify and monetize it. Check whether my host and plan allow commercial ads. Test only a local mock after a missed round. Offer a simulated ad for an optional retry alongside free restart. Verify skip grants nothing and completion grants one retry. Ask before installing. Don’t submit, deploy or request live ads. Live ads require creator authorization, approval, written terms, eligible players with consent, advertiser demand and activation.

Install the local preview with no account or API key. An agent can request backend review with a creator-authorized public URL and check the decision using a private receipt.

For optional [developer signup](skills/lootlet/SKILL.md#connect-a-game-through-developer-signup), try this prompt.

> Use $lootlet to connect my game. Ask for my public HTTPS game URL and email, get permission before sending them and check signup status after I confirm by email. Keep the receipt private. Leave game review and ads off.

[Agent guide](https://lootlet.beartw.com/agents) · [SDK](https://github.com/beartw-hq/lootlet-sdk) · [Examples](https://github.com/beartw-hq/lootlet-examples)
