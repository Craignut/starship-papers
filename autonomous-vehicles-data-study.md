# AV Safety Baseline — Dec 2026

**Prepared for:** Craig Hoenderop  
**Date:** 1 December 2026 (Australia/Melbourne)  
**Revision:** Rev 1.1  
**Revisit Checkpoints:** June 2027 (6-month) · December 2027 (12-month)

---

## Revision History
- **Rev 1.0 (1 Dec 2026):** Initial clinical baseline comparing US/global human-driven road fatalities against US commercial driverless (ADS) fatal-involvement reports over both the 16-month NHTSA SGO window and the trailing 12-month window, with explicit uncertainty bounds, risk-management framing, and delay-cost ledger.
- **Rev 1.1 (1 Dec 2026):** Added Section 8, stating the 12-month per-trip ratio, WHO baseline, at-fault distinction, theoretical fleet-scale ceiling, and standing-still cost in plain terms.

---

## 1. 16-Month US Per-Trip Comparison (Jun 2025 – Oct 2026)
- **Evidence (PUBLISHED):** US NHTSA Standing General Order (SGO) filings record **2** driverless (ADS) fatal-involvement reports across the 16-month window from 16 June 2025 to 15 October 2026 — both filed by **Waymo**:
  1. **September 2025 (Tempe, AZ):** A motorcycle rear-ended a slowing Waymo vehicle (not at fault per Waymo narrative).
  2. **August 2026 (Dallas, TX):** An SUV struck a pedestrian who was then thrown into a Waymo vehicle (not at fault per Waymo narrative).
  - **0** at-fault driverless ADS fatalities reported; **0** fatal ADS reports filed by Tesla, Zoox, or other ADS operators in that window.
- **US commercial driverless fleet (PUBLISHED, late 2026):** **~5,900** vehicles (Waymo **4,488** per NHTSA Recall 26E086, 19 Nov 2026; Tesla Robotaxi **1,306** on Texas DMV AV list, 16 Nov 2026; Zoox **~100–150**).
- **Calculation (DERIVED):** Across **~25–35 million** US driverless trips over the 16-month ramp window, the all-involvement ADS rate is **~0.06–0.08 fatal involvements per million trips**, compared with the US human-driven rate of **~0.20 deaths per million trips** (`36,215` deaths ÷ `~180 billion` US vehicle trips/year) — roughly **2.5× to 3× fewer** fatal involvements per trip.

---

## 2. Last-12-Months US Window (Dec 2025 – Nov 2026)
- **Evidence (PUBLISHED):** Within the trailing 12 months (NHTSA SGO cutoff **15 October 2026**), only **1** driverless fatal-involvement report occurred (August 2026 Dallas Waymo crash; **0** at-fault). The September 2025 Tempe incident falls outside the 12-month window.
- **Calculation (DERIVED):** Across **~22–25 million** US driverless trips through the 15 October 2026 NHTSA cutoff (**~25–29 million** over the full 12 months), the all-involvement rate is **~0.040–0.045 per million trips**.
- **Comparison (DERIVED):** Against the US human rate (**~0.20 per million trips**), US driverless vehicles recorded **4.5× to 5× fewer** fatal involvements per trip (**~78–80% fewer**), with **0** at-fault ADS incidents.

---

## 3. Global & US Human-Driving Baseline
- **Global road deaths (PUBLISHED):** **1.16 million** road traffic deaths per year worldwide (~3,180 deaths/day; ~97,000/month), per World Health Organization data released 20 July 2026.
- **Global human-driven maneuvers (DERIVED / ASSUMED):** ~1.70 billion 4-wheel registered vehicles worldwide (excluding motorcycles) × 1.5–2.5 trips/vehicle/day (anchored on US 2022 FHWA NHTS ~1.49 trips/day per household vehicle, bracketed upward for commercial/taxi fleets) = **~1.0–1.5 trillion trips/year** (central **~1.24 trillion/year**; **~0.5–1.0 deaths per million trips**, excluding motorcycles).
- **US road deaths (PUBLISHED / DERIVED):** **36,215** traffic fatalities over the latest published trailing 12 months (Jul 2025 – Jun 2026, derived from NHTSA quarterly early estimates: 10,055 Q3 2025 + 9,410 Q4 2025 + 16,750 H1 2026; FY 2025 was 36,640) — roughly **100 deaths/day** (~3,000/month).

