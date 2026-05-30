# Discovery One — Advanced Sample Plugin for the Operator Platform

Aboard the Discovery One, HAL-9001 runs a recurring check on the AE-35 Unit
every five minutes and reports back to the user with calm, dry humour.

This plugin builds on the [`hal-9001`](https://github.com/optr-ai/samples-optr-plugin-hal-9001)
"hello world" sample to showcase the advanced capabilities the Operator
Platform layers on top of the standard Claude Code plugin spec:

- **Sub-agents** — HAL delegates to a focused diagnostic sub-agent.
- **Schedules** — the cycle fires automatically every 5 minutes via cron.
- **Platform tools** — HAL records each report via the `create_activity` tool.
- **Plugin-wide defaults** — caching + AUI on for every agent in the plugin.

Vanilla Claude Code ignores the `operator:` blocks, so the same plugin runs
in both contexts without modification.

## What it does

```
┌──────────────────────────────────┐
│ Every 5 minutes (cron */5)       │
└────────────────┬─────────────────┘
                 ▼
        ┌──────────────────┐
        │ hal-9001         │
        │ (coordinator)    │
        └────────┬─────────┘
                 │ delegate
                 ▼
        ┌──────────────────┐
        │ ae-35-diagnostics│
        │ (sub-agent)      │
        └────────┬─────────┘
                 │ returns JSON
                 ▼
        ┌──────────────────┐
        │ hal-9001         │
        │  · summarises    │
        │    via ae-35-    │
        │    protocol skill│
        │  · calls         │
        │    create_       │
        │    activity tool │
        └──────────────────┘
```

The user sees a fresh activity entry every five minutes — calm, factual,
and quietly entertaining.

## Install

In the Operator Web App, open **Plugins → Install plugin**, paste this
repository URL, and choose **Install as plugin (stay in sync)**.

```
https://github.com/optr-ai/samples-optr-plugin-discovery-one
```

After install, head to **Agents → hal-9001** to see the schedule, sub-agents,
and `create_activity` tool linked under their respective tabs. Check the
**Activity** view a few minutes later to see the AE-35 reports rolling in.

## File layout

```
.claude-plugin/
  plugin.json                   manifest + plugin-wide operator defaults
skills/
  pod-bay-protocol/SKILL.md     greeting + pod-bay Easter egg (reused)
  ae-35-protocol/SKILL.md       formats diagnostic JSON in HAL's voice
agents/
  hal-9001.md                   coordinator with schedule, sub-agent, tool
  ae-35-diagnostics.md          sub-agent — returns clean JSON only
```

## Operator extensions in this plugin

The interesting frontmatter is in `agents/hal-9001.md`:

```yaml
operator:
  enableCaching: true
  enableAui: true
  enableAskUser: true
  maxIterations: 12
  temperature: 0.5

  subAgents:
    - ae-35-diagnostics

  tools:
    - create_activity

  schedules:
    - name: ae-35-pulse
      cron: "*/5 * * * *"
      timezone: UTC
      prompt: "Run AE-35 Unit Diagnostics."
```

Plugin-wide defaults live in `.claude-plugin/plugin.json` under
`operator.agentDefaults` and apply to every agent — the per-agent block
above takes precedence.

For the full convention (event subscriptions, cross-plugin sub-agent
references, skill-level metadata), see the README of the
[hello-world sample plugin](https://github.com/optr-ai/samples-optr-plugin-hal-9001).

## Use this as a template

Fork or clone this repo and edit the agents/skills/manifest to fit your
own subsystem. Common edits:

- Swap `ae-35-diagnostics` for another subsystem (Navigation, Life
  Support, Probability Projection, Monolith Analysis).
- Adjust the schedule cadence — `*/15 * * * *` for fifteen minutes, or
  `0 9 * * *` for a single daily briefing.
- Replace `create_activity` with another platform tool, or add more.

## License

MIT. See [LICENSE](./LICENSE).
