# 1 - how MOQ1 works

```
spec → twin → your agent builds → 1 unit → pilot → production
```

**spec.** one file per device, `device.yaml`: every command and response, with hex examples. each field says how we know it: verified on hardware, community, vendor doc, or unknown. we never guess a byte.

**platform.** devices from different factories often share a chip and a protocol. we write the platform once; each device adds only what differs.

**twin.** speaks the device's exact bytes, bad days included: dropped connections, low battery, band off the wrist.

**your agent.** any agent. `AGENTS.md`, a CLI with `--json` on every command, and an MCP server.

**real unit.** same code. flip from twin to hardware with one switch.

**white-label app.** web, android, ios. works with every device. fork it, change one file, ship it under your brand.

**what we don't do:** medical claims (no blood pressure, no glucose), lock-in, hidden prices.

**disclaimer.** software is provided as-is with no warranty, MOQ1 devices are wellness devices, not medical devices, builders are responsible for the laws where their users are, and MOQ1 does not receive or store their users' data. see [7 - disclaimer](7%20-%20disclaimer.md).
