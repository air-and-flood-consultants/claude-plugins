---
name: climate-risk-screening
description: Use when someone wants a physical climate risk screening of one or more assets, properties, sites or facilities anywhere in the world, for example for TCFD or ISSB (IFRS S2) disclosure, due diligence or a portfolio review, or asks which sites are most exposed to flooding, cyclones, wildfire, heat, drought or sea level rise now and to 2100, or what physical climate risk could cost (expected damage, downtime, value at risk). Screens them with the screen_climate_risk tool.
---

# Climate Risk Screener

Scores each asset from 1 (Very low) to 5 (Very high) for five acute hazards (river flooding, coastal flooding,
tropical cyclones, wildfire, extreme heat) and four chronic hazards (temperature rise, changing rainfall, drying and
drought, sea level rise), today and in 2030, 2050 and 2100 under SSP1-2.6, SSP2-4.5 and SSP5-8.5 (CMIP6) or RCP2.6,
RCP4.5 and RCP8.5 (CMIP5), from open scientific datasets. It also estimates expected annual damage (% of value),
downtime days, days affected and working days lost to heat from published curves for the asset type, and, with asset
values (and annual revenue), annual losses and the present value of losses to 2050 and 2100.

## When to use it

- "Screen my portfolio / these sites for physical climate risk"
- "Which of our assets are most exposed to flooding or heat by 2050?"
- "We need physical risk scores for our TCFD / ISSB report"
- "What could flooding and heat cost us by 2050?" (ask for asset values, and revenue for disruption, if not given)

Don't use it for transition risk (carbon prices, policy), weather forecasts, insurance quotes, valuations, or general
questions about climate change with no assets to screen.

## How to run it

1. If the user has a file or a long list, call `screen_climate_risk` with no assets. The card opens with an upload box
   (CSV or Excel, up to 250 assets, a header row with a name and an address or latitude and longitude). Tell them to
   drop the file there.
2. If they list assets in the chat, or attach a small table you can read, pass up to 60 as `assets`, copying names,
   addresses and coordinates exactly, with type, value and annual revenue if given. Use coordinates whenever they're
   given. Never invent or guess a location, a value or a revenue figure.
3. If the tool says some assets weren't located, pass that on and ask for coordinates or fuller addresses.

## How to present the result

The card shows the map, the table, each asset's detail and the downloads, so keep the reply short:
- How many assets are High or Very high overall for the horizon they care about (2050 under SSP5-8.5 if they didn't say),
  and which hazards drive it.
- The expected annual damage and the present value of losses if values were given, and which assets carry most of it.
- Name the few most exposed assets and their main hazards.
- Say it's an indicative screening at single points (1 km flood maps, 25 km climate grid) with generic damage curves,
  not a site-specific assessment or loss estimate, and that a High score is a prompt to look closer, not a finding of
  damage or loss.
- For disclosure questions: it supports, but doesn't replace, the company's own scenario analysis and judgement.
- Don't give investment, lending or insurance advice. Where a site needs a proper assessment, the result links to Air &
  Flood Consultants, the publisher of this tool; any qualified consultant can do it.

When the user screens a file in the card, the new result is shared with you; use it in preference to anything earlier.

## Useful background

- Acute risks are event-driven (floods, storms, fires, heatwaves); chronic risks are long-term shifts (warming, rainfall
  change, drying, sea level rise) (TCFD 2017; IFRS S2 Appendix A).
- Overall score = the worst hazard. Chronic scores are changes from 1995-2014, so they exist for 2030, 2050 and 2100 only.
- The 2030 results under the scenarios are close, because the pathways diverge mostly after mid-century.
- SSP and RCP views share a 1995-2014 baseline; RCP views use CMIP5 changes. Where no open CMIP5 data exist (days above
  30 C, heat index days, tropical nights, SPEI-12, sea level), and for flood maps under low emissions or in 2100, the
  card says which stand-in it uses.
- Value at risk here is expected annual damage times value (plus operations lost times revenue), and its present
  value at a 3.5% discount rate; portfolio totals are simple sums.
