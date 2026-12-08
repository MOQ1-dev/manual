# 1 - How MOQ1 works

```
spec → twin → your agent builds → 1 unit → pilot → production
```

**Spec.** One file per device, `device.yaml`: every command and response, with hex examples. Each field says how we know it: verified on hardware, community, vendor doc, or unknown. We never guess a byte.

**Platform.** Devices from different factories often share a chip and a protocol. We write the platform once; each device adds only what differs.

**Twin.** Speaks the device's exact bytes, bad days included: dropped connections, low battery, band off the wrist.

**Your agent.** Any agent. `AGENTS.md`, a CLI with `--json` on every command, and an MCP server.

**Real unit.** Same code. Flip from twin to hardware with one switch.

**White-label app.** Web, Android, iOS. Works with every device. Fork it, change one file, ship it under your brand.

**What we don't do:** medical claims (no blood pressure, no glucose), lock-in, hidden prices.
