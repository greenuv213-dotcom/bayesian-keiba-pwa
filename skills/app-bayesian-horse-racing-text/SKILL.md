---
name: app-bayesian-nar
description: "App-dedicated copy of bayesian-nar (v7.6 Neon v12.6 NAR Axis-4 & Core-x-Wing Multi-Umatan Edition) for the JRA/NAR Racing AI PWA and 1-hour-before pipeline. Evaluates Nankan 4 tracks (9R-12R) and national NAR Dirt Grade stakes (excluding Ban'ei), executes mandatory full-field evaluation, strict 0.0-100.0 percentage output (no decimals), Stage 1 anti-flatness gradient discipline (prohibiting uniform 7-10% fFund; std_f<0.22 triggers f_gain=1.0 & w_i>=0.65) and O>=15.0x fFund<=18.0% cap, simultaneous per-horse cap renormalization (f<=45.0%, O>=8.0x cap min(18%, q+10pt), O>=50x cap <=5.5% barred from ◎/◯/▲), 2-Stage Benter Bayesian Fusion strengthening O<=4.0 market favorite protection (wR>=0.58) and O<=4.5 Top-2 protection (wR>=0.42 unless severe Type II +12kg+ in >=1800m / +14kg+), >=30% late odds-drop promotion (w_i>=0.55), ◎ 1.3-6.5x anchor band + line-adaptive synthetic-odds floors, Rank S/A re-separation (S=1.5-6.2x, M3>=44%, avgW>=3.4 or synth>=1.06/0.94, strong-info), assimilates 1R-8R early-result winners into 3-race-consistent intraday bias guard, full-field exact Plackett-Luce, NAR dirt moisture/sand-depth/sloppy-dual-regime/Nankan 4-track/6-corner/1800m+ heavy-gain/Nankan-DG-local-anchor physics, NAR-dedicated Core 60% (3-line Wide always retaining ◎-◯/◎-▲/◎-☆; 2-line Core protecting ◎-◯ and picking 2nd partner from ▲/☆/forced_fav) / Alpha 40% (◎-axis Quinella 3 lines ◎-◯/◎-▲/◎-☆ + ◎+◯ split Win + budget-fitted M3>=40%-only Trio), and Triple Umatan ◎-Axis Multi x Core-x-Wing Orthogonal optimization (T1: ◎⇄{◯,▲,...}; T2/T3 Wings: ◎⇄Wing instead of W⇄W; log-ratio cost optimization at 50 JPY units), outputting backward-compatible compact JSON synced with auto_predict.py v12.6."
---

# App Bayesian NAR Local Horse Racing (v7.6 — Neon v12.6 NAR Axis-4 & Core×Wing Multi-Umatan JSON Edition)

Autonomous hierarchical Bayesian analysis system specialized for **Japanese Local Horse Racing (地方競馬: 南関東4場 [大井・川崎・船橋・浦和] 9R〜12R および全国NARダートグレード・主要重賞; strictly excluding ばんえい帯広)** dedicated to the **Racing AI App (PWA) and automated 1-hour-before GitHub Actions pipeline**. Synchronized with `auto_predict.py` (**v12.6-neon**) and `index.html` (**v12.6**):
- **NAR-Dedicated `◎`-Axis 4-Horse Portfolio Split (Patch P22 / S14)**: Empirically, NAR exhibits far more `◎-☆` 1–2 finishes than `◯-▲` reversals. Therefore, **NAR separates cleanly from JRA's `◯-▲` BOX**:
  - **Core 60% (`6,000 JPY`)**: 3-line Wide **always retains `◎-◯`, `◎-▲`, and `◎-☆` (or `forced_fav`)** without swapping `◎-☆` out for `◯-▲` (`<= 10` runners or `O_◎ <= 1.8x`: 2 lines protecting `◎-◯` as Line 1 and picking Line 2 between `▲` and `☆ / forced_fav`).
  - **Alpha 40% (`4,000 JPY`)**: **`◎`-Axis Quinella 3 lines (`◎-◯ / ◎-▲ / ◎-☆`)** + **`◎ + ◯` Split Win** (`O_◎ < 1.8x`: `25% / 75%`; else `~50% / ~50%`) + **Budget-Fitted Compact Trio (`M3 >= 40.0%` only)**, capturing `◎-☆` 1–2 hits across both Wide and Quinella.
