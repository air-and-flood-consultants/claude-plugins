# Construction Dust Risk Checker

![Construction Dust Risk Checker logo](.claude-plugin/icon.png)

IAQM dust risk for your site. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Check whether your building project needs a construction dust assessment, and how risky it is, using the Institute of Air Quality Management's Guidance on the assessment of dust from demolition and construction (January 2024). In London it also applies the Mayor of London's Control of Dust and Emissions guidance.

Ask things like:
- Do I need a construction dust assessment for my planning application?
- What's the dust risk for demolishing a house and building flats at my address?
- The council wants a dust risk assessment. Is my site low, medium or high risk?
- What dust mitigation does a medium risk site need?

You get:
- Whether a dust assessment is normally required: homes, schools and workplaces near the site, or near the lorry route, or a designated nature site within 50 m
- The homes, schools, hospitals, care homes and workplaces within 20, 50, 100 and 250 m, from OpenStreetMap, on a map you can move
- Background PM10 from Defra's maps (and the London Atmospheric Emissions Inventory in London), SSSIs, SACs and nature reserves from Natural England, and Air Quality Management Areas
- The dust emission magnitude, sensitivity of the area and risk for demolition, earthworks, construction and trackout, from the IAQM tables
- The mitigation for that risk, with the London additions, NRMM and monitoring
- A form to change any figure, and a short PDF

Who it's for: architects, developers, planning agents and contractors preparing a planning application or discharging a construction condition in the UK.

Limitations:
- Indicative only. It isn't a construction dust risk assessment. Receptor numbers are estimates from map data, measured from the point checked, and councils expect a site-specific assessment by a competent assessor.
- Designated nature sites are looked up in England only; elsewhere add them in the card.
- It doesn't assess exhaust emissions from site traffic and machinery, asbestos or contaminated soils.

Published by Air & Flood Consultants, a UK consultancy that prepares construction dust risk assessments, Dust Management Plans, air quality assessments, flood risk assessments and SuDS strategies for planning applications.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-construction-dust.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `screen_construction_dust` (Construction dust risk screening (IAQM 2024)): read-only

**Skills:**

- `construction-dust-checker`: Use when someone with a building project in the UK asks whether they need a construction dust assessment (dust risk assessment, CDRA, AQDRA) for planning, what the IAQM dust risk is for their demolition, earthworks, construction or site traffic, or which dust mitigation or Dust Management Plan measures apply. Calls screen_construction_dust, which shows the screening, the IAQM risk table and the mitigation in a card with a map, an editable form and a PDF.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-construction-dust.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-construction-dust@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Construction Dust Risk Checker** in the
connector directory, or add a custom connector with the URL `https://afc-construction-dust.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-construction-dust.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-construction-dust.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
