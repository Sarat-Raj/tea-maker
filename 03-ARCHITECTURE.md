# Machine Architecture

## Design Philosophy

> "The machine is a brain that controls vessels — not a vessel that contains pipes."

### What We Rejected (and Why)

| Approach | Why it fails |
|----------|-------------|
| Piped espresso-machine style | Tea+milk coats every surface it touches. More pipes = more contamination, more cleaning, more failure points, more places flavor degrades. |
| Infuser basket that traps leaves | Contradicts the process — leaves MUST travel into the milk for the combined boil |
| Filter before transfer | Same — filtering happens ONLY at serve time |
| Pump-driven transfer | Slurry (leaves + liquid) will clog pumps. And it adds surfaces. |
| Single-vessel sequential | Too slow. Parallel reduction is essential for the process. |

### What We Chose: Side-Heated Glass Vessels, User Pours (Home) / Auto-Tilt (Commercial)

**The only surfaces that touch liquid are the insides of 2 glass vessels and a final strainer.** That's it.

## Architecture: Two-Position Machine

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   POSITION A (Decoction)        POSITION B (Milk / Combine)  │
│                                                              │
│   ┌─── glass vessel A ───┐    ┌─── glass vessel B ───┐     │
│   │                       │    │                       │     │
│   │  water + tea leaves   │    │  milk (± sugar)       │     │
│   │  boiling, reducing    │    │  boiling, reducing    │     │
│   │                       │    │                       │     │
│   └───────────────────────┘    └───────────────────────┘     │
│   [░░ heating jacket A ░░]    [░░ heating jacket B ░░]      │
│   [    load cell A       ]    [    load cell B       ]      │
│   [    mag stirrer A     ]    [    mag stirrer B     ]      │
│                                                              │
│   ┌────────────────────────────────────────────────────┐    │
│   │              CONTROL + DISPLAY                      │    │
│   │  [A: 480→290ml ████████░░ 72%]  [Temp: 99°C]      │    │
│   │  [B: 720→480ml ██████░░░░ 58%]  [Temp: 94°C]      │    │
│   │                                                     │    │
│   │  Status: "A ready. Pour A into B."                  │    │
│   │                                                     │    │
│   │  [Profile: Dad's Kadak] [☕☕☕ 3 cups]              │    │
│   └────────────────────────────────────────────────────┘    │
│                                                              │
│   [Grinder]  [Water reservoir]  [Steam wand]                │
│                                                              │
│   ════════ FILTER + SERVE POSITION ═════════                │
│   ┌──────────────────────────────┐                          │
│   │  Strainer cradle (stainless  │                          │
│   │  mesh, removable, sits over  │                          │
│   │  cup or carafe)              │                          │
│   └──────────────────────────────┘                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## Workflow (Home Version — User Pours)

### 1. LOAD
- Drop tea into grinder hopper (or pre-ground into Vessel A)
- Pour water into Vessel A
- Pour milk into Vessel B
- Press START

### 2. PARALLEL HEATING (automatic)
- Machine heats both vessels simultaneously
- Monitors weight via load cells (reduction progress)
- Controls foam in B (auto power cut + resume)
- Display shows real-time progress bars and temperature

### 3. NOTIFICATION: "Pour A into B"
- Machine beeps / display prompts
- User lifts glass vessel A, pours contents (leaves and all) into B
- Sets A aside
- Machine detects weight increase in B, confirms pour complete

### 4. COMBINED BOIL (automatic)
- Machine heats B with leaves + milk + decoction together
- Magnetic stirrer keeps leaves in suspension (prevents burning)
- Timer counts programmed duration (default 4:30)
- Lower heat power (gentle boil, not violent)

### 5. NOTIFICATION: "Ready. Pour through filter."
- User lifts vessel B
- Pours through strainer cradle into cups
- Leaves caught in strainer
- Chai served

### 6. CLEANUP
- Rinse both glass vessels under tap (30 seconds)
- Shake out strainer
- Return vessels to machine
- Optional: press CLEAN for steam flush

## Workflow (Commercial Version — Auto-Tilt)

Same as above, but:
- Step 3: Vessel A auto-tilts into Vessel B (motor-driven pivot)
- Step 5: Vessel B auto-tilts through fixed strainer into serving carafe
- User only loads ingredients and collects carafe

## Why Glass?

- **Transparency:** See the process. Visual proof of cleanliness. Customer trust.
- **Non-reactive:** No metallic taste, doesn't stain permanently
- **Smoothest surface possible:** Ra ~0.01 μm (smoother than electropolished steel)
- **Nothing sticks badly:** Milk film wipes off glass easier than any metal
- **Non-porous:** Zero bacterial harbor at material level
- **No coating needed:** Glass IS the non-stick, hygienic surface
- **Replaceable:** If it ever breaks, $15-25 for a new vessel

## Why Side-Heating (Not Bottom)?

See `04-HEATING-SYSTEM.md` for full details. Short version:
- Heat from sides creates natural convection circulation
- Tea leaves settle to the COOL bottom — never burn
- Milk proteins don't scorch on continuously refreshing boundary layer
- Eliminates the fundamental burning problem without stirring (stirring still helps)
