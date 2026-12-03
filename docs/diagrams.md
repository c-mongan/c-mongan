# Portfolio diagrams

These editable A5 landscape diagrams explain the products through a trace waterfall, a geographic data view with a source receipt, and a support-case dossier. They are visual explanations, not exhaustive component maps or screenshots of the applications.

Open `assets/diagrams/*.drawio` in Draw.io Desktop or diagrams.net. The PNG exports also contain editable diagram XML. Light and dark PNG exports are provided; the profile links to the light export.

## Export

Tested with Draw.io Desktop 31.5.3:

```sh
for source in assets/diagrams/*.drawio; do
  drawio -x -f png --theme light -s 3 -e -o "${source%.drawio}-light.png" "$source"
  drawio -x -f png --theme dark -s 3 -e -o "${source%.drawio}-dark.png" "$source"
done
```

On macOS, use `/Applications/draw.io.app/Contents/MacOS/draw.io` if `drawio` is not on PATH. Keep the editable sources.

## Evidence and examples

Checked on 21 October 2026:

- **AgentOps:** [current README](https://github.com/c-mongan/copilot-cli-agentops-azure) and [architecture](https://github.com/c-mongan/copilot-cli-agentops-azure/blob/main/docs/architecture.md). The waterfall is an illustration. Its timing is not production evidence. Native OpenTelemetry feeds local diagnosis; strict defaults exclude prompts, code, arguments and results. Azure upload is optional and off by default. A denial is distinct from a tool error.
- **Ireland MCP:** [README](https://github.com/c-mongan/ireland-mcp) and [recorded demonstration](https://github.com/c-mongan/ireland-mcp/blob/main/docs/demo-video.md). The receipt shows the recorded €1,672.57 monthly rent statistic for Galway City, two-bedroom apartments, Q4 2025. It came from [CSO RIQ02](https://data.cso.ie/table/RIQ02), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), retrieved on 10 October 2026 from cache. This is a historical registered-tenancy statistic, not current asking rent. The figure is reformatted for explanation. Attribution: Central Statistics Office, Ireland; underlying table: RTB Average Monthly Rent Report. Map icons represent subject groups, not locations, exact coverage or live measurements.
- **Support Triage:** [workflow and synthetic cases](https://github.com/c-mongan/support-triage-agent-template) and [architecture](https://github.com/c-mongan/support-triage-agent-template/blob/main/docs/architecture.md). The dossier is an illustrative summary of synthetic webhook case SUP-1002: body parsing breaks HMAC verification; secret rotation is the misleading clue. Evidence rows show the investigation method, not a copied production report. Confidence is categorical, not a numerical probability. A human reviews the report and draft reply.

- **Sligo Basin 3D Viewer:** [README](https://github.com/c-mongan/sligo-geology-viewer), `NOTICE` and the precomputed data in [`output/json/`](https://github.com/c-mongan/sligo-geology-viewer/tree/main/output/json). Counts are taken from those files: 48 design boreholes, 103 karst points, 379 subsoil permeability polygons, 350 groundwater vulnerability zones and 3 aquifer zones. Formation names and typical thicknesses come from `model_metadata.json`; band heights in the cutaway are schematic. The Sligo pin is placed approximately. The model is an interpretation, not an engineering assessment.
- **LiveKit Voice Studio:** [README](https://github.com/c-mongan/livekit-voice-studio), [local speech recognition](https://github.com/c-mongan/livekit-voice-studio/blob/main/docs/local-stt.md) and [compatibility notes](https://github.com/c-mongan/livekit-voice-studio/blob/main/COMPATIBILITY.md). Speech recognition (Nemotron) and synthesis (Qwen3-TTS via MLX Audio) run locally by default; only text reaches a cloud reasoning provider, and only if one is chosen. Cloud speech recognition or a remote LiveKit server would also carry audio, as the callout notes. The 4.07 s figure is one synthetic observation, not a benchmark. Model weights are downloaded by the user and are not bundled.

## Visual sources and asset credits

- Creation and correction workflow: [aymenfurter/skills](https://github.com/aymenfurter/skills), `drawio-pitch` and `drawio-iterate` (MIT). The author's [AI Engineer Coach sample](https://github.com/aymenfurter/skills/tree/main/samples) informed the use of detailed technical illustrations and grouped information. No sample artwork was copied.
- OpenTelemetry icon: [CNCF artwork](https://github.com/cncf/artwork/tree/main/projects/opentelemetry), used to identify the integration. The mark remains subject to the [Linux Foundation trademark policy](https://www.linuxfoundation.org/trademark-usage). No affiliation or endorsement is implied.
- Ireland MCP mark: the project's [favicon](https://github.com/c-mongan/ireland-mcp/blob/main/web/favicon.svg), with the forest/mint direction from its [design guide](https://github.com/c-mongan/ireland-mcp/blob/main/web/DESIGN.md). Project artwork is MIT-licensed, copyright 2026 Conor Mongan.
- Republic of Ireland outline: [Natural Earth 1:50m country boundaries](https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_50m_admin_0_countries.geojson), [public domain](https://www.naturalearthdata.com/about/terms-of-use/). The main polygon is simplified geographic context; offshore islands are omitted. The shape is an editable Draw.io vector stencil.
- Sligo data credits: Geological Survey Ireland data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (contains Irish Public Sector Data); EPA Ireland; SRTM; Esri World Imagery at runtime only. Strata colours follow the viewer's own palette.
- Voice Studio names LiveKit, NVIDIA, OpenAI, GitHub and Qwen in text only, with no logos and no affiliation implied. Blue follows the existing portfolio system, which is close to the studio's cobalt token in `web/DESIGN.md`.
- Other illustrations and line icons are original native Draw.io geometry created for this profile. They are not copied publisher logos.

The detailed diagrams cover five of the eight projects shown: AgentOps, Ireland MCP, Support Triage, Sligo Basin 3D Viewer and LiveKit Voice Studio. Effects Atlas is explained by its live gallery, and Narrated Deck Studio links to the architecture page in its own repository.

## Project cards

The profile grid shows eight cards in `assets/cards/`. Every card is a 1280×720 (16:9) SVG with the same backdrop and window frame, so the set reads as one system on GitHub's light and dark themes. The backdrop is a CSS gradient. No card contains a mocked-up product screen.

Captured on 3 December 2026:

- **Ireland MCP:** the live site at [irishopendata.ie](https://irishopendata.ie), top of the home page.
- **Copilot CLI AgentOps:** the real local UI started with `node scripts/start-ui-demo.js`, showing the run `synthetic-demo-permission-denied` with the denied `fetch` call pinned. The data is generated sample data. Its timings and costs are not production measurements.
- **Sligo Basin 3D Viewer:** the live viewer at [sligo-digital-twin.vercel.app](https://sligo-digital-twin.vercel.app/), Overview mode. Contains public Irish geoscience data; see the project's [data attribution](https://github.com/c-mongan/sligo-geology-viewer#data-and-attribution). Geological surfaces and risk context are interpretations, not certified engineering assessments.
- **Effects Atlas:** the live gallery at [c-mongan.github.io/effects-atlas](https://c-mongan.github.io/effects-atlas/), collection section.

Taken from the project repositories:

- **LiveKit Voice Studio:** [`docs/studio-reply.jpg`](https://github.com/c-mongan/livekit-voice-studio/blob/main/docs/studio-reply.jpg), a screenshot of the studio running locally with a typed exchange. The image is cropped at the bottom by the frame.
- **Agent Systems Field Guide:** two of the guide's own diagrams, [`hero.svg`](https://github.com/c-mongan/agent-systems-field-guide/blob/main/diagrams/hero.svg) and [`primitive-map.svg`](https://github.com/c-mongan/agent-systems-field-guide/blob/main/diagrams/primitive-map.svg), in their dark colour scheme.

Drawn for the profile:

- **Support Triage Agent:** a typeset excerpt of the [recorded Copilot report for synthetic case SUP-1002](https://github.com/c-mongan/support-triage-agent-template/blob/main/docs/demo/copilot/reports/20261007-233738-SUP-1002-triage.md). The title, confidence label and five evidence rows are quoted from that report, with long findings shortened and source paths abbreviated. This is a report excerpt, not a product screen. The plugin runs in a terminal and has no interface of its own.
- **Narrated Deck Studio:** a pipeline diagram drawn from the project's [architecture page](https://github.com/c-mongan/narrated-deck-studio/blob/main/docs/ARCHITECTURE.md): four stages, four human approvals and the deliverables. This is a diagram, not a product screen.

Earlier card versions remain recoverable in Git history.
