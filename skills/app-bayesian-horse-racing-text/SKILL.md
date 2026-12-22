---
name: app-bayesian-horse-racing-text
description: "App-dedicated copy of bayesian-horse-racing-text (v7.5.1 Neon v12.5.1 Split-Win & S/A Engine) for the JRA Racing AI PWA and 1-hour-before pipeline. Excludes obstacle races, executes mandatory full-field evaluation, strict 0.0-100.0 percentage output (no decimals like 0.232), simultaneous per-horse cap renormalization (f<=45.0%, fFund<=50.0%, O>=8.0x cap min(18%, q+10pt), O>=50x cap <=5.5% barred from ◎/◯/▲), 2-Stage Benter Fusion strengthening O<=4.0 market favorite protection (wR>=0.58) and O<=4.5 Top-2 protection (wR>=0.42, no fade without severe Type II weight disqualify), >=30% late smart-money drop promotion (w_i>=0.55), opening-week A-rail fast-turf (CV>=9.5) inside-front promotion (even outer-turn courses), ◎ 1.4-7.0x anchor band + Top-4 overlay ratio (f/q>=1.06) or avgWide>=3.2x, Rank S/A re-separation (S=1.5-6.2x, M3>=44%, avgW>=3.4 or synth>=1.06/0.94, strong-info), surface-split 3-race intraday bias guard, visiting foreign G1 vs returning Japanese split, dirt inner-gate soft cap, 2yo extreme final-2F/record override, exact Plackett-Luce, confrontation graph, positional micro-simulation, rule clamp, counterfactual audit, Core 60% (max 3 Wide lines; <=10 runners or O_◎<=1.8x compressed to 2 lines protecting ◎-◯ and picking 2nd partner from ▲/☆/forced_fav with ☆<=8.0x priority) / Alpha 40% (◎+◯ split Win + ◎-◯-▲ Quinella 3-line BOX + budget-fitted M3>=40%-only Trio), single-longshot <=25% cap, outputting backward-compatible compact JSON synced with auto_predict.py v12.5.1."
---

# App Bayesian Horse Racing (v7.5.1 — Neon v12.5.1 Split-Win & S/A JSON Edition)

Autonomous hierarchical Bayesian analysis system for **JRA Flat Races (芝・ダート平地競走; strictly excluding obstacle races 障害戦)** dedicated to the **Racing AI App (PWA) and automated 1-hour-before GitHub Actions pipeline**. Synchronized with `auto_predict.py` (**v12.5.1-neon**) and `index.html` (**v12.5.1**):
- **2-Line Core `◎-◯` Protection & `◎ + ◯` Split Win (v12.5.1)**: In 2-line Core races (`<= 10` runners or `O_◎ <= 1.8x`), **Line 1 always protects `◎-◯`**, while **Line 2 selects between `▲` and `☆` (or `forced_fav`)** via `forced_fav -> wide >= 1.9x -> O <= 8.0x (lower odds first)` -> higher Wide odds. Alpha splits the Win stake across both **`◎` and `◯`** (`O_◎ < 1.8x`: `25% / 75%`; `O_◎ >= 1.8x`: `~50% / ~50%`) alongside **`◎-◯-▲` Quinella 3-line BOX** and budget-fitted Trio (`M3 >= 40.0%` only).
- **Opening-Week Fast-Turf Inside-Front Promotion**: On opening-week A-rail fast turf (`CV >= 9.5`) with `N_lead <= 3`—even on outer-turn courses (e.g., Hanshin 1800m外, Kyoto outer)—upgrades Frames 1–3 leaders/pocket stalkers (`+0.10 to +0.14`) and prohibits filling both `◎` and `◯` exclusively with Frames 7–8 closers.
- **Simultaneous Per-Horse Cap Renormalization, `O <= 4.0x` Favorite Protection (`w_i >= 0.58`) & `Rank S / A` Re-Separation**: Enforces `f <= 45.0%`, `O >= 8.0x` (`<= min(18.0%, q + 10.0%)`), and `O >= 50.0x` (`<= 5.5%`, barred from `◎ / ◯ / ▲`) simultaneously while summing strictly to `100.0%`, cleanly separates `S` from `A`, and uses `Pending` on the frontend until AI inference completes.

## When to Use

