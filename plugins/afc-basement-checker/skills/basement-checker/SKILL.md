---
name: basement-checker
description: Use when someone is planning a basement, cellar conversion, basement extension, lightwell or lowered floor at an address or postcode in England (especially London) and asks whether they need a Basement Impact Assessment (BIA), what the council asks for, or what the ground, groundwater, slopes, tunnels, lost rivers or flood risk look like there. Runs the check_basement_impact tool. England only.
---

# Basement Impact Checker

Gives a first, indicative basement impact screening for a site: what the council is likely to
ask for with a basement application, and what open data shows for the three themes every
Basement Impact Assessment screens (groundwater flow, slope and ground stability, surface flow
and flooding).

## When to use it

- "Do I need a Basement Impact Assessment for a basement at [address]?"
- "What does [London borough] ask for with a basement planning application?"
- "Is there a lost river, a tube tunnel or a steep slope near [address]?"
- "What's the geology under [address]? Is it London Clay? Is there groundwater?"
- "I want to add a lightwell / lower the floor / extend the cellar at [address]."

Don't use it for structural design or calculations, party wall disputes, Building Regulations,
valuations, damp or waterproofing advice, or questions with no location. Outside England, say
it covers England only.

## How to run it

1. Get a location in England. A full postcode is enough; a street address with the postcode is
   best. If the user gives neither, ask for one. Never invent or guess a postcode.
2. If the user has said what they're doing, pass `basement_type`: `new_basement`,
   `extend_basement` (extending or deepening an existing basement or cellar), `lightwell`
   (a new lightwell on its own) or `lowered_floor`. Otherwise leave it out.
3. Call `check_basement_impact` with the address exactly as the user gave it.
4. If the tool returns an error (outside England, partial postcode, address not found), pass
   the message on and ask for what's missing.

## How to present the result

The result card shows the map and the detail, so keep the reply short and plain:

- Say whether the council is likely to ask for a BIA or an equivalent statement, name the
  document, and mention an independent audit where the result says there is one (Camden,
  Lambeth, Haringey and others).
- Give the screening themes that open data flags, with the reasons (for example "gravel over
  London Clay can hold groundwater", "a culverted river is mapped about 60 m away", "a tube
  tunnel is mapped about 20 m away", "high surface water risk at the frontage").
- Say that many screening questions depend on the design (depth, footprint, drainage, trees,
  neighbours' foundations), and that groundwater levels only come from boreholes.
- Make clear it's a first screening from open data at a single point, not a Basement Impact
  Assessment, a ground investigation or structural advice.
- Where an assessment is needed or likely, the user can follow the result's link to ask
  Air & Flood Consultants, the publisher of this tool, or use any suitably qualified consultant.

Never say a river or tunnel runs under the site: say what is mapped and how far from the point
checked. Never give a groundwater level or a Burland damage category: the tool doesn't
calculate them.

## The map in the result

The card shows a map with the location pinned. The user can switch on BGS superficial and
bedrock geology, made ground, watercourses and culverts, flood zones, surface water, Source
Protection Zones, rail and tube tunnels and LiDAR hillshade, drag the pin or tap the map to check
another spot (that result is then shared with you, so use it in preference to the original
address), and download a PDF.

## Useful background

- Most London boroughs follow the screening questions in Camden's CPG Basements (2021),
  based on the Arup (2010) geological, hydrogeological and hydrological study.
- Camden, Lambeth and Haringey have BIAs independently checked at the applicant's cost.
- Westminster, Kensington and Chelsea and Islington ask for a structural or construction
  method statement signed by a chartered engineer rather than a "BIA" by name.
- London Clay isn't an aquifer, but sands and gravels above it (river terrace deposits,
  Claygate Member, Bagshot Formation) often hold groundwater at basement depth.
- Excavation within 16 m of a main river needs an Environment Agency Flood Risk Activity Permit.
- Guide: https://www.airandfloodconsultants.co.uk/basement-impact-assessment
