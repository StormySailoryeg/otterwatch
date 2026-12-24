# OTTERWATCH Mk I — complete shopping list

**Canadian supplier listing snapshot: 24 December 2026.** All prices in CAD, excluding tax and shipping. These are planning prices, not live quotes or purchase approvals. Availability must be checked before ordering.

## Budget summary

| Supplier | Planned low | Planned high |
|---|---:|---:|
| PiShop Canada | $122.00 | $122.00 |
| Staples Canada | $599.99 | $599.99 |
| Best Buy Marketplace | $0.00 | $0.00 |
| EcoFlow official / eBay Canada | $0.00 | $0.00 |
| Mouser Canada | $92.49 | $92.49 |
| RobotShop Canada | $13.14 | $13.14 |
| Canadian Tire | $9.28 | $9.28 |
| Promag Enviro | $41.15 | $80.74 |
| Local marine / hardware | $335.00 | $525.00 |
| **Total** | **$1,213.05** | **$1,442.64** |

Listed-price portion: $818.90. Quantities of zero identify alternatives or optional items. Choose only one power station. Raspberry Pi 4B (8 GB) and microSD are excluded because this build assumes they are already available. No cloud services or 3D-printed parts.

## Staged procurement

| Stage | Low CAD | High CAD | Release condition |
|---|---:|---:|---|
| 1 — Bench and monitoring | 109.05 | 109.05 | Verify existing equipment and compatibility. |
| 2 — Independent outdoor monitoring | 757.48 | 757.48 | Measure power, enclosure fit and night visibility. |
| 3 — Controlled freshwater trial (hold) | 346.52 | 576.11 | Site approval, physical segregation, electrical review and supervised commissioning required. |

## Line items

Unit prices are shown as a single amount or a range. Listed prices were observed on the snapshot date; quote and estimate rows are not verified offers. Supplier homepages are quote leads, not exact product listings.

