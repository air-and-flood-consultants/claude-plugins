---
name: flood-zone-checker
description: Use when someone asks what flood zone an address, postcode or development site in England is in, whether it is at risk of river, sea or surface water flooding, wants to see the flood maps or check their whole site boundary, wants a PDF of the result, or asks whether a planning application there needs a flood risk assessment (FRA), Sequential Test or Exception Test. Checks the Environment Agency Flood Map for Planning with the check_flood_zone and open_flood_map tools. England only.
---

# Flood Zone Checker

Screens a location or a whole site in England against the Environment Agency's Flood Map for
Planning and explains what the result means for a planning application.

## When to use it

- "What flood zone am I in?", "What flood zone is my house in?", "Is my house in a flood zone?"
- "What's the flood risk for [postcode or address]?", "Check the flood risk of this property"
- "Is [address] at risk of surface water flooding?"
- "Do I need a flood risk assessment for planning at [address]?"
- "Will I need a Sequential Test or Exception Test for this site?"
- "Show me the flood map for [address]", "Can I draw my site boundary?", "Check my whole site",
  "Can I get a PDF of this?"

Don't use it for live flood warnings or river levels (point to GOV.UK Check for flooding or
Floodline on 0345 988 1188), for Wales, Scotland or Northern Ireland, for flood insurance quotes,
or for general flooding questions with no specific location (the flood-risk-planning-checker skill
covers those).

## Which tool

- `check_flood_zone`: a quick answer for an address or postcode. Shows a result card for that
  point with the flood map in it, where the user can draw the site boundary straight away.
- `open_flood_map`: when the user wants to see the maps, check the whole site rather than one
  point, draw their red line, or get a PDF. Opens a full-screen map at the address with the
  Environment Agency layers, where the user draws the boundary themselves.
- Never draw, guess or describe a boundary for the user. The boundary check runs only from the
  map, on a boundary the user drew.

## How to run it

1. Get a location. A full postcode is enough; a street address with the postcode is best.
   If the user gives neither, ask for one. Never invent or guess a postcode.
2. Call `check_flood_zone` or `open_flood_map` with the address exactly as the user gave it.
3. If the tool returns an error (outside England, partial postcode, address not found),
   pass the message on and ask for what's missing.

## How to present the result

The card and the map show the detail, so keep the reply short. In plain English:

- Give the flood zone and the surface water risk, and what each means.
- A single point can miss part of the site. If a higher zone or risk is mapped nearby, say so,
  and suggest drawing the site boundary on the map in the card.
- Give the answer on whether a flood risk assessment is likely to be needed, and mention the
  Sequential or Exception Test only where the result does.
- Say clearly that this is an indicative screening from national mapping, not a flood risk
  assessment, and that groundwater and sewer flooding weren't checked.
- Where an FRA is needed or likely, the user can follow the result's link to get a quote from
  Air & Flood Consultants, the publisher of this tool, or use any qualified flood risk consultant.
- Offer the GOV.UK flood map link so they can check the official map themselves.

## After the user checks a boundary on the map

The map shares the boundary result with you. Use it in preference to the single-point result:

- The site takes the highest flood zone that any part of the boundary touches, however small.
  If 0.1% of the site is in Flood Zone 3, the site is in Flood Zone 3 for planning. Give the
  share of the site in each zone as well, because an FRA can show the development kept to the
  lower-risk part.
- Surface water follows the same rule: the highest band any part of the site touches.
- Sites of 1 hectare or more in Flood Zone 1 always need a flood risk assessment.
- The boundary check also reports the flood zones plus climate change, reservoir flood extents,
  recorded flood outlines and flood storage areas. Mention any that apply.
- "Not checked" means the Environment Agency service didn't answer. Never present it as "no risk".
- The PDF button on the map makes a short PDF of the map view and results. Its link lasts 24 hours.

Don't overstate certainty, give legal, insurance or mortgage advice, or describe the risk as
zero. Flood Zone 1 means a low probability of river or sea flooding, not no risk.

## Useful background

- Flood Zone 1: less than a 1 in 1,000 annual chance of river or sea flooding.
- Flood Zone 2: between 1 in 100 and 1 in 1,000 for rivers (1 in 200 to 1 in 1,000 for the sea).
- Flood Zone 3: 1 in 100 or greater for rivers (1 in 200 or greater for the sea). The council's
  Strategic Flood Risk Assessment decides whether it is 3a or functional floodplain (3b).
- Flood zones ignore flood defences. Surface water risk comes from separate mapping and can be
  high in Flood Zone 1.
- Plain-English guide: https://www.airandfloodconsultants.co.uk/flood-zones-1-vs-2-vs-3-explained
