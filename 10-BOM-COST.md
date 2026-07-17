# Bill of Materials & Cost Estimates

## Home Version — "Chai One"

### BOM Breakdown

| Category | Component | Qty | Unit Cost (USD) | Total |
|----------|-----------|-----|----------------|-------|
| **Vessels** | Borosilicate glass vessel (tapered, 500ml) | 1 | $18 | $18 |
| | Borosilicate glass vessel (tapered, 1200ml) | 1 | $25 | $25 |
| **Heating** | Silicone band heater, 2-zone, 1500W | 1 | $30 | $30 |
| | Silicone band heater, 2-zone, 1800W | 1 | $35 | $35 |
| | SSR (Solid State Relay) 25A | 4 | $5 | $20 |
| **Sensing** | Load cell 5kg + HX711 ADC | 2 | $8 | $16 |
| | K-type thermocouple + MAX6675 | 2 | $5 | $10 |
| | IR beam break sensor (overflow) | 2 | $3 | $6 |
| **Stirring** | Brushless DC motor (magnetic stirrer) | 2 | $10 | $20 |
| | PTFE stir bar (octagonal) | 2 | $4 | $8 |
| **Grinder** | Ceramic burr assembly + motor | 1 | $35 | $35 |
| | Tea hopper (sealed, 200g capacity) | 1 | $5 | $5 |
| **Control** | ESP32-S3 dev module | 1 | $7 | $7 |
| | 3.5" IPS LCD display + driver | 1 | $15 | $15 |
| | PCB (custom, assembled) | 1 | $12 | $12 |
| | Power supply (5V/3.3V for logic) | 1 | $5 | $5 |
| | Buttons, knobs, encoder | 1 set | $8 | $8 |
| **Housing** | Sheet metal body (powder coated) | 1 | $35 | $35 |
| | Drip tray (304 SS) | 1 | $8 | $8 |
| | Rubber feet (100mm height) | 4 | $2 | $8 |
| | Clamshell jacket latches (spring) | 2 | $3 | $6 |
| **Filter** | SS mesh strainer (316L, 500μm) | 1 | $7 | $7 |
| **Misc** | Wiring, connectors, thermal fuses | 1 set | $15 | $15 |
| | Power cord (3-pin, India standard) | 1 | $3 | $3 |
| | Packaging | 1 | $10 | $10 |
| | | | | |
| | **TOTAL BOM** | | | **$407** |

### Pricing Model

| | Amount |
|---|--------|
| BOM cost | $407 |
| Assembly labor | $40-60 |
| Testing/QC | $20 |
| Landed cost | ~$470-490 |
| Retail margin (2x) | ~$940-980 |
| **Target retail price** | **$499-799** (₹42,000-67,000) |

### Cost Reduction Opportunities (Volume Production)

| At volume | BOM reduction | Target retail |
|-----------|--------------|---------------|
| 1,000 units | -15% (~$346) | $599 |
| 10,000 units | -30% (~$285) | $449 |
| 50,000 units | -40% (~$244) | $349 |
| 100,000+ units | -45% (~$224) | $299 |

At 100K+ volume, this can retail at ₹25,000 — competitive with premium kitchen appliances in India (Preethi, Butterfly, Philips premium range).

## Commercial Version — "Chai Pro"

### Additional/Upgraded Components

| Component | Change from Home | Added Cost |
|-----------|-----------------|------------|
| Larger vessels (2L + 3L) | Thicker glass, glass-ceramic option | +$40 |
| Higher-power heating (2500W + 3000W) | Larger bands, beefier SSRs | +$50 |
| 7" touchscreen | Replaces 3.5" LCD | +$40 |
| WiFi + cloud connectivity | Already on ESP32, needs cloud service | +$5 hardware |
| Auto-tilt mechanism (2× motorized pivot) | Stepper motor + frame | +$80 |
| Larger grinder (500g hopper) | Bigger burrs, stronger motor | +$30 |
| Additional strainer (quick-swap) | Second filter basket | +$7 |
| Heavier-duty housing (all steel) | Larger enclosure | +$60 |
| Steam wand assembly | Boiler + wand + valve | +$60 |
| Safety certifications (BIS, CE) | Testing + documentation | +$20/unit amortized |
| | **Additional cost** | **+$392** |
| | **Total BOM (commercial)** | **~$800** |
| | **Target retail** | **$2,000-3,500** |

## Kiosk Version — "Chai Cart"

### Additional Requirements

| Component | Purpose | Added Cost |
|-----------|---------|------------|
| Continuous milk cooling reservoir | Health code compliance | +$150 |
| Multiple batch vessels (4-6 positions) | Throughput | +$200 |
| Industrial auto-tilt frames | Repeated cycling durability | +$200 |
| Water tank (20L) OR plumb connection | Self-contained operation | +$50 |
| Cash/UPI payment integration | Commercial operation | +$100 |
| IP65 enclosure | Outdoor/splash protection | +$100 |
| Larger display + menu board | Customer-facing | +$80 |
| Generator/battery compatible PSU | Mobile operation | +$150 |
| | **Total BOM (kiosk)** | **~$1,800** |
| | **Target retail** | **$5,000-8,000** |

## Recurring Revenue Opportunities

| Item | Frequency | Price | Margin |
|------|-----------|-------|--------|
| Replacement glass vessels | Every 2-5 years | $25-35 | 60% |
| Ceramic grinder burrs | Every 3-5 years | $20-25 | 70% |
| Stir bars (pack of 2) | Every 3-5 years | $8-10 | 75% |
| Strainer mesh | Every 5 years | $8-12 | 70% |
| Descaling sachets (pack of 12) | Monthly for commercial | $8-12 | 80% |
| Premium tea blends (partnerships) | Ongoing | Variable | Revenue share |
| Recipe packs (downloadable) | Ongoing | $2-5 | 95% |
| Extended warranty | Annual | $30-50 | High |

## Competitive Pricing Context (India Market)

| Product | Price (INR) | What it does |
|---------|-------------|-------------|
| Preethi mixer-grinder (premium) | ₹8,000-15,000 | Grinds, not brews |
| Morphy Richards OTG | ₹10,000-18,000 | Oven, not beverage |
| Nespresso Vertuo (imported) | ₹20,000-35,000 | Coffee pods only |
| De'Longhi espresso machine | ₹30,000-80,000 | Coffee, no chai capability |
| Chai Point commercial machine | ₹50,000-2,00,000 | Premix, not fresh brew |
| **Our Home version (at scale)** | **₹25,000-50,000** | **Fresh, authentic, programmable chai** |

**Positioning:** Premium appliance, priced between a good mixer-grinder and an imported coffee machine. Justified by daily use (2-4 times/day for an Indian household) and flavor quality no other machine delivers.
