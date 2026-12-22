---
name: app-bayesian-make-debut
description: "App-dedicated copy of bayesian-make-debut (v7.5.1 Neon v12.5.1 Split-Win & S/A Engine) for the JRA Racing AI PWA and 1-hour-before pipeline. Executes mandatory full-field evaluation, strict 0.0-100.0 percentage output (no decimals), simultaneous per-horse cap renormalization (f<=45.0%, fFund<=50.0%, O>=8.0x cap min(18%, q+10pt), O>=50x cap <=5.5% barred from ◎/◯/▲), 2-Stage Benter Bayesian Fusion strengthening O<=4.0 market favorite protection (wR>=0.58) and O<=4.5 Top-2 protection (wR>=0.42 unless Dirt <=400kg / severe Type II / verified Overbet 危), >=30% late odds-drop promotion (w_i>=0.55), ◎ 1.2-6.0x anchor band + Top-4 overlay ratio (f/q>=1.04) or avgWide>=2.8x, surface-split 3-race morning 1R-4R venue bias guard, full-field exact Plackett-Luce, workout confrontation graph, gate-to-4C positional micro-simulation, rule-stacking soft clamp, counterfactual self-audit, 10-Module Make Debut physics, Overbet 6-Trigger Filter, Mid-Longshot Override, Core 60% (max 3 Wide lines; <=10 runners or O_◎<=1.8x compressed to 2 lines protecting ◎-◯ and picking 2nd partner from ▲/☆/forced_fav with ☆<=8.0x priority) / Alpha 40% (◎+◯ split Win + ◎-◯-▲ Quinella 3-line BOX + budget-fitted M3>=40%-only Trio), single-longshot <=25% cap, and Win-Reach Hedge, outputting backward-compatible compact JSON synced with auto_predict.py v12.5.1."
---

# App Bayesian Make Debut (v7.5.1 — Neon v12.5.1 Split-Win & S/A JSON Edition)

Autonomous hierarchical Bayesian analysis system tailored for **JRA Make Debut (新馬戦 / メイクデビュー, all runners $n_i = 0$)** dedicated to the **Racing AI App (PWA) and automated 1-hour-before GitHub Actions pipeline**. Synchronized with `auto_predict.py` (**v12.5.1-neon**) and `index.html` (**v12.5.1**):
- **2-Line Core `◎-◯` Protection & `◎ + ◯` Split Win (v12.5.1)**: In 2-line Core debut races (`<= 10` runners or `O_◎ <= 1.8x`), **Line 1 always protects `◎-◯`** while **Line 2 selects between `▲` and `☆` (or `forced_fav`)** via `forced_fav -> wide >= 1.9x -> O <= 8.0x (lower odds first)` -> higher Wide odds. Alpha splits the Win stake across **`◎` and `◯`** (`O_◎ < 1.8x`: `25% / 75%`; `O_◎ >= 1.8x`: `~50% / ~50%`) alongside **`◎-◯-▲` Quinella 3-line BOX** and budget-fitted Trio (`M3 >= 40.0%` only).
- **Anchor Band & Overlay Gate**: Enforces **`◎` 1.2–6.0x anchor band**, **Top-4 overlay (`max(f / q) >= 1.04`) or `avgCoreWide >= 2.8x`**, and line-count-adaptive Core compression floors (`2 lines: >= 0.85 / avgWide >= 1.8`; `3 lines: >= 0.72 / avgWide >= 2.2`).
- **10-Module Make Debut Physics**, **Simultaneous Per-Horse Cap Renormalization**, **Stronger `O <= 4.0x` Protection (`w_i >= 0.58`)**, **`>= 30%` Late Odds-Drop Promotion (`w_i >= 0.55`)**, **Surface-Split Morning 1R–4R Venue Bias Guard**, and **`v12.5_ai_only_split` Profile**.

## When to Use

- **Morning Batch Screening (`朝一括スクリーニング`)**: Filtering all Make Debut races using $M_3$, Chaos Type (`Type S/A/B/B+`), `◎` odds (`1.2–6.0x`), Top-4 overlay ratio (`f/q`), and line-count-adaptive Core synthetic odds into `New` (`subRank`: `A` 勝負新馬 / `Pass` 見送り).
- **1-Hour-Before Automated Prediction (`発走1時間前本予想`)**: Generating full-field odds-blind `fFund` and 2-Stage Benter Fused Plackett-Luce probabilities (`f`, `fFund`, `q`, `top2`, `top3`, `wUsed`, `mark`, `role`, `tags`), `coreConnections`, Core 60% / Alpha 40% `portfolioRules`, `winReachHedge`, and `counterfactualAudit` in compact JSON.
- **Weekend Post-Race Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**: Decomposing Make Debut results across 3 factors and outputting an actionable skill patch.

