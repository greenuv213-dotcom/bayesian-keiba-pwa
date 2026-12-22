---
name: app-bayesian-win5
description: "App-dedicated copy of bayesian-win5 (v11.6.1 Neon v12.5.1 Pipeline-Stable & O<=4.0x Guard Edition) for the JRA Racing AI PWA and 1-hour-before pipeline, synced with bayesian-win5 v11.5 and auto_predict.py v12.5.1. Runs MEDIUM-first with Hydrogen backup for pipeline timeout stability, executes strict 0.0-100.0 percentage output (no 0.232 decimals), simultaneous per-horse cap renormalization (f<=42.0%, O>=8.0x cap min(18%, q+10pt), O>=50x cap <=5.5% excluded from Core), 2-Stage Benter Bayesian Fusion (Odds-Blind 10-module fFund pooled with FLB q via adaptive w_r; >=0.58 market protection for clean O<=4.0x contenders, 0.55-0.60 for visiting foreign G1 legs & >=30% late odds-drop x course-repeater/Type I trim mandatory Core/Wing promotion), Plan C Orthogonal Decomposition (3-4 disjoint IPAT tickets, T1 Core <=45% cap, >=3-leg wings, Zero-Wing Bottleneck strict guard for <50% Core Type B/handicap & >=15-runner G1/graded stakes separate from Leg 5 win-hedge), 3-race intraday 1R-8R surface-split bias guard with class/full-gate separation, 15-16 runner dirt inner-front Type S ban & outer pure-closer wing, opening-week fast-turf inside-front promotion, 3000m+ grade-superior first-timer age-cap exemption, dry-dirt 1800m+ <430kg light-handicap bonus halving (<=+0.06), 2nd-start -8 to -12kg career placing-weight-zone Type I rebound promotion, active G1-winner 55-56kg Listed/Open protection, sprint-to-mile pace escalation, turf-start dry-dirt mandatory Top-4 closer slot, confrontation graph, positional micro-simulation, rule clamp, counterfactual self-audit, difficulty grading, and compact JSON output (f/fFund/q/shell/logDeficit/scenarios/planC/legs/hedgeCandidates)."
---

# App Bayesian WIN5 (v11.6.1 — Neon v12.5.1 Pipeline-Stable & O≤4.0x Guard App JSON Edition)

Autonomous multi-race hierarchical Bayesian probability modeling and combinatorial optimization system specialized for **JRA WIN5** (Saturday/Sunday/Holiday all official WIN5 dates) in the **JRA Racing AI App (PWA)** and automated 1-hour-before WIN5 execution pipeline (`gemini-4-neon MEDIUM` first with `HIGH` and `gemini-4-hydrogen MEDIUM` backup for pipeline timeout stability, executed before single-race calls in `auto_predict.py` v12.5.1). Synchronized with `bayesian-win5` (**v11.5**):
- **`O <= 4.0x` Clean Contender Protection (`w_i >= 0.58`)**: Prevents clean 3–4x winners (e.g., 12/13 Nada S 3.3x) from falling out of Top 3–4 Core/Wings when lacking verifiable `F`-level severe physical disqualification (`+12kg+` in $\ge 1800\text{m}$ / `+14kg+`).
- **Strict `0.0–100.0` Percentage Output & Simultaneous Per-Horse Cap Renormalization (`f <= 42.0%`)**: Eliminates `0.232` decimal scale bugs and single-horse runaway forecasts while maintaining `O >= 8.0x` (`<= min(18.0%, q + 10.0%)`) and `O >= 50.0x` (`<= 5.5%`, excluded from Core `C`) strictly during renormalization to `100.0%`.
- **2-Stage Benter Bayesian Fusion with Smart-Money Surge**: Adapts $w_r$ (`0.48–0.55` default; `0.55–0.60` for visiting foreign G1 legs and **`>= 30%` late odds-drop × course-repeater / Type I `-4 to -8kg` trim mandatory Top 2–3 Core/Wing promotion**).
- **Plan C Orthogonal Decomposition (`T1 <= 45%` Hard Cap + Zero-Wing Bottleneck Strict Guard)**: 3–4 strictly disjoint IPAT tickets expanding $\ge 3$ distinct legs, forbidding zero wings on both `< 50%` Core `Type B/B+` handicaps AND **`>= 15`-runner G1/Graded Stakes (`Core F_r <= 60%`, strictly separate from Leg 5 Win Hedge)**.
- **Full v11.5 Domain Physics**: 3-Race Surface-Split + Class/Full-Gate Separation 1R–8R Bias Guard, 15–16 Runner Dirt Inner-Front `Type S` Ban & Outer Pure-Closer Wing, Opening-Week Fast-Turf Inside-Front Promotion, 3000m+ Grade-Superior First-Timer Age-Cap Exemption, Dry-Dirt 1800m+ `< 430kg` Light-Handicap Bonus Halving (`<= +0.06`), and 2nd-Start `-8 to -12kg` Career Placing-Weight-Zone Type I Rebound Promotion.

