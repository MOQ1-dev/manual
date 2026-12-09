# 2 - devices

| device | type | twin | real hardware | order |
|---|---|---|---|---|
| `band-qc-01` | screenless band | ready | verifying this week | soon |
| `ring-qc-01` | smart ring | ready | not verified yet | soon |
| glasses | smart glasses | planned | planned | planned |

## band-qc-01

screenless, all-day, long battery.

- **reads:** heart rate, HRV, SpO2, steps, sleep, skin temperature, battery
- **does:** time sync, find device
- **inside (maker's spec, not yet verified):** nordic nRF54L15, goodix GH3026 optical sensor, ST LSM6DSO motion sensor

## ring-qc-01

same platform as the band. proof that the second device on a platform takes hours, not weeks. its twin runs today and speaks the whole spec; nothing is verified on a real ring yet, so build against the twin first.

## want another device?

[open an issue](https://github.com/MOQ1-dev/manual/issues/new?title=Device%3A%20&body=Device%20%28name%20or%20link%29%3A%20%0AWhat%20you%27d%20build%3A%20%0AUnits%20%281-5%2C%2010-200%2C%20500%2B%29%3A%20): the device, what you'd build, how many units.
