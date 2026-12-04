---
name: planning-helper
description: Use when someone is preparing or considering a planning application for a site in England and wants a first steer like a planning consultant would give - what applies at the site (listed building, conservation area, Article 4, protected trees, Green Belt, flood zone, air quality, London Plan designations) and which documents and reports the council is likely to ask for. Runs the get_planning_steer tool.
---

# Planning Helper

Gives a first planning steer for a site in England: the constraints at and near the address on a
map, the documents and technical reports the council is likely to ask for with the application,
consents and permitted development notes, typical officer questions and what the council tends
to condition. London is covered in most detail.

## When to use it

- "What do I need for planning for a rear extension at [address]?"
- "Is [address] in a conservation area / listed / covered by an Article 4 direction?"
- "What reports will the council want for 6 flats at [postcode]?"
- "Can I convert this office into flats, and what will I have to submit?"
- "We're adding a basement in [borough]. What will the council ask for?"

Don't use it for appeals, enforcement, Building Regulations, valuations, or general planning
questions with no site. Outside England, say the tool covers England only.

## How to run it

1. Get a location: a full postcode, or better the street address with the postcode. If the user
   gives neither, ask. Never invent or guess a postcode.
2. If the user has said what they plan to build, pass `development_type`
   (householder_extension, householder_basement, new_dwellings_minor, new_dwellings_major,
   conversion_flats, change_of_use_residential, change_of_use_other, commercial_minor,
   commercial_major), and `dwellings` / `basement` if they said. Otherwise leave them out and,
   after the result, ask what they plan to build: the checklist depends on it, and the card also
   lets them choose.
3. Call `get_planning_steer` once per site. Pass on any error message and ask for what's missing.

## How to present the result

Talk like a planning consultant at a first meeting, briefly. The card shows the detail.

- Lead with what matters most at this site (for example: conservation area and listed building
  next door; Flood Zone 3; Article 4 removes the permitted development route).
- Name the two or three documents to sort out first and why, using the reasons the tool gives.
  Where a reason quotes the council's own validation list, say so.
- Mention consents beyond planning permission (listed building consent, tree works consent) and
  whether permitted development or prior approval might be an option, as the tool states it.
- Offer two or three of the typical officer questions as things to prepare for.
- Say it's an indicative first steer from public data and Air & Flood Consultants' research into
  councils' validation lists, not planning advice, and that the council's current local
  validation list is the authority. Some councils don't yet publish conservation areas, Article 4
  directions or TPOs to the national data, so a "none found" should be checked on the council's map.
- Where the checklist includes reports Air & Flood Consultants prepares (flood risk, drainage,
  air quality, ventilation, basement, contamination), the user can follow the card's links to ask
  them for a quote, or use any qualified consultant. Don't push it.

Don't invent policy numbers, fees, timescales or requirements the tool didn't return.

## The map in the result

The card shows a map with the site pinned and layers for heritage, Article 4, trees, Green Belt,
flood zones and surface water, air quality, and in London critical drainage areas, town centres,
the Central Activities Zone, Metropolitan Open Land and industrial land. The user can drag the pin
or tap the map to check another spot, switch the development type, tap a shape to see its name,
and download a PDF. When they move the pin or change the type, the new result is shared with you:
use it in preference to the original.

## Useful background

- Validation: every council publishes a local validation list on top of the national
  requirements. Missing documents mean the application is made invalid and not decided.
- Permitted development: many house extensions don't need an application. A Lawful Development
  Certificate confirms it. Conservation areas reduce these rights; Article 4 directions remove
  named ones; flats and listed buildings have none for most works.
- Flood risk: in Flood Zones 2 and 3 a site-specific flood risk assessment is needed; new homes
  there also need the Sequential Test unless the site is allocated (householder extensions and
  most changes of use are exempt).
- Guides: https://www.airandfloodconsultants.co.uk/services
