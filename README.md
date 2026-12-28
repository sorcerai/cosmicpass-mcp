# CosmicPass · Astrology and tarot MCP server for Claude, ChatGPT and Gemini CLI

[CosmicPass](https://cosmicpass.app/) is a free remote MCP server for natal charts and repeatable tarot readings. Connect once at `https://mcp.cosmicpass.app/mcp` over Streamable HTTP. CosmicPass requires no API key, account or local server. You still need access to your chosen assistant.

**[Add to Claude](https://claude.ai/directory/cosmicpass) · [Set up ChatGPT](guides/chatgpt.md) · [Configure Gemini CLI](guides/gemini-cli.md) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.sorcerai%2Fcosmicpass/versions/latest)**

| What you have | What to ask for | Worked example |
| --- | --- | --- |
| Date, place and exact time | A natal wheel with houses and angles, plus a text table | [Chart and expected placements](#try-a-fictional-birth-chart) |
| Date and place only | A local-noon estimate with the uncertain placements called out | [Birth chart without a birth time](https://cosmicpass.app/birth-chart) |
| A spread you want to revisit | The same cards, positions and orientations using a fixed seed | [Draw twice with `lantern`](#draw-the-same-three-tarot-cards-twice) |
| Two timed charts or a date to explore | Synastry, transits or upcoming highlights | [Tool reference](https://cosmicpass.app/mcp) |

This repository contains setup guides and request examples for the hosted service.

## Connect

### Claude

[Open CosmicPass in the Claude directory](https://claude.ai/directory/cosmicpass) and add it to your account. If the listing shows **Added**, choose **Try in chat**. Ask Claude to list the available tarot spreads to check the connection without sharing personal details.

The directory handles the server address. For manual setup or workspace help, see the [Claude setup guide](https://cosmicpass.app/install#claude).

### ChatGPT, Gemini CLI and other MCP clients

| Setting | Value |
| --- | --- |
| Name | CosmicPass |
| Server URL | `https://mcp.cosmicpass.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |

- **[ChatGPT](guides/chatgpt.md)** — Add a custom MCP server in Plugins, choose no authentication and install. Select CosmicPass in a new chat.
- **[Gemini CLI](guides/gemini-cli.md)** — Copy the four-tool configuration into `settings.json` and check discovery with `/mcp`.
- **[Other MCP clients](https://cosmicpass.app/install#mcp)** — Add the remote HTTP server and use `tools/list` to inspect the current schemas.

Custom connections depend on your client, plan and workspace settings. Clients that support MCP skills can use `cosmicpass-navigation` and `cosmicpass-tarot-reader`. The tools work independently.

### Check your connection without personal details

> Use CosmicPass to list the available tarot spreads and card counts. Do not draw any cards.

Expect Three Card Flow (3), Lunar Weave (7) and Strategic Celtic (10). If the tools are missing, confirm the URL ends in `/mcp`, refresh the tool list and check that the connector is enabled. See [setup help](https://cosmicpass.app/install#support).

## Try a fictional birth chart

> Use CosmicPass to show the natal wheel for June 2, 2500 at noon UTC, latitude 35 and longitude 12. Turn transits off. Include a table of placements.

For `cosmicpass_render_chart`, pass these arguments.

```json
{"year":2500,"month":6,"day":2,"hour":12,"minute":0,"latitude":35,"longitude":12,"timezoneId":"UTC","format":"svg","includeTransits":false}
```

Expect Sun in Gemini, Moon in Cancer and Virgo rising. Clients supporting MCP Apps can show the wheel inline. Use the text table when the client cannot display it.

### What if I don’t know my birth time?

Use `cosmicpass_get_natal_chart` with the time fields omitted.

```json
{"year":2500,"month":6,"day":2,"latitude":35,"longitude":12,"timezoneId":"UTC"}
```

The result uses local noon as an estimate and omits houses and angles. On this date the Moon moves from Cancer to Leo. Without a time, either is possible. [Compare three times and see the chart](https://cosmicpass.app/birth-chart). Use Gregorian dates from 1480 through 2519.

## Draw the same three tarot cards twice

> Use CosmicPass to draw Three Card Flow from the full deck with seed lantern. Send no question. Give me the position, card and orientation of each.

For `cosmicpass_tarot_draw_spread`, pass these arguments.

```json
{"spreadId":"three-card-flow","deckId":"full-78","seed":"lantern"}
```

| Position | Expected card | Orientation |
| --- | --- | --- |
| Past Imprint | The Hierophant | Upright |
| Present Pulse | Nine of Cups | Upright |
| Next Edge | Nine of Wands | Upright |

Omit the seed for a fresh draw. A question is optional. Keep it to yourself or in the conversation and ask your assistant to send only the spread ID. [Read the worked spread](https://cosmicpass.app/three-card-tarot) or [explore the deck](https://cosmicpass.app/tarot).

## Tools and privacy

The [tool reference](https://cosmicpass.app/mcp) covers 13 tools. The first 12 are read-only. Leave permanent deletion disabled for every example on this page.

| MCP tool | When to use it |
| --- | --- |
| `cosmicpass_get_natal_chart` | Calculate placements and aspects. Omit the time for a local-noon estimate without houses or angles. |
| `cosmicpass_render_chart` | Draw the wheel and return a text table of placements, angles and house cusps. Requires a time. |
| `cosmicpass_get_current_transits` | Compare a timed chart with the sky now or at a chosen observation date. |
| `cosmicpass_preview_transit_alerts` | Preview up to five highlights across 1–14 days. This preview needs a timed chart. |
| `cosmicpass_get_compatibility` | Compare two timed charts for synastry. Ask both people for permission first. |
| `cosmicpass_tarot_list_spreads` | See the three spreads, their positions and card counts. Start with an empty object {}. |
| `cosmicpass_tarot_list_deck` | Look up a card’s upright and reversed meanings or browse the full 78-card deck. |
| `cosmicpass_tarot_draw_spread` | Draw three, seven or ten cards. Only spreadId is required. Add a seed to repeat a draw. |
| `cosmicpass_tarot_rituals` | Find upcoming lunar phases, prompts and suggested spreads. |
| `cosmicpass_tarot_recommendations` | Get follow-up questions for a reading without drawing again. |
| `search` | Find tools by topic using a query such as tarot. |
| `fetch` | Read the accepted inputs for a help ID returned by search. |
| `cosmicpass_delete_my_data` | Remove matching data permanently. Use only after confirming the intended records. Never use this tool to test the connection. |

For a personal chart, provide the date, coordinates and time zone, plus a time if known. Leave out names, addresses and contact details. Get permission before using someone else’s birth details.

CosmicPass processes birth details in memory and caches encrypted chart results for 15 minutes. It does not save tarot questions or readings. Usage counts are daily totals by tool and outcome. Your assistant provider manages chat history separately. See the [privacy policy](https://cosmicpass.app/privacy).

For help, email hello@cosmicpass.app with the client name and a short description. Please leave out personal details and credentials.
