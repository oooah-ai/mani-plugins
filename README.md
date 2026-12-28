# Mani plugins

This marketplace carries the [Mani](https://askmani.ai) plugin for Claude. Mani is a personal CFO for people in Australia: it tracks cash flow, spending and investments. The plugin adds the Mani connector and seven skills, so Claude knows how to do a whole job in Mani, such as importing a statement or reviewing the month.

Mani is in an invite-only beta. You need a Mani account to use the plugin. You can join the waitlist at [askmani.ai](https://askmani.ai).

## Install in Claude Code

1. Type `/plugin marketplace add oooah-ai/mani-plugins` and press Enter.
2. Type `/plugin install mani@mani` and press Enter, then choose Install for you.
3. Type `/mcp`, select the Mani server and sign in from its menu.

## Install in the Claude app

1. Open Customize, then Plugins, then Add, then Add marketplace, and enter `https://github.com/oooah-ai/mani-plugins`.
2. Install Mani from it.
3. Open the plugin's Connectors tab, connect Mani and sign in.

If you already added Mani as a connector, keep it. The plugin uses the same address.

See the [plugin README](mani/README.md) for what each skill does and what data it uses.

## Licence

The files in this repository are released under the MIT licence (see [LICENSE](LICENSE)). The Mani service itself is not covered by it.
