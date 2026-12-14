# Datadog SRE Agent

An evidence-driven AI agent skill for site reliability engineering, proactive health checks, incident investigation, and controlled Datadog operations.

## Overview

Observe → Detect → Correlate → Diagnose → Assess impact → Recommend → Act when permitted → Verify.

The agent correlates infrastructure, APM, DBM, RUM, logs, Error Tracking, monitors, incidents and deployment events. It operates read-only by default and does not use Bits AI.

## Getting started

1. Connect a compatible AI agent runtime to Datadog through supported tools or an MCP integration.
2. Configure authentication securely in that runtime; grant least-privilege access.
3. Load `SKILL.md` as agent instructions (or adapt it to your runtime's skill format).
4. Start with a read-only health check for a known service and environment.
5. Validate tool coverage and permissions before enabling any write workflows or scheduling.

This repository provides agent instructions, not a standalone executable, MCP server, or hosted service. Scheduling, authentication, and tool mappings depend on your runtime.

## Example prompts

- Check production health for the last hour and report only actionable findings.
- Correlate frontend checkout failures with backend traces and logs.
- Investigate database latency following the latest deployment.
- Recommend a monitor threshold based on observed telemetry.

## Safety

Read-only by default. Explicit authorization is required for supported monitor/dashboard changes and issue workflow actions. External production remediation is not implied. Never commit credentials or customer telemetry.

See [SKILL.md](SKILL.md), [security guidance](SECURITY.md), and [examples](examples/prompts.md).

## License

MIT License. See [LICENSE](LICENSE).

Created by John Mark M. Benedicto.

## Disclaimer

Independent community project; not an official Datadog product. Datadog is a trademark of its respective owner.
