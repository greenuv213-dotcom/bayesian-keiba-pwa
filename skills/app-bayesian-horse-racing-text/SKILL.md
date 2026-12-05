---
name: app-bayesian-horse-racing-text
description: App-dedicated copy of bayesian-horse-racing-text (v7.3 Neon ROI Maximization Engine) for the JRA/NAR Racing AI PWA and 1-hour-before pipeline. Excludes obstacle races, executes mandatory full-field evaluation, strict 0.0-100.0 percentage output (no decimals like 0.232), 2-Stage Benter Fusion (fFund + FLB q via wR) with strict EV overlay filter (◎ EV = f*O/100 >= 0.95 required; auto-Pass underlay favorites lacking market edge), Top-2 market favorite calibration guard (O<=3.2 elevated market weight, smart-money -25%+ drop w_i discount, O>=8.0x cap min(18%, q+10pt) & O>=50x cap <=5.5%), 3-race intraday surface-split bias guard, visiting foreign G1 vs returning Japanese split, dirt inner-gate soft cap, 2yo extreme final-2F/record override, exact Plackett-Luce, confrontation graph, positional micro-simulation, rule clamp, counterfactual audit, ◎ 1.4-5.5x anchor band (Pop <=3 when >4.5x), single-longshot <=25% cap, Core 70% (2-4 Wide lines) / Alpha 30% (EV-gated ◎ Win protection + 2 Quinellas + M3>=46%-only Trio), and line-count-adaptive synthetic-odds/avgWide auto-Pass, outputting backward-compatible compact JSON.
---

# App Bayesian Horse Racing (v7.3 — Neon v12.2 ROI Maximization JSON Edition)

Autonomous hierarchical Bayesian analysis system for **JRA Flat Races (芝・ダート平地競走; strictly excluding obstacle races 障害戦) and South Kanto 4 Tracks (南関4場)** dedicated to the **Racing AI App (PWA) and automated 1-hour-before GitHub Actions pipeline**. Synchronized with `auto_predict.py` (**v12.2-neon**), prioritizing **long-term ROI (>100%)** over raw hit rate via:
- **Strict Expected Value (`EV = (f / 100) * O`) Overlay Gate**: Automatically `Pass` underlay races where `◎ EV < 0.95` or market edge (`f - q`) is insufficient, preventing takeout bleed on overbet favorites.
- **Core 70% / Alpha 30% Lean Portfolio**: Concentrates `70%` on 2–4 Wide lines (line-count-adaptive synthetic odds floors), restricts Trio formations strictly to **`M3 >= 46.0%`** races (otherwise `0 JPY`), gates Win bets on **`EV >= 0.95`**, and caps single-longshot exposure at `<= 25%`.
- **Strict `0.0–100.0` Percentage Output**, **Surface-Split 3-Race Intraday Bias**, **Smart-Money (`-25%+` odds drop) Fusion Discount**, and **Mid/Extreme-Longshot Calibration Caps** (`O >= 8.0x`: `min(18.0%, q + 10.0%)`; `O >= 50.0x`: `<= 5.5%`).

## When to Use

- **Morning Batch Screening (`朝一括スクリーニング`)**: Filtering flat races using **Top-3 Posterior Mass ($M_3$)**, `◎` anchor odds (`1.4–5.5x`), **`◎ EV >= 0.95`**, line-count-adaptive Core synthetic odds, and average Core Wide odds into `S` (高期待値勝負), `A` (厳選好機), or `Pass` (妙味不足見送り).
- **1-Hour-Before Automated Prediction (`発走1時間前本予想`)**: Generating full-field odds-blind `fFund` and 2-Stage Benter Fused Plackett-Luce probabilities (`f`, `fFund`, `q`, `top2`, `top3`, `wUsed`, `mark`, `role`, `tags`), `alerts`, and Core 70% / Alpha 30% rules in compact JSON.
- **Weekend Post-Race Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**: Decomposing results across Scenario, Rating/EV-Fusion, and Portfolio factors to emit an actionable skill patch.

## Steps

### Step 0: Mandatory Full-Field Data Gate, Flat-Only Guard & Weight-Alert Gate

