# Side-Heated Glass Vessel — Heating System

## Core Concept: Heat From the Sides, Not the Bottom

Traditional bottom heating (induction, coil, gas) creates a hot plate that tea/milk directly contacts. This causes burning, charring, and flavor degradation.

Side-heating inverts this: the vessel walls are heated, creating natural convection that keeps solids away from hot surfaces.

## Physics: Convection in Side-Heated Vessels

```
        │    ↑↑↑    │
        │  ↗     ↖  │
   HEAT │↑         ↑│ HEAT
        │↑   ←←←  ↑│
        │↑  ↙   ↘ ↑│
        │ ↓↓  →→  ↓↓│
        └────────────┘
          cool bottom
```

1. Liquid touching heated glass walls absorbs heat → becomes less dense → rises
2. Cooler liquid in the center sinks toward bottom
3. Creates a toroidal (donut-shaped) circulation
4. Tea leaves are denser — they settle toward the COOL bottom
5. Gentle circulation keeps them tumbling, never parked on a hot surface long enough to char
6. Milk proteins behave similarly — no scorching on continuously refreshing boundary layer

## Implementation: Silicone Band Heaters

### Cross-Section

```
         ┌──── open top (pour spout) ────┐
         │                                │
   ┌─────┤  GLASS WALL (3mm borosilicate) ├─────┐
   │░░░░░│                                │░░░░░│  ░ = silicone
   │░░░░░│    ~~~ liquid + leaves ~~~     │░░░░░│      heating
   │░HEAT│                                │HEAT░│      band
   │░░░░░│    ↑ hot liquid rises ↑        │░░░░░│
   │░░░░░│                                │░░░░░│
   │░░░░░│    leaves settle gently        │░░░░░│
   │░░░░░│    ↓  ↓  ↓  ↓  ↓  ↓         │░░░░░│
   └─────┤                                ├─────┘
         │    COOL BOTTOM (unheated)       │
         └────────────────────────────────┘
              [Load cell underneath]
```

### Two-Zone Heating

```
SIDE VIEW:

    ┌─────────┐ ← Open top / pour lip
    │         │
    │  COOL   │ ← Upper 40% unheated (reduces foam/overflow)
    │  ZONE   │
    ├─────────┤
    │░░░░░░░░░│ ← Upper heating zone (30% of power)
    │░ ZONE 2░│    Used for gentle simmer during reduction
    ├─────────┤
    │░░░░░░░░░│ ← Lower heating zone (70% of power)
    │░ ZONE 1░│    Main power for rapid boil-up
    │░░░░░░░░░│
    └─────────┘
     (cool base)
```

**Two-zone advantage:**
- Heat lower zone hard for rapid boil-up
- Shift to upper zone only for gentle simmering during reduction
- Milk foam forms at top — if only bottom half is hot, foam gets less energy pushing it over

### Heating Band Specification

| Parameter | Value |
|-----------|-------|
| Material | Food-grade silicone + etched foil element (nichrome wire) |
| Temperature range | 0-250°C (we use max 105°C) |
| Watt density | 2-5 W/cm² |
| Coverage | Lower 60% of vessel height |
| Zones | 2 independently controlled |
| Attachment | Clamshell snap-on — vessel slides in/out |
| Response time | Reaches 100°C in wall within 60 seconds |

### Power Per Position

| Vessel | Max Volume | Power | Coil Coverage |
|--------|-----------|-------|---------------|
| A (Decoction) | 500ml | 1500W total (Zone 1: 1050W, Zone 2: 450W) |
| B (Milk/Combine) | 1200ml | 1800W total (Zone 1: 1250W, Zone 2: 550W) |

### Power Management (Fits Standard Outlets)

Total peak: 1500 + 1800 = 3300W

Indian homes: 15A × 230V = 3450W available. Fits within a single outlet.

Time-sliced operation for safety margin:
```
Phase 1 (0-2 min):   A=1500W, B=1200W  = 2700W  ✓ (both heating up)
Phase 2 (2-5 min):   A=1000W, B=1800W  = 2800W  ✓ (A simmering, B catching up)
Phase 3 (5-10 min):  A=800W,  B=1000W  = 1800W  ✓ (both reducing)
Phase 4 (10-15 min): A=OFF,   B=1000W  = 1000W  ✓ (combined boil)
```

## The Clamshell Jacket (Removable Vessel Design)

The glass vessel slides in and out of the heating jacket:

```
OPEN (cleaning/removal):           CLOSED (brewing):

    ┌───────┐                        ╔═══════╗
    │ glass │                        ║░glass░║
    │vessel │   ←→ slides out        ║░vessel║
    │       │                        ║░░░░░░░║
    └───────┘                        ╚═══════╝
                                     jacket clamped
    ┌═══   ═══┐
    │░░     ░░│ ← jacket open
    │░░     ░░│
    └═══   ═══┘
```

**Mechanism:** Spring-loaded latch or magnetic closure. One-hand operation.

## Vessel Shape: Inverted Truncated Cone

```
        ╱──────────────╲     ← Wide mouth: easy pour, easy clean,
       ╱                ╲       easy to see inside, less boil-over
      │                  │      (more surface area for steam escape)
      │                  │
       ╲                ╱    ← Narrow base: concentrates liquid
        ╲──────────────╱       as volume reduces, keeps leaves in
                               contact, smaller machine footprint
```

**Benefits:**
- As liquid reduces, surface level drops less (narrower base = less volume per cm of height)
- Easier to pour — wider lip
- Self-centering in heating jacket
- Leaves concentrate at bottom = better extraction as volume drops
- Easier to wash — smooth radius at base, no tight corners

## Alternative: Induction (for Commercial Version)

For commercial machines where speed matters more than side-heating elegance:

**Glass with ferromagnetic base disc:**
```
┌──────────────────────┐
│   Borosilicate glass │  ← Transparent body
│   body               │
│                      │
│   ~~~ liquid ~~~     │
│                      │
├══════════════════════╡  ← Bonded stainless steel disc
│  Ferromagnetic base  │     (magnetic, induction-compatible)
└──────────────────────┘
     [Induction coil]
```

- Faster heating (induction is 90%+ efficient)
- Bottom heating (requires magnetic stirrer to prevent burning)
- Trade-off: loses the side-heat anti-burn advantage
- Compensate with: aggressive stirring + PFA coating on base disc interior

## Milk Overflow Prevention

Glass enables elegant optical/capacitive sensing:

### IR Beam Break
```
    ┌─────────────────┐
    │   ┃         ┃   │  ← IR emitter and receiver
    │   ┃ · · · · ┃   │     across "danger zone"
    │   ┃         ┃   │     (3cm below rim)
    │   foam rising ↑  │
    │   ~~~~~~~~~~     │
    │   milk below     │
    └─────────────────┘
```

When foam breaks beam → instant power cut. Response: <100ms.
Milk rises at ~2cm/sec → 3cm margin = 1.5 seconds grace.

### Capacitive Level Sensor
- Strip on outside of glass at max-fill line
- Liquid touching that height changes capacitance
- Triggers power cut
- Works through glass — no contact with liquid

### Power-Resume Cycle
After foam collapses (beam restored):
- Wait 2 seconds
- Resume at 60% power
- Gradually ramp back to full
- Repeat cycle as needed

This mimics the human behavior of reducing flame, waiting, then resuming.
