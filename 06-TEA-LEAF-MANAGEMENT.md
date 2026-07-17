# Tea Leaf Management — Grinding, Flow, and Filtering

## The Challenge

Tea leaves must:
1. Be FREE in the liquid (not trapped in an infuser) — they participate in the entire process
2. Transfer from Vessel A to Vessel B as part of the pour (unfiltered slurry)
3. Boil together with thickened milk in Phase C
4. Be filtered ONLY at the final dispense step

## Tea Formats (What Goes In)

| Type | Size | Common brands/origins | Notes |
|------|------|-----------------------|-------|
| CTC (Crush-Tear-Curl) | 1-3mm granules | Tata, Brooke Bond, Wagh Bakri | Most common Indian chai tea |
| Orthodox leaf | 5-15mm irregular | Darjeeling, Ceylon, Assam whole leaf | Expands 2-3x when wet |
| Dust/fannings | <1mm powder | Tea bag contents | Already fine |
| Specialty | 20-30mm rolled | Oolong, green | Unlikely for chai but should handle |

## Solution: Integrated Grinder

### Why Grind?

1. **Consistent particle size** → consistent extraction every time
2. **Faster extraction** → less boiling time needed for same strength
3. **Handles any input format** — user drops in whatever tea they have
4. **Eliminates surprise clogs** at filter stage (uniform particles)
5. **Dose control** — grind only what's needed per recipe

### Grinder Design

```
TEA HOPPER (dry storage, sealed)
        │
        ▼
┌──────────────────────────┐
│  BURR GRINDER (ceramic)  │
│                          │
│  - Ceramic burrs (not    │
│    steel — avoids metal  │
│    taste with tannins)   │
│  - Adjustable gap        │
│  - 500-1000 RPM          │
│  - Dose by time/weight   │
└──────────┬───────────────┘
           │
           ▼
    Measured dose drops
    directly into Vessel A
    (already containing water)
```

### Grind Settings (Programmable)

| Setting | Particle size | Best for |
|---------|--------------|----------|
| Coarse | 2-3mm | Light brew, short steep, less tannin |
| Medium | 1-2mm | Standard chai (CTC equivalent) |
| Fine | 0.5-1mm | Strong decoction, kadak chai |
| Powder | <0.5mm | Maximum extraction, Turkish-style |

### Grinder-Free Option

For users who prefer pre-measured loose tea:
- Open Vessel A lid
- Drop tea directly into water
- Machine proceeds without grinding step
- Grinder is a convenience feature, not mandatory

## The Pour: Handling Slurry

When user pours Vessel A into Vessel B, it's a slurry (liquid + leaf particles):

**Design considerations for Vessel A pour spout:**
- Wide lip (40-50mm) — slurry doesn't bridge or clog
- Smooth radius — no edge for leaves to catch on
- Glass transparency — user can see all contents have poured out
- Slight internal channel/guide — directs flow predictably

**For commercial auto-tilt version:**
- Vessel tilts to 60-70° angle
- Wide pour channel (50mm+)
- Controlled tilt speed: slow start, faster once flow established
- Vibration motor assist if needed (shake last leaves out)

## Filtration: The Final Step Only

### Filter Design Requirements

Must handle: hot (90°C+) thickened milk with suspended tea leaf particles

| Challenge | Solution |
|-----------|----------|
| Fine particles in thick liquid | Larger mesh than you'd think — 500-800 micron |
| Milk fat clogs fine mesh fast | Coarser mesh + gravity flow (no pressure) |
| Must be fast (user is pouring) | Large surface area filter, not a small screen |
| Multiple brews per session (commercial) | Quick-swap or tap-to-clear design |
| Easy to clean | Single-piece stainless mesh, dishwasher safe |

### Filter Options

**Option A: Strainer Cradle (Home — Recommended)**
```
┌──────────────────────────┐
│  SS mesh strainer         │
│  sits over cup/carafe     │
│  (like a tea strainer,    │
│   but larger: 100mm dia)  │
└──────────────────────────┘
```
- User pours through it manually
- Shake into bin when done
- 30-second cleanup

**Option B: French Press Plunger (Alternative Home)**
- Plunger inside Vessel B pushes leaves down
- Pour clear liquid from top
- Pro: no separate strainer needed
- Con: adds complexity to vessel, harder to clean

**Option C: Automated Pour-Through (Commercial)**
- Vessel B tilts and pours through fixed mesh basket into serving carafe below
- Mesh basket auto-ejects into waste bin
- Or: rotating drum filter (continuous operation for kiosk)

## Key Principle

> Tea leaves are a PARTICIPANT in the process, not waste to be removed early.
> They are only waste at the moment of serving.

All machine design respects this — no premature filtering, no containment that prevents leaves from entering the milk.
