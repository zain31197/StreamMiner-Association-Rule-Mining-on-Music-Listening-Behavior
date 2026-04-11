# 🎵 StreamMiner — Association Rule Mining on Music Listening Behavior

> Uncovering hidden listener patterns in real world music streaming data using MSApriori with Multiple Minimum Support (MIS) thresholds.

---

## Overview

StreamMiner is a data mining pipeline that extracts meaningful association rules from large-scale music listening histories. Rather than treating all artists equally, it employs a **Multiple Minimum Support (MSApriori)** strategy — giving each artist its own support threshold proportional to its popularity. This allows the engine to surface both mainstream trends *and* niche genre clusters that standard Apriori would miss entirely.

The dataset contains **92,834 user-artist interaction records** spanning **15,082 unique artists** across **1,837 users**, sourced from Last.fm listening histories.

---

## Key Results at a Glance

| Stage | Output |
|---|---|
| Preprocessing (threshold = 50) | 1,837 user transactions, avg. 44 artists/user |
| Frequent 1-itemsets (F1) | 754 artists |
| Frequent 2-itemsets (F2) | 682 pairs |
| Frequent 3-itemsets (F3) | 811 triplets |
| Association rules (minconf = 60%) | 327 rules |
| Top lift score | **31.78** — Martin L. Gore ↔ Dave Gahan (Depeche Mode) |

---

## Pipeline Architecture

```
Raw Data (user_artists.dat + artists.dat)
        │
        ▼
  Data Merging & Cleaning
        │
        ▼
  Playcount Thresholding (≥ 50)
        │
        ▼
  Transaction Construction (basket per user)
        │
        ▼
  MIS Computation (proportional, α=0.5, floor=0.01, cap=0.10)
        │
        ▼
  Phi Pruning (φ=0.10 → 14.3% candidate pair reduction)
        │
        ▼
  MSApriori (F1 → F2 → F3)
        │
        ▼
  Rule Generation & Scoring
        │
        ▼
  Listener Persona Clustering + Cold-Start Recommendations
```

---

## Data Distributions

### Playcount Distribution

The raw playcount data spans from 1 to 352,698 — a heavily right-skewed power-law distribution. A threshold of **50** was selected to filter incidental listens and retain only genuine listening behavior.

![Playcount Distribution](1.png)

*Left: log-scale full distribution. Right: zoomed 0–500 range showing the density of low-playcount records.*

### Top Artists by Transaction Frequency

![Top 15 Artists by Transaction Frequency](2.png)

Lady Gaga leads with **580 appearances** across 1,837 user libraries (~31.6% support), followed closely by Britney Spears and The Beatles.

---

## MIS Strategy — Why Not Standard Apriori?

Standard Apriori applies a single global minimum support. This creates a dilemma:

- **Too low** → Flooded with trivial patterns from popular artists
- **Too high** → Niche genre clusters (metal, synth-pop, post-punk) disappear entirely

**Solution:** Assign each item its own minimum support threshold proportional to its actual popularity.

```
MIS(item) = clamp(α × support(item), floor=0.01, cap=0.10)
```

With `α = 0.5`, Lady Gaga's MIS caps at **0.10** while a niche artist floors at **0.01** — allowing both to participate in pattern discovery on fair terms.

---

## Phi Pruning

Phi (φ) prevents pairing items with wildly different support values. Tested across three values:

| φ Value | Candidate Pairs | Pruned | Pruning Rate |
|---|---|---|---|
| 0.05 | 19,900 | 6,672 | 33.5% |
| **0.10** | **19,900** | **2,842** | **14.3%** |
| 0.20 | 19,900 | 488 | 2.5% |

**φ = 0.10** selected — removes extreme cross-popularity mismatches without eliminating legitimate cross-genre patterns.

---

## Top Association Rules by Lift

> Lift > 1 signals a genuine co-listening relationship beyond random chance. Higher lift = more surprising and actionable.