- **Morning Batch Screening (`朝一括スクリーニング`)**: Filtering flat races using **Top-3 Posterior Mass ($M_3$)**, `◎` anchor odds (`1.4–7.0x`), Top-4 max overlay ratio (`f/q`), line-count-adaptive Core synthetic odds, and average Core Wide odds into `S` (最優先勝負), `A` (厳選好機), or `Pass` (見送り).
- **1-Hour-Before Automated Prediction (`発走1時間前本予想`)**: Generating full-field odds-blind `fFund` and 2-Stage Benter Fused Plackett-Luce probabilities (`f`, `fFund`, `q`, `top2`, `top3`, `wUsed`, `mark`, `role`, `tags`), `alerts`, `coreConnections`, and Core 60% / Alpha 40% rules in compact JSON.
- **Weekend Post-Race Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**: Decomposing results across Scenario, Rating/Fusion, and Portfolio factors to emit an actionable skill patch.

## Steps

### Step 0: Mandatory Full-Field Data Gate, Flat-Only Guard & Weight-Alert Gate

- **Flat Races Only**: Never evaluate obstacle/steeplechase races (`障害戦 / 障`); output `rank: "Pass"` immediately if invoked on one.
- **No Partial-Field Prediction**: Inspect **all $N$ active declared runners** (excluding scratched/withdrawn `取消・除外` runners completely before normalization).
- **Official Weight Auto-Downgrade vs. Level B Fallback (`alerts`)**:
  - **Severe Weight Disqualification (`F`-level)**: `+12kg` or more in $\ge 1800\text{m}$, OR `+14kg` or more at any distance. Only these clear physical disqualifications allow hard-fading (`消/危`) a Top-2 market favorite ($O_i \le 4.5$).
  - When official weights are published: apply Type II (`+10kg+` / `+12kg+` in $\ge 1800\text{m}$) downgrades directly inside `fFund`/`f` & `mark`, and log concise notes in `alerts`.
  - When official weights are NOT yet published (`Level B`): emit conditional fallback rules in `alerts` and `triggers`.

### Step 1: Evidence Taxonomy (F / E / H), Confrontation Graph & Regularization Clamp

- Classify every input strictly into **`F` (Verifiable Fact)**, **`E` (Validated Effect)**, or **`H` (Heuristic / Candidate Prior)** on a dimensionless Plackett-Luce logit scale ($\theta_i \in \mathbb{R}$, baseline $0.00$), separating 1st-place shift ($\Delta \theta^{(1)}_i$), 2nd/3rd retention ($\delta^{\text{place}}_i$), and uncertainty ($\sigma_i^2$).
- **Transitive Confrontation Graph**: Calibrate direct meetings, 1-hop shared opponents, weight differentials ($1\text{kg} \approx 0.15\sim 0.20\text{s}$), and same-day class clocks / next-out winners (`ハイレベル戦 [+0.06,+0.14]` vs. `低レベル戦割引 [-0.06,-0.12]`).
- **Soft-Clamp Regularization**: Merge overlapping mechanisms ($\le \pm 0.18$) and enforce $|\sum \Delta \theta_i| \le 0.45$, $\delta^{\text{place}}_i \in [-0.30, +0.25]$ unless overridden by clear `F`-level discontinuity.

### Step 2: Core Bayesian Domain Modules (v7.5.1)

Execute all domain physics internally across all $N$ active runners:

1. **JRA Turf Cushion Value (`CV`), Opening-Week Inside-Front Promotion, Moisture & Wind Physics**:
   - **Opening-Week A-Rail Fast-Turf (`CV >= 9.5`) Inside-Front Promotion**: In 1600m–2000m turf graded stakes / Open / 3-Win races with $N_{\text{lead}} \le 3$—**even on outer-turn courses (`外回りコース` such as Hanshin 1800m外 or Kyoto outer)**—grant $\Delta \theta^{(1)}_i \in [+0.10, +0.14]$ to tactical leaders and 2nd–3rd pocket stalkers in **Frames 1–3**, and **never place Frames 7–8 closers in both `◎` and `◯` without inside-front coverage in the Top 3**.
   - High-Rebound Fast Turf ($\text{CV} \ge 10.0$ / opening-week A/B-rail): Boost cruising speed, inside-rail savers (`Frames 1–3`), and fast Last-3F ($+0.06\text{ to }+0.12$); penalize wide deep closers ($-0.06\text{ to }-0.12$).
   - High-CV ($\ge 9.6$) Turf 1200m Sprint: Boost top opening-3F sprinters in Frames 6–8 ($+0.10\text{ to }+0.18$).
   - Low-Rebound Tough Turf ($\text{CV} < 8.5$ / Moisture $\ge 15\%$) & Subarctic Turf (`札幌・函館`): Halve fast-track clock bonuses ($\le +0.05$) and upgrade sustained-pace (`RPCI <= 48.5`) top-3 runners.
   - Intraday Rain / Homestretch Headwind ($\ge 5\text{m/s}$): Penalize exposed lone leaders ($-0.10\text{ to }-0.15$).
