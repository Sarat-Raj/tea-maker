# Programmability — Recipe Engine & Control System

## Philosophy

> "Every tea drinker's preference is a saved profile."

This is not a one-recipe machine. It's a platform that executes arbitrary tea programs.

## Full Parameter Space

```yaml
tea_program:
  name: "Dad's Kadak Chai"
  
  decoction:
    water_volume_ml: 480          # adjustable 100-1000ml
    tea_dose_grams: 20            # adjustable 5-50g
    grind_setting: "fine"         # coarse / medium / fine / powder / skip
    additives:                    # optional spice additions
      - type: "ginger"
        amount_grams: 5
      - type: "cardamom"
        amount_grams: 2
      - type: "cinnamon"
        amount_grams: 1
    boil_temperature_c: 100       # 85-100°C
    reduction_target_ml: 290      # target volume after reduction
    reduction_target_percent: 40  # alternative: reduce BY this %
    heat_profile: "rolling_boil"  # rolling_boil | gentle_simmer | aggressive
    stir_speed_rpm: 100           # 0-300
    
  milk:
    volume_ml: 720                # adjustable 200-1500ml
    type: "whole"                 # whole | toned | plant_based | condensed
    sugar_grams: 30               # 0-100g (0 for sugar-free)
    sugar_timing: "with_milk"     # with_milk | after_combine | none
    boil_temperature_c: 95        # 70-100°C
    reduction_target_ml: 480      # target volume
    reduction_target_percent: 33  # alternative
    foam_control: "auto"          # auto | aggressive | gentle
    stir_speed_rpm: 80            # 0-300
    heat_profile: "careful"       # careful (slow ramp) | standard | fast
    
  combination:
    boil_temperature_c: 92        # 80-100°C
    hold_time_sec: 270            # adjustable 60-600 seconds
    stir_during_combine: true
    stir_speed_rpm: 120           # higher than individual phases
    heat_profile: "gentle_boil"   # gentle_boil | rolling | simmer
    
  dispensing:
    cups: 3
    serving_temperature_c: 75     # 60-90°C
    
  cleaning:
    auto_rinse_after: true
    rinse_duration_sec: 30
```

## Sensor Feedback System (Real-Time Adaptation)

The machine doesn't just follow timers — it **measures and adapts:**

### Load Cell Feedback Loop
```
Every 2 seconds:
  current_weight = load_cell.read()       # Precision: ±1g
  current_temp = thermocouple.read()      # Precision: ±0.5°C
  evaporation_rate = Δweight / Δtime
  
  if current_weight <= target_weight:
    STOP heating → TRANSITION to next state
  
  if evaporation_rate > safe_threshold:
    REDUCE power (prevent violent boil / splashing)
  
  if temp > max_safe_temp:
    EMERGENCY shutoff
    
  estimated_time_remaining = (current_weight - target) / evaporation_rate
  DISPLAY to user: "2:45 remaining"
```

### Self-Adapting Behavior
- **Altitude compensation:** At sea level, water boils at 100°C. In Shimla (2200m), it's 93°C. Machine monitors boiling point and adjusts reduction time expectations.
- **Milk fat variation:** Whole milk evaporates differently than toned milk. Load cell tracks actual rate, not assumed rate.
- **Ambient temperature:** Cold kitchen = slower initial heat-up. Machine adjusts power profile.

## State Machine

```
IDLE → GRIND → FILL_A → FILL_B → 
                    │         │
                    ▼         ▼
              HEAT_A (parallel) HEAT_B
                    │              │
                    ▼              ▼
              REDUCE_A        REDUCE_B
                    │              │
                    ▼              │
              A_READY             │
                    │              ▼
                    │         B_READY
                    │              │
                    ▼──────────────▼
                  WAIT_FOR_POUR
                    │
                    ▼ (user pours A into B, or auto-tilt)
                  POUR_DETECTED (load cell B increases)
                    │
                    ▼
                  COMBINED_BOIL (timer + stirrer)
                    │
                    ▼
                  READY_TO_SERVE
                    │
                    ▼ (user pours through filter)
                  DISPENSED
                    │
                    ▼
                  AUTO_RINSE (optional)
                    │
                    ▼
                  IDLE
```

## User Interface

### Home Version — Simple Controls

```
┌─────────────────────────────────────────────┐
│                                             │
│   [☕ PROFILE 1]  [☕ PROFILE 2]  [☕ +]    │  ← Saved one-touch profiles
│                                             │
│   Strength: ●●●●○         (light → kadak)  │
│   Cups:     ◀ 3 ▶                          │
│   Sugar:    ●●○○○         (0g → sweet)     │
│   Milk:     ●●●○○         (less → creamy)  │
│                                             │
│          [ ▶ BREW ]                         │
│                                             │
│   [⚙️ Advanced]  [🧹 Clean]  [💨 Steam]    │
│                                             │
└─────────────────────────────────────────────┘
```

"Advanced" opens full parameter editing on a connected phone app (BLE/WiFi).

### Commercial Version — Full Digital

- 7" touchscreen
- 20+ saved profiles with names
- Time scheduling (auto-brew at 6 AM)
- Usage analytics (cups/day, peak times, popular profiles)
- Remote monitoring via WiFi
- Maintenance alerts (descale reminder, replace filter, clean grinder)
- Multi-user profiles (each staff member's preference)

## Example Profiles

| Person | Key settings |
|--------|-------------|
| "Kadak chai" | reduction: 50%, grind: powder, milk ratio: 30%, combined boil: 5 min |
| "Bombay cutting" | total output: 100ml, sugar: high, reduction: 60% |
| "Kashmiri noon chai" | temp: 85°C, salt: 2g, no sugar, baking soda for pink color |
| "Masala chai" | spice basket, longer combined boil (6 min), ginger 8g |
| "Teh tarik" (Malaysian) | condensed milk, no reduction of milk, vigorous stir/aeration |
| "Light milky" | reduction: 15%, milk ratio: 70%, grind: coarse, combined boil: 2 min |
| "Office quick" | Express: minimal reduction, pre-ground, 5 min total |

## Hardware: Control Unit

| Component | Spec |
|-----------|------|
| MCU | ESP32-S3 (WiFi + BLE + dual core + sufficient GPIO) |
| Load cells | 2× 5kg, 0.1g resolution (HX711 ADC) |
| Temperature | 2× K-type thermocouple + MAX6675 |
| Foam sensor | IR beam break OR capacitive strip |
| Heating control | 2× SSR (Solid State Relay) per heating zone = 4 total |
| Stirrer motor | 2× brushless DC motor (under each position) |
| Grinder motor | 1× DC motor with encoder (dose by rotation count) |
| Display | 3.5" IPS LCD or 2.9" e-ink (low power, always visible) |
| Connectivity | WiFi (ESP32 native) for app control + OTA updates |
| Power | 230V AC input, internal PSU for logic (5V/3.3V) |
