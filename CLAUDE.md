# Baseball Analytics Portfolio — CLAUDE.md

## 目前專案
**Pitcher Analysis: 鄧愷威 (Kai-Wei Teng)**

## 投手基本資料
- 姓名：Kai-Wei Teng（鄧愷威）
- 球隊：San Francisco Giants
- MLBAM ID：678906
- FanGraphs ID：24282
- MLB 初登板：2024 年

## 核心研究問題
> "How did Kai-Wei Teng's deliberate shift from a sinker-heavy to a sweeper-primary approach change his effectiveness at the MLB level?"

## Project Title
**"From Sinker to Sweeper: Kai-Wei Teng's Pitch Design Evolution (2024–2026)"**

## 球種分布概況（Statcast 原始資料）
| Season | Pitches | SI%  | ST%  | FF%  | CU%  | SL%  | CH%  | 備註 |
|--------|---------|------|------|------|------|------|------|------|
| 2024   | 204     | 44%  | 17%  | 6%   | 19%  | 11%  | 3%   | MLB debut，sinker 為主 |
| 2025   | 594     | 12%  | 39%  | 25%  | 14%  | 0%   | 10%  | 後半季才上大聯盟，SL 消失 |
| 2026   | 361     | 19%  | 37%  | 29%  | 8%   | 0%   | 7%   | 截至 4/21 |

## 分析敘事
鄧愷威 2024 年以 sinker 為主力球種（44%）首度登上大聯盟。
2025 年前半季在小聯盟重建投球組合，8 月回歸後 sweeper 成為主力（39%），sinker 大幅減少。
2026 年延續 sweeper 優先策略，但 sinker 略有回升，curveball 幾乎消失。
這是一個現代投球設計（pitch design）的標準轉型案例。

## 專案結構
```
BASEBALL/
├── CLAUDE.md                         ← 本檔案
├── kai_wei_teng/
│   ├── data/raw/                     ← Statcast CSV 原始資料
│   ├── notebooks/
│   │   ├── 01_data_acquisition.ipynb
│   │   ├── 02_pitch_mix_evolution.ipynb
│   │   ├── 03_movement_analysis.ipynb
│   │   └── 04_effectiveness.ipynb
│   └── figures/                      ← 輸出圖表
└── test.py
```

## 資料來源
- **主要**：Baseball Savant / Statcast，透過 `pybaseball` 取得
- `statcast_pitcher('YYYY-MM-DD', 'YYYY-MM-DD', player_id=678906)`
- **補充**：FanGraphs（聚合統計，player_id=24282）

## MVP 目標（第一版）
1. [ ] 資料取得並儲存為 CSV（`01_data_acquisition.ipynb`）
2. [ ] Pitch mix 演變圖（每季球種使用率 stacked bar chart）
3. [ ] Pitch movement plot（2024 vs 2025 vs 2026 對比）
4. [ ] 核心效能指標比較（velocity, spin rate, whiff%）
5. [ ] README.md（專案說明、核心發現）

## 技術偏好
- Python 3.x
- pandas, matplotlib, seaborn, plotly
- pybaseball（Statcast 資料取得）
- Jupyter Notebooks（分析）
- 儘量保持程式碼簡潔，不加不必要的 comment
