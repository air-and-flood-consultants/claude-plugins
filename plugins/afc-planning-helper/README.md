# Planning Helper England

![Planning Helper England logo](.claude-plugin/icon.png)

First steer for planning. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Get a first steer on a planning application for any address in England, the way a planning consultant would give one at a first meeting. London is covered in most detail.

Ask things like:
- What do I need for planning for a rear extension at this address?
- Is my house in a conservation area, listed, or covered by an Article 4 direction?
- What reports will the council want for 6 flats here?
- Can I convert this office into flats, and what will I have to submit?
- We're adding a basement in Camden. What will the council ask for?

For each site you get:
- A map with the site pinned and the constraints around it: listed buildings, conservation areas, Article 4 directions, Tree Preservation Orders, Green Belt, scheduled monuments, flood zones and surface water, Air Quality Management Areas, and in London critical drainage areas, town centres, the Central Activities Zone, Metropolitan Open Land, industrial land and Air Quality Focus Areas
- What applies at the site and within 50 m, in plain English
- For your type of development: the documents and technical reports the council is likely to ask for (required, likely, or may be asked for), each with the reason, and where we have read it, a quote from the council's own validation list
- Consents beyond planning permission, and notes on permitted development and prior approval
- Typical questions council officers ask, and what the council tends to put in conditions
- A short PDF of the map and the checklist

On the map you can drag the pin to check another spot, switch the development type, turn layers on and off, and tap a shape to see its name.

Who it's for: homeowners and small developers starting a planning application, architects and agents checking a site, and anyone wondering what the council will want before they apply.

Limitations:
- It checks one point (the address, the postcode centre or the pin) and what lies within 50 m, not your whole site boundary.
- Constraint data comes from planning.data.gov.uk, the Environment Agency and the GLA. Some councils don't yet publish conservation areas, Article 4 directions or Tree Preservation Orders there, so always check the council's own map.
- Council-specific checklists come from Air & Flood Consultants' research into local validation lists and decisions, which is most complete for London. The council's current validation list is the authority.
- It's a first steer, not planning advice or a planning decision.

Published by Air & Flood Consultants, a UK consultancy that prepares flood risk assessments, drainage strategies, air quality assessments, ventilation strategies, basement impact assessments and contamination desk studies for planning applications. Where the checklist includes one of these, the result links to our website.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-planning-helper.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `get_planning_steer` (Planning first steer): read-only

**Skills:**

- `planning-helper`: Use when someone is preparing or considering a planning application for a site in England and wants a first steer like a planning consultant would give - what applies at the site (listed building, conservation area, Article 4, protected trees, Green Belt, flood zone, air quality, London Plan designations) and which documents and reports the council is likely to ask for. Runs the get_planning_steer tool.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-planning-helper.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: environment.data.gov.uk, tiles.openfreemap.org, tiles.planning.data.gov.uk.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-planning-helper@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Planning Helper England** in the
connector directory, or add a custom connector with the URL `https://afc-planning-helper.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-planning-helper.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-planning-helper.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
