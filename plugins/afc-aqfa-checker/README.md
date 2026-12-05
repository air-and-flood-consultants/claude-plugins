# London AQFA Checker

![London AQFA Checker logo](.claude-plugin/icon.png)

London Air Quality Focus Areas. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Check whether a London address or postcode is in one of the GLA's 160 Air Quality Focus Areas (AQFA), and what London Plan 2021 Policy SI 1 means for a planning application there.

Ask things like:
- Is my site in an Air Quality Focus Area? Is my postcode in an AQFA?
- How far is this address from the nearest London Air Quality Focus Area?
- Do I need an air quality assessment for planning in London?
- Does a minor development in a Focus Area need an Air Quality Neutral assessment?

For each London location you get:
- Whether it's inside a GLA Air Quality Focus Area, or how far away the nearest one is (up to 1 km)
- Whether it's also inside an AQMA
- The GLA's modelled NO2, PM10 and PM2.5 annual means there for 2025 and 2030 (LAEI 2019), next to the objectives
- The borough
- What London Plan Policy SI 1 means for major, minor or householder development: an air quality assessment, Air Quality Neutral, and design measures to reduce exposure
- Links to an interactive map of London's Air Quality Focus Areas, the GLA's Focus Area data, and guides on Air Quality Neutral and ventilation strategies

On the map in the result you can:
- See the Air Quality Focus Areas, AQMAs and the GLA's concentration maps for NO2, PM10 and PM2.5 in 2025 and 2030
- Drag the pin, or tap the map, to check another spot
- Download a short PDF of the map and the results

Who it's for: architects, planning agents and developers working on London planning applications, and homeowners who want to know what a Focus Area means for their address.

Limitations:
- Greater London only. Focus Areas are a London designation; elsewhere, check for an AQMA.
- It checks a single point (the address point, or the centre of the postcode). If a Focus Area is close, check your site boundary.
- The concentrations are the GLA's modelled projections (LAEI 2019), not measurements. It doesn't give live air pollution levels and doesn't cover ULEZ or congestion charges.
- It's an indicative screening, not an air quality assessment.

Published by Air & Flood Consultants, a UK consultancy that prepares air quality assessments, Air Quality Neutral assessments and ventilation strategies for London planning applications. Each result links to an interactive Focus Area map, guides to air quality assessments in London and, where an assessment may be needed, a way to ask us about one.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-aqfa-checker.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `check_air_quality_focus_area` (Check London Air Quality Focus Area): read-only

**Skills:**

- `aqfa-checker`: Use when someone asks whether a London address or postcode is in or near a GLA Air Quality Focus Area (AQFA), or what London Plan Policy SI 1 means for a planning application there, including air quality assessments and Air Quality Neutral. Checks Focus Area and AQMA boundaries with the check_air_quality_focus_area tool. Greater London only.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-aqfa-checker.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-aqfa-checker@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **London AQFA Checker** in the
connector directory, or add a custom connector with the URL `https://afc-aqfa-checker.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-aqfa-checker.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-aqfa-checker.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