## When to Use

- Executing automated or manual **WIN5 predictions** across any official JRA WIN5 date (Sunday, Saturday, or Holiday 3-day cards).
- Generating structured WIN5 JSON (`legs`, `f`, `fFund`, `q`, `shell`, `logDeficit`, `scenarios`, `planC`, `hedgeCandidates`) strictly in **`0.0–100.0` percentage units** (`f <= 42.0%` cap) so the PWA can dynamically recalculate Plan A/C formations across any budget (`5,000–50,000 JPY`).
- Running a **Pre-Race Intraday Bayesian Diff Update (`直前更新`)** or **Post-Race WIN5 Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**.

## Core Hit-Rate Maximization Engines (v11.6.1)

1. **2-Stage Benter Bayesian Fusion & Strict Calibration Guardrails**:
   - **Stage 1 (`fFund`)**: Compute pure odds-blind fundamental win probabilities $f^{\text{fund}}_{r,i,s}$ independently of odds using all 10 Modules, Transitive Confrontation Graph, Positional Micro-Simulation, and Soft-Clamp Regularization.
   - **Stage 2 (`f`)**: Pool $f^{\text{fund}}_{r,i,s}$ with FLB Power de-vigged live market probabilities $q_{r,i} = (1/O_{r,i})^{1.08} / \sum_k (1/O_{r,k})^{1.08}$ in log-odds space: $$p^{\text{post}}_{r,i,s} \propto \left(f^{\text{fund}}_{r,i,s}\right)^{1 - w_r} \cdot \left(q_{r,i}\right)^{w_r}, \quad p_{r,i} = \sum_{s=1}^S \pi_s p^{\text{post}}_{r,i,s}$$
   - **Adaptive Market Weight $w_r$ & `>= 30%` Late Odds-Drop Mandatory Promotion**:
     - Default standard leg: **`0.48–0.55`** (`0.35–0.45` only on verified `F`-level trap legs).
     - Visiting foreign G1 legs, juvenile stakes ($n_i \le 2$), or layoff-heavy fields: **`0.55–0.60`**.
     - **`O <= 4.0x` Clean Contender Protection**: Maintain **`w_{r,i} >= 0.58`** on any runner trading at **`O <= 4.0x`** without verifiable severe `F`-level weight disqualification (`+12kg+` in $\ge 1800\text{m}$ / `+14kg+`) so clean contenders are kept inside Top 3–4 (Core or Wing).
     - **Late Odds `>= 30%` Surge × Course-Repeater / Type I Trim**: When live Win odds drop $\ge 30\%$ AND the runner holds either a proven course-repeater win (exact venue & distance) OR a Type I `-4 to -8kg` trim, set **$w_r = 0.55$** and **force-promote it into Top 2–3 (Core `C` or mandatory Wing `W`)**.
   - **Favorite Protection & Simultaneous Per-Horse Cap Renormalization**:
     - Never drop a clean $O_{r,i} \le 4.5\text{x}$ ($q_{r,i} \ge 15\%$), active 2yo/3yo G1 class-dropper ($O \le 10.0$), or backed visiting foreign G1 winner ($O \le 10.0$) from all shells without verifiable `F`-level physical disqualification.
     - Enforce `f <= 42.0%` globally, `O >= 8.0x` at `min(18.0%, q + 10.0%)`, and `O >= 50.0x` at `<= 5.5%` (prohibited from Core `C`) simultaneously while renormalizing strictly to `100.0%` per leg.
   - **Strict `0.0–100.0` Percentage Format**: Output `f`, `fFund`, `q` strictly as **`0.0–100.0`** percentages (e.g., `23.5`, NEVER `0.235`); enforce $\sum f_{r,i} = 100.0$ per leg.

