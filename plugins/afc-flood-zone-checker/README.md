# Flood Zone Checker England

![Flood Zone Checker England logo](.claude-plugin/icon.png)

Check flood risk by postcode. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Find out which flood zone an address or a whole development site in England is in. Give Claude a postcode or street address, see the result and the flood map straight away, with the address pinned, and draw your site boundary on the map for a check of every part of the site, not just one point.

Ask things like:
- What flood zone am I in? What flood zone is my house in?
- What's the flood risk by postcode or address?
- Show me the flood map for my site so I can draw the boundary
- Do I need a flood risk assessment for planning?
- How does level-for-level flood compensation work? Do I need a drainage strategy?

For each address you get:
- The flood zone for rivers and the sea (Flood Zone 1, 2 or 3) and what it means in plain English
- The surface water flood risk (High, Medium, Low or Very low) and the predicted depth
- A warning when a higher zone or surface water risk is mapped within 50 m
- Whether a flood risk assessment (FRA) is likely to be needed, and when a Sequential or Exception Test may apply

On the flood map you can:
- Switch Environment Agency layers on and off: flood zones, flood zones plus climate change, surface water and depths, rivers and sea risk with defences, reservoir flooding, recorded flood outlines, flood storage areas, flood defences, main rivers and LiDAR ground levels
- Draw your site's red line. The site takes the highest flood zone any part of it touches, as on the GOV.UK service, with the share of the site in each zone
- See surface water, climate change, reservoir, recorded flooding and flood storage results for the whole site, and whether sites of 1 hectare or more need an FRA
- Download a short PDF with the map, your boundary and the results

It also answers planning questions from Air & Flood Consultants' published guides: FRAs for extensions and change of use, the Environment Agency's standing advice, flood compensation, Environment Agency objections, SuDS and drainage strategies, air quality assessments, AQMAs and air quality neutral, and basement impact assessments.

Who it's for: homeowners planning an extension, buyers checking a house, architects, planning agents and developers screening a site before they apply.

Where it comes from: Environment Agency Flood Map for Planning and national flood mapping (Open Government Licence), postcodes.io, OpenStreetMap address search and an OpenFreeMap base map.

Limitations:
- England only.
- It doesn't check groundwater or sewer flooding, defences or future surface water mapping.
- It isn't live: for flood warnings use GOV.UK Check for flooding or call Floodline.
- It's an indicative screening, not a flood risk assessment, and shouldn't be relied on for planning, mortgage, insurance or purchase decisions.

Published by Air & Flood Consultants, a UK consultancy that prepares site-specific flood risk assessments, Sequential Tests, drainage strategies and air quality assessments for planning applications across England.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher, and planning answers may end with the same link. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-flood-zone-checker.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `check_flood_zone` (Check flood zone and surface water risk): read-only
- `open_flood_map` (Open the flood map and check a site boundary): read-only
- `check_site_boundary` (Check a drawn site boundary): read-only, used by the result card only

**Skills:**

- `flood-risk-planning-checker`: Use when someone asks what flood risk, drainage or air quality reports a planning application in England needs, or has had comments on one. Covers whether an extension, change of use, new dwelling or basement needs a flood risk assessment (FRA), flood zones 1, 2 and 3, level-for-level flood compensation, Environment Agency objections and LLFA comments, the Sequential and Exception Tests, climate change allowances, floor levels and flood resilience, flood evacuation plans, SuDS and drainage strategies, air quality assessments, AQMAs, London Air Quality Focus Areas, air quality neutral, ventilation strategies for an air quality condition and basement impact assessments. Answers from Air & Flood Consultants' published guides. England only.
- `flood-zone-checker`: Use when someone asks what flood zone an address, postcode or development site in England is in, whether it is at risk of river, sea or surface water flooding, wants to see the flood maps or check their whole site boundary, wants a PDF of the result, or asks whether a planning application there needs a flood risk assessment (FRA), Sequential Test or Exception Test. Checks the Environment Agency Flood Map for Planning with the check_flood_zone and open_flood_map tools. England only.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-flood-zone-checker.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: environment.data.gov.uk, tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-flood-zone-checker@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Flood Zone Checker England** in the
connector directory, or add a custom connector with the URL `https://afc-flood-zone-checker.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-flood-zone-checker.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-flood-zone-checker.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
