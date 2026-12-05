# Climate Risk Screener

![Climate Risk Screener logo](.claude-plugin/icon.png)

Physical climate risk scores. A free screening tool for Claude by [Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy.

Screen a list of assets anywhere in the world for physical climate risk: the hazard screening behind TCFD and ISSB (IFRS S2) climate disclosures, property due diligence and portfolio reviews.

Ask things like:
- Screen my property portfolio for physical climate risk (then drop your CSV or Excel file into the result)
- Which of these sites are most exposed to flooding, storms and heat by 2050, and what could it cost?
- What are the acute and chronic physical risks for our warehouse in Rotterdam and our office in Miami?

For each asset you get:
- Scores from 1 (Very low) to 5 (Very high) for river flooding, coastal flooding, tropical cyclones, wildfire, extreme heat, temperature rise, changing rainfall, drying and drought, and sea level rise
- Today, 2030, 2050 and 2100 under SSP1-2.6, SSP2-4.5 and SSP5-8.5 (CMIP6), or RCP2.6, RCP4.5 and RCP8.5 (CMIP5)
- The measured value behind each score: flood depth, cyclone winds, days above 30, 35 and 40 C, heat index days, warming, rainfall change, dry spells and local sea level rise
- Impacts: expected annual damage as a share of value, downtime days a year, days affected, and working days lost to heat, from published damage and disruption curves for the asset type
- Value at risk: annual losses and the present value of losses to 2050 and 2100, when you give asset values (and annual revenue for disruption)

In the result you can:
- Upload a CSV or Excel file of up to 250 assets (name plus address, or latitude and longitude; type, value and revenue optional)
- See the assets on a world map coloured by risk, switch horizon, SSP or RCP and scenario, and switch the table between scores and impacts
- Open each asset's detail
- Download the results as Excel, CSV or a short PDF summary

Data: WRI Aqueduct Floods, FLOPROS, the World Bank Climate Change Knowledge Portal (CMIP6), the IPCC AR6 Atlas (CMIP5), NOAA IBTrACS, STORM, GFED5, NASA and IPCC AR6 sea level, JRC damage curves and FEMA Hazus, all named in every result.

Who it's for: sustainability and ESG teams preparing climate disclosures, property and infrastructure owners, lenders, investors, consultants and anyone checking where their sites stand.

Limitations:
- An indicative screening at single points with generic damage curves, not a site-specific risk assessment, loss estimate, valuation or investment advice
- Flood maps are on a 1 km grid and climate indicators on a 25 km grid; surface water flooding, groundwater and local defences aren't included
- Up to 25 assets per screening can be located from an address alone; give coordinates for the rest
- Uploaded lists are processed for the screening and not stored; downloads are deleted after 24 hours

Published by Air & Flood Consultants, a UK consultancy that prepares flood risk assessments, drainage strategies and climate-related assessments. Each result links to a way to ask us about a site-specific assessment.

Publisher's own promotion: where a related report may be needed, the result links to a quote request from Air & Flood Consultants, the publisher. These aren't affiliate links, and any qualified consultant can do the work.

## What this plugin adds

**MCP server (remote, no sign-in):** `https://afc-climate-risk.airandfloodconsultants.workers.dev/mcp`, hosted by Air & Flood Consultants on Cloudflare Workers. In the
Claude apps you can also add the same server on its own as a connector (see Install). Its tools:

- `screen_climate_risk` (Screen assets for physical climate risk): read-only

**Skills:**

- `climate-risk-screening`: Use when someone wants a physical climate risk screening of one or more assets, properties, sites or facilities anywhere in the world, for example for TCFD or ISSB (IFRS S2) disclosure, due diligence or a portfolio review, or asks which sites are most exposed to flooding, cyclones, wildfire, heat, drought or sea level rise now and to 2100, or what physical climate risk could cost (expected damage, downtime, value at risk). Screens them with the screen_climate_risk tool.

## What it sends and where

- When Claude calls a tool, the tool's inputs (for example the address, postcode or figures you gave) go to the server above.
  The server looks them up on the public services named in its [privacy policy](https://afc-climate-risk.airandfloodconsultants.workers.dev/privacy) and returns the result.
  It keeps no database of requests. Files the server makes for you (such as a PDF or a results file) are kept at a private, unguessable link for
  24 hours, then deleted.
- Where your Claude app shows the result card, the card loads its map and data from the server and from: tiles.openfreemap.org.
- The plugin runs nothing on your computer. It has no hooks, commands or local scripts.

## Install

In Claude Code:

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-climate-risk@air-and-flood-consultants
```

In the Claude apps (claude.ai, desktop, mobile) you can also add the server on its own: find **Climate Risk Screener** in the
connector directory, or add a custom connector with the URL `https://afc-climate-risk.airandfloodconsultants.workers.dev/mcp` and no authentication.

## Limits

This is an indicative screening from open data, not a professional assessment, and it shouldn't be relied on for planning,
purchase, insurance or investment decisions. See the [terms](https://afc-climate-risk.airandfloodconsultants.workers.dev/terms).

## Support and licence

Questions or problems: email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk) or see the [support page](https://afc-climate-risk.airandfloodconsultants.workers.dev/support).
Licensed under the Apache License 2.0 (see `LICENSE`). Data sources and their licences are listed on the server's pages.
