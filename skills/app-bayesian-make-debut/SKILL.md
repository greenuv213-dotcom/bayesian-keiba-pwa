---
name: app-bayesian-make-debut
description: App-dedicated copy of bayesian-make-debut (v7.3 Neon ROI Maximization Edition) for the JRA Racing AI PWA and 1-hour-before pipeline. Executes mandatory full-field evaluation, strict 0.0-100.0 percentage output (no decimals), 2-Stage Benter Bayesian Fusion with strict Debut EV overlay filter (◎ EV >= 0.90 required; auto-Pass underlay newcomer favorites), smart-money -25%+ drop w_i discount, O>=8x cap min(18%, q+10pt) & O>=50x cap <=5.5%, surface-split 3-race morning 1R-4R venue bias guard, full-field exact Plackett-Luce, workout confrontation graph, gate-to-4C positional micro-simulation, rule-stacking soft clamp, counterfactual self-audit, 10-Module Make Debut physics (including Dirt <420kg penalty / <=400kg ◎ ban & Dirt inner-gate soft cap), Overbet 6-Trigger Filter, Mid-Longshot Override, ◎ 1.2-5.5x anchor band, single-longshot <=25% cap, Core 70% (2-4 Wide lines) / Alpha 30% (EV-gated ◎ Win protection + 2 Quinellas + M3>=46%-only Trio), line-count-adaptive synthetic-odds auto-Pass, and Win-Reach Hedge, outputting backward-compatible compact JSON.
---

# App Bayesian Make Debut (v7.3 — Neon v12.2 ROI Maximization JSON Edition)

Autonomous hierarchical Bayesian analysis system tailored for **JRA Make Debut (新馬戦 / メイクデビュー, all runners $n_i = 0$)** dedicated to the **Racing AI App (PWA) and automated 1-hour-before GitHub Actions pipeline**. Synchronized with `auto_predict.py` (**v12.2-neon**), focusing strictly on **positive-overlay newcomer races** via:
- **Strict Debut EV Overlay Gate (`◎ EV >= 0.90`)**: Automatically `Pass` overbet, value-poor newcomer trials (`◎ EV < 0.90`) where public hype compresses odds below true probability.
- **Core 70% / Alpha 30% Lean Portfolio**: Concentrates `70%` on 2–4 Wide lines (line-count-adaptive synthetic odds floors), restricts Trio formations strictly to **`M3 >= 46.0%`** races (`0 JPY` otherwise), gates Win bets on `EV >= 0.95`, and caps single-longshot exposure at `<= 25%`.
- **10-Module Make Debut Physics**, **Surface-Split Morning 1R–4R Venue Bias Guard**, **Smart-Money (`-25%+` drop) Fusion Discount**, and **Strict `0.0–100.0` Percentage Output**.

## When to Use

- **Morning Batch Screening (`朝一括スクリーニング`)**: Filtering all Make Debut races using $M_3$, Chaos Type (`Type S/A/B/B+`), `◎` odds (`1.2–5.5x`), **`◎ EV >= 0.90`**, and line-count-adaptive Core synthetic odds into `New` (`subRank`: `A` 勝負新馬 / `Pass` 妙味不足見送り).
- **1-Hour-Before Automated Prediction (`発走1時間前本予想`)**: Generating full-field odds-blind `fFund` and 2-Stage Benter Fused Plackett-Luce probabilities (`f`, `fFund`, `q`, `top2`, `top3`, `wUsed`, `mark`, `role`, `tags`), `coreConnections`, Core 70% / Alpha 30% `portfolioRules`, `winReachHedge`, and `counterfactualAudit` in compact JSON.
- **Weekend Post-Race Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**: Decomposing Make Debut results across 3 factors and outputting an actionable skill patch.

## Steps

### Step 0: Mandatory Full-Field Data Gate

- **No Partial-Field Prediction**: Inspect **all $N$ active declared runners** (gate, horse number, name, sex/age, carried weight & apprentice claim, jockey, trainer, Sire × BMS, live odds, and official race-day horse weights once announced ~50–60 min pre-post). Exclude scratched/withdrawn (`取消・除外`) runners completely before normalization.
- Never fabricate unpublished data; mark missing items as `未発表` in `triggers`.

### Step 1: Evidence Taxonomy (F / E / H), Workout Confrontation Graph & Regularization Clamp

