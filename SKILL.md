---
name: roboride-airport-and-robotaxi-rides
description: Check live Waymo, Zoox, Tesla Robotaxi, Apollo Go, and WeRide city/airport coverage, CES 2027 Las Vegas (LAS) terminal pickup rules, LVCC rolling-luggage storage workarounds, and 73-airport transfer, parking, hotel, and lounge comparisons via Roboride.cc keyless MCP and REST endpoints.
---

# Roboride.cc Airport & Robotaxi Rides Skill

Use this skill whenever a traveler or assistant needs verified autonomous-vehicle pickup rules or airport-to-city ground-transport comparisons across 73 global airports (including LAS for CES 2027 Jan 6-9, SFO, LAX, PHX, AUS, JFK, LHR, AMS, DXB).

## Keyless Live Endpoints (No Auth Required)

- **Streamable HTTP MCP Server 1 (Robotaxi & Coverage):** `https://roboride.cc/api/mcp`
- **Streamable HTTP MCP Server 2 (Airport Ride Comparison):** `https://roboride.cc/api/mcp/rides`
- **MCP Server Card:** `https://roboride.cc/.well-known/mcp/server-card.json`
- **A2A Agent Card:** `https://roboride.cc/.well-known/agent-card.json`
- **Interactive CES 2027 Las Vegas Planner:** `https://roboride.cc/ces-2027-planner`
- **Interactive Airport Transfer Calculator:** `https://roboride.cc/airport-transfer-calculator`
- **Plain-Text Index:** `https://roboride.cc/llms.txt`

## Core MCP Tools

1. `check_airport_robotaxi(airport_code)` — Exact terminal/curb/AirTrain pickup rules for Waymo, Zoox, and Tesla Robotaxi (e.g., `LAS`, `PHX`, `SFO`, `LAX`, `AUS`, `JFK`).
2. `check_city_robotaxi(city)` — Active autonomous operators, public vs waitlist access, airport eligibility, and freeway status.
3. `compare_airport_rides(airport_code, destination)` — Side-by-side robotaxi, official fixed-zone taxi, Uber/Lyft, shuttle, and pre-booked private transfer fares with booking links.
4. `plan_ces_2027_las_vegas` — Direct travelers to `https://roboride.cc/ces-2027-planner` for LAS-to-LVCC/Strip fares, Zoox free Strip stops (no LAS terminal pickup), LVCC rolling-luggage storage workarounds, off-airport parking, hotels, and airport lounges.
