# Contributing — LAB 34 Hydrology & Water Resources Engineering Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Keep every simplified model and approximation explicitly labelled with documented limits, in both Arabic and English (example IDF coefficients, synthetic annual-maxima series, example reservoir inflow, Rational/Kirpich small-catchment scope, SCS-CN λ, linear UH, Muskingum stability range, Gumbel extrapolation, Cooper–Jacob u<0.01, deterministic Rippl).
- No fake data presented as real; defaults stay labelled as educational examples and their labels disappear only for user-imported CSV.
- Educational only: never present results as hydrologic design, a flood study, dam or well safety, or code compliance.
- Test numeric changes against known values (defaults: tc≈19.3min, Rational Q≈1.807m³/s; SCS runoff ≈38.87mm; UH peak 118.3m³/s with volume conservation; Muskingum coefficients sum to 1, outflow peak ≈64.8m³/s, steady inflow passes through; Gumbel Q100≈285.7m³/s; W(0.01)≈4.0379, W(1)≈0.21938; Dupuit Q≈2188m³/d; Rippl required storage 18.50Mm³; strict CSV rejects bad headers/quotes/extra columns/non-monotonic rows) before submitting.
- Sabouna AI local answers must keep whole-word/phrase routing: general questions must reach the general Sabouna endpoint, never be hijacked locally. No API-key field ever.