2. **JRA Dirt Moisture, Turf-Start, Wet-Sprint Waiver & Inner-Gate Soft Cap**:
   - Dry Dirt ($m_{\text{dirt}} < 3.0\%$): Boost outer power ($[+0.05,+0.10]$); penalize kickback-fragile inside draws ($[-0.12,-0.22]$ on 15+ full-gate $\ge 1400\text{m}$).
   - Wet/Sloppy Short Dirt ($\le 1200\text{m}$): Waive Frames 1–2 kickback penalty ($0.00\text{ to }+0.08$) for Top-3 early speed or Top-3 popularity.
   - Top-2 Market Favorite ($O_i \le 4.5$), Turf-Start Dirt, or 3yo/4yo Streak Riser Inner Soft Cap: Cap inside-kickback penalty to $[-0.08, -0.12]$ and retain Core eligibility.
   - Outer Large-Frame Stalker Survival: Boost tactical stalkers in Frames 6–8 (especially $\ge 500\text{kg}$).
3. **Fillies Pocket, Handicap Physics, Active G1 56kg Drop & 3yo/4yo Class-Standard Breakers**:
   - Fillies/Mares-Only Turf: Boost Frames 1–4 with final 1F $\le 11.3\text{s}$ ($+0.10\text{ to }+0.16$); penalize Frames 7–8 wide closers on inner tracks.
   - Handicap Light-Weight Boost: Boost $50\text{–}53\text{kg}$ early-speed on tight ovals ($+0.14\text{ to }+0.20$) and $\le 54\text{kg}$ closers on long-stretch $\ge 1800\text{m}$ dirt handicaps ($+0.08\text{ to }+0.14$), EXCEPT halve the $\le 53\text{kg}$ bonus ($\le +0.06$) for `< 430kg` horses in dry tough dirt ($\text{Moisture} \le 5.0\%$) $\ge 1800\text{m}$.
   - Active 2yo/3yo G1-Winner Listed/Open $55\text{–}56\text{kg}$ Class-Drop Protection ($+0.12\text{ to }+0.18$) & Ascending 3yo/4yo Class-Standard / Final-2F Breakers (Turf $\le 22.8\text{s}$ / Dirt $\le 24.4\text{s}$: $[+0.14, +0.22]$).
4. **Favorite Hazards, Returning Japanese vs. Visiting Foreign G1 Split, 2yo Override & Weights**:
   - Silver-Collector Ceiling: Cap 1st-place ($\Delta \theta^{(1)}_i \in [-0.12, -0.22]$) while boosting 2nd/3rd retention ($\delta^{\text{place}}_i \in [+0.12, +0.20]$).
   - Returning Japanese Overseas Cap ($\ge 5\text{th}$ / $\ge 1.0\text{s}$ defeat: `fFund <= 20%`) applies strictly to Japanese-trained returnees; evaluate active **visiting foreign G1 contenders** independently with $w_r \ge 0.50$.
   - Extreme 2yo Turf Record / Final-2F $\le 22.0\text{s}$ Override: Never drop into `無印` solely for outer draw.
   - Weights: Type I (`-2 to -8kg` trim, net peak-weight recovery, 2yo/3yo growth, or 2nd-start `-8 to -12kg` return into career placing weight zone: $[0.00,+0.12]$); Type II (`+10kg+` / `+12kg+` in $\ge 1800\text{m}$: $[-0.12,-0.22]$; severe disqualify at `+12kg+` in $\ge 1800\text{m}$ or `+14kg+`); Type III (unscheduled $\le -10\text{kg}$ depletion outside placing zone: $[-0.06,-0.15]$).