- **Triple Umatan `◎`-Axis Multi × Core×Wing Orthogonal & Log-Ratio Cost (Patch P23 / S14)**:
  - **T1 (Core)**: `◎ ⇄ {◯, ▲, ...}` (`2 × (k - 1)` pts per leg, capturing both `◎` winning and `◎` finishing 2nd).
  - **T2 / T3 (Wings)**: Strictly **`◎ ⇄ Wing (#1 ⇄ {#4, #5})`** (NEVER longshot-vs-longshot `W ⇄ W`), scaled via exact log-ratio efficiency `ln(newProb / oldProb) / ln(newPts / oldPts)` at `50円` units.
- **Anti-Flat `fFund` Gradient & `O >= 15.0x` Stage-1 Cap (Patch P24 / S14)**: Prohibits flat uniform `fFund` distributions (7–10% across all runners; `std_f < 0.22` triggers `f_gain = 1.0` & `w_i >= 0.65`) and caps **`O >= 15.0x` runners at `fFund <= 18.0%`** in Stage 1 to stop free-tier longshot distortion.

## When to Use

- **Batch Screening (`スクリーニング`)**: Filtering Nankan 9R–12R and national NAR Dirt Grade / Graded stakes into `S`, `A`, or `Pass` using `◎` odds (`1.3–6.5x`), $M_3$, line-count-adaptive Core synthetic odds, and average Core Wide odds.
- **1-Hour-Before Automated Prediction (`発走1時間前本予想`)**: Generating full-field 2-Stage Benter Fused Plackett-Luce probabilities (`f`, `fFund`, `q`, `wUsed`, `top2`, `top3`, `mark`, `role`, `tags`), `coreConnections` (`◎-◯/▲/☆`), NAR Core 60% / Alpha 40% `portfolioRules`, and `counterfactualAudit` in compact JSON (compatible with free-tier `gemini-4-hydrogen` / `gemini-3.8-flash` routing).
- **Triple Umatan Optimization (`トリプル馬単`)**: Generating calibrated 1st/2nd-place probabilities across Nankan `10R, 11R, 12R` (`f <= 45.0%` cap) for `◎`-axis Core×Wing orthogonal multi formations at `50円` units.
- **Post-Race Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**: Decomposing NAR single-race & Triple Umatan results across 3 factors and emitting an actionable skill patch.

## Steps

### Step 0: Mandatory Full-Field Data Gate & Scope Guard

- **Target Scope**: South Kanto 4 tracks (`大井・川崎・船橋・浦和`) 9R–12R and national NAR Dirt Grade / major graded stakes. Strictly exclude Ban'ei (`ばんえい`) and lower-class non-Nankan flat races (`rank: "Pass"`).
- **No Partial-Field Prediction**: Inspect **all $N$ active declared runners** (gate, horse number, name, sex/age, carried weight & apprentice claim `▲☆◇★`, jockey, trainer, live odds, and official horse weights/diffs once announced ~50–60 min pre-post). Exclude scratched/withdrawn (`取消・除外`) runners completely before normalization.

### Step 1: Evidence Taxonomy (F / E / H), Confrontation Graph & NAR Track/Venue/Weight Physics

Classify all inputs into **`F` (Fact)**, **`E` (Validated Effect)**, or **`H` (Heuristic Prior)** on a Plackett-Luce logit scale ($\theta_i \in \mathbb{R}$, baseline $0.00$). Construct an internal **Transitive Confrontation Graph** (direct meetings, 1-hop shared opponents, weight diffs, same-day class clocks). Bundle overlapping positional switches ($\le +0.16$) and enforce the **global soft clamp ($\vert{}\sum \Delta \theta_i\vert{} \le 0.45$, $\delta^{\text{place}}_i \in [-0.30, +0.25]$)** unless overridden by `F`-level discontinuity.