| Antecedent | Consequent | Confidence | Lift |
|---|---|---|---|
| Martin L. Gore | Dave Gahan | 86.5% | **31.78** |
| Dave Gahan | Martin L. Gore | 64.0% | **31.78** |
| George Harrison | Paul McCartney | 60.6% | 22.27 |
| Babyshambles | The Libertines | 63.6% | 21.65 |
| blessthefall | Bring Me The Horizon | 78.1% | 20.50 |
| Rainbow | Deep Purple | 67.9% | 20.44 |
| Dio | Deep Purple | 67.7% | 20.40 |
| Anthrax | Slayer | 80.8% | 20.05 |
| *NSYNC | Backstreet Boys | 79.3% | 18.92 |
| Erasure | Pet Shop Boys | 85.4% | 18.67 |

**Notable insight:** The highest-lift rules are *not* the most popular artists. The strongest signal comes from **solo members of the same band** (Depeche Mode: lift 31.78; former Beatles: lift 22.27) — a pattern impossible to detect without this approach.

---

## Listener Personas

Three distinct listener clusters emerge from the rule topology:

### 🎸 The Retro Rock Purist
Gravitates toward classic rock and heavy metal. Rule cluster: `Dio → Deep Purple`, `Rainbow → Deep Purple` (all connected through guitarist Ritchie Blackmore). Playlist trigger: any of Deep Purple, Dio, Rainbow, Black Sabbath, Judas Priest.

### 💃 The Pop Diva Devotee
Dominated by female pop icons from 2008–2012. `{Lady Gaga, Britney Spears}` co-appear in **22.4%** of all user libraries. Expanding to `{Rihanna, Christina Aguilera, Britney Spears}` still yields 16.9% support.

### 🕶️ The Post-Punk Historian
80s synth-pop obsessive. `Ultravox → Duran Duran` at 90.9% confidence, `Simple Minds → Duran Duran` at 82.8%. Dense cluster around Depeche Mode, Erasure, and Pet Shop Boys.

---

## Rule Scoring & Top-50 Selection

Engineering constraint: only **50 rules** can be served at inference time. Scoring function to select the best 50 from 327:

```
Score = 0.2 × support + 0.3 × confidence + 0.5 × (lift / max_lift)
```

Weights rationale:
- **Support (0.2):** Breadth of applicability — important but not dominant
- **Confidence (0.3):** Prediction reliability
- **Lift (0.5):** Non-obviousness — prioritizes surprising, high-value connections over trivially popular ones

---

## Cold-Start Recommendations

For new users with minimal listening history, rules are matched against seed artists and ranked by score:

**Example:** User listened to *Paris Hilton* and *Jennifer Lopez*

| Seed | Recommended | Confidence | Lift |
|---|---|---|---|
| Paris Hilton | Lindsay Lohan | 76.3% | 12.19 |
| Paris Hilton | Gwen Stefani | 63.2% | 9.21 |
| Paris Hilton | Mariah Carey | 76.3% | 6.34 |
| Paris Hilton | Hilary Duff | 65.8% | 8.17 |
| Jennifer Lopez | Beyoncé | 81.7% | 4.19 |

As user history grows, matching shifts from 1-item to 2- and 3-item antecedents for higher-precision recommendations.

---

## Tech Stack

- **Python** — data preprocessing, transaction building, support computation
- **Jupyter Notebook** — exploratory analysis and pipeline orchestration
- **pandas / numpy** — data manipulation
- **matplotlib / seaborn** — visualization
- **Custom MSApriori** — implemented from scratch with MIS + phi pruning

---

## Repository Structure

```
├── data/
│   ├── user_artists.dat       # Raw user-artist play counts
│   └── artists.dat            # Artist ID to name mapping
├── notebooks/
│   └── StreamMiner-Association-Rule-Mining-on-Music-Listening-Behavior.ipynb.ipynb             # Full pipeline notebook
├── outputs/
│   ├── frequent_itemsets.csv  # F1, F2, F3 results
│   ├── rules.csv              # All 327 association rules
│   └── top50_rules.csv        # Scored and selected rules
├── figures/
│   ├── 1.png                  # Playcount distribution
│   └── 2.png                  # Top 15 artists chart
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/your-username/streamminer.git
cd streamminer
pip install -r requirements.txt
jupyter notebook notebooks/StreamMiner-Association-Rule-Mining-on-Music-Listening-Behavior.ipynb.ipynb
```

---


## License

MIT License — see `LICENSE` for details.
