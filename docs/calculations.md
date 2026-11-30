# Calculation reference / Referencia de cálculos

- Ohm: I = V/R, R > 0. Example: 24 V / 120 Ω = 0.2 A.
- Balanced three-phase active input power: P = √3 × line-to-line voltage × line current × power factor / 1000 (kW). Example: 400 V, 10 A, PF 0.8 = 5.543 kW. This is not motor shaft power.
- Linear scaling: engineering value = min + (signal − lower)/(upper − lower) × (max − min). Example: 12 mA on 4–20 mA with 0–100 bar range = 50 bar. 5 V on 0–10 V with 0–100 range = 50.
- Invalid examples: zero resistance, power factor above 1, signal outside nominal range, maximum not greater than minimum.

These are manual verification cases, not a record of executed browser tests. Out-of-range signals may indicate faults; consult the device manual. Never use these estimates as the sole basis for electrical protection sizing or safety decisions.