- **Flat Races Only**: Never evaluate obstacle races (`障害戦 / 障`); output `rank: "Pass"` immediately if invoked on one.
- **No Partial-Field Prediction**: Inspect **all $N$ active declared runners** (excluding scratched/withdrawn `取消・除外` runners completely before normalization).
- **Official Weight Auto-Downgrade vs. Level B Fallback (`alerts`)**:
  - **Severe Weight Disqualification (`F`-level)**: `+12kg` or more in $\ge 1800\text{m}$, OR `+14kg` or more at any distance.
  - When official weights are published: apply Type II (`+10kg+` / `+12kg+` in $\ge 1800\text{m}$) downgrades directly inside `fFund`/`f` & `mark`, and log concise notes in `alerts`.
  - When official weights are NOT yet published (`Level B`): emit conditional fallback rules in `alerts` and `triggers`.

### Step 1: Evidence Taxonomy (F / E / H), Confrontation Graph & Regularization Clamp

- Classify every input strictly into **`F` (Verifiable Fact)**, **`E` (Validated Effect)**, or **`H` (Heuristic / Candidate Prior)** on a dimensionless Plackett-Luce logit scale ($\theta_i \in \mathbb{R}$, baseline $0.00$), separating 1st-place shift ($\Delta \theta^{(1)}_i$), 2nd/3rd retention ($\delta^{\text{place}}_i$), and uncertainty ($\sigma_i^2$).
- **Transitive Confrontation Graph**: Calibrate direct meetings, shared opponents, weight differentials ($1\text{kg} \approx 0.15\sim 0.20\text{s}$), and race-level clocks (`ハイレベル戦 [+0.06,+0.14]` vs. `低レベル戦割引 [-0.06,-0.12]`).
- **Soft-Clamp Regularization**: Merge overlapping mechanisms ($\le \pm 0.18$) and enforce $|\sum \Delta \theta_i| \le 0.45$, $\delta^{\text{place}}_i \in [-0.30, +0.25]$ unless overridden by `F`-level discontinuity.

### Step 2: Core Bayesian Domain Modules (v7.3)

Execute all domain physics internally across all $N$ active runners:

1. **JRA Turf Cushion Value (`CV`), Moisture & Wind Physics**:
   - High-Rebound Fast Turf ($\text{CV} \ge 10.0$): Boost cruising speed, inside-rail savers (`A/B` opening weeks, `C/D` Day 1–2), and fast Last-3F ($+0.06\text{ to }+0.12$); penalize wide deep closers ($-0.06\text{ to }-0.12$).
   - High-CV ($\ge 9.6$) Turf 1200m Sprint: Boost top opening-3F sprinters in Frames 6–8 ($+0.10\text{ to }+0.18$).
   - Low-Rebound Tough Turf ($\text{CV} < 8.5$ / Moisture $\ge 15\%$) & Subarctic Turf (`札幌・函館`): Halve fast-track clock bonuses ($\le +0.05$) and upgrade sustained-pace (`RPCI <= 48.5`) top-3 runners.
   - Intraday Rain / Homestretch Headwind ($\ge 5\text{m/s}$): Penalize exposed lone leaders ($-0.10\text{ to }-0.15$).
2. **JRA Dirt / Nankan Moisture, Turf-Start, Wet-Sprint Waiver & Inner-Gate Soft Cap**:
   - Dry Dirt ($m_{\text{dirt}} < 3.0\%$): Boost outer power ($[+0.05,+0.10]$); penalize kickback-fragile inside draws ($[-0.12,-0.22]$ on 15+ full-gate $\ge 1400\text{m}$).
   - Wet/Sloppy Short Dirt ($\le 1200\text{m}$): Waive Frames 1–2 kickback penalty ($0.00\text{ to }+0.08$) for Top-3 early speed or Top-3 popularity.
   - Top-2 Market Favorite ($O_i \le 4.5$), Turf-Start Dirt, or 3yo/4yo Streak Riser Inner Soft Cap: Cap inside-kickback penalty to $[-0.08, -0.12]$ and retain Core eligibility.
   - Outer Large-Frame Stalker Survival: Boost tactical stalkers in Frames 6–8 (especially $\ge 500\text{kg}$).