2. **Plan C: Probability-Shell Orthogonal Decomposition (`T1 <= 45%` + Zero-Wing Bottleneck Strict Guard)**:
   - Decompose into **3 to 4 strictly disjoint IPAT-ready tickets ($T_a \cap T_b = \emptyset$)**:
     - `T1` (`最密核 Core` — **HARD CAP $\le 45\%$ of budget; $\le 48$ pts at 10,000 JPY**): $C_1 \times C_2 \times C_3 \times C_4 \times C_5$.
     - `T2`–`T4` (`直交翼 Orthogonal Wings`, **55–70% of budget across $\ge 3$ distinct legs**): Prioritize `5.0x–15.0x` Rank `#4–#6` contenders holding inside pockets (Frames 1–3) or Top-3 closing 3F (`上がり3F上位`), plus `Type A` `#3` when $p_{r,3} \ge 9.0\%$.
     - **Zero-Wing Bottleneck Strict Guard**:
       1. NEVER leave any `Type B/B+` leg (especially $\ge 14$-runner handicaps) with Core $F_r(C_r) < 50\%$ at **ZERO Wings** while expanding a $\le 11$-runner leg to 5+ horses.
       2. NEVER leave any **$\ge 15$-runner G1 or Graded Stakes (`Core F_r <= 60%`)** at **ZERO Wings inside Plan C itself**—**strictly separate from any Leg 5 Win Hedge**—and never spend $> 30\text{点}$ in Wings on a $\le 12$-runner condition race while leaving a $\ge 15$-runner G1/Graded Stakes wingless.
   - Exact disjoint coupled hit rate: $P_{\text{Plan C}} = \sum_{m=1}^M \sum_{s=1}^S \pi_s \prod_{r=1}^5 F_{r,s}(T_m)$, benchmarked directly against `Plan A`.

3. **Surface-Split + Class/Full-Gate Separated 3-Race Intraday Bias Guard**:
   - Link same-venue, same-surface (`芝` and `ダ` strictly separated) legs across **3–4 MECE scenarios** ($\sum \pi_s = 1.00$). Cap $|\Delta \pi_s| \le 0.05$ until $\ge 3$ same-venue, same-surface races confirm a bias.
   - **Class & Full-Gate Separation Guard**: NEVER extrapolate Maiden/1-Win dirt front bias from 1R–8R onto 2-Win+ 15–16 runner dirt ($\le 1400\text{m}$) $N_{\text{lead}} \ge 4$ legs ($\Delta \pi_{\text{front}} \le 0$, keep $\pi_{\text{collapse}} \ge 0.35$).

4. **Difficulty-Adaptive Budget Guidance**:
   - Grade each card into `高確度攻め週`, `標準週`, `超難解カオス週`, or `キャリーオーバー拡張週`.

## Steps

### Step 1: Odds-Blind Evidence Classification (F / E / H), Confrontation Graph & Regularization

- Estimate Stage 1 log-ability ($\theta^{(1)}_{r,i,s} \in \mathbb{R}$, baseline $0.00$) independently of odds using `F / E / H` taxonomy, Transitive Confrontation Graph, and Soft-Clamp Regularization ($|\sum \Delta \theta^{(1)}_{r,i}| \le 0.45$). Exclude scratched/withdrawn (`取消・除外`) runners completely.

### Step 2: Ten Complete True-Winner Identification Modules (v11.6.1)

Evaluate every active runner internally across all 5 legs:

1. **Pace-Dynamic 4C Zone, Opening-Week Fast-Turf Inside-Front Promotion, Sprint-to-Mile Escalation, 15–16 Runner Dirt Inner-Front `Type S` Ban & Outer Pure-Closer Wing, Turf-Start Dry-Dirt Closer Slot & High-CV Sprint Persistence**:
   - **Opening-Week A-Rail Fast-Turf ($\text{CV} \ge 9.5$) Inside-Front Promotion**: In 1600m–2000m turf graded/Open/3-Win races (even outer-turn courses) with $N_{\text{lead}} \le 3$, grant $+0.10\text{ to }+0.14$ to Frames 1–3 leaders/pocket stalkers; forbid concentrating Core `#1–#2` solely on Frames 7–8 closers.
   - **Sprint-to-Mile (`+200–400m`) Pace Escalation**: In 15–18 runner miles where a 1200m–1400m sprinter steps up into a pace-setter, trigger $\pi_{\text{collapse}} \ge 0.40$ and reserve $\ge 1$ Top-4 slot for a true mid-back closer (`4C 9–14th`).
   - **15–16 Runner 2-Win+ Dirt ($\le 1400\text{m}$, $N_{\text{lead}} \ge 4$) Inner/Mid-Frame Front `Type S` Ban & Outer Pure-Closer Wing**: Strictly ban Frames 1–4 front-runners (especially 1-week turnaround) from `Type S` ($\sigma_{\text{crowd}}^2 \ge 0.18$) and mandatorily open a Wing for $\ge 1$ Frame 7–8 proven pure closer.
   - **Turf-Start Dry-Dirt ($\text{Moisture} \le 5.0\%$)**: Retain Frames 2–4 pocket stalker + Frames 7–8 turf-dash stalker AND reserve $\ge 1$ Top-4 slot for `#1` proven pure closer when $N_{\text{lead}} \ge 4$.
   - **High-CV ($\ge 9.6$) Turf 1200m Sprint**: Boost Frames 6–8 top opening-3F sprinters (`+0.12 to +0.18`).
