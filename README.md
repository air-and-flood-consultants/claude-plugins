# Air & Flood Consultants plugins for Claude

Free planning and environmental screening tools for Claude, published by
[Air & Flood Consultants](https://www.airandfloodconsultants.co.uk), a UK consultancy that prepares flood risk
assessments, drainage strategies, air quality assessments and other technical reports for planning applications.

Each plugin adds one remote MCP server (hosted by Air & Flood Consultants, no sign-in) and a skill that tells Claude
when and how to use it. The servers return a result card with a map where your Claude app supports it, and a text
summary everywhere else.

| Plugin | What it does | Covers |
|---|---|---|
| [`afc-flood-zone-checker`](plugins/afc-flood-zone-checker) | Flood zone and surface water risk for an address or a drawn site boundary, flood map, PDF | England |
| [`afc-aqfa-checker`](plugins/afc-aqfa-checker) | GLA Air Quality Focus Areas, AQMAs and London Plan Policy SI 1 | Greater London |
| [`afc-aqma-checker`](plugins/afc-aqma-checker) | Air Quality Management Areas and whether an air quality assessment is likely | UK |
| [`afc-contamination-checker`](plugins/afc-contamination-checker) | First land contamination screening and whether a Phase 1 desk study is likely | England |
| [`afc-basement-checker`](plugins/afc-basement-checker) | Council basement requirements and a first basement impact screening | England, London first |
| [`afc-bng-ugf-calculator`](plugins/afc-bng-ugf-calculator) | Indicative biodiversity net gain and Urban Greening Factor from a site plan or areas | England |
| [`afc-climate-checker`](plugins/afc-climate-checker) | NPPF climate change policies CC1 to CC3 for a site, with flood, allowances and SuDS facts | England |
| [`afc-climate-risk`](plugins/afc-climate-risk) | Physical climate risk screening of assets to 2100, with damage and value at risk | Worldwide |
| [`afc-planning-helper`](plugins/afc-planning-helper) | A first planning steer: constraints, documents the council is likely to ask for, consents | England |
| [`afc-air-quality-neutral`](plugins/afc-air-quality-neutral) | Air Quality Neutral benchmarks and offsetting (London Plan SI 1) | Greater London |
| [`afc-construction-dust`](plugins/afc-construction-dust) | Construction dust screening with the IAQM method (2024): receptors, background PM10, risk per activity, mitigation | UK |

## Install in Claude Code

```
/plugin marketplace add air-and-flood-consultants/claude-plugins
/plugin install afc-flood-zone-checker@air-and-flood-consultants
```

Swap in any plugin name from the table. In the Claude apps (claude.ai, desktop and mobile) you can also add each
server on its own as a connector; each plugin's README gives its URL.

## Privacy and limits

The plugins run nothing on your computer: no hooks, commands or local scripts. When Claude calls a tool, its inputs
(an address, postcode or figures) go to that plugin's server, which looks them up on public data services and returns
the result. Each server's privacy policy, terms and support page are linked from its plugin README.

The results are indicative screenings from open data, not professional assessments.

## Support and licence

Email [info@airandfloodconsultants.co.uk](mailto:info@airandfloodconsultants.co.uk). Licensed under the Apache License 2.0.
The Climate Risk Screener's engine is open source at
[air-and-flood-consultants/climate-risk-mcp](https://github.com/air-and-flood-consultants/climate-risk-mcp).
