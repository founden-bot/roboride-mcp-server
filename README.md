# Roboride.cc Public MCP Server (`cc.roboride/robotaxi-coverage`)

Free, unauthenticated, read-only **Model Context Protocol (MCP)** server over Streamable HTTP JSON-RPC 2.0 (`https://roboride.cc/api/mcp`).

## Endpoint & Discovery
- **MCP Endpoint:** `https://roboride.cc/api/mcp`
- **MCP Discovery Card:** `https://roboride.cc/.well-known/mcp.json`
- **A2A Agent Card:** `https://roboride.cc/.well-known/agent-card.json`
- **Open Datasets (CC BY 4.0):** `https://roboride.cc/data` (`/data/ski-transfers.json`, `/data/holiday-airport-services.json`, `/data/robotaxi-coverage.json`, `/data/holiday-promo-codes.json`)
- **LLM Index:** `https://roboride.cc/llms.txt`

## 7 Read-Only Tools
1. `check_airport_robotaxi`: Terminal/curbside pickup rules, hours, transfer baseline, and holiday services across **73 global airports**.
2. `check_holiday_airport_services`: Dec 19 to Jan 3 Christmas & New Year rail/surge notices, fixed transfers (Kiwitaxi code `Roboride`, Welcome Pickups, SunTransfers), US/UK off-airport parking, LoungePair day passes, and luggage storage (Qeepl code `SJJGKIOS`, Radical Storage `blog10`, Bounce).
3. `check_ski_transfer`: Verified Winter 2026-27 airport-to-ski-resort whole-car prices across **14 European & Canadian airports** (GVA, ZRH, INN, SZG, MXP, TRN, LYS, MUC, GNB, CMF, VCE, VRN, BCN, YVR to 66 resorts) and **5 US ski hubs** (DEN, SLC, EGE, JAC, RNO to 28 resorts), plus multi-modal rail/bus (Omio, Flibco), winter-tire car rentals (DiscoverCars), ski-bag storage, and terminal lounges.
4. `check_city_robotaxi`: Live city geofence status, Waymo invite status, and freeway status across 45+ global cities.
5. `list_robotaxi_airports`: Filter all 73 tracked airports by pickup status or country.
6. `list_robotaxi_cities`: Filter tracked cities by status or operator.
7. `compare_robotaxi_operators`: Fleet facts for Waymo, Tesla Robotaxi, Zoox, Motional, Apollo Go, WeRide, and Wayve.

## Dec 20 to Jan 5 European Ski Transfer Quick Links
- **Full Ski Transfers Hub (108 Alpine + 28 US routes):** https://roboride.cc/ski-transfers
- **Geneva (GVA, 22 resorts from EUR 190):** https://roboride.cc/blog/geneva-airport-to-chamonix-morzine-val-thorens-ski-transfers-2026-27
- **Innsbruck (INN), Salzburg (SZG), Munich (MUC) & Zurich (ZRH):** https://roboride.cc/blog/innsbruck-salzburg-zurich-austria-ski-transfers-2026-27
- **Milan Malpensa (MXP) & Turin (TRN) Italian Alps:** https://roboride.cc/blog/milan-malpensa-turin-ski-transfers-mxp-trn-cervinia-sestriere-2026-27
- **Holiday Airport Rides Hub:** https://roboride.cc/holiday-airport-rides

## Client Config
```json
{
  "mcpServers": {
    "roboride": {
      "url": "https://roboride.cc/api/mcp"
    }
  }
}
```

## Native European Language Ski & Holiday Guides (DE · FR · NL · IT · ES)

Both `check_ski_transfer` and `check_holiday_airport_services` now return matching `european_language_guides` URLs across 20 native-language guides (Deutsch, Français, Nederlands, Italiano, Español) covering Geneva (GVA), Zurich (ZRH), Innsbruck (INN), Salzburg (SZG), Munich (MUC), Chambéry (CMF), Grenoble (GNB), Lyon (LYS), Milan Malpensa (MXP), Turin (TRN), Venice (VCE), Verona (VRN), Barcelona (BCN), Paris (CDG/ORY), Amsterdam Schiphol (AMS), Rome (FCO/CIA), and Madrid (MAD), alongside live landing-time quoting and verified promo codes (`Roboride` on Kiwitaxi through Jan 10, 2027; `SJJGKIOS` on Qeepl; `blog10` on Radical Storage).