### Step 3: Surface-Split 3-Race Bias Guard, 2-Stage Benter Fusion & Calibration Guardrails

1. **Surface-Split Positional Micro-Simulation**: Simulate `スタート → 1角 → 3-4角 → 直線進路` across **3 MECE scenarios** ($\sum \pi_s = 1.00$). Shift $\pi_s$ by $+10\%\sim +20\%$ **ONLY when $\ge 3$ earlier same-venue, same-surface (`芝` and `ダ` strictly separated) races** confirm a directional bias (never extrapolating Maiden/1-Win dirt front bias onto 2-Win+ 15–16 runner dirt $\le 1400\text{m}$ $N_{\text{lead}} \ge 4$); otherwise cap at $\le \pm 5\%$.
2. **2-Stage Benter Bayesian Fusion & Guardrails**:
   - **Stage 1 (`fFund`)**: Compute clean odds-blind fundamental win probabilities strictly in **`0.0–100.0` percentages** ($\sum f^{\text{fund}} = 100.0\%$, capped at `<= 50.0%` per horse).
   - **Stage 2 (`f`)**: Pool `fFund` with FLB Power de-vigged $q_i = (1/O_i)^{1.08} / \sum_k (1/O_k)^{1.08}$ using baseline $w_r \in [0.50, 0.55]$:
     - **Stronger Top-Contender Protection (`1.0 < O_i <= 4.0`, no severe weight disqualify)**: Maintain **`w_{r,i} >= 0.58`** (up to `0.72`), strictly prohibit `消` or `危`, and keep eligible for Core/Top 3.
     - **Top-2 Favorite Protection (`4.0 < O_i <= 4.5`, no severe weight disqualify)**: Maintain **`w_{r,i} >= 0.42`**, strictly prohibit `消` or `危`, and keep eligible for Core connections.
     - **Smart-Money Surge (`>= 30%` late odds drop from morning odds, no severe weight disqualify)**: Raise **`w_{r,i} >= 0.55`**.
     - **Simultaneous Per-Horse Cap Renormalization**: Enforce `f <= 45.0%` globally, `O_i >= 8.0x` at `f <= min(18.0%, q_i + 10.0%)`, and `O_i >= 50.0x` at `f <= 5.5%` (barred from `◎ / ◯ / ▲`) simultaneously during renormalization so no capped horse exceeds its ceiling after summing to `100.0%`.
   - **Strict Percentage Format**: Output ALL probability fields (`f`, `fFund`, `q`, `top2`, `top3`, `m3`, `hitRate`, `breakEvenRate`) strictly in **`0.0–100.0`** percentage units (NEVER `0.0–1.0` decimals). Enforce $\sum f = 100.0\%, \sum \text{top2} = 200.0\%, \sum \text{top3} = 300.0\%$.

### Step 4: v12.5.1 Core 60% / Alpha 40% (`◎-◯` 2-Line Protection, `◎+◯` Split Win & Quinella BOX) Portfolio & S/A Re-Separation

- **Auto-Pass Gate (No Adverse-Selection `EV_◎` Cutoff)**:
  - Declare **`rank: "Pass"`** immediately if ANY of the following holds:
    1. Obstacle race (`障害戦`) or missing live odds.
    2. **`◎` odds outside `1.4x–7.0x`** (`> 7.0x` mid-longshot pivots are strictly banned).
    3. Line-count-adaptive Core compression floor violated:
       - 2 Wide lines (`<= 10` runners OR `O_◎ <= 1.8x`): `coreSyntheticOdds < 0.90` OR `avgCoreWide < 1.9`
       - 3 Wide lines (`>= 11` runners AND `O_◎ > 1.8x`): `coreSyntheticOdds < 0.78` OR `avgCoreWide < 2.4`
    4. `m3 < 34.0%`, OR `<= 8` active runners with compressed odds (`avgCoreWide < 2.6` or Top-2 favs `<= 2.3x`).
    5. Race-level overlay insufficient: **`maxOverlayRatio = max(f_i / q_i)` among Top 4 `< 1.06` AND `avgCoreWide < 3.2`**.
