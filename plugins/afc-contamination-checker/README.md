# Land Contamination Checker

![Land Contamination Checker logo](.claude-plugin/icon.png)

Land contamination screening. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Get a first, indicative land contamination screening for an address or postcode in England, and find out whether a planning application there is likely to need a Phase 1 contamination desk study (preliminary risk assessment).

Ask things like:
- Is there likely to be contamination at my site? Is my house near a landfill?
- Do I need a contamination report or Phase 1 desk study for planning at this address?
- The council want a contaminated land assessment for my new house. Why?
- Is this postcode in a Source Protection Zone or a coal mining area?

For each location in England you get:
- An indicative screening (Low, Moderate or High potential for contamination to matter) with the reasons
- Historic landfill and permitted waste sites at or near the location, with distances
- The geology, including any mapped made ground or infilled ground
- Groundwater sensitivity from the aquifers and Source Protection Zones below it
- Coal mining areas, radon, nearby brownfield register sites, and current railways, industrial land, filling stations and vehicle repair nearby
- Whether a Phase 1 desk study is likely to be needed for the kind of development, and what the council's validation list says, where we have read it
- The planning position: NPPF policy P2 on ground conditions and the conditions councils commonly attach

On the map in the result you can:
- See landfill and waste sites, Source Protection Zones, coal mining risk areas, made ground, geology, aquifers and radon
- Drag the pin, or tap the map, to check another spot
- Download a short PDF of the map and the results

Who it's for: homeowners, self-builders, architects, planning agents and developers at the start of a planning application in England.

Limitations:
- England only.
- It checks a single point (the address point, or the centre of the postcode), not the whole site boundary.
- It uses open national records. It doesn't search old maps or past land uses, which is where most contamination comes from, so a Low result doesn't mean the land is clean.
- It's an indicative screening, not a Phase 1 desk study or a site investigation.

Published by Air & Flood Consultants, a UK consultancy that prepares Phase 1 contamination desk studies, flood risk assessments and air quality assessments for planning applications. Each result links to guidance on Phase 1 assessments and, where one may be needed, a way to ask us about one.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-contamination-checker.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `check_land_contamination` (Check land contamination (England)): read-only

**Skills:**

- `contamination-checker`: Use when someone asks whether land contamination, landfill, made ground or ground gas could matter at an address or postcode in England, or whether a planning application there is likely to need a Phase 1 contamination desk study (preliminary risk assessment) or a contaminated land condition. Screens open government records with the check_land_contamination tool. England only.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-contamination-checker.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: map.bgs.ac.uk, services-eu1.arcgis.com, tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-contamination-checker@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Land Contamination Checker** in the
connector directory, or add a custom connector with the URL `https://afc-contamination-checker.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-contamination-checker.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-contamination-checker.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
