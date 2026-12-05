# AQMA Checker UK

![AQMA Checker UK logo](.claude-plugin/icon.png)

Air Quality Management Areas. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Check whether an address or postcode anywhere in the UK is in an Air Quality Management Area (AQMA), and whether a planning application there is likely to need an air quality assessment.

Ask things like:
- Is my house in an AQMA? Is my postcode in an Air Quality Management Area?
- What's the nearest AQMA to this site, and how far away is it?
- Do I need an air quality assessment for planning here?
- Will the council want an air quality assessment for 12 flats at this address?

For each location you get:
- Whether it's inside an AQMA, and which one
- The nearest AQMA within 1 km and roughly how far away it is
- The local authority
- Whether an air quality assessment is likely to be needed for major, minor or householder development, in plain English
- The EPUK & IAQM traffic screening thresholds that apply on roads in or next to an AQMA
- In London, the GLA's modelled NO2, PM10 and PM2.5 annual means there for 2025 and 2030 (LAEI 2019), next to the objectives
- Links to an AQMA map and to Defra's AQMA register

On the map in the result you can:
- See the AQMA boundaries and, in London, the GLA's concentration maps for NO2, PM10 and PM2.5 in 2025 and 2030
- Drag the pin, or tap the map, to check another spot
- Download a short PDF of the map and the results

Who it's for: architects, planning agents and developers screening a site before they apply, homeowners and buyers who want to know what an AQMA means for their address, and anyone looking for an AQMA map check by postcode.

Covers England, Wales, Scotland and Northern Ireland, with London sites also pointed to the GLA's Air Quality Focus Areas.

Limitations:
- AQMA boundaries are a snapshot (March 2026). Councils declare, amend and revoke AQMAs, so the council's latest Annual Status Report is the authority.
- It checks a single point (the address point, or the centre of the postcode). It doesn't use your site boundary.
- London concentrations are the GLA's modelled projections (LAEI 2019), not measurements. It doesn't give live air pollution levels or forecasts, and doesn't cover Clean Air Zones or ULEZ charges.
- It's an indicative screening, not an air quality assessment.

Published by Air & Flood Consultants, a UK consultancy that prepares air quality assessments, Air Quality Neutral assessments and ventilation strategies for planning applications. Each result links to an interactive AQMA map, a guide to when an air quality assessment is needed and, where one may be needed, a way to ask us about it.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-aqma-checker.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `check_aqma` (Check AQMA status): read-only

**Skills:**

- `aqma-checker`: Use when someone asks whether an address or postcode in the UK is in or near an Air Quality Management Area (AQMA), or whether a planning application there is likely to need an air quality assessment. Checks AQMA boundaries with the check_aqma tool. Covers England, Wales, Scotland and Northern Ireland.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-aqma-checker.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-aqma-checker@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **AQMA Checker UK** in the
connector directory, or add a custom connector with the URL `https://afc-aqma-checker.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-aqma-checker.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-aqma-checker.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