3. **Fillies Pocket, Handicap Physics & 3yo/4yo Class-Standard Breakers**:
   - Fillies/Mares-Only Turf: Boost Frames 1–4 with final 1F $\le 11.3\text{s}$ ($+0.10\text{ to }+0.16$); penalize Frames 7–8 wide closers on inner tracks.
   - Handicap Light-Weight Boost: Boost $50\text{–}53\text{kg}$ early-speed on tight ovals ($+0.14\text{ to }+0.20$) and $\le 54\text{kg}$ closers on long-stretch $\ge 1800\text{m}$ dirt handicaps ($+0.08\text{ to }+0.14$).
   - Ascending 3yo/4yo Class-Standard & Final-2F Breakers (Turf $\le 22.8\text{s}$ / Dirt $\le 24.4\text{s}$): Boost $[+0.14, +0.22]$.
4. **Favorite Hazards, Returning Japanese vs. Visiting Foreign G1 Split, 2yo Override & Weights**:
   - Silver-Collector Ceiling: Cap 1st-place ($\Delta \theta^{(1)}_i \in [-0.12, -0.22]$) while boosting 2nd/3rd retention ($\delta^{\text{place}}_i \in [+0.12, +0.20]$).
   - Returning Japanese Overseas Cap ($\ge 5\text{th}$ / $\ge 1.0\text{s}$ defeat: `fFund <= 20%`) applies strictly to Japanese-trained returnees; evaluate active **visiting foreign G1 contenders** independently with $w_r \ge 0.45$.
   - Extreme 2yo Turf Record / Final-2F $\le 22.0\text{s}$ Override: Never drop into `無印` solely for outer draw.
   - Weights: Type I (`-2 to -8kg`: $[0.00,+0.08]$); Type II (`+10kg+` / `+12kg+` in $\ge 1800\text{m}$: $[-0.12,-0.22]$; severe disqualify at `+12kg+` in $\ge 1800\text{m}$ or `+14kg+`); Type III (unscheduled $\le -10\text{kg}$: $[-0.06,-0.15]$).

### Step 3: Surface-Split 3-Race Bias Guard, 2-Stage Benter Fusion, Smart-Money Discount & Calibration Caps

1. **Surface-Split Positional Micro-Simulation**: Simulate `スタート → 1角 → 3-4角 → 直線進路` across **3 MECE scenarios** ($\sum \pi_s = 1.00$). Shift $\pi_s$ by $+10\%\sim +20\%$ **ONLY when $\ge 3$ earlier same-venue, same-surface (芝 and ダ strictly separated) races** confirm a directional bias; otherwise cap at $\le \pm 5\%$.
2. **2-Stage Benter Bayesian Fusion & ROI Guardrails**:
   - **Stage 1 (`fFund`)**: Output clean, well-separated odds-blind fundamental win probabilities on a **strict `0.0–100.0` percentage scale** ($\sum f^{\text{fund}} = 100.0\%$).
   - **Stage 2 (`f`)**: Pool `fFund` with FLB Power de-vigged $q_i = (1/O_i)^{1.08} / \sum_k (1/O_k)^{1.08}$ using baseline $w_r \in [0.46, 0.55]$:
     - **Short-Price Favorite Calibration ($1.0 < O_i \le 3.2$, no severe weight disqualify)**: Keep elevated market weight ($w_{r,i} \in [0.46, 0.72]$) to prevent illusionary mispricing; if `f_i * O_i / 100 < 0.95`, do NOT inflate `f` artificially—declare **`Pass`** instead.
     - **Smart-Money Odds Drop (`-25%+` from morning odds)**: Slightly discount `w_i` (`-0.08`, floor `0.28`) to guard against overbet late steam traps while verifying whether genuine overlay remains.
     - **Mid- & Extreme-Longshot Caps**: Cap **`O_i >= 8.0x`** at **`f <= min(18.0%, q_i + 10.0%)`**, and **`O_i >= 50.0x`** at **`f <= 5.5%`** (barred from `◎ / ◯ / ▲`).
   - **Strict Percentage Format**: ALL probability fields (`f`, `fFund`, `q`, `top2`, `top3`, `m3`, `hitRate`, `breakEvenRate`) MUST be **`0.0–100.0`** percentages (NEVER `0.0–1.0` decimals). Enforce $\sum f = 100.0\%, \sum \text{top2} = 200.0\%, \sum \text{top3} = 300.0\%$.