- **Rank S / A Re-Separation (Non-Pass Races)**:
  - **`rank: "S"`**: `1.5 <= O_◎ <= 6.2` AND `m3 >= 44.0%` AND (`avgCoreWide >= 3.4` OR `coreSyntheticOdds >= 1.06` [2 lines] / `0.94` [3 lines]) AND **strong info gate** (`official weights announced` OR `graded stakes` OR `m3 >= 50.0%`).
  - **`rank: "A"`**: Passes all Pass gates (`1.4–7.0x`, `m3 >= 34.0%`, compression & overlay floors) but below `S` thresholds.
- **Core 60% / Alpha 40% Allocation (Synced with `auto_predict.py` v12.5.1 & `index.html` v12.5.1)**:
  - **Core Shield (`60%` = `6,000 JPY`)**: **Max 3 Wide lines**:
    - `<= 10` runners OR `O_◎ <= 1.8x`: **2 Wide lines** where **Line 1 always protects `◎-◯`** and **Line 2 selects between `▲` and `☆` (or `forced_fav`)** in order: `forced_fav (O<=5.0)` -> `wide >= 1.9x` -> `O <= 8.0x (lower odds first)` -> higher Wide odds.
    - `>= 11` runners AND `O_◎ > 1.8x`: **3 Wide lines** (`◎-◯`, `◎-▲`, plus forced Top-2 market fav `◎-人気` if omitted, else `◯-▲` when `O_◎ >= 2.4x` or `◎-☆`).
    - Inverse-odds Dutching; single-longshot cap `<= 25%` (`2,500 JPY`, rounded down to 100 JPY).
  - **Alpha Booster (`40%` = `4,000 JPY`)**:
    - **Budget-Fitted Compact Trio Formation**: Allowed **ONLY when `M3 >= 40.0%`** (capped at `25%` of Alpha; auto-compresses Row 3 / Row 1 under smaller budgets so `points * 100 JPY` fits cleanly); otherwise `0 JPY`.
    - **`◎ + ◯` Split Win (`28%` of post-Trio Alpha)**: Split across **`◎` and `◯`** (`O_◎ < 1.8x`: `25% ◎ / 75% ◯`; `O_◎ >= 1.8x`: `~50% ◎ / ~50% ◯`; cap any single `O >= 10.0x` Win at half the longshot cap rounded down to 100 JPY).
    - **`◎-◯-▲` Quinella 3-Line BOX (Remainder of Alpha)**: Split **`40% / 32% / 28%`** across `馬連 ◎-◯`, `馬連 ◎-▲`, and **`馬連 ◯-▲` (裏目BOX)**.

### Step 5: App-Optimized Backward-Compatible JSON Schemas

Output **ONLY a single valid JSON object** in app pipeline mode.

#### Mode A: `スクリーニング` (Morning Batch Screening JSON)

```json
{
  "date": "YYYY-MM-DD",
  "venue": "中山",
  "strategyProfile": "v12.5_ai_only_split",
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
      "name": "有馬記念(G1)",
      "surfaceDist": "芝2500m",
      "postTime": "15:40",
      "rank": "S | A | Pass",
      "skill": "app-bayesian-horse-racing-text",
      "pivotType": "Single-Pivot | Dual-Pivot | Pass",
      "nLead": 3,
      "m3": 48.6,
      "coreSyntheticOdds": 0.96,
      "avgCoreWide": 3.8,
      "maxOverlayRatio": 1.18,
      "expectedRoi": 115.0,
      "hitRate": 56.5,
      "breakEvenRate": 49.0,
      "summary": "35字以内の◎軸・上位f/q妙味・M3判定根拠"
    }
  ]
}
```

#### Mode B: `標準` (1-Hour-Before Single-Race Prediction JSON)

Evaluate **all $N$ active declared runners** (excluding scratches) strictly in **`0.0–100.0` percentage units** (`f <= 45.0%` cap):

