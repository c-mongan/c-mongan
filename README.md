# Conor Mongan

I build AI agents and developer tools that make production problems faster to find and fix.

Member of Technical Staff at **Microsoft** · previously Technical Support Engineer II at **Datadog** · Dublin, Ireland

## Selected work

- **[CI Culprit Scout](https://github.com/c-mongan/ci-culprit-scout)**: Investigates failed CI runs using workflow history. The history-aware policy classified 78 of 89 cases correctly in a [documented benchmark](https://github.com/c-mongan/ci-culprit-scout/blob/main/docs/canonical-benchmark.md), versus 30 for rules alone.
- **[Copilot CLI AgentOps](https://github.com/c-mongan/copilot-cli-agentops-azure#quickstart)**: Traces local agent runs so you can see which tool call failed or took too long. The synthetic demo runs locally without an Azure account.
- **[Ireland MCP](https://github.com/c-mongan/ireland-mcp)**: Answers questions from official Irish public data and cites the sources so you can check the answer yourself.

**Open-source contribution:** [LogDx PR #1](https://github.com/eyuansu62/LogDx/pull/1) added model-pinned Copilot backends, long-context evaluation, and a Drain3 baseline to an upstream CI diagnosis study.

## Project gallery

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://irishopendata.ie"><img src="assets/cards/ireland-mcp-card.svg" alt="Ireland MCP website: Ask AI about Ireland, see the source, with a live server status panel" width="100%"></a>
      <h3>Ireland MCP</h3>
      <p>A free, read-only MCP server that lets ChatGPT, Claude or Copilot answer from official Irish public data and cite the source.</p>
      <p><a href="https://irishopendata.ie">Demo</a> · <a href="https://github.com/c-mongan/ireland-mcp">Code</a> · <a href="assets/diagrams/ireland-mcp-light.png">Architecture</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/c-mongan/copilot-cli-agentops-azure#quickstart"><img src="assets/cards/agentops-card.svg" alt="AgentOps run detail for a synthetic demo run: trace waterfall with a denied fetch call pinned" width="100%"></a>
      <h3>Copilot CLI AgentOps</h3>
      <p>Turns a local Copilot CLI session into a trace waterfall, so you can find the tool call that failed or ran slowly.</p>
      <p><a href="https://github.com/c-mongan/copilot-cli-agentops-azure#quickstart">Demo</a> · <a href="https://github.com/c-mongan/copilot-cli-agentops-azure">Code</a> · <a href="assets/diagrams/agentops-light.png">Architecture</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/c-mongan/ci-culprit-scout#readme"><img src="assets/cards/ci-culprit-scout-card.svg" alt="CI Culprit Scout benchmark: 87.6% accuracy on 89 proven CI failures across 27 open-source repos, compared with rules-only and retry-only policies" width="100%"></a>
      <h3>CI Culprit Scout</h3>
      <p>Classifies failed CI runs using recent workflow history and can suggest a likely culprit commit. The classification benchmark scored 78 of 89 documented cases.</p>
      <p><a href="https://github.com/c-mongan/ci-culprit-scout#readme">Code</a> · <a href="https://github.com/c-mongan/ci-culprit-scout/blob/main/docs/canonical-benchmark.md">Benchmark</a> · <a href="https://github.com/c-mongan/ci-culprit-scout/blob/main/docs/diagrams/architecture.svg">Architecture</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://sligo-digital-twin.vercel.app/"><img src="assets/cards/sligo-viewer-card.svg" alt="Sligo Basin 3D viewer: satellite terrain with the stratigraphic column, site classification and layer controls" width="100%"></a>
      <h3>Sligo Basin 3D Viewer</h3>
      <p>A Three.js viewer for an interpreted 3D geological model of the Sligo Basin, built from public Irish geoscience data.</p>
      <p><a href="https://sligo-digital-twin.vercel.app/">Demo</a> · <a href="https://github.com/c-mongan/sligo-geology-viewer">Code</a> · <a href="assets/diagrams/sligo-viewer-light.png">Architecture</a> · <a href="https://github.com/c-mongan/sligo-geology-viewer#data-and-attribution">Data sources</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/c-mongan/livekit-voice-studio#readme"><img src="assets/cards/voice-studio-card.svg" alt="LiveKit Voice Studio conversation screen with every pipeline stage set to run on this computer" width="100%"></a>
      <h3>LiveKit Voice Studio</h3>
      <p>A voice AI studio for Apple Silicon Macs that runs speech recognition, the model and the voice locally, or switches individual parts to cloud services.</p>
      <p><a href="https://github.com/c-mongan/livekit-voice-studio/releases/tag/portfolio-overview-2026-10-23">Video</a> · <a href="https://github.com/c-mongan/livekit-voice-studio">Code</a> · <a href="assets/diagrams/voice-studio-light.png">Architecture</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://c-mongan.github.io/effects-atlas/"><img src="assets/cards/effects-atlas-card.svg" alt="Effects Atlas collection page: search and filters above a grid of static effect previews" width="100%"></a>
      <h3>Effects Atlas</h3>
      <p>40 copyable React examples for websites: 28 visual effects and 12 practical recipes, each with a downloadable starter project.</p>
      <p><a href="https://c-mongan.github.io/effects-atlas/">Demo</a> · <a href="https://github.com/c-mongan/effects-atlas">Code</a> · <a href="https://c-mongan.github.io/effects-atlas/storybook/">Storybook</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/c-mongan/agent-systems-field-guide#readme"><img src="assets/cards/field-guide-card.svg" alt="Two diagrams from the guide: the spectrum from instructions to subagents, and what each primitive adds" width="100%"></a>
      <h3>Agent Systems Field Guide</h3>
      <p>A vendor-neutral guide with runnable labs for choosing between instructions, skills, tools, MCP, workflows and subagents.</p>
      <p><a href="https://github.com/c-mongan/agent-systems-field-guide#readme">Guide</a> · <a href="https://github.com/c-mongan/agent-systems-field-guide">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/c-mongan/narrated-deck-studio#readme"><img src="assets/cards/deck-studio-card.svg" alt="Pipeline diagram: source folder to narrated deck through four human approvals, ending in checksummed deliverables" width="100%"></a>
      <h3>Narrated Deck Studio</h3>
      <p>A local studio that turns a folder of source files into narrated PowerPoints and captioned videos, with four human approvals.</p>
      <p><a href="https://github.com/c-mongan/narrated-deck-studio">Code</a> · <a href="https://github.com/c-mongan/narrated-deck-studio/blob/main/docs/ARCHITECTURE.md">Architecture</a></p>
    </td>
  </tr>
</table>

## Tools

**Observability:** Datadog, OpenTelemetry, Azure Monitor, KQL<br>
**Build:** TypeScript, Python, Azure Functions, GitHub Actions, MCP, Agent Skills

[LinkedIn](https://www.linkedin.com/in/conor-mongan/) · [Diagram sources](docs/diagrams.md)
