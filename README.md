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

## 2027 Multilingual US Robotaxi City Guides (6 Languages)

Native-language 2027 guides for international visitors covering San Francisco (`SFO`/`SJC`), Los Angeles (`LAX`), Phoenix (`PHX`), Austin (`AUS`), and Miami (`MIA`/`FLL`), paired with [56+ airport hotel directories](https://roboride.cc/hotels) and [10-city itineraries](https://roboride.cc/itineraries):

| Language | 2027 5-City Overview | Flagship City Guides |
|---|---|---|
| **Español (ES)** | [Overview](https://roboride.cc/es/itinerarios-robotaxi-estados-unidos-2027) | [San Francisco](https://roboride.cc/es/waymo-san-francisco-guia-turistas-2027) · [Los Ángeles](https://roboride.cc/es/waymo-los-angeles-guia-turistas-2027) · [Phoenix & Scottsdale](https://roboride.cc/es/waymo-phoenix-scottsdale-guia-turistas-2027) · [Austin](https://roboride.cc/es/waymo-tesla-austin-guia-turistas-2027) · [Miami](https://roboride.cc/es/waymo-tesla-miami-guia-turistas-2027) |
| **Deutsch (DE)** | [Overview](https://roboride.cc/de/robotaxi-staedtereisen-usa-2027) | [San Francisco](https://roboride.cc/de/waymo-san-francisco-guide-touristen-2027) · [Los Angeles](https://roboride.cc/de/waymo-los-angeles-guide-touristen-2027) · [Phoenix & Scottsdale](https://roboride.cc/de/waymo-phoenix-scottsdale-guide-touristen-2027) · [Austin](https://roboride.cc/de/waymo-tesla-austin-guide-touristen-2027) · [Miami](https://roboride.cc/de/waymo-tesla-miami-guide-touristen-2027) |
| **日本語 (JA)** | [Overview](https://roboride.cc/ja/usa-robotaxi-ryoko-model-course-2027) | [San Francisco](https://roboride.cc/ja/waymo-san-francisco-kanko-guide-2027) · [Los Angeles](https://roboride.cc/ja/waymo-los-angeles-kanko-guide-2027) · [Phoenix & Scottsdale](https://roboride.cc/ja/waymo-phoenix-scottsdale-kanko-guide-2027) · [Austin](https://roboride.cc/ja/waymo-tesla-austin-kanko-guide-2027) · [Miami](https://roboride.cc/ja/waymo-tesla-miami-kanko-guide-2027) |
| **Français (FR)** | [Overview](https://roboride.cc/fr/itineraires-robotaxi-etats-unis-2027) | [San Francisco](https://roboride.cc/fr/waymo-san-francisco-guide-touriste-2027) · [Los Angeles](https://roboride.cc/fr/waymo-los-angeles-guide-touriste-2027) · [Phoenix & Scottsdale](https://roboride.cc/fr/waymo-phoenix-scottsdale-guide-touriste-2027) · [Austin](https://roboride.cc/fr/waymo-tesla-austin-guide-touriste-2027) · [Miami](https://roboride.cc/fr/waymo-tesla-miami-guide-touriste-2027) |
| **Português (PT)** | [Overview](https://roboride.cc/pt/roteiros-robotaxi-estados-unidos-2027) | [San Francisco](https://roboride.cc/pt/waymo-san-francisco-guia-turista-2027) · [Los Angeles](https://roboride.cc/pt/waymo-los-angeles-guia-turista-2027) · [Phoenix & Scottsdale](https://roboride.cc/pt/waymo-phoenix-scottsdale-guia-turista-2027) · [Austin](https://roboride.cc/pt/waymo-tesla-austin-guia-turista-2027) · [Miami](https://roboride.cc/pt/waymo-tesla-miami-guia-turista-2027) |
| **中文 (ZH)** | [Overview](https://roboride.cc/zh/meiguo-wurenche-lvyou-gonglue-2027) | [San Francisco](https://roboride.cc/zh/waymo-san-francisco-gonglue-2027) · [Los Angeles](https://roboride.cc/zh/waymo-los-angeles-gonglue-2027) · [Phoenix & Scottsdale](https://roboride.cc/zh/waymo-phoenix-scottsdale-gonglue-2027) · [Austin](https://roboride.cc/zh/waymo-tesla-austin-gonglue-2027) · [Miami](https://roboride.cc/zh/waymo-tesla-miami-gonglue-2027) |

## 2027 Robotaxi Trip Shortlist Quiz & City Itineraries (Live)
- **[30-Second Robotaxi City Trip Shortlist Quiz](https://roboride.cc/trip-planner):** Pick San Francisco, Los Angeles, Phoenix, Austin, or Miami plus stay base and hotel tier for a ranked shortlist of robotaxi-zone hotels (Booking.com, Expedia), pay-per-visit airport lounges (LoungePair, Airport.Online), and city tours (Viator, GetYourGuide).
- **[Jan–Mar 2027 Robotaxi City Itineraries](https://roboride.cc/itineraries):** Timed arrival-to-departure itineraries across 10 cities ([Las Vegas](https://roboride.cc/itineraries/las-vegas), [San Francisco](https://roboride.cc/itineraries/san-francisco), [Phoenix](https://roboride.cc/itineraries/phoenix), [Los Angeles](https://roboride.cc/itineraries/los-angeles), [Austin](https://roboride.cc/itineraries/austin), [Miami](https://roboride.cc/itineraries/miami), [San Diego](https://roboride.cc/itineraries/san-diego), [Orlando](https://roboride.cc/itineraries/orlando), [Nashville](https://roboride.cc/itineraries/nashville), [Dubai](https://roboride.cc/itineraries/dubai)).
- **[CES 2027 & 5-Hub US Airport Robotaxi Pickup Guide](https://roboride.cc/blog/ces-2027-us-airport-robotaxi-pickup-guide):** Verified Jan 2027 terminal pickup rules for LAS, PHX, SFO, LAX, and AUS.

## 2027 US Airport Robotaxi & Conventions Distribution (Updated 26 Dec 2026)
- **Python SDK (v0.4.0):** https://pypi.org/project/roboride/0.4.0/ (`get_us_airports_2027()`, `get_conventions_2027()`, `mcp_call()`)
- **OpenML CC BY 4.0 Datasets:** https://www.openml.org/d/48613 (73 US Airports 2027) · https://www.openml.org/d/48614 (13 Q1 2027 US Conventions)
- **Figshare v4 DOI:** https://doi.org/10.6084/m9.figshare.35306608
- **5-Hub January 2027 Guides:** [CES 2027 5-Hub Matrix](https://roboride.cc/blog/ces-2027-us-airport-robotaxi-pickup-guide) · [PHX Waymo 2027](https://roboride.cc/blog/phoenix-sky-harbor-waymo-airport-guide) · [SFO Waymo 2027](https://roboride.cc/blog/does-waymo-go-to-sfo-airport-pickup) · [LAX Waymo 2027](https://roboride.cc/blog/does-waymo-go-to-lax-los-angeles-guide) · [AUS Airport 2027](https://roboride.cc/blog/austin-airport-to-downtown-bus-uber-taxi-robotaxi) · [CFP Championship Allegiant Stadium (Jan 25)](https://roboride.cc/blog/las-vegas-airport-to-allegiant-stadium-uber-taxi-shuttle)

## 2027 Visual US Robotaxi Service-Area Maps (Waymo, Tesla & Zoox)

![2027 US Robotaxi Cities Map](https://roboride.cc/maps/robotaxi-cities-map-united-states-wide.jpg)

See the complete **[2027 6-Hub US Robotaxi Visual Map & Airport Pickup Guide (SF, Phoenix, LA, Austin, Miami & Las Vegas CES 2027)](https://github.com/founden-bot/global-airport-transfer-prices-2026/blob/main/2027-US-ROBOTAXI-CITY-MAPS.md)**, interactive **[2027 City Itineraries](https://roboride.cc/itineraries)**, and **[2027 Airport Transfer vs. Rideshare Calculator](https://roboride.cc/airport-transfer-calculator)**.

## Group Airport Transfer Planner (2027 Trade Shows & Alps Ski Groups)

For teams, ski groups, and families landing on multiple flights, Roboride.cc provides a free self-serve multi-flight group transfer planner:

- **Live Planner:** https://roboride.cc/group-transfers (159 ski & city routes, 18 Q1 2027 trade shows including CES Las Vegas, J.P. Morgan Healthcare SF, ICE Barcelona, FITUR Madrid, Bett UK London, WHX Dubai, Première Vision Paris, and ISE Barcelona)
- **Features:** Dynamic-programming vehicle combination & flight-wait-time optimizer, ski-bag luggage sizing, paste-a-list arrival parser, zero-account shareable plan URLs, and `.ics` calendar export
- **Open Benchmark JSON:** [`data/group-transfers-2027.json`](data/group-transfers-2027.json) (CC BY 4.0)