1. **Moisture ($m_{\text{dirt}}$), Sand Depth & Sloppy-Track Dual Regime**:
   - **Dry Power Dirt ($m_{\text{dirt}} < 3.0\%$ / deep white sand)**: Boost power/outer sustained runners ($+0.05\text{ to }+0.10$); penalize kickback-fragile inside draws ($-0.06\text{ to }-0.12$; soft-capped for `O <= 4.5x` Top-2 favs).
   - **Sloppy/Heavy Track ($m_{\text{dirt}} \ge 10.0\%$): (i) Outer Large-Frame Stalker Boost**: Upgrade large-framed speed/stalkers ($\ge 500\text{kg}$, especially with `-2 to -10kg` Type I trim) in **Frames 6–8** ($+0.08\text{ to }+0.16, \delta^{\text{place}}_i \in [+0.06, +0.12]$). **(ii) Extended-Distance Sloppy Attrition ($\ge 2000\text{m}$)**: Boost light-framed local stayers ($\le 450\text{kg}$) with `-4 to -8kg` trim ($+0.12\text{ to }+0.22$).
   - **Outer Clean-Air Lead Steal & JRA Multi-Grade Winner Immunity**: In Dirt Grade races (1800m–2000m), grant $+0.10\text{ to }+0.16$ to proven JRA multi-grade winners drawn Frames 7–8 able to secure clean outside 1st–2nd, waiving `+200m` extension penalties.
   - **Inner Deep Sand (`イン死に馬場`)**: When confirmed by 1R–8R + earlier 9R–11R consistency ($\ge 3$ races), penalize rail hugging ($-0.08\text{ to }-0.15$) and boost paths 3–5 / outer Frames 6–8 ($+0.08\text{ to }+0.14$).
2. **Nankan 4-Track & Regional Geometry**:
   - **大井 (Right)**: Outer loop (`1200/1400/1800/2000m`, 386m stretch) aids outer stalkers/closers ($+0.06\text{ to }+0.12$); inner loop (`1500/1600m`, 286m stretch) favors Frames 1–4 speed ($+0.08\text{ to }+0.12$).
   - **川崎 (Left, 300m stretch)**: Sharp hairpin turns; `900m/1600m` favor Frames 1–3 gate speed ($+0.08\text{ to }+0.14$).
   - **船橋 (Left, 308m stretch, Banked Spiral Turns)**: Strongly aids outer stalkers/makuri in **Frames 5–8** ($+0.08\text{ to }+0.14$), amplified further when 1R–8R intraday telemetry confirms outer-frame dominance.
   - **浦和 (Left, 220m stretch) & Tight-Oval Pace-Collapse Nankan Top-Rider 3rd-Place Exemption**: Top 3 at 3C–4C is critical ($+0.10\text{ to }+0.16$); Frame 1 slow breakers face boxed-in risk ($\delta^{\text{place}}_i \in [-0.08, -0.15]$). When $\pi_{\text{collapse}} \ge 30\%$, grant $\delta^{\text{place}}_i \in [+0.12, +0.20]$ to proven Nankan closers ridden by Nankan top riders (`矢野貴之・御神本訓史・笹川翼・吉原寛人`).
   - **6-Corner Middle/Long-Distance (笠松・名古屋・園田・金沢・川崎2100m)**: Enforce forward-retention scenario floor $\pi_{\text{forward}} \ge 35\%\text{–}40\%$.
3. **Weight Rules, Prep Bounce-Back, Nankan DG Local Anchor & Transfer/Distance Caps**:
   - **1800m+ Heavy-Gain (+12kg+) & Any-Distance (+14kg+) Strict Type II Disqualification**: Unconditional Type II ($\Delta \theta_i \in [-0.14, -0.22], \delta^{\text{place}}_i \in [-0.10, -0.15]$, clamp $w_{r,i} \le 0.16$, barred from 1st-place anchor); boost rival lean-trim (`-8 to +2kg`) stalkers ($+0.06\text{ to }+0.12$).
   - **JRA Contender Return Weight-Loss Guard**: Proven JRA contenders shipping to `Jpn2/Jpn3` off a 2–4 month layoff at `-10 to -18kg` default to `Type I/Neutral` unless emaciated.
   - **JRA Transfer 1st Run (`転入初戦`) & Untested Distance Extension Cap**: Expand $\sigma_i^2$; cap `fFund <= 35%` for untested $\ge +400\text{m}$ / $\ge 2400\text{m}$ favorites.
   - **Prep-Race Bounce-Back & Nankan DG Local Top-Rider 3rd-Place Anchor**: Restore $+0.12\text{ to }+0.20$ for single-digit prep flops returning with `-4 to -8kg` lean trim; boost course-proven Nankan top-rider locals ($\delta^{\text{place}}_i \in [+0.14, +0.22]$) for 2nd/3rd in South Kanto `Jpn1–Jpn3`.

### Step 2: Positional Micro-Simulation, 1R–8R Intraday Bias Guard, Anti-Flat `fFund` & 2-Stage Benter Fusion

