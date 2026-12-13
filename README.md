# Roboride.cc MCP Server (`cc.roboride/robotaxi-coverage`)

Public, zero-auth, read-only **Model Context Protocol (MCP)** server and OpenAPI data service for live global robotaxi coverage (Waymo, Tesla Robotaxi, Zoox, Apollo Go, WeRide, Verne, May Mobility), airport curbside pickup rules, and sourced pre-booked airport transfer prices across **45 cities and 55 major global airports**.

- **Live Streamable HTTP MCP Endpoint:** `https://roboride.cc/api/mcp`
- **MCP Discovery Card:** [https://roboride.cc/.well-known/mcp.json](https://roboride.cc/.well-known/mcp.json)
- **A2A Agent Card:** [https://roboride.cc/.well-known/agent-card.json](https://roboride.cc/.well-known/agent-card.json)
- **Official MCP Registry:** `cc.roboride/robotaxi-coverage` ([registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/v0/servers?search=roboride))
- **Open Dataset (CC BY 4.0):** [https://roboride.cc/data](https://roboride.cc/data)
- **Interactive Global Map & Airport Transfers:** [https://roboride.cc](https://roboride.cc)

## Available MCP Tools

| Tool | Description |
|---|---|
| `check_airport_robotaxi` | Check whether Waymo, Zoox, Tesla Robotaxi, or another autonomous fleet picks up at an airport (e.g. PHX, SFO, LAX, LAS, SJC, DEN, MIA, JFK, LHR, AMS, DXB), with exact terminal/curb/AirTrain rules and sourced private transfer prices. |
| `check_city_robotaxi` | Check which robotaxi operators run in any of 45 global cities, driverless vs. safety-driver status, Waymo invite-code status, and freeway eligibility. |
| `list_robotaxi_airports` | List all 55 tracked global airports with robotaxi pickup status and starting transfer prices. |
| `list_robotaxi_cities` | List all 45 tracked cities worldwide with live operators and verification dates. |
| `compare_robotaxi_operators` | Compare Waymo, Tesla Robotaxi, Zoox, Apollo Go, WeRide, and Verne side by side. |

## Quick Connect (Claude Desktop, Cursor, Windsurf, Custom Agents)

Add the remote Streamable HTTP MCP server to your MCP client configuration (no API key required):

```json
{
  "mcpServers": {
    "roboride": {
      "url": "https://roboride.cc/api/mcp"
    }
  }
}
```

## Test with curl

```bash
curl -s -X POST https://roboride.cc/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_airport_robotaxi","arguments":{"airport":"SFO"}}}'
```

## Direct Open-Data & Quote Endpoints (No Auth)

- `GET https://roboride.cc/data/robotaxi-cities.csv` (45 cities)
- `GET https://roboride.cc/data/robotaxi-airports.csv` (55 airports + transfer pricing)
- `GET https://roboride.cc/data/robotaxi-coverage.json` (full structured JSON)
- `GET https://roboride.cc/api/rides/quote?fromLat=37.7749&fromLng=-122.4194&toLat=37.6213&toLng=-122.3790` (live road-routed fare & geofence check)
- `GET https://roboride.cc/llms.txt` (LLM-friendly guide & coverage index)

## License

Data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution to [Roboride.cc](https://roboride.cc).
