# Climate Policy Checker

![Climate Policy Checker logo](.claude-plugin/icon.png)

NPPF CC1 to CC3 site checklist. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Check a site in England against the climate change policies of the National Planning Policy Framework (August 2026): CC1 planning for climate change, CC2 mitigation and CC3 adaptation.

Ask things like:
- What do the NPPF climate change policies mean for 8 flats at my postcode?
- Which climate change documents will the council want for my planning application?
- Do I need a flood risk assessment or a sequential test here?
- What climate change allowance should the drainage design use at this address?

For each site you get:
- A checklist against CC1, CC2 and CC3 for your type of scheme: what each policy asks for, what councils usually expect (flood risk, drainage, energy and carbon, overheating, water, trees and green infrastructure, travel) and which items are key
- The site's flood zone, surface water risk, whether it is inside the Environment Agency's flood zones plus climate change, and recorded flooding
- Whether a flood risk assessment, sequential test and exception test are likely to apply (NPPF policies F4 to F6)
- The Environment Agency's climate change allowances for the site's management catchment: peak river flow, peak rainfall for drainage design and, near the sea, sea level rise
- What the national SuDS standards (June 2025) ask of the drainage, and what a flood risk assessment and drainage strategy must show
- In London, the London Plan policies on energy, overheating, water, drainage and urban greening

On the map in the result you can:
- See flood zones, surface water, flood zones plus climate change, recorded flooding and main rivers
- Drag the pin, or tap the map, to check another spot, and switch the scheme type
- Download a short PDF of the map and the checklist

Who it's for: architects, planning agents, developers and homeowners preparing planning applications in England.

Limitations:
- England only.
- It checks one point (the address, or the centre of the postcode), not your whole site boundary.
- Local plan policies are not checked outside London; councils' local plans and validation lists add their own requirements.
- It's an indicative checklist, not a flood risk assessment or drainage strategy.

Published by Air & Flood Consultants, a UK consultancy that prepares flood risk assessments, SuDS and drainage strategies and sequential tests for planning applications. Each result links to our guides and, where an assessment is likely to be needed, a way to ask us for a quote.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-climate-checker.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `check_climate_change_policies` (Check NPPF climate change policies for a site): read-only

**Skills:**

- `climate-checker`: Use when someone preparing or reviewing a planning application in England asks what the National Planning Policy Framework's climate change policies (CC1, CC2, CC3, August 2026) mean for their site, or what climate evidence the council will expect - flood risk, flood risk assessment, sequential or exception test, climate change allowances, sustainable drainage (SuDS), energy and carbon, overheating, water efficiency, green infrastructure. Builds a site checklist with the check_climate_change_policies tool. England only.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-climate-checker.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: environment.data.gov.uk, tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-climate-checker@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Climate Policy Checker** in the
connector directory, or add a custom connector with the URL `https://afc-climate-checker.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-climate-checker.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-climate-checker.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
