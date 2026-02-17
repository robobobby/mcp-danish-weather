# mcp-danish-weather 🌦️

MCP server for Danish weather data from DMI (Danish Meteorological Institute). Part of the [Nordic MCP Toolkit](https://github.com/robobobby).

## Tools

| Tool | Description |
|------|-------------|
| `current_weather` | Current conditions for any Danish location |
| `weather_forecast` | Hourly forecast up to 72 hours ahead |
| `historical_weather` | Past weather with hourly/daily/monthly/yearly resolution |

## Location Formats

- **City name:** `copenhagen`, `aarhus`, `odense`, `gilleleje`
- **Postal code:** `1000`, `8000`, `5000`
- **Coordinates:** `55.6761,12.5683`

## Installation

```bash
npx mcp-danish-weather
```

Or add to your MCP client config:

```json
{
  "mcpServers": {
    "danish-weather": {
      "command": "npx",
      "args": ["-y", "mcp-danish-weather"]
    }
  }
}
```

## Examples

Ask your AI assistant:
- "What's the weather in Copenhagen right now?"
- "Will it rain in Aarhus tomorrow?"
- "What was the temperature in Odense last January?"
- "Show me the 72-hour forecast for Gilleleje"

## Data Source

[Danish Meteorological Institute (DMI)](https://www.dmi.dk/) — Denmark's national weather service. Free API, no authentication required.

## Part of the Nordic MCP Toolkit

- [mcp-danish-cvr](https://github.com/robobobby/mcp-danish-cvr) — Danish company registry
- [mcp-danish-addresses](https://github.com/robobobby/mcp-danish-addresses) — Danish address lookups & geocoding
- **mcp-danish-weather** — Danish weather data (this package)

## License

MIT
