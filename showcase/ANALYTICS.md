# Measuring activity with incomplete observations

[Showcase](../README.md) · [Contests](CONTESTS.md) · [Editorial](EDITORIAL.md)

A community dashboard helps with two different decisions. Membership shows how large the community is at the date observed. Voice presence helps identify times when people tend to gather. Monthly participation describes how many distinct people had eligible activity. The panel gives each measure its own definition and time window.

![Actual analytics frontend in a local run. An observation warning and a voice chart show gaps in a synthetic window.](../assets/visual/stats-voice.webp)

*Actual SistemaWebMCES interface rendered with synthetic observations. The counts in this screenshot are demonstration values.*

## Membership in the dashboard

![Historical dashboard crop showing membership at the end of the selected period and a later snapshot.](../assets/visual/stats-observed.png)

*I included this dashboard capture to show the difference between the count at the end of the period and a later membership reading.*

## Preserve gaps from collection to export

Enderman aggregates observations over time and the web dashboard turns them into a series, hourly presence and monthly participation views. The daily calendar follows Madrid time and handles clock changes. The monthly activity view follows its own persisted UTC calendar. Observations missing from the source remain missing in the series and the CSV.

Coverage is the portion of a period for which the system has observations. Period comparisons have a minimum-coverage rule. A gap therefore changes which comparisons the product can support, rather than producing a misleading zero. Voice presence and the voice activity counted for progression remain separate measures.

## Use the same definitions in a future experiment

I’ve used the dashboard to identify recurring patterns of activity. I’d like to test whether forecasts could help schedule events around staff availability and the time zones of members. I would compare any model against a simple calendar baseline on a later period and measure attendance separately from presence in voice. This is future work.

The local capture run exercised the real date filter, switched the daily view to voice and exported a CSV in which missing observations remained empty. An approved real dataset and a specific decision supported by the dashboard would strengthen the product story. [See the dashboard sequence](../demo/README.md) · [Evidence](EVIDENCE.md)
