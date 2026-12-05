# Air Quality Neutral Calculator

![Air Quality Neutral Calculator logo](.claude-plugin/icon.png)

AQN benchmarks and offsetting. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Check whether a development in London is Air Quality Neutral under London Plan Policy SI 1, using the Greater London Authority's Air Quality Neutral London Plan Guidance (February 2023).

Ask things like:
- Is my development air quality neutral?
- Work out the building and transport emissions benchmarks for my scheme
- What's the air quality neutral offsetting payment?
- I'm building 6 flats with heat pumps and no parking. Do I meet AQN?

You get:
- Whether the scheme is minor or major, and whether the simplified procedure applies: heat pumps, gas boilers rated below 40 mg/kWh NOx or a heat network connection; parking within the London Plan maximum
- The Building Emissions Benchmark: floorspace by land use x the Table 3.1 rate for the heating type, against the predicted NOx from the energy use
- The Transport Emissions Benchmark: homes or floorspace x the Table 4.1 trip rate for the CAZ, Inner or Outer London, against the predicted car trips
- Where a benchmark is missed, the offsetting payment over 30 years with Defra's latest damage costs, and the redesign and mitigation steps that come first
- From an address: CAZ, Inner or Outer London, and whether the site is in an Air Quality Focus Area
- A card where you can change any figure and see the result update, and a short PDF

Who it's for: architects, planning agents, developers, energy and transport consultants preparing a London planning application.

Limitations:
- Indicative only. It isn't an Air Quality Neutral assessment. The figures should come from the scheme's energy and transport assessments, and the council decides whether the scheme is Air Quality Neutral and whether an offset is acceptable.
- Greater London only: Air Quality Neutral is a London Plan policy.
- Focus Areas and the CAZ are checked at the address point, not the whole site boundary.

Published by Air & Flood Consultants, a UK consultancy that prepares air quality assessments, Air Quality Neutral assessments, flood risk assessments and SuDS strategies for planning applications.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-air-quality-neutral.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `calculate_air_quality_neutral` (Air Quality Neutral calculator (London Plan SI 1)): read-only

**Skills:**

- `air-quality-neutral-calculator`: Use when someone with a planning application in Greater London asks whether their development is Air Quality Neutral (London Plan Policy SI 1), needs the Building Emissions Benchmark (BEB) or Transport Emissions Benchmark (TEB), the minor-development simplified tests, or an AQN offsetting payment. Calls calculate_air_quality_neutral, which shows the result and an editable form in a card with a PDF.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-air-quality-neutral.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: none besides the server itself.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-air-quality-neutral@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Air Quality Neutral Calculator** in the
connector directory, or add a custom connector with the URL `https://afc-air-quality-neutral.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-air-quality-neutral.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-air-quality-neutral.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