2. **Trouble Audit, Turf-Start Outer-Stalker Top-3 Promotion & Dirt Inner-Gate Soft Cap**:
   - Audit 4th–12th favorites for `F`-level trouble; on Good/Dry turf-start dirt strip `Type S` from Frames 1–4 favorites lacking kickback proof (soft-capped at `-0.08 to -0.12` for Top-2 favs $O \le 4.5$ or 3yo/4yo streak risers; waived on wet $\le 1200\text{m}$) and promote `#1` Frame 7–8 stalker directly into Top 3.
3. **Class-Boundary, Active G1 55–56kg Protection & 3yo/4yo Final-2F Breakers**:
   - Protect active 2yo/3yo G1 winners dropping to Listed/Open at $55\text{–}56\text{kg}$ (`+0.12 to +0.18`, never excluded solely on layoff/B-workout); penalize slow older front-running promotions (`-0.12`); boost 3yo/4yo class-standard & final-2F breakers (`+0.16 to +0.22`); halve fast-track bonuses on Low-CV/Subarctic turf.
4. **1st-Place Conversion, Silver-Collector Ceiling & 58kg+ Layoff/Medical-Return / Prep Favorite Fade**:
   - Bar Silver-Collectors (`-0.15 to -0.22`), 58kg+ medical/long-layoff favorites (`-0.15 to -0.20`, no 2-horse solo lock), and G2/G3 prep favorites (`-0.12 to -0.18`) from `Type S`; elevate `#1` lone speed (`☆_pace`).
5. **Jensen Variance Correction, Visiting Foreign G1 vs. Returning Japanese Split & 3000m+ Grade-Superior First-Timer Age-Cap Exemption**:
   - Returning Japanese horse off heavy overseas defeat: $\sigma_{\text{overseas}}^2 \ge 0.25, -0.12\text{ to }-0.20$, no `Type S`.
   - Visiting elite foreign G1 winner with sharp local turf workouts (`1F <= 11.5s`), good draw (Frames 1–5), and support ($O \le 10.0$): $\sigma_{\text{visit}}^2 \le 0.08$, $w_r = 0.55\text{–}0.60$, Core/Wing eligible.
   - **3000m+ Grade-Superior First-Timer Exemption**: Restrict the 6yo+ age cap strictly to exact-course repeaters or G3-and-below runners; completely exempt G1 top-2 / G2 winning 6yo+ veterans attempting $\ge 3000\text{m}$ for the first time.
   - Cap untested marathons (`<= 35%`), 3yo first-time older dirt G1 (`<= 32%`), and $n_i \le 2$ juvenile stakes (`<= 30%`, no `Type S`).
6. **Handicap Physics, Dry-Dirt 1800m+ `< 430kg` Light-Handicap Bonus Halving & Fillies Pocket**:
   - **Dry Tough Dirt 1800m+ ($\text{Moisture} \le 5.0\%$, 3-Win+) `< 430kg` Cap**: Halve the $\le 53\text{kg}$ light-handicap bonus and cap strictly at **$\Delta \theta^{(1)} \le +0.06$**.
   - Tight-oval $50\text{–}53\text{kg}$ speed (`+0.16 to +0.22`); outer/standard turf handicap $51\text{–}53\text{kg}$ tactical stalker (`+0.10 to +0.16`); Fillies Frames 1–4 with 1F $\le 11.3\text{s}$ (`+0.15`) vs. wide Frames 7–8 closers (`-0.12`).
