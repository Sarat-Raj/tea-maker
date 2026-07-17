# Next Steps — Open Questions & Future Work

## Open Design Questions

### 1. The Pour Moment (Safety & Ergonomics)
- User is pouring boiling slurry (100°C, leaves + liquid) — how to make this safe?
- Handle design for glass vessels (heat-resistant silicone grip? detachable handle?)
- Weight when full: Vessel B with combined contents = ~1.2L = 1.2kg + vessel weight
- Spout design for clean pour (no drip, no splash, wide enough for leaves)
- Left-hand vs right-hand pouring?

### 2. Stir Bar During Pour
- When user lifts vessel to pour, does the stir bar fall out?
- Solution A: Heavy bar + concave (dished) vessel bottom = bar stays put
- Solution B: Magnetic "parking" spot at bottom of vessel holds bar
- Solution C: Bar is large enough to be caught by pour spout geometry
- Needs physical prototyping to validate

### 3. Glass Durability Over Thousands of Thermal Cycles
- Borosilicate can handle it (lab equipment does this)
- But need to validate for THIS specific vessel shape and wall thickness
- Thermal fatigue testing: 1000+ cycles of room temp → 100°C → rinse under cold tap
- Assess with/without coating (coating could mask micro-cracks)

### 4. Exact Heating Profile for Milk
- Power ramp-up curve: too fast = overflow before sensor reacts
- Sensor response time (100ms) vs. milk rise speed (2cm/sec) = safe
- But what about the initial heating phase? Milk foams unpredictably during first boil.
- Need experimental data: film milk heating in glass, measure foam speed vs. temperature

### 5. Form Factor / Industrial Design
- What does this look like on a kitchen counter?
- Size constraints (Indian kitchens are small)
- Footprint target: 30cm × 20cm × 35cm tall?
- Aesthetic language: premium but warm (not cold/clinical lab equipment)
- Color: see through glass as design feature, not hidden

### 6. The Grinder-to-Vessel Transition
- Ground tea needs to land in vessel A which contains water
- Gravity chute? Dosing funnel?
- What about wet splashback from boiling water hitting the chute?
- Sequence: fill water FIRST, grind tea INTO water (avoids dry tea blowing away)

## Validation Needed

### Prototype Phase 1: Process Validation
- [ ] Build a manual version (glass vessels + external band heaters + thermometer + kitchen scale)
- [ ] Confirm side-heating creates sufficient convection to prevent burning
- [ ] Measure actual reduction times at different wattages
- [ ] Test various tea types (CTC, orthodox, dust) with grinder
- [ ] Validate overflow sensor concept (IR beam + power cut timing)
- [ ] Confirm stir bar stays in vessel during pour

### Prototype Phase 2: Integrated Control
- [ ] ESP32 controlling heating bands via SSR
- [ ] Load cell integration for volume tracking
- [ ] Basic UI (just LCD + buttons)
- [ ] Automated heating profile execution
- [ ] Test 50+ brew cycles for reliability

### Prototype Phase 3: User Testing
- [ ] Give to 10-20 Indian households for 2 weeks
- [ ] Feedback on: taste quality, ease of use, cleaning, form factor
- [ ] Compare output to their stovetop method (blind taste test)
- [ ] Identify pain points and missed requirements

## Regulatory Pathway

| Market | Certification | Notes |
|--------|--------------|-------|
| India | BIS (ISI mark) for electrical appliances | IS 302 (safety), IS 4250 (heating appliances) |
| India | FSSAI (if sold with tea/food products) | Only if bundling consumables |
| EU | CE marking (LVD + EMC directives) | Required for import/sale |
| US | UL/ETL listing | Required for retail |
| Global | IEC 60335-1 (safety of household appliances) | Base standard |
| Food contact | NSF/ANSI 2 (voluntary but credibility-building) | Commercial version should target this |

## Business Questions

- Patent filing: Parallel reduction + combination brewing method — is this patentable? (Likely yes as a machine/process patent)
- Trademark: Brand name, visual identity
- Manufacturing partner: India-based (cost), with export capability
- Distribution: D2C (online first) vs. retail partnerships
- Pricing strategy: Premium positioning or volume play?
- Tea brand partnerships: Co-branded tea blends optimized for the machine?
- Subscription model: Premium recipes + tea delivery + maintenance kits

## Research Still Desired

- [ ] Deep dive into existing Indian chai machine patents (USPTO + Indian Patent Office)
- [ ] Competitive teardown: Chai Point, Cherise, Tapri machines — what do they actually do inside?
- [ ] Material science: Long-term silicone band heater performance on glass
- [ ] Market sizing: Willingness to pay survey in target demographics
- [ ] Talk to chai tapri owners: What would make them switch from gas stove?
- [ ] Supply chain: Borosilicate glass vessel manufacturers in India (Borosil, HNG, Piramal Glass)
- [ ] Regulatory consultation: BIS certification timeline and cost for new appliance category
