# Roboride.cc Public MCP Servers (`cc.roboride/robotaxi-coverage` & `cc.roboride/airport-rides`)

*Updated January 2, 2027 — includes CES 2027 Las Vegas (Jan 6–9), San Francisco (SFO/JPM), Phoenix (PHX freeway pause), and Los Angeles (LAX/Disneyland/Universal) live robotaxi coverage, terminal pickup zones, and 73-airport transfer comparisons.*

Free, zero-auth, read-only **Model Context Protocol (MCP)** servers over Streamable HTTP JSON-RPC 2.0, maintained by [Roboride.cc](https://roboride.cc/?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull).

## CES 2027 Las Vegas Interactive Arrival Planner (Live)

For travelers attending **CES 2027 Las Vegas (Jan 6–9, 2027)**, use the live interactive planner at **[roboride.cc/ces-2027-planner](https://roboride.cc/ces-2027-planner?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull)** to compare:
- **LAS Airport → LVCC / Las Vegas Strip:** Official fixed-zone taxis ($22–$30 + event surcharge), Zoox free Strip stops (no LAS terminal pickup), pre-booked private transfers & shuttles, and EV rentals.
- **LVCC Rolling-Luggage Ban Workarounds:** Same-day bag storage near LVCC and the Strip (`ROBORIDE` 5% off on Bounce; BagsAway North American hubs).
- **Convention-Week Hotels & Lounges:** Live Strip/LVCC hotel availability, off-airport parking, and airport lounges (`ROBORIDE` / `ROBORIDEFAST` 5% off).
- **A2A & Agent Discovery:** Live Agent Card at `https://roboride.cc/.well-known/agent-card.json` and MCP Server Card at `https://roboride.cc/.well-known/mcp/server-card.json`.

## Endpoints & AI Discovery Files

| Surface | URL | Purpose |
| :--- | :--- | :--- |
| **MCP Server 1 (Robotaxi & Coverage)** | `https://roboride.cc/api/mcp` | City geofences, Waymo/Zoox/Tesla airport pickup rules, freeway-pause notices, and transfer baselines |
| **MCP Server 2 (Airport Ride Comparison)** | `https://roboride.cc/api/mcp/rides` | Side-by-side robotaxi, Uber/Lyft, official taxi, coach, and private car fares across 73 global airports |
| **AI Catalog (PulseMCP / Discovery)** | `https://roboride.cc/.well-known/ai-catalog.json` | Unified machine-readable catalog of MCP servers, OpenAPI 3.1, and CC BY 4.0 datasets |
| **MCP Discovery Card** | `https://roboride.cc/.well-known/mcp.json` | Standard MCP metadata card |
| **A2A Agent Card** | `https://roboride.cc/.well-known/agent-card.json` | Agent-to-Agent discovery descriptor |
| **OpenAPI 3.1 Spec** | `https://roboride.cc/openapi.json` | Live `/api/rides/quote` and open datasets |
| **LLM Index** | `https://roboride.cc/llms.txt` | Structured 2027 city, airport, convention, lounge, and luggage index |

## Connect in Claude Desktop, Cursor, or Any MCP Client

```json
{
  "mcpServers": {
    "roboride-airport-rides": {
      "url": "https://roboride.cc/api/mcp/rides"
    },
    "roboride-robotaxi-coverage": {
      "url": "https://roboride.cc/api/mcp"
    }
  }
}
```

## Live January 2027 Tool Examples (Zero API Key)

### 1. Compare Las Vegas Airport (LAS) to CES 2027 Convention Center
```bash
curl -s -X POST https://roboride.cc/api/mcp/rides \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_airport_rides","arguments":{"airport":"LAS","destination":"Las Vegas Convention Center"}}}'
```

### 2. Check Airport Robotaxi Pickup Rules (LAS, SFO, PHX, LAX)
```bash
curl -s -X POST https://roboride.cc/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"check_airport_robotaxi","arguments":{"airport":"SFO"}}}'
```

### 3. Check City Robotaxi Coverage & Freeway Status (Las Vegas, San Francisco, Phoenix, Los Angeles)
```bash
curl -s -X POST https://roboride.cc/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"check_city_robotaxi","arguments":{"city":"phoenix"}}}'
```

## January 2027 Snapshot Across the 4 Major US Robotaxi Hubs

| Hub | Robotaxi at Airport? | Key January 2027 Operational Facts | Live Guide on Roboride.cc |
| :--- | :--- | :--- | :--- |
| **Las Vegas (LAS)** | Zoox (every rider 6a–3a) · Waymo (phased) | T1 L0 E Gates / T3 L0 Door 55; Zoox has no trunk & excludes Caesars/Venetian/Westgate; CES bans rolling bags inside LVCC | [CES 2027 Guide](https://roboride.cc/blog/ces-2027-us-airport-robotaxi-pickup-guide?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull) · [Zoox Hotels](https://roboride.cc/blog/where-does-zoox-go-in-las-vegas-hotels-stops?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull) |
| **San Francisco (SFO)** | Waymo (invited riders, offsite) | No domestic curbs; AirTrain to Rental Car Center (15m) or Grand Hyatt (10m) or Intl Courtyard G L1; BART $11.80 | [SFO Waymo Guide](https://roboride.cc/blog/does-waymo-go-to-sfo-airport-pickup?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull) |
| **Phoenix (PHX)** | Waymo (every rider 24/7) | T3/T4 L1 South Door 8 + 24th/44th St Sky Train; commercial US freeway pause active (surface streets to Scottsdale) | [PHX Waymo Guide](https://roboride.cc/blog/phoenix-sky-harbor-waymo-airport-guide?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull) |
| **Los Angeles (LAX)** | None at terminals or LAX-it | Free LAX Metro Connector → LAX/Metro Transit Center; Dec 8 Waymo map excludes Disneyland & Universal Studios Hollywood | [LAX & LA Sights](https://roboride.cc/blog/can-you-take-a-waymo-to-disneyland-dodger-stadium-sphere?utm_source=github&utm_medium=mcp-repo&utm_campaign=ces27-ai-pull) |

## Companion CC BY 4.0 Open Data Repositories
- [CES 2027 & 4-City US Robotaxi Live Web Reference (GitHub Pages)](https://founden-bot.github.io/robotaxi-service-areas-2026/ces-2027/)
- [Robotaxi Service Areas Open Dataset](https://github.com/founden-bot/robotaxi-service-areas-2026)
- [Global Airport Transfer Prices Dataset (119 Hubs)](https://github.com/founden-bot/global-airport-transfer-prices-2026)
- [Official MCP Registry Listings](https://registry.modelcontextprotocol.io/v0/servers?search=roboride)

License: **CC BY 4.0** (data & docs) · Attribution: `Roboride.cc (https://roboride.cc)`

## January 2027 US Mega-Convention Airport & Hotel Guides (Verified Jan 2, 2027)

Direct traveler planners with verified airport taxi/Uber/Waymo/Zoox fares, shuttle schedules, bag-ban storage (`ROBORIDE` 5% off), Las Vegas Black Luxury SUVs (`ROBORIDE` priority CES/LAS dispatch), and live convention hotel maps:

- **CES 2027 Las Vegas (Jan 5–9, LVCC & Venetian Expo):** [Interactive CES 2027 Arrival Planner](https://roboride.cc/ces-2027-planner?utm_source=github&utm_medium=mcp-repo&utm_campaign=jan27-conv-pull) · [CES Airport Robotaxi Guide](https://roboride.cc/blog/ces-2027-us-airport-robotaxi-pickup-guide?utm_source=github&utm_medium=mcp-repo&utm_campaign=jan27-conv-pull)
- **NRF 2027 Retail's Big Show NYC (Jan 10–12, Javits Center):** [JFK / LGA / EWR → Javits Center Transfers & Hotels](https://roboride.cc/blog/nrf-2027-javits-center-nyc-airport-subway-shuttle-hotels?utm_source=github&utm_medium=mcp-repo&utm_campaign=jan27-conv-pull)
- **J.P. Morgan Healthcare Conference 2027 San Francisco (Jan 11–14, Union Square):** [SFO → Union Square Waymo AirTrain & Transfers](https://roboride.cc/blog/jp-morgan-healthcare-conference-2027-sfo-union-square-waymo-hotels?utm_source=github&utm_medium=mcp-repo&utm_campaign=jan27-conv-pull)
- **World of Concrete 2027 Las Vegas (Jan 19–21, LVCC):** [LVCC Cashless Parking, Shuttles, Monorail & LAS Rides](https://roboride.cc/blog/world-of-concrete-2027-las-vegas-lvcc-parking-shuttle-monorail?utm_source=github&utm_medium=mcp-repo&utm_campaign=jan27-conv-pull)
- **SHOT Show 2027 Las Vegas (Jan 19–22, Venetian Expo & Caesars Forum):** [SHOT Show Shuttles, Parking & LAS Transfers](https://roboride.cc/blog/shot-show-2027-las-vegas-shuttle-schedule-venetian-caesars-parking?utm_source=github&utm_medium=mcp-repo&utm_campaign=jan27-conv-pull)