1. **1R–8R Assimilated Intraday Bias Guard**:
   - Simulate `発馬 → 1角 → 3-4角 → 直線進路` across **3 MECE scenarios** ($\sum \pi_s = 1.00$).
   - Incorporate same-day finished **1R–8R + earlier 9R–11R winners** with strict consistency caps: **$\ge 3$ consistent races ($\pm 10\%\text{–}20\%$)**, **2 consistent races ($\pm 6\%\text{–}10\%$)**, **$< 2$ races ($\le \pm 5\%$)**.
2. **Stage 1 Anti-Flatness Gradient & Longshot Guard (`Patch P24 / S14`)**:
   - **Never output flat uniform `fFund` values** (e.g., 7–10% across every runner in a 12–14 horse race). Produce a clear, calibrated probability gradient separating genuine Top-4 contenders (`12–35%`) from tail runners (`1–4%`) so $\text{std}(\ln f^{\text{fund}}) \ge 0.35$. (If `std_f < 0.22`, the fusion engine disables variance amplification `f_gain = 1.0` and shifts to `w_i >= 0.65`.)
   - **Stage 1 Longshot Cap**: Strictly cap **`O_i >= 15.0x` runners at `fFund <= 18.0%`** (global `fFund <= 50.0%`, $\sum f^{\text{fund}} = 100.0\%$).
3. **Stage 2 Adaptive Benter Fusion & Simultaneous Per-Horse Cap Renormalization**:
   - Pool `fFund` with FLB Power de-vigged $q_i = (1/O_i)^{1.08} / \sum_k (1/O_k)^{1.08}$ using baseline $w_r \in [0.45, 0.55]$:
     - **Stronger Favorite Protection (`1.0 < O_i <= 4.0`, no severe `+12kg+` in $\ge 1800\text{m}$ / `+14kg+` disqualify)**: Maintain **`w_{r,i} >= 0.58`** (up to `0.72`), strictly prohibit `消 / 危`, and keep eligible for Core/Top 3.
     - **Top-2 Favorite Protection (`4.0 < O_i <= 4.5`, no severe disqualifier)**: Maintain **`w_{r,i} >= 0.42`**, strictly prohibit `消 / 危`, and keep eligible for Core connections.
     - **Smart-Money Surge (`>= 30%` late odds drop)**: Raise **`w_{r,i} >= 0.55`**.
     - **Simultaneous Per-Horse Cap Renormalization**: Enforce `f <= 45.0%` globally, `O_i >= 8.0x` at `min(18.0%, q_i + 10.0%)`, and `O_i >= 50.0x` at `<= 5.5%` (barred from `◎ / ◯ / ▲`) simultaneously during renormalization so no capped horse exceeds its ceiling after summing to `100.0%`.
   - **Strict Percentage Format**: Output ALL probabilities strictly in **`0.0–100.0` percentage units** (NEVER `0.0–1.0` decimals); enforce $\sum f = 100.0\%, \sum \text{top2} = 200.0\%, \sum \text{top3} = 300.0\%$.

### Step 3: v12.6 NAR-Dedicated Portfolio (`◎`-Axis 4-Horse Connection) & Triple Umatan Core×Wing Multi

- **Auto-Pass Gate (No JRA `EV_◎` Suffocation)**:
  - Declare **`rank: "Pass"`** if: (1) Ban'ei or non-bettable lower-class flat race (`< 9R` non-graded), (2) missing live odds at post time, (3) **`◎` odds outside `1.3x–6.5x`**, (4) line-count-adaptive Core compression floor violated (`2 lines: synth < 0.85 or avgWide < 1.8`; `3 lines: synth < 0.72 or avgWide < 2.2`), (5) `m3 < 32.0%`, (6) `<= 8` runners compressed (`avgWide < 2.6` or Top-2 favs `<= 2.3x`), OR (7) NAR dominant-chalk compression (`O_1 <= 1.4x` and `avgWide < 2.2x`).
- **Rank S / A Re-Separation (Non-Pass Races)**:
  - **`rank: "S"`**: `1.5 <= O_◎ <= 6.2` AND `m3 >= 44.0%` AND (`avgCoreWide >= 3.4` OR `coreSyntheticOdds >= 1.06` [2 lines] / `0.94` [3 lines]) AND **strong info gate** (`official weights announced` OR `graded stakes` OR `m3 >= 50.0%`).
  - **`rank: "A"`**: Passes all Pass gates below `S` thresholds.