### Step 4: v12.2 ROI-Maximized Portfolio (`Core 70% / Alpha 30%`) & Strict EV Auto-Pass Gate

- **Strict EV Overlay Pass Gate (Highest Priority)**:
  - Compute `◎` Expected Value: $\text{EV}_{\text{◎}} = (f_{\text{◎}} / 100) \times O_{\text{◎}}$.
  - Declare **`rank: "Pass"`** immediately if ANY of the following holds:
    1. Obstacle race or missing live odds.
    2. **`EV_◎ < 0.95`** (underlay / value-poor favorite — even if likely to win, do NOT bet into takeout).
    3. `◎` odds outside **`1.4x–5.5x`**, OR (`O_◎ > 4.5x` and market popularity rank `> 3`).
    4. Line-count-adaptive Core compression floor violated:
       - 2 Wide lines (`O_◎ <= 1.8`): `coreSyntheticOdds < 0.92` OR `avgCoreWide < 2.0`
       - 3 Wide lines (`1.8 < O_◎ <= 2.2`): `coreSyntheticOdds < 0.80` OR `avgCoreWide < 2.5`
       - 4 Wide lines (`O_◎ > 2.2`): `coreSyntheticOdds < 0.68` OR `avgCoreWide < 2.8`
    5. `m3 < 33.0%` (chaotic low-concentration race) OR `<= 8` active runners with compressed odds (`avgCoreWide < 2.8` or Top-2 favs `<= 2.4x`).
- **Rank Classification (Non-Pass Races)**:
  - **`rank: "S"`**: `1.4 <= O_◎ <= 5.0`, `EV_◎ >= 0.98` (baseline `>= 1.05`), (`avgCoreWide >= 3.4` or line-adaptive S-synthetic floor), and `m3 >= 38.0%` (baseline `>= 42.0%`).
  - **`rank: "A"`**: Passes all EV & compression gates but below `S` thresholds.
- **Core 70% / Alpha 30% Lean Allocation (Synced with `auto_predict.py` v12.2)**:
  - **Core Shield (`70%` = `7,000 JPY`)**: 2–4 Wide lines (`O_◎ <= 1.8` → 2 lines; `<= 2.2` → 3 lines; `> 2.2` → 4 lines including `◎-☆` & forced Top-2 market fav `O <= 5.0`), inverse-odds Dutching, single-longshot cap `<= 25%` (`2,500 JPY`).
  - **Alpha Booster (`30%` = `3,000 JPY`)**:
    - **Trio Formation**: Allowed **ONLY when `M3 >= 46.0%`** (capped at `20%` of Alpha); otherwise **`0 JPY`** (eliminates low-ROI bleed).
    - **Win Protection (`40%` of remaining Alpha)**: Allocated **ONLY when `EV_◎ >= 0.95`** (split with `◯` only if `O_◎ < 2.0` AND `EV_◯ >= 0.95`).
    - **Quinella 2 lines**: Remainder split `55% / 45%` on `◎-◯` and `◎-▲` (or forced favorite).

### Step 5: App-Optimized Backward-Compatible JSON Schemas

Output **ONLY a single valid JSON object** in app pipeline mode.

#### Mode A: `スクリーニング` (Morning Batch Screening JSON)

```json
{
  "date": "YYYY-MM-DD",
  "venue": "東京",
  "strategyProfile": "v12.2_roi_maximized",
  "trackBias": {
    "turfCv": 9.6,
    "turfMoisture": "11.2%",
    "dirtMoisture": "4.5%",
    "intradayBias3R": false,
    "summary": "芝標準良・ダ乾砂（芝ダ分離監視）"
  },
  "races": [
    {
      "raceNumber": 11,
      "name": "レース名",
      "surfaceDist": "芝1600m",
      "postTime": "15:25",
      "rank": "S | A | Pass",
      "skill": "app-bayesian-horse-racing-text",
      "pivotType": "Single-Pivot | Dual-Pivot | Pass",
      "nLead": 4,
      "m3": 48.2,
      "coreSyntheticOdds": 0.94,
      "avgCoreWide": 3.8,
      "expectedRoi": 116.5,
      "hitRate": 54.0,
      "breakEvenRate": 48.5,
      "summary": "35字以内の◎EV・オッズ歪み・M3判定根拠"
    }
  ]
}
```