## OpenAPI 3.1, RFC 9727 API Catalog & Zero-Script Embed Widgets (Added Dec 2026)

In addition to the Streamable HTTP MCP server (`https://roboride.cc/api/mcp`), Roboride.cc publishes machine-readable discovery specs and zero-script HTML widgets:

- **OpenAPI 3.1.0 Specification:** [`https://roboride.cc/openapi.json`](https://roboride.cc/openapi.json)
- **RFC 9727 API Catalog:** [`https://roboride.cc/.well-known/api-catalog`](https://roboride.cc/.well-known/api-catalog)
- **Agentic Resource Discovery (ARD 1.0):** [`https://roboride.cc/.well-known/ai-catalog.json`](https://roboride.cc/.well-known/ai-catalog.json)
- **Zero-Script Embeddable Widgets (Travel Blogs, Newsrooms & STR Hosts):** [`https://roboride.cc/partners`](https://roboride.cc/partners) (`/embed/airports`, `/embed/cities`, `/embed/ski-transfers`, and `/embed/<iata>` across 73 global airports)
- **Institutional Ticker-Mapped Alternative Data (GOOGL, TSLA, AMZN, UBER, LYFT):** [`https://roboride.cc/data/robotaxi-alternative-data`](https://roboride.cc/data/robotaxi-alternative-data)

## CES 2027 & January 2027 US Airport Robotaxi Pickups (Updated December 25, 2026)

- **[CES 2027 Airport Robotaxi Guide: LAS, PHX, SFO, LAX & AUS](https://roboride.cc/blog/ces-2027-us-airport-robotaxi-pickup-guide):** Verified terminal doors and geofence limits for Las Vegas (Zoox T1 Level 0 / T3 Door 55, Waymo phased, Vegas Loop intermittent), Phoenix (Waymo 24/7 curb with freeways paused), San Francisco (Waymo off domestic curbs via AirTrain), Los Angeles (no LAX terminal pickups), and Austin (Uber-Waymo & Tesla excluded), with pre-booked airport transfers, pay-per-visit lounge hubs (ahead of Priority Pass's Jan 6, 2027 fee update), and travel insurance comparisons.
- **CES 2027 Las Vegas Shuttles & LVCC Guide:** https://roboride.cc/blog/las-vegas-airport-to-convention-center-ces-shuttle
- **5-Hub Airport Lounge Day Passes:** [LAS](https://roboride.cc/lounges/las) · [PHX](https://roboride.cc/lounges/phx) · [SFO](https://roboride.cc/lounges/sfo) · [LAX](https://roboride.cc/lounges/lax) · [AUS](https://roboride.cc/lounges/aus)


## Jan-Mar 2027 Robotaxi City Itineraries (10 Active Hubs)

Live interactive planners with verified geofences, airport curb pickup rules, in-zone neighborhoods, and open MCP/CSV data:

- **10-City Hub:** https://roboride.cc/itineraries
- **Airport & In-Zone Hotels (70+ Airports):** https://roboride.cc/hotels
- **San Francisco (SFO/SJC):** https://roboride.cc/itineraries/san-francisco
- **Los Angeles (LAX):** https://roboride.cc/itineraries/los-angeles
- **Phoenix & Scottsdale (PHX):** https://roboride.cc/itineraries/phoenix
- **Austin (AUS):** https://roboride.cc/itineraries/austin
- **Miami & Miami Beach (MIA/FLL):** https://roboride.cc/itineraries/miami
- **Las Vegas (LAS):** https://roboride.cc/itineraries/las-vegas
- **San Diego (SAN):** https://roboride.cc/itineraries/san-diego
- **Dubai (DXB):** https://roboride.cc/itineraries/dubai
- **Orlando (MCO):** https://roboride.cc/itineraries/orlando
- **Nashville (BNA):** https://roboride.cc/itineraries/nashville
