# OTTERWATCH Mk I

**Open-source, local-first wildlife monitoring for small vessels.**

> Status: planning and procurement. No production software, completed hardware, field tests, or deployment are claimed yet.

## Goals

- Run on a Raspberry Pi 4B (8 GB) with local camera recording and event review.
- Operate without internet access, cloud accounts, subscriptions, or a 3D printer.
- Use a self-contained rechargeable power source and reversible, weather-conscious mounting.
- Provide automatic monitoring, local event logs, health checks, and a local dashboard.
- Evaluate a separate, fixed, gentle freshwater feature only where approved and physically isolated from people, animals, walking surfaces, and neighboring boats.

## Non-goals

No animal-targeting or tracking-to-actuation interfaces, aiming mechanisms, projectiles, high-pressure jets, vinegar or chemical sprays. The camera never controls the water feature. Water hardware stays disabled until site approval, professional installation review, and supervised acceptance tests. Emergency shutoff must remain available even when automatic monitoring is enabled.

## Planned architecture

- **Monitoring:** Raspberry Pi OS, Python, compatible camera, local storage and a local-only dashboard.
- **Independent power:** rechargeable power station, appropriate regulated supply, monitoring and power-loss recovery.
- **Protection:** ventilated/protected mounting, weatherproof cable entry, and suitable corrosion-resistant hardware.
- **Optional fixed-area water feature:** separate control and safety review; no camera-to-water connection.

## Procurement and documentation

- [Complete Canadian supplier shopping list](docs/shopping-list.md) — parts, quantities, CAD prices, availability, links and purchasing stages.
- [Shopping list CSV](docs/shopping-list.csv) — machine-readable procurement data.
- [Hardware planning](docs/hardware.md)
- [Development roadmap](docs/roadmap.md)

## Development and contributions

Contributions are welcome via issues and pull requests. Keep private location data, credentials, real footage, and personal procurement records out of this public repository. Do not expose the dashboard directly to the internet. Proposals must respect the non-goals above.

## License

[MIT](LICENSE)
