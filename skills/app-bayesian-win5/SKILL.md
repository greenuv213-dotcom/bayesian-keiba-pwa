---
name: app-bayesian-win5
description: App-dedicated copy of bayesian-win5 (v11.4 Neon High-EV ROI Edition) for the JRA Racing AI PWA and 1-hour-before pipeline. Executes strict 0.0-100.0 percentage output (no 0.232 decimals), 2-Stage Benter Bayesian Fusion (Odds-Blind 10-module fFund pooled with FLB de-vigged q via adaptive w_r; 0.50-0.60 for visiting foreign G1 legs, smart-money -25%+ drop w_i discount, O>=8x cap min(18%, q+10pt) & O>=50x <=5.5% cap excluding <5.5% extreme longshots from Core), Plan C Probability-Shell Orthogonal Decomposition (3-4 disjoint IPAT tickets with T1 Core <=45% hard cap, >=3-leg wing coverage, and priority wing allocation for positive-EV 5.0-15.0x mid-price Rank #4-#6 overlays while avoiding non-overlay underlay waste), surface-split 3-race-consistent 1R-8R intraday Bayesian bias guard, dry-dirt mandatory Top-4 closer slot & wet-sprint/Top-2-fav dirt inner-gate soft cap, visiting elite foreign G1 vs returning Japanese horse split, confrontation graph, positional micro-simulation, rule-stacking clamp, counterfactual self-audit, difficulty grading, and outputs backward-compatible compact JSON (f/fFund/q/shell/logDeficit/scenarios/planC/legs/hedgeCandidates) synced with v12.2-neon.
---

# App Bayesian WIN5 (v11.4 — Neon v12.2 High-EV ROI App JSON Edition)

Autonomous multi-race hierarchical Bayesian probability modeling and combinatorial optimization system specialized for **JRA WIN5** (Saturday/Sunday/Holiday all official WIN5 dates) in the **JRA Racing AI App (PWA)** and automated 1-hour-before WIN5 execution pipeline (`gemini-4-neon HIGH`). Synchronized with `auto_predict.py` (**v12.2-neon**), maximizing **expected return per yen** by combining:
- **Strict `0.0–100.0` Percentage Output** (zero `0.232` decimal bugs).
- **2-Stage Benter Bayesian Fusion with EV Overlay Focus**: Evaluates per-horse overlay (`EV = (f / 100) * O`), applies smart-money (`-25%+` odds drop) `w_i` discount, protects Top-2 market favorites (`O <= 4.5` lacking severe Type II disqualify) from reckless total omission, and enforces **`O >= 8.0x` cap (`min(18.0%, q + 10.0%)`) & `O >= 50.0x` cap (`<= 5.5%`, strictly excluded from Core `C`)**.
- **Plan C Orthogonal Decomposition (`T1 <= 45%` Hard Cap + High-EV Mid-Price Wings)**: Allocates 55–70% of points to disjoint Wings (`T2`–`T4`) targeting **positive-EV `5.0x–15.0x` Rank `#4–#6` overlays** across $\ge 3$ legs while eliminating low-EV scatter on dead `< 5.5%` longshots.
- **Surface-Split 3-Race Intraday Bias Synchronization** (`芝` and `ダ` strictly separated).

## When to Use

- Executing automated or manual **WIN5 predictions** across any official JRA WIN5 date (Sunday, Saturday, or Holiday 3-day cards).
- Generating structured WIN5 JSON (`legs`, `f`, `fFund`, `q`, `shell`, `logDeficit`, `scenarios`, `planC`, `hedgeCandidates`) strictly in **`0.0–100.0` percentage units** so the PWA can dynamically recalculate Plan A/C formations across any budget (`5,000–50,000 JPY`).
- Running a **Pre-Race Intraday Bayesian Diff Update (`直前更新`)** or **Post-Race WIN5 Audit & Skill Patch Generation (`事後検証・スキル改訂パッチ生成`)**.

## Core High-EV Engines (v11.4)

1. **2-Stage Benter Bayesian Fusion & Strict Calibration Guardrails**:
   - **Stage 1 (`fFund`)**: Compute pure odds-blind fundamental win probabilities $f^{\text{fund}}_{r,i,s}$ independently of odds using all 10 Modules, Transitive Confrontation Graph, Positional Micro-Simulation, and Soft-Clamp Regularization.
   - **Stage 2 (`f`)**: Pool $f^{\text{fund}}_{r,i,s}$ with FLB Power de-vigged live market probabilities $q_{r,i} = (1/O_{r,i})^{1.08} / \sum_k (1/O_{r,k})^{1.08}$ in log-odds space: $$p^{\text{post}}_{r,i,s} \propto \left(f^{\text{fund}}_{r,i,s}\right)^{1 - w_r} \cdot \left(q_{r,i}\right)^{w_r}, \quad p_{r,i} = \sum_{s=1}^S \pi_s p^{\text{post}}_{r,i,s}$$
   - **Adaptive Market Weight $w_r$**: Default **`0.45–0.55`** (`0.55–0.60` for visiting foreign G1 legs, juvenile stakes $n_i \le 2$, or layoff-heavy fields; `0.35–0.45` on clear `F`-level trap legs; `-0.08` discount on `-25%+` smart-money drop steam).
   - **Favorite Protection & Longshot Caps**: Never drop a clean $O_{r,i} \le 4.5\text{x}$ favorite (or $O_{r,i} \le 10.0$ visiting G1 winner) from all active shells without verifiable `F`-level disqualification (`+12kg+` in $\ge 1800\text{m}$ / `+14kg+`). Cap `O >= 8.0x` at `min(18.0%, q + 10.0%)` and `O >= 50.0x` at `<= 5.5%` (excluded from Core `C`).
   - **Strict `0.0–100.0` Percentage Format**: Output `f`, `fFund`, `q` strictly as **`0.0–100.0`** percentages (e.g., `23.5`, NEVER `0.235`); enforce $\sum f_{r,i} = 100.0$ per leg.
2. **Plan C: Probability-Shell Orthogonal Decomposition (`T1 <= 45%` + High-EV `5–15x` Mid-Price Wings)**:
   - Decompose into **3 to 4 strictly disjoint IPAT-ready tickets ($T_a \cap T_b = \emptyset$)**:
     - `T1` (`最密核 Core` — **HARD CAP $\le 45\%$ of budget; $\le 48$ pts at 10,000 JPY**): High-density Core $C_1 \times C_2 \times C_3 \times C_4 \times C_5$.
     - `T2`–`T4` (`直交高EV翼 Orthogonal EV Wings`, **55–70% of budget across $\ge 3$ distinct legs**): Expand $\ge 3$ distinct legs into disjoint Wing sets $W_a$ ($W_a \cap C_a = \emptyset$) prioritizing **positive-EV (`EV >= 0.95`) `5.0x–15.0x` Rank `#4–#6` contenders** holding inside pockets (Frames 1–3) or Top-3 closing 3F (`上がり3F上位`), while eliminating dead `< 5.5%` scatter tickets.
   - Exact disjoint coupled hit rate: $P_{\text{Plan C}} = \sum_{m=1}^M \sum_{s=1}^S \pi_s \prod_{r=1}^5 F_{r,s}(T_m)$, benchmarked against `Plan A`.
3. **Surface-Split Venue-Coupled Bias Synchronization (3-Race Minimum Consistency Guard)**:
   - Link same-venue, same-surface (`芝` and `ダ` strictly separated) legs across **3 MECE scenarios** ($\sum \pi_s = 1.00$). Cap any scenario weight shift at $|\Delta \pi_s| \le 0.05$ until $\ge 3$ same-venue, same-surface races confirm a consistent bias.
4. **Difficulty-Adaptive Budget Guidance**:
   - Grade each card into `高確度攻め週`, `標準週`, `超難解カオス週`, or `キャリーオーバー拡張週` (advise defensive `3,000–5,000 JPY` sizing on low-EV / high-chaos weeks).

## Steps

### Step 1: Odds-Blind Evidence Classification (F / E / H), Confrontation Graph & Regularization

- Estimate Stage 1 log-ability ($\theta^{(1)}_{r,i,s} \in \mathbb{R}$, baseline $0.00$) independently of odds using `F / E / H` taxonomy, Transitive Confrontation Graph, and Soft-Clamp Regularization ($|\sum \Delta \theta^{(1)}_{r,i}| \le 0.45$). Exclude scratched/withdrawn (`取消・除外`) runners completely.

### Step 2: Ten True-Winner Identification Modules (v11.4)

Evaluate every active runner internally across all 5 legs:

1. **Pace-Dynamic 4C Zone, Turf-Start Dry-Dirt Mandatory Top-4 Closer Slot & High-CV Sprint Persistence**: $N_{\text{lead}} \le 3$ boosts stalkers within $\le 0.6\text{s}$ at 4C; $N_{\text{lead}} \ge 4$ triggers $\pi_{\text{collapse}} \ge 0.35$ and reserves $\ge 1$ Top-4 slot for `#1` proven pure closer on dry turf-start dirt; High-CV ($\ge 9.6$) turf 1200m boosts Frames 6–8 early speed (`+0.12 to +0.18`).
2. **Trouble Audit, Turf-Start Outer-Stalker Promotion & Dirt Inner-Gate Soft Cap**: Audit 4th–12th favorites for `F`-level trouble; cap inside-kickback penalty at `-0.08 to -0.12` for Top-2 market favorites ($O \le 4.5$) or 3yo/4yo streak risers and waive on wet $\le 1200\text{m}$; promote `#1` Frame 7–8 stalker into Top 3.
3. **Class-Boundary & 3yo/4yo Final-2F Breakers**: Penalize slow unpressured older promotions (`-0.12`); boost 3yo/4yo class-standard & final-2F breakers (`+0.16 to +0.22`); halve fast-track bonuses on Low-CV/Subarctic turf.
4. **1st-Place Conversion, Silver-Collector Ceiling & 58kg+ Layoff / Prep Favorite Fade**: Bar Silver-Collectors and 58kg+ long-layoff favorites from `Type S` solo locks (`-0.15 to -0.22`).
5. **Jensen Variance Correction & Visiting Foreign G1 vs. Returning Japanese Split**: Cap returning Japanese horses off heavy overseas defeat (`-0.12 to -0.20`, no `Type S`); evaluate active visiting elite foreign G1 winners separately with $w_r = 0.55\text{–}0.60$.
6. **Handicap Physics & Fillies Inside-Pocket Dynamics**: Tight-oval $50\text{–}53\text{kg}$ speed (`+0.16 to +0.22`); Fillies Frames 1–4 with 1F $\le 11.3\text{s}$ (`+0.15`) vs. wide Frames 7–8 closers (`-0.12`).
7. **Course Repeater & Off-Condition Close-Defeat Reset**: Reset $\le 0.2\text{s}$ current-class contenders off track/draw mismatch (`+0.14 to +0.20`).
8. **Jockey Tactical Match & Gate Reliability**: $\ge 30\%$ slow-start rate in last 5 starts -> barred from `Type S`.
9. **Workout Lap Physics & G1 S-Workout / Classic $\le 0.2\text{s}$ Outer-Draw Exemption**: Cap outer penalty at $\ge -0.05$ and grant `+0.14 to +0.20` for proven G1 winners with S-grade workouts or autumn 3yos within $\le 0.2\text{s}$ of a Classic G1.
10. **Surface-Split Intraday CV, Moisture/Wind Shift & `Type B+` Detection**: Penalize front-runners under afternoon rain or headwind $\ge 5\text{m/s}$; enforce 3-Race Minimum Consistency Guard.

### Step 3: Exact Disjoint Plan C & EV Self-Audit

Verify before emitting JSON:
- `T1.points <= 48` (at 10,000 JPY; $\le 45\%$) AND `T2`–`T4` expand $\ge 3$ distinct legs prioritizing positive-EV `5.0x–15.0x` Rank `#4–#6` contenders.
- Strict pairwise disjointness ($T_a \cap T_b = \emptyset$), Top-2 favorite protection, `O>=8x`/`O>=50x` caps, and **strict `0.0–100.0` percentage scaling** ($\sum f = 100.0$ per leg).

### Step 4: App-Optimized Output Format (Backward-Compatible Strict JSON Schema)

Output **ONLY a single valid JSON object** matching the schema below in pipeline mode. Keep `note` under 35 characters. **CRITICAL: `f`, `fFund`, and `q` MUST be percentages `0.0–100.0` (e.g., `28.4`, NEVER `0.284`).**

```json
{
  "date": "YYYY-MM-DD",
  "skill": "app-bayesian-win5",
  "version": "11.4",
  "difficultyGrade": "高確度攻め週 | 標準週 | 超難解カオス週 | キャリーオーバー拡張週",
  "budgetGuidance": "通常10,000円（低EV/カオス週は3,000〜5,000円防衛）",
  "recommendedPlan": "Plan C | Plan A | Plan B-1 | Plan B-2",
  "intradayBiasGuard": "3戦未満(±5pt制限中) | 3戦以上確認済(芝ダ分離)",
  "summary": "5レース全体の期待値(EV)妙味・会場連動バイアス・中穴翼配置要約(80字以内)",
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
        "role": "第1翼(Leg1高EV中穴5-15倍)",
        "legs": [[2, 12, 14], [5, 6], [9, 1], [5, 6], [14, 5]],
        "points": 24,
        "hitRate": 1.38,
        "scenarioSync": "s1/s2中穴上り"
      },
      {
        "id": "T3",
        "role": "第2翼(Leg3純差し+内枠)",
        "legs": [[11], [5, 6], [8, 12, 4], [5, 6], [14, 5]],
        "points": 24,
        "hitRate": 1.05,
        "scenarioSync": "s2前崩れ同期"
      },
      {
        "id": "T4",
        "role": "第3翼(Leg2#3・Leg5内ポケット中穴)",
        "legs": [[11], [14], [9, 1], [5, 6], [14, 5, 2, 1]],
        "points": 16,
        "hitRate": 0.65,
        "scenarioSync": "高EV翼同期"
      }
    ]
  },
  "legs": [
    {
      "leg": 1,
      "venue": "中山10R",
      "name": "レース名",
      "surfaceDist": "芝1600m",
      "postTime": "14:50",
      "nLead": 3,
      "legType": "Type S | Type A | Type B | Type B+",
      "typeBPlus": false,
      "wR": 0.50,
      "paceNote": "展開・EV妙味オッズ短評(40字以内)",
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
          "tags": ["F:重賞3着", "H:EV0.99軸"],
          "note": "30字以内のEV・F/H根拠"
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

- **NEVER output `f`, `fFund`, or `q` as `0.0–1.0` decimals** (e.g., `0.232`); ALWAYS output **`0.0–100.0` percentages** (e.g., `23.2`) so $\sum f = 100.0$ per leg.
- **NEVER drop a clean Top-2 market favorite ($O_{r,i} \le 4.5$) or well-backed visiting G1 winner ($O_{r,i} \le 10.0$) from all shells** without verifiable `F`-level weight disqualification (`+12kg+` in $\ge 1800\text{m}$ / `+14kg+`).
- **NEVER let `O >= 8.0x` exceed `min(18.0%, q + 10.0%)`**, and **NEVER let `O >= 50.0x` exceed `5.5%` or enter Core `C`**.
- Always sort `horses` strictly by `f` descending, exclude scratched runners, enforce `T1 <= 45%` and $\ge 3$-leg disjoint high-EV wings, enforce surface-split 3-Race Minimum Consistency Guard, and output valid parseable JSON without conversational text.
