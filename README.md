# Monetize AI games with a coding agent

**Creator terms.** Creators keep **80% of net ad revenue**. The **$25 minimum payout** applies to confirmed unpaid earnings in USD. No traffic minimum to apply. Approval, written terms, eligible players, demand and activation are required. Test ads and self-play earn nothing. Timing, payment method and country support are confirmed before activation.

[Pricing](https://lootlet.beartw.com/pricing) · [Payouts](https://lootlet.beartw.com/payouts) · [Eligibility](https://lootlet.beartw.com/eligibility) · [Terms](https://lootlet.beartw.com/terms) · [Compare options](https://lootlet.beartw.com/compare) · [Sample report](https://lootlet.beartw.com/earnings)

The public SDK, examples and agent skill use the [MIT license](https://github.com/beartw-hq/lootlet-sdk/blob/main/LICENSE). Paid delivery is a separate service.

## Install for a single project

[Read the skill](skills/lootlet/SKILL.md) first. From your game repository, list the available skills, then choose Lootlet for the agent you use. This example installs a project copy for Codex. For Cursor or Claude Code, replace `codex` with `cursor` or `claude-code`.

Review any existing project skill before replacing it. The skills CLI sends anonymous usage data by default. To opt out, set `DISABLE_TELEMETRY=1` in your shell before either command. This also disables the CLI’s security-audit requests. You can instead review and copy the `skills/lootlet` directory manually into your agent’s supported skills folder.

```sh
npx --yes skills@1.13.1 add beartw-hq/lootlet-agent-skills --list
npx --yes skills@1.13.1 add beartw-hq/lootlet-agent-skills --skill lootlet --agent codex --copy
```

Start a new agent session in the project if needed. Select `lootlet` explicitly. Installing these instructions leaves SDK setup, signup, review and deployment to you. No game yet? Try the [Three.js starter](https://github.com/beartw-hq/lootlet-examples/tree/main/three-starter).

Try this request when a creator wants to monetize an AI game that runs in a browser.

> Use $lootlet to help me monetize my AI game. Show me one safe ad break and test it in a preview build. Ask before submitting anything.

Install the local preview with no account or API key. An agent can request backend review with a creator-authorized public URL and check the decision using a private receipt.

For optional [developer signup](skills/lootlet/SKILL.md#connect-a-game-through-developer-signup), try this prompt.

> Use $lootlet to connect my game. Ask for my public HTTPS game URL and email, get permission before sending them and check signup status after I confirm by email. Keep the receipt private. Leave game review and ads off.

[Agent guide](https://lootlet.beartw.com/agents) · [SDK](https://github.com/beartw-hq/lootlet-sdk) · [Examples](https://github.com/beartw-hq/lootlet-examples)
