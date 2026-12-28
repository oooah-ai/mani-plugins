# Mani for Claude

Work on your money in [Mani](https://askmani.ai) from a conversation with Claude. The plugin adds the Mani connector and seven skills. Each skill reads its steps from Mani when you use it, so the steps are always current.

You need a Mani account. Mani is in an invite-only beta, and you can join the waitlist at [askmani.ai](https://askmani.ai).

## What you can ask

Ask in your own words, and Claude picks the skill. In Claude Code you can also type its name.

| Ask Claude | Skill |
|---|---|
| "Help me set up Mani" | `/mani:first-time-setup` |
| "Import this statement" (attach the file) | `/mani:import-statement` |
| "Sort my transactions from last year" | `/mani:categorize-history` |
| "How did last month go?" | `/mani:monthly-review` |
| "Which subscriptions am I paying for?" | `/mani:regular-payments-check` |
| "Get my records ready for my tax agent" | `/mani:tax-time` |
| "Am I covered or short this month?" | `/mani:show-figures` |

## What Claude can do in Mani

- You choose what Claude can reach. In Mani, each set of books is set to Off, Read, or Read and draft.
- Some changes affect your figures or a decision you made. Mani makes Claude ask you before it saves those.
- Mani cannot move money or place trades. It never asks for your bank or broker password.
- Mani gives records, not financial or tax advice.

## Data

The plugin has no scripts and stores nothing. It does not save notes from your chats.

When you use it, Claude sends requests, and any statement you ask it to import, to your Mani account at `askmani.ai`. Mani's answers go to Claude, and they can include transactions, balances and names. You can disconnect at any time in Mani. See the [Mani privacy page](https://askmani.ai/privacy).

## If something is not working

- **Claude says Mani needs a sign-in:** in Claude Code, type `/mcp`, select the Mani server and sign in. In the Claude app, connect Mani from the plugin's Connectors tab.
- **Claude cannot see one of your books:** open Mani and check the access you gave it.
- **Nothing from Mani appears:** in Claude Code, type `/plugin` and check that Mani is enabled.

## Licence

MIT. See [LICENSE](LICENSE).
