# Model limits — LAB 34 Hydrology & Water Resources Engineering Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

**ملخص عربي: تعليمي فقط — ليس تصميماً هيدرولوجياً ولا دراسة فيضان ولا سلامة سد أو بئر ولا مطابقة كود. الافتراضيات أمثلة تعليمية موسومة (معاملات IDF، سلسلة قمم اصطناعية، وارد خزان مثالي)، وحدود كل نموذج مذكورة بجانب نتائجه داخل الصفحة.
Educational only — not hydrologic design, a flood study, dam or well safety, or code compliance. Defaults are labelled educational examples (IDF coefficients, synthetic annual-maxima series, example reservoir inflow), and each model's limits are stated beside its results in the page.**

## 1 — IDF, Rational method, Kirpich tc
The IDF relation `i=a/(t+b)^c` is empirical; the default coefficients (a=1200, b=15, c=0.75) are a **labelled educational example, not any real station's coefficients** — real work requires documented local IDF analysis (outside this lab). The Rational method `Q=C·i·A/360` (i in mm/h, A in ha) assumes uniform rainfall over a small catchment with negligible storage and peak flow at storm duration ≈ tc; the page warns above ~80ha and when duration is far from tc. It gives a peak only, no hydrograph or volume timing. Kirpich `tc=0.0195·L^0.77·S^−0.385` (L in m, S a fraction, tc in min) was developed for small rural basins and is one of many tc estimators that can differ substantially.

## 2 — SCS Curve Number runoff
`S=25400/CN−254` mm, `Ia=λS`, `Q=(P−Ia)²/(P−Ia+S)` for P>Ia. CN lumps soil, cover and antecedent moisture; AMC I/III conversions use the NEH relations `CN_I=CN_II/(2.281−0.01281·CN_II)` and `CN_III=CN_II/(0.427+0.00573·CN_II)`. λ=0.2 is conventional but debated (newer studies suggest ≈0.05) — λ is adjustable so sensitivity is visible. Single-event depth/volume only: no time distribution, no peak discharge, no baseflow. CN selection error dominates results in practice.

## 3 — Unit hydrograph convolution
Discrete convolution `Qn=Σ Um·P(n−m+1)` with UH ordinates in m³/s per mm and excess pulses in mm per Δt. UH theory is **linear and time-invariant**: proportionality, superposition, spatially uniform excess rain, fixed basin response. The volume check (ΣQ·Δt versus excess depth × area) and implied unit depth (ΣU·Δt/A, should be ≈1mm) expose UH/area inconsistency; the convolution itself conserves volume mathematically (Σout = ΣU·ΣP). Defaults are a labelled example roughly consistent with 41km². No baseflow separation or loss model is included — excess rainfall is user-supplied.

## 4 — Muskingum routing
Linear storage routing `O(n+1)=C0·I(n+1)+C1·I(n)+C2·O(n)`, coefficients always summing to 1, initial outflow set equal to initial inflow. The stability/accuracy range `2Kx<Δt<2K(1−x)` is checked and **violations are warned about explicitly while results are still shown as computed** (negative outflows are flagged, never hidden or clipped). No dynamic wave, backwater, overbank flooding or lateral inflow; K and x are held constant although they vary with discharge in reality.

## 5 — Flood frequency (Weibull + Gumbel)
Default annual maxima are a **labelled synthetic series**, not river measurements; strict CSV `year,peak_flow` (5–5000 rows, strictly increasing years, positive flows, no quotes/extra columns/blank lines/non-numeric cells) replaces it and removes the label. Weibull plotting positions `T=(n+1)/m`; Gumbel fit by **method of moments** (α=s√6/π, u=x̄−0.5772α) — no L-moments/MLE, goodness-of-fit test, confidence intervals, historical/paleoflood data, or nonstationarity (climate/land-cover change). Return levels for T beyond twice the record length are flagged as fragile extrapolation in the table. Educational only — not a design flood.

## 6 — Groundwater (Theis, Cooper–Jacob, Dupuit)
Theis drawdown `s=Q/(4πT)·W(u)`, `u=r²S/(4Tt)`, with W(u)=E1(u) computed by series (u<2) and continued fraction (u≥2), verified against W(0.01)≈4.0379 and W(1)≈0.21938. Assumptions: homogeneous infinite confined aquifer, fully penetrating well, constant Q, no boundaries, neighbouring wells, well loss or partial penetration. Cooper–Jacob `s≈Q/(4πT)·ln(2.25Tt/(r²S))` is a **labelled approximation shown for comparison, approximately valid only for u<0.01** — the page says which regime applies. Dupuit `Q=πK(H²−hw²)/ln(R/rw)` assumes steady radial flow in an unconfined aquifer with an imposed radius of influence R; specific capacity Q/(H−hw) is an indicator, not a sustainable-yield assessment. Defaults are a labelled educational example.

## 7 — Reservoir storage (Rippl / sequent-peak)
Sequent-peak `K(t)=max(0,K(t−1)+D−I(t))` cycled over the record until required storage (max K) converges; cumulative mass curves of inflow versus demand are charted. Default inflow is a **labelled educational example**; strict CSV `period,inflow` replaces it. Deterministic single-record analysis: no evaporation, seepage, dead storage, sedimentation, operating rules, environmental flows or probabilistic reliability; cycling assumes the record repeats representatively. If demand exceeds mean inflow the page states explicitly that **no finite storage suffices long-term** and the value shown is single-cycle only. Not dam design or reservoir safety.

## Strict CSV and lists
CSV import (flood and reservoir sections): exact header, exactly two columns, strict numeric cells, strictly increasing first column, range checks, 2MB file cap, no quotes/blank lines/extra columns — violations are rejected with an explicit bilingual message and stale results are cleared; nothing is silently repaired or faked. Comma-separated lists (UH, excess, inflow hydrograph, annual maxima, reservoir inflow) are validated the same way. User data stays on the device; only general Sabouna questions go to the Sabouna server.
