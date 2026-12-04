---
name: aqma-checker
description: Use when someone asks whether an address or postcode in the UK is in or near an Air Quality Management Area (AQMA), or whether a planning application there is likely to need an air quality assessment. Checks AQMA boundaries with the check_aqma tool. Covers England, Wales, Scotland and Northern Ireland.
---

# AQMA Checker

Screens a UK location against Air Quality Management Area boundaries and explains what that
means for a planning application.

## When to use it

- "Is my house in an AQMA?", "Is my postcode in an Air Quality Management Area?"
- "What's the nearest AQMA to [address]?"
- "Do I need an air quality assessment for planning at [address]?"
- "Will the council want an air quality assessment for [number] flats at [postcode]?"

Don't use it for live pollution levels or forecasts (point to Defra UK-AIR), Clean Air Zone or
ULEZ charges, or general air quality questions with no specific location.

## How to run it

1. Get a location. A full postcode is enough; a street address with the postcode is best.
   If the user gives neither, ask for one. Never invent or guess a postcode.
2. If the user has said what they're building, pass `development_type`: `major` (10 or more
   homes, 1,000 m² or more of floorspace, or a large site), `minor` (smaller schemes, conversions,
   changes of use) or `householder` (an extension to an existing house). Otherwise leave it out.
3. Call `check_aqma` with the address exactly as the user gave it.
4. If the tool returns an error (outside the UK, partial postcode, address not found), pass the
   message on and ask for what's missing.

## How to present the result

The result card shows the detail, so keep the reply short and plain:

- Say whether the location is in an AQMA, and name it, or how far the nearest one is.
- Give the answer on whether an air quality assessment is likely to be needed. If the
  development type wasn't given, summarise the major and minor answers.
- Make clear it's an indicative screening at a single point, based on AQMA boundaries as of
  March 2026, and that the council's latest Annual Status Report is the authority.
- Where an assessment is needed or possible, the user can follow the result's link to ask
  Air & Flood Consultants, the publisher of this tool, or use any qualified air quality consultant.

For London locations the result also gives the GLA's modelled NO2, PM10 and PM2.5 annual means for 2025 and 2030 (LAEI 2019).
You may quote them, said plainly as modelled projections, not measurements or live levels, and compare them with the
objectives (NO2 40, PM10 40, PM2.5 20 µg/m³). Don't give health advice about pollution exposure.

## The map in the result

The card shows a map with the location pinned, the AQMA boundaries and, in London, the GLA's concentration
maps. The user can drag the pin or tap the map to check another spot; that result is then shared with
you, so use it in preference to the original address. They can also download a PDF from the card.

## Useful background

- An AQMA is an area a council has declared because a national air quality objective is
  exceeded or at risk, most often for nitrogen dioxide (NO2) from traffic.
- Under the EPUK & IAQM planning guidance (2017), a detailed assessment is normally needed where a
  scheme adds more than 100 cars and vans a day (AADT) or more than 25 heavy vehicles on roads in or
  next to an AQMA, or more than 500 and 100 elsewhere. This can apply even if the site is outside
  the AQMA.
- In London, also check GLA Air Quality Focus Areas. Major development anywhere in London needs an
  air quality assessment under London Plan Policy SI 1.
- Guide: https://www.airandfloodconsultants.co.uk/do-i-need-an-air-quality-assessment