```json
{
  "raceId": "20261227-nak-11",
  "venue": "中山11R",
  "name": "有馬記念(G1)",
  "surfaceDist": "芝2500m",
  "postTime": "15:40",
  "skill": "app-bayesian-horse-racing-text",
  "strategyProfile": "v12.5_ai_only_split",
  "rank": "S | A | Pass",
  "pivotType": "Single-Pivot | Dual-Pivot | Pass",
  "nLead": 3,
  "rpci": 50.4,
  "wR": 0.50,
  "m3": 48.6,
  "coreSyntheticOdds": 0.96,
  "avgCoreWide": 3.8,
  "maxOverlayRatio": 1.18,
  "intradayBias3R": true,
  "expectedRoi": 115.0,
  "hitRate": 56.5,
  "breakEvenRate": 49.0,
  "scenario": "芝ダ分離バイアス・展開・3シナリオ重み要約(80字以内)",
  "horses": [
    {
      "mark": "◎ | ◯ | ▲ | ☆ | △ | 消",
      "role": "最安定Top-3軸 | 融合上位強制結線 | 安定Connector | 展開特注穴 | 危険人気馬",
      "num": 5,
      "name": "馬名",
      "style": "逃 | 先 | 差 | 追",
      "f": 24.8,
      "fFund": 26.5,
      "q": 22.0,
      "wUsed": 0.58,
      "top2": 44.5,
      "top3": 60.2,
      "odds": 3.6,
      "tags": ["F:中山芝2500好績", "H:2段階融合軸+0.14"],
      "comment": "35字以内のF/H核心根拠"
    }
  ],
  "tailSummary": { "count": 8, "sumF": 9.8, "sumTop3": 28.4 },
  "coreConnections": [[5, 6], [5, 1], [6, 1]],
  "portfolioRules": {
    "coreRatio": 0.60,
    "alphaRatio": 0.40,
    "coreLineCap": 3,
    "singleLongshotCapPct": 0.25
  },
  "alerts": ["馬体重Type II(+12kg超)自動減点、または急落オッズ昇格(50字以内)"],
  "counterfactualAudit": "◎破綻時の◯-▲ワイド＆馬連BOX・◎+◯単勝分割防衛状態(60字以内)",
  "triggers": ["直前馬体重・T-38〜5mオッズ急落(-30%+)確認トリガー(40字以内)"]
}
```

#### Mode C: `事後検証` (Weekend Post-Race Audit & Skill Patch JSON)

Output a JSON object containing `auditSummary`, 3-factor decomposition (`scenarioError` including opening-week inside-front check, `ratingError` including `O <= 4.0x` protection & simultaneous per-horse cap check, and `portfolioError` including 2-line Core `◎-◯` protection, `◎ + ◯` Win split, `◎-◯-▲` Quinella BOX, and `Rank S/A` separation), and `skillPatch`.

## Gotchas

- **NEVER output probabilities as `0.0–1.0` decimals** (e.g., `0.232`); ALWAYS output **`0.0–100.0` percentages** (e.g., `23.2`) so $\sum f = 100.0$, enforcing simultaneous caps (`f <= 45.0%`, `O >= 8.0x` `<= min(18.0%, q + 10.0%)`, `O >= 50.0x` `<= 5.5%` barred from `◎ / ◯ / ▲`).
- **NEVER drop `◎-◯` from a 2-line Core**: Always protect `◎-◯` as Line 1 and select Line 2 between `▲` and `☆ / forced_fav`.
- **NEVER concentrate both `◎` and `◯` on Frames 7–8 closers on opening-week A-rail fast turf (`CV >= 9.5`, `N_lead <= 3`)—even on outer-turn courses**; retain inside-front (Frames 1–3) coverage in Top 3.
- **NEVER auto-Pass a clean `1.4–4.0x` favorite solely on `EV_◎ < 0.85/0.95`**, and **NEVER bet races where `◎` exceeds `7.0x`** (`> 7.0x` is strict Pass).
- **NEVER hard-fade (`消/危`) or omit from Core connections a Top-2 market favorite ($O_i \le 4.5$)** unless it has a verifiable severe `F`-level weight disqualification (`+12kg+` in $\ge 1800\text{m}$ or `+14kg+`); keep $w_{r,i} \ge 0.58$ for `O <= 4.0x` and $\ge 0.42$ for `4.0 < O <= 4.5x`.
- **NEVER disperse Core Wide across 4 lines**, never put the entire Win stake on one horse instead of `◎ + ◯` split, never include Trio when `M3 < 40.0%`, never include obstacle races or scratched runners, and always output valid parseable JSON without conversational text.
