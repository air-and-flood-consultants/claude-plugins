# Basement Impact Checker

![Basement Impact Checker logo](.claude-plugin/icon.png)

Basement impact screening. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Planning a basement, a cellar conversion, a lightwell or a lowered floor? Get a first screening of the site in seconds, before you commission any reports.

Ask things like:
- Will I need a Basement Impact Assessment for a basement at my address?
- What does my London borough ask for with a basement planning application?
- Is there a lost river or a tube tunnel near my house?
- What's the geology under my site? Is there groundwater at basement depth?

For an address or postcode in England you get:
- Whether the council is likely to ask for a Basement Impact Assessment (BIA) or an equivalent statement, what it asks for, and whether it has reports independently audited (detailed for all London boroughs)
- The BGS geology at the site (superficial deposits and bedrock) and what it means for groundwater, plus Source Protection Zones
- LiDAR slopes on the plot, next door and across the wider hillside, against the 7 degree screening threshold
- Rivers, streams and culverted lost rivers within 100 m where OpenStreetMap has them, tube and rail tunnels nearby, Environment Agency flood zones and surface water risk
- A plain-English first pass of the standard screening questions for groundwater, slope and ground stability, and surface flow and flooding, with the questions that depend on your design listed too

On the map in the result you can:
- Switch on geology, made ground, watercourses and culverts, flood zones, surface water, Source Protection Zones, tunnels and LiDAR hillshade
- Drag the pin, or tap the map, to check another spot
- Download a short PDF of the map and the screening

Who it's for: homeowners, architects, planning agents and developers planning basement work, especially in London.

Limitations:
- England only. Council requirements are detailed for London boroughs and a few councils elsewhere.
- It checks a single point (the address point, the postcode centre or your pin), not the site boundary.
- It can't tell you the groundwater level, the depth of a tunnel or the damage category for your neighbours: a Basement Impact Assessment and a ground investigation do that.
- Lost rivers appear only where OpenStreetMap volunteers have mapped them.
- It's a first screening from open data, not a Basement Impact Assessment.

Published by Air & Flood Consultants, a UK consultancy that prepares Basement Impact Assessments, flood risk assessments and groundwater studies for planning applications. Each result links to guides on Basement Impact Assessments and, where one is likely to be needed, a way to ask us about it.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-basement-checker.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `check_basement_impact` (Check basement impact screening): read-only

**Skills:**

- `basement-checker`: Use when someone is planning a basement, cellar conversion, basement extension, lightwell or lowered floor at an address or postcode in England (especially London) and asks whether they need a Basement Impact Assessment (BIA), what the council asks for, or what the ground, groundwater, slopes, tunnels, lost rivers or flood risk look like there. Runs the check_basement_impact tool. England only.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-basement-checker.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: environment.data.gov.uk, map.bgs.ac.uk, tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-basement-checker@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Basement Impact Checker** in the
connector directory, or add a custom connector with the URL `https://afc-basement-checker.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-basement-checker.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-basement-checker.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