- **NAR-Dedicated Core 60% / Alpha 40% Allocation (Patch P22 — Synced with `auto_predict.py` v12.6 & `index.html` v12.6)**:
  - **Core Shield (`60%` = `6,000 JPY`)**:
    - `>= 11` runners AND `O_◎ > 1.8x`: **3 Wide lines always anchored on `◎`**: **`◎-◯`**, **`◎-▲`**, and **`◎-☆` (or `forced_fav`)** (do NOT replace `◎-☆` with `◯-▲`).
    - `<= 10` runners OR `O_◎ <= 1.8x`: **2 Wide lines protecting `◎-◯` as Line 1** and picking Line 2 between `▲` and `☆ / forced_fav` (`forced_fav -> wide >= 1.9x -> O <= 8.0x lower-odds first`).
    - Inverse-odds Dutching; single-longshot cap `<= 25%` (`2,500 JPY`, rounded down to 100 JPY).
  - **Alpha Booster (`40%` = `4,000 JPY`)**:
    - **Budget-Fitted Compact Trio**: Allowed **ONLY when `M3 >= 40.0%`** (`25%` Alpha cap, auto-compressing Row 3/Row 1 under smaller budgets).
    - **`◎ + ◯` Split Win (`28%` of post-Trio Alpha)**: `O_◎ < 1.8x`: `25% ◎ / 75% ◯`; else `~50% ◎ / ~50% ◯`.
    - **`◎`-Axis Quinella 3 Lines (`40% / 32% / 28%` of remainder)**: **`馬連 ◎-◯`**, **`馬連 ◎-▲`**, and **`馬連 ◎-☆` (or `forced_fav`)** to capture NAR's high `◎-☆` 1–2 frequency profitably.