- Classify every input strictly into **`F` (Fact)**, **`E` (Validated Effect)**, or **`H` (Heuristic Prior)** on a Plackett-Luce logit scale ($\theta_i \in \mathbb{R}$, baseline $0.00$), separating $\Delta \theta^{(1)}_i$, $\delta^{\text{place}}_i$, and $\sigma_i^2$.
- **Workout Confrontation Graph**: Calibrate sparring results against the sparring partner's actual JRA class and clock standards.
- **Collinearity Guard & Global Soft Clamp**: Bound combined camp/pedigree shifts at $\le +0.20$ and enforce $|\sum \Delta \theta_i| \le 0.45$, $\delta^{\text{place}}_i \in [-0.30, +0.25]$ unless overridden by `F`-level discontinuity (e.g., Dirt $\le 400\text{kg}$ physique wall or gate re-test).

### Step 2: Ten-Module Make Debut Physics (v7.3)

Evaluate all $N$ active runners ($n_i = 0$) internally across all 10 modules:

1. **Module 1 — Dirt Untested Kickback Hazard, Inner-Gate Soft Cap & Ultra-Lightweight Penalty**:
   - Frames 1–2 on Good/Dry Dirt: $[-0.22, -0.35]$ unless lone-lead gate ($\le 11.8\text{s}$), $\ge 500\text{kg}$ with kickback schooling, wet/sloppy $\le 1200\text{m}$ waiver ($0.00\text{ to }+0.08$), or Top-2 market favorite ($O_i \le 4.5$) / turf-start soft cap ($[-0.08, -0.12]$).
   - **Dirt Physique Wall**: Penalize **$< 420\text{kg}$** by $[-0.14, -0.22]$. If **$\le 400\text{kg}$**, strictly ban from `◎` & `Single-Pivot` and boost $\ge 470\text{kg}$ rivals ($+0.08\text{ to }+0.12$).
   - Outer Large-Frame Bonus (Frames 6–8, Colts $\ge 480\text{kg}$ / Fillies $\ge 460\text{kg}$): $[+0.15, +0.25]$.
2. **Module 2 — Turf 3-Regime Cushion Value (`CV`) & Opening-Week Rail**:
   - High-CV opening week ($\ge 9.8$): Boost Frames 1–3 with gate 1F $\le 12.0\text{s}$ ($+0.08\text{ to }+0.15$); Low-CV ($\text{CV} < 8.8$ / Moisture $\ge 15\%$) & Subarctic turf: Halve fast-track 1F bonuses and upgrade woodchip/slope endurance loads.
3. **Module 3 — Winning 4C Feasibility Gate ($\le 0.6\text{s}$) vs. $N_{\text{lead}} \ge 4$ Pace-Collapse Closer**:
   - Slow/steady ($N_{\text{lead}} \le 3$): Boost runners within $\le 0.6\text{s}$ at 4C with 1F $\le 11.3\text{s}$; retain closers as `Connector`. High pace ($N_{\text{lead}} \ge 4$): Trigger $\pi_{\text{collapse}} \ge 35\%$ and elevate `#1` pack-tolerant closer.
4. **Module 4 — Educational Debut Favorite Fade vs. Lone-Speed Steal**:
   - Attenuate 1st-place ($-0.10\text{ to }-0.18$) for educational-riding favorites while retaining place floor (`Connector`) and elevating `#1` lone speed (`☆_pace`).
5. **Modules 5 & 6 — Fillies-Only Pocket Bonus, Tight-Oval Apprentice Speed & Steep-Uphill Stature**:
   - Fillies-only turf: Boost Frames 1–4 ($+0.10\text{ to }+0.16$); tight-oval $50\text{–}52\text{kg}$ apprentice claims with fast gate gain $+0.12\text{ to }+0.18$.
6. **Module 7 — Special-Course Geometry (`新潟芝直1000m`), Sibling Heritage & 3yo Late-Debut Cap**:
   - Niigata 1000m Straight boosts Frames 7–8 ($+0.18\text{ to }+0.28$); 3yo setback favorites capped at `fFund <= 30%`.
7. **Module 8 — Workout 8-Axis Audit, Transport Loss & Stayer Slope-Only Cap**:
   - Older-Class & Final-2F Breakers (`+0.16 to +0.24`), High-Class Sparring (`+0.16 to +0.25`), mid-week-to-race-day transport loss `-8kg to -12kg` guards, and Stayer Slope-Only Cap (`2000m+` turf / `1800m` dry dirt).
8. **Modules 9 & 10 — Overbet 6-Trigger Filter (`危`) & Mid-Longshot Override (`☆_override`)**:
   - Flag $O_i \le 2.5$ favorites as **`危`** when supported by verifiable `F`-level flaws (light 1-week load, `< 5` breezes, Dirt $\le 400\text{kg}$, severe Type II `+14kg+`, gate re-test, Slope-only stayer wall). Promote modest-pedigree overlays ($O_i \in [8.0, 25.0]$) with $\ge 6\text{–}8$ works + sparring proof (`f <= min(18.0%, q + 10.0%)`).

