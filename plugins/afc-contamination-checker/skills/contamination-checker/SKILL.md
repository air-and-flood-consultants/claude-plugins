---
name: contamination-checker
description: Use when someone asks whether land contamination, landfill, made ground or ground gas could matter at an address or postcode in England, or whether a planning application there is likely to need a Phase 1 contamination desk study (preliminary risk assessment) or a contaminated land condition. Screens open government records with the check_land_contamination tool. England only.
---

# Land Contamination Checker

Gives a first, indicative land contamination screening for a location in England from open government
records, and says whether a planning application there is likely to need a Phase 1 desk study.

## When to use it

- "Is there likely to be contamination at [address]?", "Is my site near a landfill?"
- "Do I need a contamination report / Phase 1 / desk study for planning at [address]?"
- "The council want a contaminated land assessment for my new house at [postcode]. Why?"
- "Is [address] in a Source Protection Zone?", "What's the geology at [postcode]?", "Is it in a coal mining area?"

Don't use it for Wales, Scotland or Northern Ireland, for interpreting soil test results, for buying or
mortgage advice, or for questions with no location.

## How to run it

1. Get a location in England. A full postcode is enough; a street address with the postcode is best.
   If the user gives neither, ask for one. Never invent or guess a postcode.
2. If the user has said what they're building, pass `development_type`:
   `householder` (extension), `new_homes_gardens`, `new_flats`, `change_of_use_residential`,
   `commercial` or `school_nursery`. Otherwise leave it out.
3. If the user has said what the site was used for before, pass `site_history`: `industrial` (works, garage,
   filling station, depot, railway land, fuel tanks), `agricultural`, `residential` or `greenfield`. Otherwise leave it out.
4. Call `check_land_contamination` with the address exactly as the user gave it.
5. If the tool returns an error (outside England, partial postcode, address not found), pass the message on
   and ask for what's missing.

## How to present the result

The result card shows the map and the detail, so keep the reply short and plain:

- Give the indicative potential (Low, Moderate or High) and the main reason, for example a historic landfill
  about 180 m away, or mapped made ground.
- Give the answer on whether a Phase 1 desk study is likely to be needed for their development. If the
  development type wasn't given, summarise it for new homes and for an extension.
- Mention ground gas, groundwater sensitivity (aquifer, Source Protection Zone), coal mining or radon only where
  the result flags them. Radon is a Building Regulations matter (protective measures in new buildings), not
  usually a planning one.
- Current land uses nearby (railways, industrial land, filling stations, vehicle repair) come from OpenStreetMap
  and show what is there today, not what was there in the past.
- If the council's validation list is quoted, say what it asks for and link it.
- Always make clear it's an indicative screening at a single point from open records, not a Phase 1, and that
  it doesn't search old maps or past land uses, which is where most contamination comes from. A Low result
  doesn't mean the land is clean.
- Where a Phase 1 is needed or likely, the user can follow the result's link to ask Air & Flood Consultants,
  the publisher of this tool, or use any competent contaminated land consultant.

Don't state that land is or isn't contaminated, don't estimate remediation costs, and don't give health advice.

## The map in the result

The card shows a map with the location pinned, a 500 m search ring and switchable layers: historic landfill,
permitted waste sites, Source Protection Zones, coal mining risk areas, made ground, geology, aquifers and radon. The user can drag the pin or tap the map to
check another spot; that result is then shared with you, so use it in preference to the original address.
They can also download a PDF from the card.

## Useful background

- NPPF (August 2026) policy P2 Ground conditions: sites must be suitable for the proposed use taking account of
  contamination and land instability; site assessment information, prepared by a competent person, should be
  available; responsibility for a safe development rests with the developer or landowner. Annex C lists that
  site assessment information as the information requirement for P2.
- Most councils' validation lists ask for a land contamination assessment (at least a Phase 1 desk study) on
  previously developed land, and many for any sensitive use such as new homes, schools and nurseries.
- Councils often grant permission with a staged contaminated land condition: desk study and site
  investigation, remediation scheme, verification report, and reporting unexpected contamination.
- Assessments follow the Environment Agency's Land Contamination Risk Management (LCRM) and BS 10175. Ground gas
  protection follows BS 8485. Radon protection in new buildings follows the Building Regulations (BRE BR211): basic
  protection where the potential is 3% or more, full protection at 10% or more. The radon figure in the result is
  the highest in the 1 km square; a UKradon report gives the figure for the address.
- The aquifer information is the BGS hydrogeology map (aquifer productivity), not the Environment Agency's aquifer
  designations, which aren't open data. A Phase 1 confirms the designations.
- In a coal mining Development High Risk Area, most planning applications need a Coal Mining Risk Assessment.
- Guide: https://www.airandfloodconsultants.co.uk/contamination-risk-assessment
