# Connect CosmicPass to ChatGPT

Use the same free remote MCP server for a natal chart, a chart wheel and a repeatable tarot spread. You need a ChatGPT workspace that allows custom MCP servers. CosmicPass requires no account or API key.

## Add the plugin

1. In [ChatGPT Plugins](https://chatgpt.com/plugins), choose **+** → **Add custom MCP server**.
2. Name it **CosmicPass**. For the description, enter `Astrology charts and tarot spreads`.
3. Under **Connection**, paste the Streamable HTTP URL below. Choose **No authentication**.
4. Review the warning and choose **Create as a plugin** if you agree. Review the tools and install. You can leave `cosmicpass_delete_my_data` disabled for every reading.
5. Start a new chat, type `@` and select **CosmicPass**.

```text
https://mcp.cosmicpass.app/mcp
```

If the option is missing, check [OpenAI’s connection instructions](https://developers.openai.com/plugins/deploy/connect-chatgpt) and ask your workspace admin about custom MCP access. A CosmicPass API key won’t unlock this option.

## Check the connection

> Use CosmicPass to list the tarot spreads and card counts. Don’t draw any cards.

Look for a call to `cosmicpass_tarot_list_spreads` with `{}`. Expect Three Card Flow (3), Lunar Weave (7) and Strategic Celtic (10). This checks the connection without birth details or a personal question.

## Request a wheel and a text table

> Use CosmicPass to render a natal chart for June 2, 2500 at 12:00 UTC, latitude 35, longitude 12. Turn transits off. Show the wheel and list the Sun, Moon and rising sign in a table.

The fictional example gives **Sun in Gemini, Moon in Cancer and Virgo rising**. If your chat shows only text, the placements in the `cosmicpass_render_chart` result still let you verify the calculation. [See the exact arguments and expected output](../README.md#try-a-fictional-birth-chart).

**Unknown birth time?** Ask for a second calculation.

> Use cosmicpass_get_natal_chart for the same date, coordinates and time zone. Omit hour and minute. Tell me which placements depend on the time.

The estimate uses local noon. Leave houses and the rising sign out of the interpretation. The Moon changes from Cancer to Leo that day, so either sign is possible. [Compare three times on the same date](https://cosmicpass.app/birth-chart).

## Repeat a reading

> Use cosmicpass_tarot_draw_spread with spreadId three-card-flow, deckId full-78 and seed lantern. Omit the question. Give me the three positions, cards and orientations.

Start a new chat with CosmicPass selected and send the same request. [Compare the cards](../README.md#draw-the-same-three-tarot-cards-twice). The seed repeats the draw. ChatGPT may phrase its reading differently.

## If the tool didn’t run

- **No CosmicPass call in the answer** — Check that you installed the plugin and selected it in this chat. Ask for the exact tool by name.
- **Connection error** — Use the full URL above, including the `mcp.` subdomain and final `/mcp`. The [tool reference](https://cosmicpass.app/mcp) is a web page.
- **Before using real details** — Review the arguments shown by ChatGPT. Leave out names and private questions. See [CosmicPass privacy](https://cosmicpass.app/privacy) and your chat provider’s data settings.

[All tools and examples](../README.md) · [Gemini CLI setup](gemini-cli.md) · [Claude directory](https://claude.ai/directory/cosmicpass)
