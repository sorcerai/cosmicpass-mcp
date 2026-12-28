# Connect CosmicPass to Gemini CLI

This setup adds a free remote astrology and tarot MCP server to **Gemini CLI**. It does not change the Gemini website or mobile app. You need [working model access in the CLI](https://geminicli.com/docs/get-started/authentication/). CosmicPass requires no key or local process.

## Add four read-only tools

Open `~/.gemini/settings.json` for your user or `.gemini/settings.json` in a trusted project. If you already have an `mcpServers` object, merge just the `cosmicpass` entry into it. Keep your other settings.

```json
{
  "mcpServers": {
    "cosmicpass": {
      "httpUrl": "https://mcp.cosmicpass.app/mcp",
      "includeTools": [
        "cosmicpass_tarot_list_spreads",
        "cosmicpass_tarot_draw_spread",
        "cosmicpass_render_chart",
        "cosmicpass_get_natal_chart"
      ]
    }
  }
}
```

`httpUrl` selects Streamable HTTP. The allowlist includes only the four tools in these examples. Keep normal tool confirmations enabled and leave Google credentials out of this entry.

## Verify the server

Restart Gemini CLI, run `/mcp` and look for `cosmicpass` and the tools above. Ask this first.

> Call CosmicPass’s cosmicpass_tarot_list_spreads with empty arguments. Return only the spread names and card counts.

You should see Three Card Flow (3), Lunar Weave (7) and Strategic Celtic (10).

## Reproduce a three-card draw

> Call cosmicpass_tarot_draw_spread twice with the identical arguments below. Compare each position, card and orientation. Keep my question private.

```json
{"spreadId":"three-card-flow","deckId":"full-78","seed":"lantern"}
```

| Position | Expected on both calls |
| --- | --- |
| Past Imprint | The Hierophant, upright |
| Present Pulse | Nine of Cups, upright |
| Next Edge | Nine of Wands, upright |

Check that Gemini made both calls with the same lowercase seed. Omit the seed for a new draw. [Read the worked example](https://cosmicpass.app/three-card-tarot).

## Calculate a chart in the terminal

> Use cosmicpass_get_natal_chart for June 2, 2500 at latitude 35, longitude 12, time zone UTC. Birth time unknown. Omit hour and minute. Report the Moon’s possible signs and explain why the ascendant is missing.

The result uses a local-noon estimate. On this date the Moon can be in Cancer or Leo. Without a time, there are no houses or angles.

> Now use cosmicpass_render_chart with the same details and a known time of 12:00 UTC. Set includeTransits to false. Print the placements as a text table.

Expect **Sun in Gemini, Moon in Cancer and Virgo rising**. The text table works in a terminal even when an embedded wheel is unavailable. [View the chart and compare times](https://cosmicpass.app/birth-chart).

## Troubleshooting

- **Server missing from `/mcp`** — Check the active settings file, JSON syntax and duplicate `mcpServers` keys. Restart the CLI.
- **Server disconnected** — Verify `httpUrl` and the final `/mcp` path. Check your workspace’s remote-server policy and the [Gemini CLI MCP reference](https://geminicli.com/docs/tools/mcp-server/).
- **A different tool is missing** — The example limits discovery to four tools. To add one, review the [tool reference](../README.md#tools-and-privacy) and add its exact name to `includeTools`.
- **Model sign-in fails** — Check [Google’s access changes](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals). CosmicPass cannot authenticate your Gemini session.

[All tools and examples](../README.md) · [ChatGPT setup](chatgpt.md) · [Privacy](https://cosmicpass.app/privacy)
