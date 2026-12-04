---
name: bng-ugf-calculator
description: Use when someone preparing a planning application in England wants to work out biodiversity net gain (BNG), biodiversity units, the 10% target, BNG exemptions or the Urban Greening Factor (UGF) for their scheme, from a site plan or from areas they give. Opens a calculator card with open_bng_ugf_calculator (upload the plan, set the scale, draw the habitats) or calculates from typed areas with calculate_bng_ugf.
---

# BNG and UGF Calculator

Indicative biodiversity net gain and Urban Greening Factor calculations for a planning
application in England, using the multipliers in Natural England's Statutory Biodiversity
Metric (v1.1.1, November 2026) or the Small Sites Metric (v1.2.3), and London Plan 2021
Table 8.2 for the UGF.

## When to use it

- "Work out the biodiversity net gain for my site plan"
- "Does my scheme meet the 10% BNG target?", "How many biodiversity units do I need?"
- "Is my small site exempt from biodiversity net gain?"
- "What's the urban greening factor for my scheme?", "Do I meet the 0.4 UGF target?"

Don't use it for ecological surveys, finding an ecologist, watercourse units, legal advice,
or sites outside England. A general question with no scheme ("what is BNG?") can be
answered without the tool.

## Which tool

- **The user has a site plan** (or wants to draw): call `open_bng_ugf_calculator`. Pass the
  address if they gave one (it puts the site on a map and tells whether London Plan Policy
  G5 applies), and `development_type`, `main_use` and `calculate` only if they said.
  The user uploads the plan in the card; it stays on their device.
- **The user gives areas in words**: call `calculate_bng_ugf` with the existing habitats
  (with condition and what happens to each: retained, lost or enhanced), the new habitats
  (new buildings and paving count as "Developed land; sealed surface") and, for the UGF,
  the surface cover after development and the site area.

Use the statutory metric's habitat names. Never invent areas, habitats or conditions: ask.
Gardens, introduced shrub and similar habitats have a fixed condition ("Condition Assessment
N/A"); sealed surfaces are "N/A - Other". Lawns are usually "Modified grassland".

## Presenting the result

The card shows the detail, so keep the reply short:

- Give the BNG % change against the 10% target and, if short, how many area units are
  needed. Mention the trading rules only if they fail.
- Give any likely exemption the card flags. Since 6 August 2026 (SI 2026/790): sites of
  0.2 ha or less (red line) are exempt unless an onsite priority habitat is impacted; the
  self-build exemption has gone; temporary development (5 years or less) is exempt.
  Householder applications and de minimis (under 25 m² of habitat and under 5 m of
  hedgerow, no priority habitat) are still exempt.
- Give the UGF against its target: 0.4 mainly residential, 0.3 mainly commercial (London
  Plan G5, major development; some boroughs, e.g. Brent, ask minor schemes too). Outside
  London it applies only where the local plan asks.
- Always say it's indicative: not the official statutory metric tool, a biodiversity gain
  plan or an ecological survey. Habitat condition should be assessed by a competent person
  and the council will want the official metric workbook. The Excel download mirrors the
  official tool's sheets, so the rows can be keyed in.

When the user draws in the card, the results are shared with you. Use them in preference to
anything said earlier, and help the user improve the scheme: for example more vegetated
garden or other neutral grassland instead of hard surfaces, green roofs, new trees, or a
pond.

## Background

- Units = area (ha) x distinctiveness (V.High 8, High 6, Medium 4, Low 2, V.Low 0) x
  condition (Good 3, Fairly Good 2.5, Moderate 2, Fairly Poor 1.5, Poor 1, N/A 1, N/A -
  Other 0) x strategic significance (1.15 / 1.1 / 1). Created habitat also x temporal
  multiplier (0.965 per year to target condition) x difficulty (1 / 0.67 / 0.33 / 0.1).
- Individual trees use set areas: small 0.0041 ha, medium 0.0163, large 0.0366, very large
  0.0765. New trees in private gardens don't count.
- Statutory credits are the last resort: 2 credits per unit needed, from £42,000 a credit.
- UGF = sum of (factor x area) / site area.
- Air & Flood Consultants does SuDS strategies (green roofs and rain gardens count towards
  the UGF), flood risk and air quality assessments. It does not do ecological surveys or
  BNG assessments.
