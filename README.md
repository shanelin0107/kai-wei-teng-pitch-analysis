# From Sinker to Sweeper: Kai-Wei Teng's Pitch Design Evolution (2024–2026)

A Statcast-based analysis of how Taiwanese right-hander **Kai-Wei Teng (鄧愷威)** rebuilt his arsenal — shifting from a sinker-heavy approach to a sweeper-primary identity — and what that transformation did to his effectiveness at the MLB level.

**Data**: 1,241 pitches · Baseball Savant / Statcast · 2024–2026-04-28  
**Tools**: Python, pandas, matplotlib, seaborn, pybaseball

---

## The Story

Teng debuted in 2024 leaning heavily on a sinking fastball (44% usage). His numbers were rough: K% of 12.7%, FIP of 6.92. The sweeper existed (17%) but was poorly located and actively hurt him (RV/100 = **+6.1**).

He spent the first half of 2025 in the minors rebuilding his pitch mix. When he returned in August, the arsenal had been redesigned: sinker cut to 12%, sweeper became the primary weapon at 39%, slider eliminated entirely. The results were immediate — FIP dropped to 3.76, K% tripled to 28.2%.

In 2026 (now with the Houston Astros), the transformation has held. The sweeper sits at 37% usage with elite swing-and-miss rates. The more interesting story is the **sinker revival**: now a complementary weapon, it posts the best RV/100 of any pitch in his arsenal (-4.0), likely because hitters over-committing to the sweeper get beaten inside.

---

## Key Findings

| | 2024 | 2025 | 2026 |
|---|---|---|---|
| **IP** | 10.3 | 29.3 | 27.3 |
| **K%** | 12.7% | 28.2% | 20.5% |
| **BB%** | 14.5% | 12.0% | 10.7% |
| **FIP** | 6.92 | **3.76** | 5.27 |
| **ST Usage** | 17% | 39% | 37% |
| **ST Whiff%** | 21% | 34% | **34%** |
| **ST RV/100** | +6.1 | -1.5 | -1.3 |

> 2026 FIP elevated primarily by HR (5 in 27.3 IP); K% and BB% both improved relative to 2024.

---

## Analysis

### 1. Pitch Mix Evolution

The structural shift is clear: sinker collapses, sweeper takes over, slider disappears entirely, four-seam rises as the fastball of choice.

![Pitch Mix Stacked Bar](kai_wei_teng/figures/01_pitch_mix_stacked.png)

![SI vs ST Trend](kai_wei_teng/figures/02_si_st_trend.png)

The velocity profile across seasons shows the four-seam ticking up (+0.9 mph, 2024→2026) while sweeper velocity also climbs gradually — a sign of improving arm strength and confidence in the pitch.

![Velocity Trend](kai_wei_teng/figures/03_velocity_trend.png)

---

### 2. Pitch Movement

The movement plot tells the physical story of the redesign. Each arrow shows year-over-year shift; circle size = usage %.

The 2024 sinker cluster (large, arm-side) shrinks dramatically. The sweeper cluster (glove-side) grows and stabilizes — the pitch shape is consistent across seasons, meaning the movement itself wasn't what changed. **What changed was command and deployment.**

![Movement Evolution](kai_wei_teng/figures/04_movement_evolution.png)

Breaking it out by season makes the cluster size shift unmistakable:

![Movement by Season](kai_wei_teng/figures/05_movement_by_season.png)

---

### 3. Effectiveness

#### Season Outcomes & FIP

FIP dropped from 6.92 → 3.76 in 2025 as K% tripled and HR rate was cut in half. The 2026 uptick is driven by HR variance, not by command regression — BB% is actually at a career low.

![Season Outcomes](kai_wei_teng/figures/06_season_outcomes.png)

#### K% / BB% Trend

![K% BB% Trend](kai_wei_teng/figures/09_k_bb_trend.png)

#### Swing-and-Miss by Pitch