- **Triple Umatan `◎`-Axis Multi × Core×Wing Orthogonal (`トリプル馬単` — Patch P23)**:
  - Scale in `50円` units across Nankan `10R, 11R, 12R`.
  - **T1 (Core Nucleus)**: **`◎ ⇄ {◯, ▲, ...}`** (`2 × (k - 1)` pts per leg).
  - **T2 / T3 (Orthogonal Wings)**: Strictly **`◎ ⇄ Wing (#1 ⇄ {#4, #5})`** (`2 × wCount` pts on the expanded leg while keeping other legs inside T1's Core range so `T1 ∩ T2 ∩ T3 = ∅`). **NEVER construct longshot-vs-longshot `W ⇄ W` wing slices.**
  - **Log-Ratio Optimization**: Expand legs strictly by `ln(newProb / oldProb) / ln(newPts / oldPts)` using Plackett-Luce 2nd-place approximation.

### Step 4: App-Optimized Backward-Compatible JSON Schemas

Output **ONLY a single valid JSON object** when invoked by the automated pipeline.

#### Mode A: `スクリーニング` (Venue Batch Screening JSON)

```json
{
  "date": "YYYY-MM-DD",
  "venue": "船橋",
  "strategyProfile": "v12.6_nar_axis_split",
  "trackBias": {
    "going": "良",
    "dirtMoisture": "4.2%",
    "sandDepth": "10cm",
    "intradayBiasConsistentR": 5,
    "summary": "1R-8R込5R一致で外枠(6〜8枠)優勢"
  },
  "races": [
    {
      "raceNumber": 11,
      "name": "レース名",
      "surfaceDist": "ダ1600m",
      "postTime": "20:10",
      "rank": "S | A | Pass",
      "skill": "app-bayesian-nar",
      "pivotType": "Single-Pivot | Dual-Pivot | Pass",
      "nLead": 4,
      "m3": 54.8,
      "coreSyntheticOdds": 0.96,
      "avgCoreWide": 3.6,
      "expectedRoi": 114.5,
      "hitRate": 58.4,
      "breakEvenRate": 50.0,
      "summary": "35字以内の外枠バイアス・M3・判定根拠"
    }
  ]
}
```

#### Mode B: `標準` (1-Hour-Before Single-Race Prediction JSON)

Evaluate **all $N$ active declared runners** (excluding scratches) strictly in **`0.0–100.0` percentage units** (`f <= 45.0%` cap, non-flat `fFund`, `O >= 15.0x` `fFund <= 18.0%`):

```json
{
  "raceId": "202612234411",
  "venue": "大井11R",
  "name": "レース名",
  "surfaceDist": "ダ1600m",
  "postTime": "20:10",
  "skill": "app-bayesian-nar",
  "strategyProfile": "v12.6_nar_axis_split",
  "rank": "S | A | Pass",
  "pivotType": "Single-Pivot | Dual-Pivot | Pass",
  "nLead": 4,
  "wR": 0.50,
  "m3": 54.8,
  "coreSyntheticOdds": 0.96,
  "avgCoreWide": 3.6,
  "intradayBiasConsistentR": 5,
  "expectedRoi": 114.5,
  "hitRate": 58.4,
  "breakEvenRate": 50.0,
  "scenario": "ナイター含水率・1R-8R込当日バイアス・3シナリオ要約(80字以内)",
  "horses": [
    {
      "mark": "◎ | ◯ | ▲ | ☆ | △ | 消",
      "role": "最安定Top-3軸 | 融合上位強制結線 | 安定Connector | 外枠特注穴 | 危険人気馬",
      "num": 10,
      "name": "馬名",
      "style": "逃 | 先 | 差 | マ",
      "f": 32.4,
      "fFund": 34.0,
      "q": 29.5,
      "wUsed": 0.58,
      "top2": 54.2,
      "top3": 68.5,
      "odds": 2.6,
      "tags": ["F:大井外1600好績", "H:2段階融合軸+0.14"],
      "comment": "35字以内のF/H核心根拠"
    }
  ],
  "tailSummary": { "count": 8, "sumF": 9.8, "sumTop3": 28.4 },
  "coreConnections": [[10, 12], [10, 3], [10, 8]],
  "portfolioRules": {
    "coreRatio": 0.60,
    "alphaRatio": 0.40,
    "coreLineCap": 3,
    "singleLongshotCapPct": 0.25
  },
  "counterfactualAudit": "NAR◎軸から◯▲☆へのワイド＆馬連3点流し＋◎+◯単勝分割で◎-☆決着を二重捕捉(60字以内)",
  "triggers": ["直前馬体重(1800m+の+12kg+ Type II)・ナイター直前-30%急落検知(40字以内)"]
}
```

#### Mode C: `トリプル馬単` (3-Leg `◎`-Axis Core×Wing Orthogonal Multi JSON)

Output `legs` (`10R, 11R, 12R` with `f <= 45.0%`, non-flat `fFund`, `q`, `top2`) plus orthogonal `shellTickets` (`T1_Core`: `◎ ⇄ {◯, ▲, ...}` and `T2/T3_Wing`: `◎ ⇄ Wing` strictly disjoint at `50円` units).

#### Mode D: `事後検証` (Post-Race Audit & Skill Patch JSON)

Output `auditSummary`, 3-factor decomposition (`scenarioError` including 1R–8R bias & night-drop timing audit, `ratingError` including flat-`fFund` / `O >= 15.0x` cap / `O <= 4.0x` protection check, and `portfolioError` including NAR `◎`-axis 4-horse Wide+Quinella & Triple Umatan `◎ ⇄ Wing` audit), and `skillPatch`.

## Gotchas

- **NEVER output probabilities as `0.0–1.0` decimals**; ALWAYS output **`0.0–100.0` percentages** so $\sum f = 100.0$, enforcing simultaneous caps (`f <= 45.0%`, `O >= 8.0x` `<= min(18.0%, q + 10.0%)`, `O >= 50.0x` `<= 5.5%` barred from `◎ / ◯ / ▲`).
- **NEVER output flat uniform `fFund` values (e.g., 7–10% across all runners)** and **NEVER inflate `O >= 15.0x` runners above `fFund = 18.0%`** in Stage 1.
- **NEVER replace `◎-☆` with `◯-▲` in NAR 3-line Core or NAR Alpha Quinella**: Always retain `◎-◯ / ◎-▲ / ◎-☆` across both Wide and Quinella (and protect `◎-◯` as Line 1 in 2-line Core).
- **NEVER construct longshot-vs-longshot (`W ⇄ W`) Wings in Triple Umatan**: T1 uses `◎ ⇄ {◯, ▲, ...}` and T2/T3 Wings strictly use **`◎ ⇄ Wing (#1 ⇄ {#4, #5})`**.
- **NEVER apply JRA-style `EV_◎ >= 0.85/0.95` Pass cutoffs to NAR**; never hard-fade (`消/危`) a clean Top-2 favorite ($O_i \le 4.5$, keeping $w_{r,i} \ge 0.58$ for `O <= 4.0x` and $\ge 0.42$ for `4.0 < O <= 4.5x`), never put the entire Win stake on one horse instead of `◎ + ◯` split, exclude Ban'ei and scratched runners, and output valid parseable JSON without conversational text.
