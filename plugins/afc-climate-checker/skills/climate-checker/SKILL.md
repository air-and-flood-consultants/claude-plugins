---
name: climate-checker
description: Use when someone preparing or reviewing a planning application in England asks what the National Planning Policy Framework's climate change policies (CC1, CC2, CC3, August 2026) mean for their site, or what climate evidence the council will expect - flood risk, flood risk assessment, sequential or exception test, climate change allowances, sustainable drainage (SuDS), energy and carbon, overheating, water efficiency, green infrastructure. Builds a site checklist with the check_climate_change_policies tool. England only.
---

# Climate Change Policy Checker

Builds a checklist for a site in England against chapter 5 of the National Planning Policy
Framework (NPPF, published 17 August 2026), "Meeting the challenge of climate change":
CC1 (planning for climate change), CC2 (mitigation) and CC3 (adaptation). It goes deeper on
flood risk and drainage, which is where Air & Flood Consultants works.

## When to use it

- "What do the NPPF climate change policies mean for my site at [address]?"
- "Which climate change documents will the council want for 8 flats at [postcode]?"
- "Do I need a flood risk assessment or a sequential test at [address]?"
- "What climate change allowance should the drainage use at [postcode]?"
- "How do I show my scheme meets CC3?"

Don't use it for sites in Wales, Scotland or Northern Ireland (the NPPF is England only), live
flood warnings, general questions about climate change with no site, or as a substitute for a
flood risk assessment or drainage design.

## How to run it

1. Get a location in England. A full postcode works; a street address with the postcode is best.
   If the user gives neither, ask. Never invent or guess a postcode.
2. If the user has said what they're building, pass `development_type`:
   `householder`, `minor_residential` (1 to 9 homes), `major_residential` (10 or more homes or a
   housing site of 0.5 ha or more), `minor_non_residential`, `major_non_residential` (1,000 m² or
   more, or 1 ha or more), or `change_of_use`. Otherwise leave it out; the card lets the user pick.
3. Call `check_climate_change_policies` with the address exactly as given.
4. If the tool returns an error (outside England, partial postcode, address not found), pass the
   message on and ask for what's missing.

## How to present the result

The card shows the map and the full checklist, so keep the reply short and plain:

- Lead with the flood facts: flood zone, surface water risk, whether the site is inside the flood
  zones plus climate change, and whether a flood risk assessment, sequential test and exception
  test are likely.
- Give the design figures the tool returns: the peak river flow allowances for the management
  catchment and the peak rainfall allowance for drainage design. If the tool names neighbouring
  catchments, say the allowance follows the dominant source of flooding.
- Say what the drainage needs: a statement against the national SuDS standards wherever drainage
  could be affected; a full strategy with calculations for major development.
- Then the key CC2 and CC3 items for the scheme type (the tool marks them "Key").
- Explain that CC1 is a plan-making policy: it works through the council's local plan, which sets
  local standards (carbon, water efficiency, green infrastructure). CC2 and CC3 are national
  decision-making policies that apply to the application itself.
- Make clear it's an indicative checklist at one point, not a flood risk assessment or drainage
  strategy, and that the council's local plan and validation list add requirements.

## Facts you can rely on (all from the tool's sources)

- NPPF August 2026: plan-making policies "should not be used when making decisions on development
  proposals" (paragraph 8). CC1 is plan-making; CC2 and CC3 are national decision-making policies.
- Annex C lists two climate-related items for local validation lists: a site-specific flood risk
  assessment (policy F4) and a statement on how the national SuDS standards are met (policy F8).
  Other documents (energy, overheating, water) come from local plan policies (policy DM2).
- Policy F4: an FRA for all development in Flood Zones 2 and 3; in Flood Zone 1 for sites of
  1 ha or more, land with critical drainage problems, and land the SFRA or the Flood Map for
  Planning shows at risk from any source, now or in the future.
- Policy F5: the sequential test applies in areas at risk now or in the future from any source.
  Exempt: householder development, small non-residential extensions under 250 m², changes of use
  (except to caravan, camping, chalet, mobile or park home sites).
- Annex F table 3: homes (More vulnerable) need the exception test in Flood Zone 3a, not Zone 2,
  and should be refused in the functional floodplain (3b).
- Environment Agency climate change allowances: peak river flow by management catchment (central,
  higher central, upper end; 2020s, 2050s, 2080s); peak rainfall by management catchment (2050s
  and 2070s; upper end for development lasting beyond 2100, which includes homes).
- National SuDS standards (Defra, June 2025): runoff destination order (reuse, infiltration,
  surface water body, surface water sewer, combined sewer); at least the first 5 mm of rainfall
  intercepted; peak rates limited to greenfield or 3 l/s/ha, whichever is greater; the upper end
  climate change allowance; 10% urban creep.

Don't add numbers or policy wording the tool didn't return. If asked about something the tool
doesn't cover (local plan policies outside London, groundwater, sewer flooding), say the council's
local plan and strategic flood risk assessment are the place to check, or that a site-specific
assessment would answer it.

## Links

Each result has links to Air & Flood Consultants' guides on flood risk assessments, SuDS and the
sequential test, and NPPF chapter 5 on GOV.UK. A quote link appears when the scheme type is known
and an FRA or drainage strategy is likely. Mention it once at most.