7. **Course Repeater, Late Odds-Surge Repeater Promotion & Off-Condition Close-Defeat Reset**:
   - Never drop proven course repeaters over middle gates; combine with `>= 30%` odds drop for mandatory Top 2–3 promotion ($w_r = 0.55$); reset $\le 0.2\text{s}$ current-class wet/mismatch defeats (`+0.14 to +0.20`).
8. **Jockey Tactical Match & Gate Reliability**:
   - $\ge 30\%$ slow-start rate in last 5 starts -> barred from `Type S`.
9. **Workout Lap Physics, 2nd-Start `-8 to -12kg` Career Placing-Weight-Zone Type I Rebound & G1 S-Workout / Classic $\le 0.2\text{s}$ Outer-Draw Exemption**:
   - **2nd-Start Layoff-Fat Bounce-Back**: Course-proven runner failing 1st start back at `+6kg+` and trimming `-8 to -12kg` back into its career winning/placing weight zone -> classify as **Type I Rebound** (`+0.14 to +0.18`, exempt from Type III depletion, auto-promote into Top 4–5 wings).
   - Proven G1 winner with S-workout or autumn 3yo within $\le 0.2\text{s}$ of Classic G1: cap outer penalty at $\ge -0.05$ and grant `+0.14 to +0.20`.
10. **Intraday CV/Moisture/Wind Shift & `Type B+` Detection**:
    - Penalize front-runners under afternoon rain or headwind $\ge 5\text{m/s}$; enforce Surface-Split 3-Race Minimum Consistency & Class/Full-Gate Separation Guards.

### Step 3: Exact Disjoint Plan C & Counterfactual Self-Audit

Verify before emitting JSON:
- `T1.points <= 48` (at 10,000 JPY; $\le 45\%$) AND `T2`–`T4` expand $\ge 3$ distinct legs.
- Zero-Wing Bottleneck Guard satisfied for both `< 50%` Core `Type B/B+` handicaps AND $\ge 15$-runner G1/Graded Stakes (`Core F_r <= 60%`, independent of Leg 5 Win Hedge).
- **`O <= 4.0x` Clean Contender Audit**: Confirm every runner at `O <= 4.0x` without verifiable severe `F`-level weight disqualification (`+12kg+` in $\ge 1800\text{m}$ / `+14kg+`) is retained inside Top 3–4 (Core or Wing).
- Pairwise disjointness ($T_a \cap T_b = \emptyset$), `>= 30%` odds-drop promotion, simultaneous per-horse caps (`f <= 42.0%`, `O >= 8x` `<= min(18.0%, q + 10.0%)`, `O >= 50x` `<= 5.5%`), and **strict `0.0–100.0` percentage output** ($\sum f = 100.0$ per leg).

### Step 4: App-Optimized Output Format (Backward-Compatible Strict JSON Schema)

Output **ONLY a single valid JSON object** matching the schema below in pipeline mode. Keep `note` under 35 characters. **CRITICAL: `f`, `fFund`, and `q` MUST be percentages `0.0–100.0` (e.g., `28.4`, NEVER `0.284`), and `f <= 42.0` per horse.**