---

## 4. Explicit Statistical Caveats & Uncertainty
- **Thin sample size:** One or two fatal events is a thin reed for a precise safety multiple. Exact 95% Poisson confidence intervals span **0.025–5.57 events** for `n = 1` (roughly **0.8× to 180×** vs. US human drivers) and **0.24–7.22 events** for `n = 2`.
- **Asymmetry of historical evidence:** The absence of at-fault fatalities across ~25–35 million trips is genuine evidence, not zero information, but it does not yet outweigh a century of human driving statistics across trillions of miles. The 12-month window bounds the comparison to current-generation commercial fleets rather than legacy prototypes.
- **Data cutoffs & domain mismatch:**
  - NHTSA SGO crash filings end **15 October 2026** (~6 weeks of late Oct–Nov 2026 not yet published).
  - NHTSA US human fatality estimates end **30 June 2026** (Q3/Q4 2026 pending).
  - Commercial robotaxi trips average **~4 miles** on geofenced urban streets, whereas human baselines span rural highways, high-speed interstates, and all weather regimes.

---

## 5. Risk-Management Frame
- The engineering and policy question was never whether autonomous vehicles will ever be involved in a fatality — no transport mode achieves zero. The operational standard is whether autonomous systems beat the fatality rate society already accepts under human control, measured per trip and per mile as sample size accumulates (the same actuarial standard used in commercial aviation).

---

## 6. Delay-Cost Trade-Off
- Status-quo human driving carries a continuous baseline mortality rate of **~3,000 deaths/month** in the US and **~97,000 deaths/month** worldwide (**DERIVED**).
- Every month of regulatory or deployment delay is an active allocation choice with a measurable baseline toll attached. Policy decisions explicitly trade **potential lives saved** (if the lower autonomous fatality rate holds at wider operating scale) against **economic and labor displacement** (commercial and passenger driving jobs replaced). Both belong on the decision ledger rather than treating the status quo as zero-cost.

---

## 7. Revisit Checkpoints (June 2027 & December 2027)
Re-pull and compare the following figures against this Rev 1.0 baseline:
1. Updated NHTSA SGO ADS fatal crash reports (total involvements vs. at-fault count).
2. Cumulative US and global driverless trip volumes (Waymo, Tesla Robotaxi, Zoox, Apollo Go, Pony.ai, WeRide).
3. Narrowed 95% Poisson confidence intervals on the per-trip and per-mile safety multiples.
4. Latest NHTSA US and WHO global human road-fatality baselines.

---

## 8. What These Numbers Mean (In Plain Terms)
- **Four out of five:** In the trailing 12-month US window, a 78–80% lower fatal-involvement rate means that for every five fatal crashes recorded per trip under human control, roughly four did not occur under autonomous control (**DERIVED** from **PUBLISHED** NHTSA SGO and human baselines).
- **Scale of the baseline:** Worldwide, human-driven road traffic kills **1.16 million** people a year — about **3,180 every day** (**PUBLISHED**, WHO). That is the working baseline any new transport system is measured against.
- **Not causing the crash:** Zero at-fault fatal reports is the mechanical difference between a machine being struck by an external vehicle (such as a rear-ending motorcycle or a pedestrian thrown by another car) and a system initiating a fatal error itself.
- **Theoretical fleet-scale ceiling (ASSUMED — not a prediction):** In theory, if the entire US vehicle fleet operated autonomously and held the exact 78–80% reduction observed in the trailing 12-month window, annual US road fatalities (~36,215/year) would fall by that same order — roughly four-fifths of fatal crashes avoided (**~28,000–29,000 fewer deaths/year**, **DERIVED**). Keep the boundary sharp: the **evidence** is a 12-month per-trip ratio from geofenced urban robotaxis with a thin sample (`n = 1`, 95% Poisson CI ~0.8× to 180×); the **assumption** is that the same ratio survives expansion to rural highways, interstates, all weather, and a full national fleet.
- **Cost of standing still:** Because the existing fleet runs at a steady baseline of ~3,000 US deaths/month (~97,000/month globally, **DERIVED**), every month deployment stays on the current human baseline carries a predictable number of deaths that a proven lower-rate system would otherwise prevent.
