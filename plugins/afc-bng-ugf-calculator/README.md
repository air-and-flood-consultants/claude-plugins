# BNG and UGF Calculator

![BNG and UGF Calculator logo](.claude-plugin/icon.png)

Biodiversity net gain and UGF. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Work out biodiversity net gain (BNG) and the Urban Greening Factor (UGF) for a planning application in England, straight from your site plan.

Ask things like:
- Work out the biodiversity net gain for my site plan
- Does my scheme meet the 10% biodiversity net gain target?
- What's the urban greening factor for my London scheme?
- Is my small site exempt from biodiversity net gain?

How it works:
- Upload your site plan (PDF, PNG or JPG) in the card. It opens on your device and isn't uploaded anywhere.
- Set the scale by measuring a length you know, or type the drawing scale for a PDF.
- Draw the red line, what's on the site now and what you're proposing: buildings and paving, gardens, grassland, planting, green roofs, ponds, trees, hedges and green walls.
- Results update as you draw.

You get:
- Biodiversity units before and after development, the % change against the 10% target, and how many units you're short, using the multipliers in Natural England's statutory biodiversity metric (v1.1.1) or the Small Sites Metric (v1.2.3)
- The trading rules check, row by row
- Likely exemptions: householder applications, sites of 0.2 ha or less (applications from 6 August 2026) and de minimis
- The Urban Greening Factor against the London Plan targets (0.4 residential, 0.3 commercial), and how much more greening would reach them
- An Excel workbook laid out like the statutory metric's sheets, with live formulas you can check and key into the official tool, and a short PDF of the drawn plan and the results

No plan to hand? Give Claude the areas and it calculates from those, or try the sample plan in the card.

Who it's for: architects, planning agents, developers and self-builders preparing a planning application.

Limitations:
- Indicative only. It isn't the official statutory metric tool, a biodiversity gain plan or an ecological survey. Habitat types and condition should be assessed by a competent person, and councils expect the official metric workbook.
- Watercourses aren't calculated.
- England only. The UGF is a London Plan policy; elsewhere it applies only where the council asks for it.
- Areas depend on the scale you set and the shapes you draw.

Published by Air & Flood Consultants, a UK consultancy that prepares flood risk assessments, SuDS strategies and air quality assessments for planning applications.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-bng-ugf-calculator.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `open_bng_ugf_calculator` (Open the BNG and UGF calculator): read-only
- `calculate_bng_ugf` (Calculate BNG and UGF from areas): read-only

**Skills:**

- `bng-ugf-calculator`: Use when someone preparing a planning application in England wants to work out biodiversity net gain (BNG), biodiversity units, the 10% target, BNG exemptions or the Urban Greening Factor (UGF) for their scheme, from a site plan or from areas they give. Opens a calculator card with open_bng_ugf_calculator (upload the plan, set the scale, draw the habitats) or calculates from typed areas with calculate_bng_ugf.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-bng-ugf-calculator.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-bng-ugf-calculator@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **BNG and UGF Calculator** in the
connector directory, or add a custom connector with the URL `https://afc-bng-ugf-calculator.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-bng-ugf-calculator.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-bng-ugf-calculator.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