## Steps

### Step 0: Mandatory Full-Field Data Gate

- **No Partial-Field Prediction**: Inspect **all $N$ active declared runners** (gate, horse number, name, sex/age, carried weight & apprentice claim, jockey, trainer, Sire × BMS, live odds, and official race-day horse weights once announced ~50–60 min pre-post). Exclude scratched/withdrawn (`取消・除外`) runners completely before normalization.
- Never fabricate unpublished data; mark missing items as `未発表` in `triggers`.

### Step 1: Evidence Taxonomy (F / E / H), Workout Confrontation Graph & Regularization Clamp

- Classify every input strictly into **`F` (Fact)**, **`E` (Validated Effect)**, or **`H` (Heuristic Prior)** on a Plackett-Luce logit scale ($\theta_i \in \mathbb{R}$, baseline $0.00$), separating $\Delta \theta^{(1)}_i$, $\delta^{\text{place}}_i$, and $\sigma_i^2$.
- **Workout Confrontation Graph**: Calibrate sparring results against the sparring partner's actual JRA class and clock standards.
- **Collinearity Guard & Global Soft Clamp**: Bound combined camp/pedigree shifts at $\le +0.20$ and enforce $|\sum \Delta \theta_i| \le 0.45$, $\delta^{\text{place}}_i \in [-0.30, +0.25]$ unless overridden by `F`-level discontinuity (e.g., Dirt $\le 400\text{kg}$ physique wall or gate re-test).

### Step 2: Ten-Module Make Debut Physics (v7.5.1)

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
   - Flag $O_i \le 2.5$ favorites as **`危`** only when supported by verifiable `F`-level flaws (light 1-week load, `< 5` breezes, Dirt $\le 400\text{kg}$, severe Type II `+14kg+`, gate re-test, Slope-only stayer wall). Promote modest-pedigree overlays ($O_i \in [8.0, 25.0]$) with $\ge 6\text{–}8$ works + sparring proof (`f <= min(18.0%, q + 10.0%)`).

### Step 3: Gate-to-4C Micro-Simulation, Surface-Split Morning Bias, 2-Stage Fusion & Calibration Caps

1. **Surface-Split Morning 1R–4R Venue Bias Guard**: Separate `芝` and `ダ` strictly. Shift $\pi_s$ by $\pm 10\%\text{–}20\%$ only with $\ge 3$ consistent same-surface races ($\le \pm 5\%$ otherwise).
2. **2-Stage Benter Bayesian Fusion & Guardrails**:
   - **Stage 1 (`fFund`)**: Clean odds-blind fundamental probabilities strictly in **`0.0–100.0` percentages** ($\sum f^{\text{fund}} = 100.0\%$, capped at `<= 50.0%` per horse).
   - **Stage 2 (`f`)**: Pool with FLB Power de-vigged $q_i$ ($\gamma \approx 1.08$) at baseline $w_r \in [0.48, 0.55]$:
     - **Stronger Favorite Protection (`1.0 < O_i <= 4.0` lacking Dirt $\le 400\text{kg}$ / severe Type II / verified `危`)**: Maintain **`w_{r,i} >= 0.58`** (up to `0.72`) and strictly prohibit `消 / 危`.
     - **Top-2 Favorite Protection (`4.0 < O_i <= 4.5` lacking verifiable disqualifiers)**: Maintain **`w_{r,i} >= 0.42`** and strictly prohibit `消 / 危`.
     - **Smart-Money Surge (`>= 30%` late odds drop)**: Raise **`w_{r,i} >= 0.55`**.
     - **Simultaneous Per-Horse Cap Renormalization**: Enforce `f <= 45.0%` globally, `O_i >= 8.0x` at `min(18.0%, q_i + 10.0%)`, and `O_i >= 50.0x` at `<= 5.5%` (barred from `◎ / ◯ / ▲`) simultaneously during renormalization so no capped horse exceeds its ceiling after summing to `100.0%`.
   - **Strict Percentage Format**: Output ALL probabilities strictly in **`0.0–100.0` percentage units** (NEVER `0.0–1.0` decimals); enforce $\sum f = 100.0\%, \sum \text{top2} = 200.0\%, \sum \text{top3} = 300.0\%$.