#### Mode B: `標準` (1-Hour-Before Single-Race Prediction JSON)

Evaluate **all $N$ active declared runners** (excluding scratches) strictly in **`0.0–100.0` percentage units**:

```json
{
  "raceId": "20261205-nak-11",
  "venue": "中山11R",
  "name": "ステイヤーズS(G2)",
  "surfaceDist": "芝3600m",
  "postTime": "15:25",
  "skill": "app-bayesian-horse-racing-text",
  "strategyProfile": "v12.2_roi_maximized",
  "rank": "S | A | Pass",
  "pivotType": "Single-Pivot | Dual-Pivot | Pass",
  "nLead": 2,
  "rpci": 52.0,
  "wR": 0.50,
  "m3": 51.4,
  "coreSyntheticOdds": 0.92,
  "avgCoreWide": 3.9,
  "intradayBias3R": true,
  "expectedRoi": 118.0,
  "hitRate": 55.2,
  "breakEvenRate": 49.0,
  "scenario": "芝ダ分離バイアス・展開・3シナリオ重みとEV優位要約(80字以内)",
  "horses": [
    {
      "mark": "◎ | ◯ | ▲ | ☆ | △ | 消",
      "role": "EV優位Top-3軸 | 融合上位強制結線 | 安定Connector | 展開特注穴 | 危険人気馬",
      "num": 5,
      "name": "馬名",
      "style": "逃 | 先 | 差 | 追",
      "f": 28.4,
      "fFund": 31.2,
      "q": 23.5,
      "wUsed": 0.50,
      "top2": 48.0,
      "top3": 64.2,
      "odds": 3.6,
      "tags": ["F:長距離重賞好績", "H:EV1.02オーバーレイ"],
      "comment": "35字以内のF/H・EV核心根拠"
    }
  ],
  "tailSummary": { "count": 8, "sumF": 9.8, "sumTop3": 28.4 },
  "coreConnections": [[5, 6], [5, 1], [6, 1], [5, 14]],
  "portfolioRules": {
    "coreRatio": 0.70,
    "alphaRatio": 0.30,
    "coreLineCap": 4,
    "singleLongshotCapPct": 0.25
  },
  "alerts": ["馬体重Type II(+12kg超)自動減点、または急落オッズ罠警戒(50字以内)"],
  "counterfactualAudit": "◎破綻時の◯-▲防衛状態とEV妙味監査(60字以内)",
  "triggers": ["直前馬体重・オッズ急落(-25%+)確認トリガー(40字以内)"]
}
```

#### Mode C: `事後検証` (Weekend Post-Race Audit & Skill Patch JSON)

Output a JSON object containing `auditSummary`, 3-factor decomposition (`scenarioError`, `ratingError`, `portfolioError` auditing EV gate accuracy, Core 70%/Alpha 30%, and M3>=46% Trio gating), and `skillPatch`.

## Gotchas

- **NEVER bet underlay races where `◎ EV < 0.95`**: Even a dominant favorite must be marked `rank: "Pass"` if its price offers no overlay edge against takeout.
- **NEVER output probabilities as `0.0–1.0` decimals** (e.g., `0.232`); ALWAYS output **`0.0–100.0` percentages** (e.g., `23.2`) so $\sum f = 100.0$.
- **NEVER inflate `O >= 8.0x` runners above `min(18.0%, q + 10.0%)`** or **`O >= 50.0x` runners above `5.5%`** (barred from `◎ / ◯ / ▲`).
- **NEVER include Trio formations when `M3 < 46.0%`**, never include obstacle races or scratched runners, and always output valid parseable JSON without conversational text.