### Step 3: Gate-to-4C Micro-Simulation, Surface-Split Morning Bias, 2-Stage Fusion & Calibration Caps

1. **Surface-Split Morning 1R–4R Venue Bias Guard**: Separate 芝 and ダート strictly. Shift $\pi_s$ by $\pm 10\%\text{–}20\%$ only with $\ge 3$ consistent same-surface races ($\le \pm 5\%$ otherwise).
2. **2-Stage Benter Bayesian Fusion & ROI Guardrails**:
   - **Stage 1 (`fFund`)**: Clean odds-blind fundamental probabilities strictly in **`0.0–100.0` percentages** ($\sum f^{\text{fund}} = 100.0\%$).
   - **Stage 2 (`f`)**: Pool with FLB Power de-vigged $q_i$ ($\gamma \approx 1.08$) at baseline $w_r \in [0.48, 0.55]$:
     - Short-price favorite calibration ($1.0 < O_i \le 3.2$ lacking Dirt $\le 400\text{kg}$ / severe Type II / verified `危`): Keep elevated market weight ($w_{r,i} \in [0.46, 0.72]$) and let the **`◎ EV >= 0.90`** gate filter out non-overlay races honestly.
     - Smart-Money `-25%+` odds drop: Discount `w_i` (`-0.08`, floor `0.28`) to guard against hype steam traps.
     - Calibration Caps: **`O_i >= 8.0x`** capped at **`min(18.0%, q_i + 10.0%)`**; **`O_i >= 50.0x`** capped at **`5.5%`** (barred from `◎ / ◯ / ▲`).
   - **Strict Percentage Format**: Output ALL probabilities strictly in **`0.0–100.0` percentage units** (NEVER `0.0–1.0` decimals); enforce $\sum f = 100.0\%, \sum \text{top2} = 200.0\%, \sum \text{top3} = 300.0\%$.

### Step 4: v12.2 Debut ROI Portfolio (`Core 70% / Alpha 30%`) & Strict EV Auto-Pass Gate

- **Strict Debut Auto-Pass Gate**: Declare **`Pass`** (`subRank: "Pass"`) immediately if:
  1. Live odds missing.
  2. **`EV_◎ = (f_◎ / 100) * O_◎ < 0.90`** (underlay newcomer favorite lacking overlay edge).
  3. `◎` odds outside **`1.2x–5.5x`**.
  4. Line-count-adaptive Core compression floor violated:
     - 2 Wide lines (`O_◎ <= 1.8`): `coreSyntheticOdds < 0.88` OR `avgCoreWide < 1.9`
     - 3 Wide lines (`1.8 < O_◎ <= 2.2`): `coreSyntheticOdds < 0.76` OR `avgCoreWide < 2.3`
     - 4 Wide lines (`O_◎ > 2.2`): `coreSyntheticOdds < 0.64` OR `avgCoreWide < 2.5`
  5. `<= 8` active runners with compressed odds (`avgCoreWide < 2.8` or Top-2 favs `<= 2.4x`).
- **Core 70% / Alpha 30% Lean Structure**:
  - **Core Shield (`70%` = `7,000 JPY`)**: 2–4 Wide lines with mandatory `◎-☆` & forced Top-2 market favorite (`O <= 5.0`) connection; single-longshot cap `<= 25%` (`2,500 JPY`).
  - **Alpha Booster (`30%` = `3,000 JPY`)**: Trio **ONLY when `M3 >= 46.0%`** (else `0 JPY`); Win protection **ONLY when `EV_◎ >= 0.95`** (split with `◯` only when `O_◎ < 2.0` AND `EV_◯ >= 0.95`); Quinella 2 lines + optional Win-Reach Hedge (`B_hedge = ⌈G_min / O_j⌉`).

### Step 5: App-Optimized Backward-Compatible JSON Schemas

Output **ONLY a single valid JSON object** in app pipeline mode.

#### Mode A: `スクリーニング` (Morning Make Debut Batch Screening JSON)