### Step 4: v12.5.1 Debut Core 60% / Alpha 40% (`◎-◯` 2-Line Protection, `◎+◯` Split Win & Quinella BOX) Portfolio & Auto-Pass Gate

- **Auto-Pass Gate**: Declare **`Pass`** (`subRank: "Pass"`) immediately if:
  1. Live odds missing.
  2. **`◎` odds outside `1.2x–6.0x`**.
  3. Line-count-adaptive Core compression floor violated:
     - 2 Wide lines (`<= 10` runners OR `O_◎ <= 1.8x`): `coreSyntheticOdds < 0.85` OR `avgCoreWide < 1.8`
     - 3 Wide lines (`>= 11` runners AND `O_◎ > 1.8x`): `coreSyntheticOdds < 0.72` OR `avgCoreWide < 2.2`
  4. `<= 8` active runners with compressed odds (`avgCoreWide < 2.6` or Top-2 favs `<= 2.3x`).
  5. Top-4 overlay insufficient: **`maxOverlayRatio < 1.04` AND `avgCoreWide < 2.8`**.
- **Core 60% / Alpha 40% Structure (Synced with `auto_predict.py` v12.5.1 & `index.html` v12.5.1)**:
  - **Core Shield (`60%` = `6,000 JPY`)**: **Max 3 Wide lines** (`<= 10` runners or `O_◎ <= 1.8x`: strictly **2 Wide lines protecting `◎-◯` as Line 1** and picking Line 2 between `▲` and `☆ / forced_fav` via `forced_fav -> wide >= 1.9x -> O <= 8.0x lower-odds first`); inverse-odds Dutching; single-longshot cap `<= 25%` (`2,500 JPY`, rounded down to 100 JPY).
  - **Alpha Booster (`40%` = `4,000 JPY`)**: Budget-fitted Compact Trio **ONLY when `M3 >= 40.0%`** (`25%` of Alpha cap, auto-compressing Row 3/Row 1 under smaller budgets) + **`◎ + ◯` Split Win** (`28%` of post-Trio Alpha; `O_◎ < 1.8x`: `25% / 75%`, else `~50% / ~50%`) + **`◎-◯-▲` Quinella 3-line BOX (`40% / 32% / 28%`)** + optional Win-Reach Hedge (`B_hedge = ⌈G_min / O_j⌉`).

### Step 5: App-Optimized Backward-Compatible JSON Schemas

Output **ONLY a single valid JSON object** in app pipeline mode.

#### Mode A: `スクリーニング` (Morning Make Debut Batch Screening JSON)

```json
{
  "date": "YYYY-MM-DD",
  "venue": "中山",
  "strategyProfile": "v12.5_ai_only_split",
  "trackBias": {
    "turfCv": 9.8,
    "turfMoisture": "11.0%",
    "dirtMoisture": "3.2%",
    "intradayBiasConsistentR": 2,
    "summary": "Aコース・芝高速良・ダ乾砂（芝ダ分離）"
  },
  "races": [
    {
      "raceNumber": 5,
      "name": "2歳新馬",
      "surfaceDist": "芝1800m",
      "postTime": "12:25",
      "rank": "New",
      "subRank": "A | Pass",
      "chaosType": "Type S | Type A | Type B | Type B+",
      "skill": "app-bayesian-make-debut",
      "pivotType": "Single-Pivot | Dual-Pivot | Pass",
      "nLead": 2,
      "rpci": 59.5,
      "m3": 54.2,
      "coreSyntheticOdds": 0.96,
      "avgCoreWide": 3.5,
      "maxOverlayRatio": 1.15,
      "expectedRoi": 116.4,
      "hitRate": 57.0,
      "breakEvenRate": 49.0,
      "summary": "35字以内の◎軸・調教優位・M3判定根拠"
    }
  ]
}
```

#### Mode B: `標準` (1-Hour-Before Single-Race Prediction JSON)

