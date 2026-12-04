---
name: aqfa-checker
description: Use when someone asks whether a London address or postcode is in or near a GLA Air Quality Focus Area (AQFA), or what London Plan Policy SI 1 means for a planning application there, including air quality assessments and Air Quality Neutral. Checks Focus Area and AQMA boundaries with the check_air_quality_focus_area tool. Greater London only.
---

# London AQFA Checker

Screens a London location against the Greater London Authority's Air Quality Focus Areas
and AQMAs, and explains what London Plan Policy SI 1 means for a planning application.

## When to use it

- "Is my site in an Air Quality Focus Area?", "Is my postcode in an AQFA?"
- "How far is [London address] from the nearest Air Quality Focus Area?"
- "Do I need an air quality assessment for planning in London at [address]?"
- "Does a minor development in a Focus Area need an Air Quality Neutral assessment?"

Don't use it for locations outside Greater London (Focus Areas are a London designation; check
AQMAs instead), live pollution levels, ULEZ or congestion charges, or questions with no location.

## How to run it

1. Get a London location. A full postcode is enough; a street address with the postcode is best.
   If the user gives neither, ask for one. Never invent or guess a postcode.
2. If the user has said what they're building, pass `development_type`: `major`, `minor` or
   `householder`. Otherwise leave it out.
3. Call `check_air_quality_focus_area` with the address exactly as the user gave it.
4. If the tool returns an error (outside London, partial postcode, address not found), pass the
   message on and ask for what's missing.

## How to present the result

The result card shows the detail, so keep the reply short and plain:

- Say whether the location is in a Focus Area, or how far the nearest one is, and whether it's
  in an AQMA.
- Give the answer on whether an air quality assessment is likely to be needed. If the
  development type wasn't given, summarise the major and minor answers.
- If a Focus Area is close, say that the site boundary decides whether it applies. Focus Area
  boundaries are drawn as simple shapes; the user can see them on the map in the card and move the pin.
- Make clear it's an indicative screening at a single point, not an air quality assessment.
- Where an assessment is needed or possible, the user can follow the result's link to ask
  Air & Flood Consultants, the publisher of this tool, or use any qualified air quality consultant.

In London the result also gives the GLA's modelled NO2, PM10 and PM2.5 annual means for 2025 and 2030 (LAEI 2019).
You may quote them, said plainly as modelled projections, not measurements or live levels, and compare them with the
objectives (NO2 40, PM10 40, PM2.5 20 µg/m³). Don't give health advice about pollution exposure.

## The map in the result

The card shows a map with the location pinned, the Focus Areas and AQMAs, and the GLA's concentration
maps. The user can drag the pin or tap the map to check another spot; that result is then shared with
you, so use it in preference to the original address. They can also download a PDF from the card.

## Useful background

- London Plan 2021 Policy SI 1: major development must be submitted with an air quality
  assessment; all development must be at least Air Quality Neutral; proposals in Air Quality Focus
  Areas should show design measures that minimise exposure.
- The Focus Areas are the GLA's LAEI 2019 set of 160 areas.
- The GLA's Air Quality Neutral guidance (February 2023) gives Focus Areas as a reason a borough
  may ask for the full Air Quality Neutral procedure even for minor development.
- Most London boroughs are whole-borough AQMAs.
- Guide: https://www.airandfloodconsultants.co.uk/air-quality-assessment-london