```json
{
  "date": "YYYY-MM-DD",
  "venue": "東京",
  "strategyProfile": "v12.2_roi_maximized",
  "trackBias": {
    "turfCv": 9.8,
    "turfMoisture": "11.0%",
    "dirtMoisture": "3.2%",
    "intradayBiasConsistentR": 2,
    "summary": "Aコース開幕週・芝高速良・ダ乾砂（芝ダ分離）"
  },
  "races": [
    {
      "raceNumber": 5,
      "name": "2歳新馬",
      "surfaceDist": "芝1800m",
      "postTime": "12:15",
      "rank": "New",
      "subRank": "A | Pass",
      "chaosType": "Type S | Type A | Type B | Type B+",
      "skill": "app-bayesian-make-debut",
      "pivotType": "Single-Pivot | Dual-Pivot | Pass",
      "nLead": 2,
      "rpci": 59.5,
      "m3": 54.2,
      "coreSyntheticOdds": 0.96,
      "avgCoreWide": 3.8,
      "expectedRoi": 118.4,
      "hitRate": 55.0,
      "breakEvenRate": 48.0,
      "summary": "35字以内の◎EV・調教優位・M3判定根拠"
    }
  ]
}
```

#### Mode B: `標準` (1-Hour-Before Single-Race Prediction JSON)

Evaluate **all $N$ active declared runners** (excluding scratches), sort `horses` by **`f` descending**, strictly in **`0.0–100.0` percentage units**:

```json
{
  "raceId": "20261205-nak-05",
  "venue": "中山5R",
  "name": "2歳新馬",
  "surfaceDist": "芝1800m",
  "postTime": "12:25",
  "skill": "app-bayesian-make-debut",
  "strategyProfile": "v12.2_roi_maximized",
  "rank": "New",
  "subRank": "A | Pass",
  "chaosType": "Type S | Type A | Type B | Type B+",
  "pivotType": "Single-Pivot | Dual-Pivot | Pass",
  "nLead": 2,
  "rpci": 59.5,
  "wR": 0.52,
  "m3": 54.2,
  "coreSyntheticOdds": 0.96,
  "avgCoreWide": 3.8,
  "intradayBiasConsistentR": 2,
  "expectedRoi": 118.4,
  "hitRate": 55.0,
  "breakEvenRate": 48.0,
  "scenario": "午前芝ダ分離バイアス・想定RPCI・3シナリオ重みとEV優位要約(80字以内)",
  "activeModules": ["M2:高CV開幕イン先行", "M3:4角0.6s射程圏", "M8:古馬基準突破"],
  "horses": [
    {
      "mark": "◎ | ◯ | ▲ | ☆ | △ | 危",
      "role": "EV優位Top-3＆突破軸 | 安定Connector | 中穴Override | 過剰人気危",
      "num": 6,
      "name": "馬名",
      "style": "逃 | 先 | 差 | 追",
      "f": 29.5,
      "fFund": 32.0,
      "q": 25.0,
      "wUsed": 0.52,
      "top2": 49.0,
      "top3": 64.0,
      "odds": 3.4,
      "tags": ["F:CW 6F 80.9-22.4s", "H:EV1.00オーバーレイ"],
      "comment": "35字以内のF/H・EV核心根拠"
    }
  ],
  "tailSummary": { "count": 8, "sumF": 11.2, "sumTop3": 36.5 },
  "coreConnections": [[6, 3], [6, 11], [3, 11], [6, 2]],
  "portfolioRules": {
    "coreRatio": 0.70,
    "alphaRatio": 0.30,
    "coreLineCap": 4,
    "singleLongshotCapPct": 0.25
  },
  "winReachHedge": [
    { "num": 11, "name": "馬名", "odds": 12.5, "hedge10k": 800, "hedge20k": 1600 }
  ],
  "counterfactualAudit": "◎出遅れ時の◯-▲防衛状態とEV妙味・ダート馬格監査(60字以内)",
  "triggers": ["直前馬体重(ダ420kg未満/週中比-8kg超)・急落オッズ確認(45字以内)"]
}
```

#### Mode C: `事後検証` (Weekend Post-Race Audit & Skill Patch JSON)

Output a JSON object containing `auditSummary`, 3-factor decomposition (`scenarioError`, `ratingError`, `portfolioError`), and `skillPatch`.

## Gotchas

- **NEVER bet underlay Make Debut races where `◎ EV < 0.90`**: Declare `subRank: "Pass"` / `rank: "Pass"` to avoid hype-compressed traps.
- **NEVER output probabilities as `0.0–1.0` decimals** (e.g., `0.265`); ALWAYS output **`0.0–100.0` percentages** (e.g., `26.5`) so $\sum f = 100.0$.
- **NEVER let `O >= 8.0x` exceed `min(18.0%, q + 10.0%)`** or **`O >= 50.0x` exceed `5.5%`** (barred from `◎ / ◯ / ▲`).
- **NEVER include Trio formations when `M3 < 46.0%`**, never assign `◎` to a Dirt newcomer weighing $\le 400\text{kg}$, and always output valid parseable JSON without conversational text.