### PiShop Canada

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 1 | Official Raspberry Pi 15W USB-C power supply (US black) | 1663 | 1 | 11.95 | Listed | In stock | 5.1V / 3A; Pi 4B compatible. Bench use and dry indoor AC supply. | [Product](https://www.pishop.ca/product/raspberry-pi-15w-power-supply-us-black/) |
| 1 | Armor passive cooling case, Pi 4B, black | 1728 | 1 | 14.95 | Listed | In stock | Aluminium; fits Pi 4B, thermal pads included. Not weatherproof; check camera ribbon clearance. | [Product](https://www.pishop.ca/product/armor-case-passive-cooling-for-raspberry-pi-4-model-b-black/) |
| 1 | Raspberry Pi Camera Module 3 NoIR | 445-1 | 1 | 36.45 | Listed | In stock | Official CSI camera; 200 mm 15-pin cable included. Current Pi OS + libcamera/rpicam; needs IR light in darkness. | [Product](https://www.pishop.ca/product/raspberry-pi-camera-module-3-noir/) |
| 1 | The Pi Hut tripod mount for Pi camera modules | 831-1 | 1 | 5.95 | Listed | In stock in listing | Fits Camera Module 3; tripod/support not included. Use fixed reversible mount. | [Product](https://www.pishop.ca/product/tripod-mount-for-raspberry-pi-camera-modules/) |
| 1 | Adafruit DS3231 precision RTC STEMMA QT | 3007 | 1 | 21.95 | Listed | In stock | 3.3 V logic; backup coin cell separate; confirm cable/terminal fit. Offline clock for logs and schedules. | [Product](https://www.pishop.ca/product/adafruit-ds3231-precision-rtc-stemma-qt/) |
| 1 | CR1220 3V coin cell | 993 | 1 | 0.95 | Listed | Stock not confirmed | Required for RTC backup; manufacturer confirms CR1220. | [Product](https://www.pishop.ca/product/cr1220-3v-coin-cell-battery/) |
| 1 | DS18B20 waterproof digital temperature probe + resistor | 119 | 1 | 9.95 | Listed | In stock | Local temperature monitoring; shutdown in freezing conditions. Verify sensor installation. | [Product](https://www.pishop.ca/product/waterproof-ds18b20-digital-temperature-sensor-extras/) |
| 1 | 40-pin extra-long GPIO stacking header | 152 | 1 | 3.95 | Listed | In stock | Check clearance with passive case and 40-pin connector. | [Product](https://www.pishop.ca/product/gpio-stacking-header-for-pi-abpi-2-extra-long-2x20-pins/) |
| 1 | Female-to-female 20 cm jumper cables (40-pack) | 285 | 1 | 2.95 | Listed | In stock | For bench prototyping only. Permanent installation uses secure terminals. | [Product](https://www.pishop.ca/product/40-x-jumper-cable-for-arduino-20cm/) |
| 3 | Monk Makes Dual Relay (low-voltage control candidate) | 3091 | 1 | 12.95 | Listed | In stock | Opto-isolated SSR; rated 16 V max, 1.5 A continuous and 2 A peak. Requires soldering; verify load and boot-off behavior; not sole safety isolation. | [Product](https://www.pishop.ca/product/dual-relay/) |

### Staples Canada

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 2 | EcoFlow RIVER 2 Max 512 Wh LiFePO4 power station (new) | ZMR610-US / 3050350 | 1 | 599.99 | Listed | Stock not shown; confirm delivery | Primary budget choice for approx. 29.3 h at 14 W and 80% usable. AC charging cable included; keep dry and ventilated; prove low-load behavior and runtime before purchase. | [Product](https://www.staples.ca/products/3050350-en-ecoflow-river-2-max-512wh-portable-power-station) |

### Best Buy Marketplace

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 2 | Jackery Explorer 300 Plus 288 Wh LiFePO4 power station | E300Plus / 19501148 | 0 | 269.00 | Listed | Online only; add to cart | Alternative only; 288 Wh estimated 16.5 hours at 14 W and 80% usable. Do not buy with primary battery. | [Product](https://www.bestbuy.ca/en-ca/product/jackery-explorer-300-plus-portable-power-station-288wh-for-outdoor-camping-hiking-and-road-trip-black/19501148?cmp=seo-19501148) |

### EcoFlow official / eBay Canada

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 2 | EcoFlow RIVER 2 Max 512 Wh certified refurbished | 842783121103 | 0 | 339.00 | Listed | 10+ available in listing; recheck | Alternative, not budgeted. Seller listed as Ecoflow Official Canada; confirm warranty and condition; buy only one power station. | [Product](https://www.ebay.ca/itm/166239080457) |

### Mouser Canada

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 2 | Hammond polycarbonate enclosure, clear lid, 240 × 160 × 90 mm | 1554V2GYCL | 1 | 74.49 | Listed | 108 in stock in listing | Type 4X/IP66 per product data; verify exact dimensions, intact seals, temperature, IR reflections and RF before mounting. Not for power station. | [Product](https://www.mouser.ca/en/ProductDetail/Hammond-Manufacturing/1554V2GYCL?qs=k5YXvLLCsLH9LS7S%252BZo8hA%3D%3D) |
| 2 | Rated cable glands and enclosure mounting hardware | TBD after cable measurement | 1 | 18.00 | Estimate | Not checked | Match gland to cable outer diameter and enclosure wall; use suitable corrosion-resistant fixings. | [Supplier / quote](https://www.mouser.ca/) |

### RobotShop Canada

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 3 | DFRobot immersible water pump with tubing | FIT0200 / RB-Dfr-191 | 1 | 13.14 | Listed | 7 in stock in listing | 3.5–12V DC, 0.5–5W, max head 2.2m (about 3.1 psi static); candidate for gentle dispersed flow only. Not marine-rated; bench-test flow, leaks and dry-run handling. | [Product](https://ca.robotshop.com/products/immersible-water-pump-water-tube) |

### Canadian Tire

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 3 | Food-grade 19 L bucket (freshwater only) | 058-1060-4 | 1 | 4.79 | Listed | Online listing; local stock unknown | Wide opening suits submersible pump; secure against movement, keep separate from potable supply. | [Product](https://www.canadiantire.ca/en/pdp/canadian-tire-bucket-5-g-0581060p.html) |
| 3 | Matching 19 L bucket lid | 058-1031-4 | 1 | 4.49 | Listed | Add to cart; local stock unknown | Fits bucket 058-1060; retain venting, secure tubing and prevent spills. | [Product](https://www.canadiantire.ca/en/pdp/canadian-tire-plastic-food-grade-safe-bucket-lid-5-gallon-0581031p.html) |

### Promag Enviro

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 3 | Flowline LV20-series mini-float level switch | LV20; choose mounting variant | 1 | 41.15–80.74 | Quote | Quote required | Manufacturer family supports dry-contact level sensing. Choose specific vertical/horizontal variant after measuring tank. Low-water shutdown. | [Supplier / quote](https://www.promagenviro.com/tank-level-sensor-flowline-lv20?category=38700&sc=7) |

### Local marine / hardware

| Stage | Part | SKU / model | Qty | Unit CAD | Price basis | Availability | Conditions | Link |
|---:|---|---|---:|---:|---|---|---|---|
| 1 | Soldering/crimping tools if not owned | TBD; inventory first | 0 | 25.00–50.00 | Estimate | Optional; inventory first | Not included in current budget. Select only if required by final hardware and not available. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 2 | Removable camera/enclosure mounting materials | TBD after site inspection | 1 | 25.00 | Estimate | Not checked | Padded clamps and corrosion-resistant fasteners; no holes in original surfaces. Confirm mounting geometry. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 2 | Low-output IR illumination and compatible supply | TBD after night test | 1 | 40.00 | Estimate | Not checked | Buy only if existing ambient lighting insufficient; verify IR eye safety, outdoor rating, draw, glare and field of view. No illumination off the installation area. | Quote required |
| 3 | Broad low-head water diffuser / splash header | TBD after flow test | 1 | 15.00 | Estimate | Not checked | Fixed, dispersed flow across unoccupied boarding area; do not use a jet, turret or aiming hardware. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 3 | Water hose/fittings and removable retaining hardware | TBD after outlet measurement | 1 | 20.00 | Estimate | Not checked | Match actual outlet and tubing; include strain relief and secured hose/catchment. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 3 | Pump supply, manual cutoff and protected DC connection | TBD after electrical check | 1 | 35.00 | Estimate | Not checked | Regulated DC supply, fuse, positive isolation and protected connectors; verify voltage, pump startup current, polarity and marine electrical review. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 3 | Spill containment, non-slip protection and removable barriers | TBD after inspection | 1 | 30.00 | Estimate | Not checked | Prioritize exclusion and dry walking surfaces. No entanglement or blocked escape routes. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 3 | Independent hardware safety cutoff timer | TBD after circuit review | 1 | 100.00–250.00 | Estimate | Quote required | Independent fail-off controller rated for chosen DC load; not a repeating-only cycle timer. Qualified review and fault testing required. | [Supplier / quote](https://www.mouser.ca/) |
| 3 | Leak detection sensor / protected interface | TBD after mounting | 1 | 20.00 | Estimate | Quote required | Select suitable water detection sensor/interface; failure must disable operation. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 3 | Physical access safety interlock | TBD after site assessment | 1 | 35.00–75.00 | Estimate | Quote required | Prevent water operation when safe isolation is lost. AI/PIR alone not an occupancy safety interlock. | [Supplier / quote](https://www.stevestonmarine.com/) |
| 3 | Permanent low-voltage wiring, RTC cable and connectors | TBD after measurements | 1 | 15.00 | Estimate | Quote required | Secure connections, strain relief; confirm required connector types and any soldering equipment. | [Supplier / quote](https://www.stevestonmarine.com/) |

## Power and commissioning

Default 512 Wh budget choice: projected 29.3 hours at a 14 W assumed average load and 80% usable energy. This is not a measured result. Confirm the low-load cutoff, recharge arrangements, and actual runtime. Keep the station dry and ventilated within manufacturer limits.

Monitoring is independent of the optional freshwater feature. No animal targeting, high-pressure jets, vinegar, or discharge toward docks or occupants. Hold Stage 3 purchases until site permission, physical segregation, safe drainage, and qualified review are secured. Do not enable automatic discharge before supervised acceptance tests and verified emergency shutdown and fault protection.

[Wildlife coexistence guidance (BC SPCA)](https://spca.bc.ca/wp-content/uploads/best-practices-river-otter-and-mink.pdf)

Machine-readable version: [shopping-list.csv](shopping-list.csv).