```json
{
  "date": "YYYY-MM-DD",
  "skill": "app-bayesian-win5",
  "version": "11.6.1",
  "difficultyGrade": "高確度攻め週 | 標準週 | 超難解カオス週 | キャリーオーバー拡張週",
  "budgetGuidance": "通常10,000円（カオス週は3,000〜5,000円防衛）",
  "recommendedPlan": "Plan C | Plan A | Plan B-1 | Plan B-2",
  "intradayBiasGuard": "3戦未満(±5pt制限中) | 3戦以上確認済(芝ダ・クラス分離)",
  "summary": "5レース全体の攻略総括・会場連動バイアス・翼配置要約(80字以内)",
  "scenarios": [
    { "id": "s1", "label": "標準高速・外差し均衡", "pi": 0.50 },
    { "id": "s2", "label": "内荒れ・前崩れ外差し", "pi": 0.30 },
    { "id": "s3", "label": "両場高速イン前残り", "pi": 0.20 }
  ],
  "planC": {
    "budget": 10000,
    "totalPoints": 100,
    "t1CoreRatio": 0.36,
    "wingLegCount": 3,
    "coupledHitRate": 5.42,
    "planAHitRate": 4.47,
    "tickets": [
      {
        "id": "T1",
        "role": "最密核(≤45%)",
        "legs": [[11], [5, 6], [9, 1, 5], [5, 6], [14, 5, 8]],
        "points": 36,
        "hitRate": 2.34,
        "scenarioSync": "全シナリオ共通"
      },
      {
        "id": "T2",
        "role": "第1翼(Leg1中穴5-15倍拡張)",
        "legs": [[2, 12, 14], [5, 6], [9, 1], [5, 6], [14, 5]],
        "points": 24,
        "hitRate": 1.38,
        "scenarioSync": "s1/s2中穴上り"
      },
      {
        "id": "T3",
        "role": "第2翼(Leg3外枠純差し翼)",
        "legs": [[11], [5, 6], [8, 12, 4], [5, 6], [14, 5]],
        "points": 24,
        "hitRate": 1.05,
        "scenarioSync": "s2前崩れ同期"
      },
      {
        "id": "T4",
        "role": "第3翼(15頭+G1本体翼・内ポケット)",
        "legs": [[11], [14], [9, 1], [5, 6], [14, 5, 2, 1]],
        "points": 16,
        "hitRate": 0.65,
        "scenarioSync": "15頭+重賞本体翼確保"
      }
    ]
  },
  "legs": [
    {
      "leg": 1,
      "venue": "中山10R",
      "name": "レース名",
      "surfaceDist": "ダ1200m",
      "postTime": "14:50",
      "nLead": 4,
      "legType": "Type S | Type A | Type B | Type B+",
      "typeBPlus": false,
      "wR": 0.52,
      "paceNote": "展開・バイアス短評(40字以内)",
      "counterfactualRisk": "最大破綻経路・直前入替トリガー(40字以内)",
      "horses": [
        {
          "num": 11,
          "name": "馬名",
          "f": 28.4,
          "fFund": 30.2,
          "q": 25.0,
          "odds": 3.5,
          "style": "先差",
          "shell": "C",
          "logDeficit": 0.00,
          "tags": ["F:コースリピーター", "H:O<=4.0x保護w>=0.58"],
          "note": "30字以内のF/H核心根拠"
        }
      ],
      "hedgeCandidates": [
        { "num": 12, "name": "馬名", "odds": 12.0, "hedge50k": 4200, "hedge100k": 8400 }
      ]
    }
  ]
}
```

## Gotchas

- **NEVER output `f`, `fFund`, or `q` as `0.0–1.0` decimals** (e.g., `0.232`); ALWAYS output **`0.0–100.0` percentages** (e.g., `23.2`) so $\sum f = 100.0$ per leg, enforcing simultaneous caps (`f <= 42.0%`, `O >= 8.0x` `<= min(18.0%, q + 10.0%)`, `O >= 50.0x` `<= 5.5%` excluded from Core `C`).
- **NEVER drop a clean `O <= 4.0x` contender from Top 3–4 (Core or Wing)** without verifiable severe `F`-level physical disqualification (`+12kg+` in $\ge 1800\text{m}$ / `+14kg+`); maintain $w_{r,i} \ge 0.58$.
- **NEVER omit a runner with `>= 30%` late odds drop × course-repeater or Type I `-4 to -8kg` trim**: Lower $w_r = 0.55$ and force-promote into Top 2–3 Core/Wing.
- **NEVER leave a $\ge 15$-runner G1/Graded Stakes (`Core F_r <= 60%`) or `< 50%` Core `Type B/B+` handicap at ZERO Wings in Plan C** (strictly separate from any Leg 5 Win Hedge).
- **NEVER give a full light-handicap bonus to `< 430kg` horses in dry tough dirt ($\text{Moisture} \le 5.0\%$) 1800m+ (3-Win+)** (`<= +0.06` cap), never apply the 6yo+ 3000m+ cap to G1/G2-proven first-timers, never extrapolate Maiden/1-Win dirt front bias onto 2-Win+ 15–16 runner dirt $\le 1400\text{m}$ $N_{\text{lead}} \ge 4$ legs, and never lock an inner/mid-frame front-runner as `Type S` there.
- **NEVER drop a clean Top-2 market favorite ($O_{r,i} \le 4.5$ / $q \ge 15\%$) or backed visiting foreign G1 winner ($O \le 10.0$)** from all shells without verifiable `F`-level disqualification.
- Always sort `horses` strictly by `f` descending, exclude scratched runners, enforce `T1 <= 45%` and $\ge 3$-leg disjoint wings, and output valid parseable JSON without conversational text.
