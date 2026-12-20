# SEPTA MCP

This is an MCP server for SEPTA (Southeastern Pennsylvania Transportation Authority) schedules and upcoming departures.

It lets a connected AI agent answer questions like:

- When is the next 12 bus from 13th and Walnut?
- Which corner is the stop on?
- What trains go from Jefferson to Malvern on Sunday?
- Are there any delays or detours on the El today?
- What's the closest stop to Reading Terminal Market?

## Use it

To use it, add the MCP URL to your setup:

- MCP URL: https://owenhealy.com/mcp/septa

No login or API key is required. All tools are read-only and use SEPTA's public data.

To see the MCP requests and their responses, see https://owenhealy.com/mcp/septa/test

## What it covers

- **Regional Rail, Metro, and buses:** Regional Rail lines, the subway (L1 Market-Frankford Line, B1–B3 Broad Street Line), trolleys (T1–T5, G1, D1, D2), the M1 Norristown High Speed Line, and SEPTA buses.
- **Schedules and live status:** Published timetables for any date in the current schedule, plus live delays, track numbers, vehicle positions, and service alerts.
- **Everyday names and places:** Works with older or informal names ("the El", "Market East", "Route 10"), cross streets, addresses, and landmarks.

## Limits

- **SEPTA only:** NJ Transit, PATCO, and Amtrak are not covered.
- **No live subway data:** SEPTA does not publish real-time feeds for the L1 or Broad Street Line, so subway times are schedule-based frequency estimates.
- **Trip planning:** No single-step trip planning across different modes, rail and Metro itineraries allow at most one transfer, and bus lookups cover direct routes only.

## Self-hosting

Requires Python 3.11+:

```bash
pip install .
septa-mcp --transport http --port 8000   # HTTP at http://localhost:8000/mcp
septa-mcp                                # stdio, for local MCP clients
```

See [DEVELOPMENT.md](DEVELOPMENT.md) for deployment, configuration, tool details, and testing.
