# Electrical

## Power path

Original service panel → two 100 A breakers → combiner (input side) → inverters → combiner (output side) → 200 A secondary panel.

## Combiner

Four Eaton 125 A main-lug-only 4/8-circuit Type BR load centres, CSA-certified, plug-on neutral compatible (Home Depot Canada 1000419295):

| Panel | Purpose |
|---|---|
| L1-IN | AC charging/input to the three L1 inverters |
| L2-IN | AC charging/input to the three L2 inverters |
| L1-OUT | Output from the three L1 inverters |
| L2-OUT | Output from the three L2 inverters |

## Breakers

| Circuit | Size |
|---|---|
| Each inverter AC input | 40 A single-pole (5000 W ÷ 120 V × 1.25) |
| Each inverter AC output | 60 A single-pole |
| Feeders from original panel | 2 × 100 A |

## Code notes (CEC / CSA)

- Usable output is capped by the 100 A feeders at about 96 A continuous per leg (~11.5 kW per leg), not the 15 kW nameplate of three inverters.
- Neutral-ground bond only at the original main panel, never in the combiner panels.
- Components must be CSA-listed for a permitted install. DIN-rail terminal blocks (even IEC/CE-rated) are not acceptable; use CSA-listed load centres.
- A ~46 kWh lithium bank falls under the CEC's energy-storage requirements (location, separation, ventilation, disconnects, working space).
- Have an ESA-licensed electrician review before energizing.
