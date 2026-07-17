# 🍵 Tea Machine Project

## Quick Summary

**What:** An automated milk tea (chai) brewing machine — like a La Marzocco, but for tea.

**How:** Side-heated glass vessels, zero internal pipes, user pours (home) or auto-tilt (commercial). Fully programmable. Radically hygienic.

**Why:** No machine on Earth currently replicates the authentic Indian chai process: parallel dual-reduction of tea decoction and milk, followed by boiling unfiltered decoction (leaves and all) IN the thickened milk, filtering only at serve time.

**Market:** India + SE Asia. 350M+ tea-drinking Indian households. 5M+ chai vendors.

## Key Design Decisions

1. **Glass vessels** (not metal) — visible, cleanable, non-reactive, smoothest surface
2. **Side-heating** (not bottom) — silicone band heaters create convection, leaves settle to cool bottom, nothing burns
3. **No pipes, no pumps** — liquid only touches inside of 2 glass vessels + final strainer
4. **Leaves stay FREE** — no infuser basket, no early filtering. Leaves travel into milk. Filter only at serve.
5. **Load-cell control** — measures actual volume reduction, doesn't follow timers
6. **Programmable recipes** — every household's preference is a saved profile

## Files

| File | Contents |
|------|----------|
| `01-OVERVIEW.md` | Project summary, vision, product line |
| `02-PROCESS.md` | The authentic 3-step tea process |
| `03-ARCHITECTURE.md` | Machine architecture, workflow, why no pipes |
| `04-HEATING-SYSTEM.md` | Side-heated glass, band heaters, overflow prevention |
| `05-BURNING-PROBLEM.md` | Why tea/milk burns and how we solve it |
| `06-TEA-LEAF-MANAGEMENT.md` | Grinding, slurry handling, final filtration |
| `07-PROGRAMMABILITY.md` | Recipe engine, sensors, state machine, UI |
| `08-HYGIENE-DESIGN.md` | Anti-pest, cleaning routine, NSF compliance |
| `09-MATERIALS-COATINGS.md` | Glass types, coatings, component materials |
| `10-BOM-COST.md` | Bill of materials, pricing, competitive context |
| `11-RADICAL-IDEAS.md` | Cross-industry innovations, rejected ideas |
| `12-NEXT-STEPS.md` | Open questions, validation plan, regulatory path |

## Status

**Phase:** Concept design complete. Ready for physical prototyping.

**Created:** July 2026  
**Last updated:** July 14, 2026