Evaluate **all $N$ active declared runners** (excluding scratches), sort `horses` by **`f` descending**, strictly in **`0.0–100.0` percentage units** (`f <= 45.0%` cap):

```json
{
  "raceId": "20261227-nak-05",
  "venue": "中山5R",
  "name": "2歳新馬",
  "surfaceDist": "芝1800m",
  "postTime": "12:25",
  "skill": "app-bayesian-make-debut",
  "strategyProfile": "v12.5_ai_only_split",
  "rank": "New",
  "subRank": "A | Pass",
  "chaosType": "Type S | Type A | Type B | Type B+",
  "pivotType": "Single-Pivot | Dual-Pivot | Pass",
  "nLead": 2,
  "rpci": 59.5,
  "wR": 0.52,
  "m3": 54.2,
  "coreSyntheticOdds": 0.96,
  "avgCoreWide": 3.5,
  "maxOverlayRatio": 1.15,
  "intradayBiasConsistentR": 2,
  "expectedRoi": 116.4,
  "hitRate": 57.0,
  "breakEvenRate": 49.0,
  "scenario": "午前芝ダ分離バイアス・想定RPCI・3シナリオ重み要約(80字以内)",
  "activeModules": ["M2:高CV開幕イン先行", "M3:4角0.6s射程圏", "M8:古馬基準突破"],
  "horses": [
    {
      "mark": "◎ | ◯ | ▲ | ☆ | △ | 危",
      "role": "最安定Top-3＆突破軸 | 安定Connector | 中穴Override | 過剰人気危",
      "num": 6,
      "name": "馬名",
      "style": "逃 | 先 | 差 | 追",
      "f": 28.4,
      "fFund": 30.2,
      "q": 25.0,
      "wUsed": 0.58,
      "top2": 48.0,
      "top3": 63.0,
      "odds": 3.4,
      "tags": ["F:美W 6F 81.2-22.6s", "H:古馬基準突破+0.20"],
      "comment": "35字以内のF/H核心根拠"
    }
  ],
  "tailSummary": { "count": 8, "sumF": 11.2, "sumTop3": 36.5 },
  "coreConnections": [[6, 3], [6, 11], [3, 11]],
  "portfolioRules": {
    "coreRatio": 0.60,
    "alphaRatio": 0.40,
    "coreLineCap": 3,
    "singleLongshotCapPct": 0.25
  },
  "winReachHedge": [
    { "num": 11, "name": "馬名", "odds": 12.5, "hedge10k": 800, "hedge20k": 1600 }
  ],
  "counterfactualAudit": "◎出遅れ時の◯-▲ワイド＆馬連BOX・◎+◯単勝分割防衛監査(60字以内)",
  "triggers": ["直前馬体重(ダ420kg未満/週中比-8kg超)・T-38〜5m急落確認(45字以内)"]
}
```

#### Mode C: `事後検証` (Weekend Post-Race Audit & Skill Patch JSON)

Output a JSON object containing `auditSummary`, 3-factor decomposition (`scenarioError`, `ratingError`, `portfolioError`), and `skillPatch`.

## Gotchas

- **NEVER output probabilities as `0.0–1.0` decimals** (e.g., `0.265`); ALWAYS output **`0.0–100.0` percentages** (e.g., `26.5`) so $\sum f = 100.0$, enforcing simultaneous caps (`f <= 45.0%`, `O >= 8.0x` `<= min(18.0%, q + 10.0%)`, `O >= 50.0x` `<= 5.5%` barred from `◎ / ◯ / ▲`).
- **NEVER drop `◎-◯` from a 2-line Core**: Always protect `◎-◯` as Line 1 and pick Line 2 between `▲` and `☆ / forced_fav`.
- **NEVER hard-fade (`消/危`) or omit from Core connections a Top-2 market favorite ($O_i \le 4.5$)** lacking Dirt $\le 400\text{kg}$, severe Type II (`+14kg+`), or verified `F`-level `危` workout/gate flaws; keep $w_{r,i} \ge 0.58$ for `O <= 4.0x` and $\ge 0.42$ for `4.0 < O <= 4.5x`.
- **NEVER disperse Core Wide across 4 lines**, never put the entire Win stake on one horse instead of `◎ + ◯` split, never include Trio when `M3 < 40.0%`, never assign `◎` to a Dirt newcomer weighing $\le 400\text{kg}$, and always output valid parseable JSON without conversational text.