Sweeper Whiff% climbed from 21% → 34% → 34%, now comfortably above MLB average for the pitch type. CSW% (Called Strike + Whiff per pitch) tells a similar story.

![Whiff & CSW Heatmap](kai_wei_teng/figures/07_whiff_csw_heatmap.png)

Chase rate — how often hitters swing at pitches outside the zone — reflects the sweeper's deception:

![Chase Heatmap](kai_wei_teng/figures/08_chase_heatmap.png)

#### Pitch Run Value (RV/100)

Run value per 100 pitches (FanGraphs convention: **negative = better for pitcher**). The sweeper flipped from a liability (+6.1 in 2024) to an asset (-1.5, -1.3). Notably, the 2026 sinker at -4.0 is the best single-pitch value in the dataset.

![Run Value Heatmap](kai_wei_teng/figures/10_run_value_heatmap.png)

---

### 4. Pitch Location

Each pitch type occupies a distinct vertical layer. The four-seam lives elevated, the sinker sits low and inside, the sweeper targets low-away — set up to sweep off the plate and induce chases.

![Location by Pitch Type](kai_wei_teng/figures/11_location_by_pitch.png)

#### Sweeper Command Improvement

The tighter clusters in 2025–2026 are not just aesthetics — the standard deviation of location dropped ~15% horizontally and ~26% vertically after the 2025 rebuild. More consistent location → harder for hitters to track.

![Sweeper Location Evolution](kai_wei_teng/figures/12_sweeper_location_evolution.png)

#### Where the Sweeper Generates Misses

Whiffs cluster in the low-away quadrant (plate_x ≈ +1.0, out of zone), while contact is generated when the pitch drifts toward the middle of the plate. The pitch works when it's thrown to the edge.

![Sweeper Outcome Location](kai_wei_teng/figures/13_sweeper_outcome_location.png)

---

## Why the Sinker Works Better Now

One of the more counterintuitive findings: the sinker — which was the *problem* pitch in 2024 — now posts the best RV/100 in the arsenal (-4.0 in 2026). The mechanism is likely tunnel-based:

- Sweeper-heavy usage primes hitters to look away and late
- Sinker comes in at similar release point but breaks arm-side and down, not glove-side
- Hitters who have committed to chasing the sweeper get beaten early and inside

This is pitch design working as intended: one pitch makes the other better.

---

## Methodology

**Data source**: Baseball Savant via `pybaseball.statcast_pitcher()`, MLBAM ID 678906.

**Coordinate conventions** (matching Baseball Savant):
- `hb = -pfx_x * 12` (inches, pitcher's perspective: negative = glove side)
- `ivb = pfx_z * 12` (inches, positive = more rise)
- `plate_x / plate_z` used for location (catcher's perspective)

**FIP formula**: `(13×HR + 3×(BB+HBP) − 2×K) / IP + 3.15` — computed from Statcast CSV (FanGraphs API returns 403).

**RV/100**: `mean(delta_run_exp) × 100` — batter's perspective raw, negative values = good for pitcher.

---

## Reproduce

```bash
git clone https://github.com/<your-username>/kai-wei-teng-pitch-analysis.git
cd kai-wei-teng-pitch-analysis
pip install pybaseball pandas matplotlib seaborn scipy jupyter

# Run notebooks in order
jupyter notebook kai_wei_teng/notebooks/
```

---

## Project Structure

```
kai_wei_teng/
├── data/raw/               Statcast CSVs (2024–2026)
├── figures/                Output charts (01–13)
└── notebooks/
    ├── 01_data_acquisition.ipynb
    ├── 02_pitch_mix_evolution.ipynb
    ├── 03_movement_analysis.ipynb
    ├── 04_effectiveness.ipynb
    └── 05_location_heatmap.ipynb
```

---

*Data through 2026-04-28. Analysis by [@schlin590](https://github.com/schlin590).*
