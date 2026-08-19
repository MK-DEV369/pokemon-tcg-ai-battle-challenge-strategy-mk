# Pokémon TCG AI Battle Challenge — Agentic Optimization Framework

[![Kaggle Competition](https://img.shields.io/badge/Kaggle-Competition-blue?style=flat-square&logo=kaggle)](https://www.kaggle.com/competitions/pokemon-tcg-ai-battle-challenge-strategy)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-green?style=flat-square&logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

An Operations Research & Game-Theoretic Framework for the **Pokémon Trading Card Game (TCG)**, submitted to the Kaggle **Pokémon TCG AI Battle Challenge (Strategy & Simulation Categories)**.

Rather than relying on end-to-end Reinforcement Learning (RL) or heuristic rule bases, this project formulates competitive Pokémon TCG as a sequence of deterministic mathematical optimization problems:
1. **Spectral Graph Laplacian & PageRank** for card synergy discovery.
2. **Mixed-Integer Linear Programming (MILP)** for legal, optimal 60-card deck synthesis.
3. **Hypergeometric Probability** to eliminate game-start mulligan liabilities ($N \ge 8$ Basic Pokémon).
4. **Vectorized Monte Carlo Stochastic Battle Simulation** ($10,000+$ matches) for empirical payoff matrix generation.
5. **Minimax Nash Equilibrium Solver** (`scipy.optimize.linprog`) to extract the unexploitable metagame strategy.

---

## 🏆 Key Results

- **Strictly Dominant Strategy:** Minimax Nash Equilibrium solver proved **Turbo Lightning** is a 100% pure-strategy Nash Equilibrium ($p^* = [1.0, 0.0, 0.0, 0.0]$).
- **Matchup Dominance:** Turbo Lightning achieved **93.3% win rate** vs Darkness Setup, **99.8%** vs Water Acceleration, and **92.2%** vs Lost Zone Toolbox.
- **Hypergeometric Guarantee:** Including $N = 8$ Basic Pokémon guarantees a **91.2% probability** of drawing $\ge 1$ Basic in the opening 7-card hand, eliminating mulligan penalties.

---

## 📂 Repository Structure

```text
├── main.py                                      # Production StrategicPTCGAgent script for Kaggle Simulation Category
├── deck.csv                                     # 60-card legal deck list (verified Card IDs)
├── submission.tar.gz                            # Packaged submission archive (main.py + deck.csv)
├── strategy_report.md                           # Kaggle Strategy Category writeup report (1,439 words)
├── Strategy_Report_PTCG_AI_Battle_Challenge.docx# Word Document report export with 18 embedded figures
├── ptcg-ai-strategy-agentic-optimization-framework.ipynb # Full research & optimization Jupyter Notebook
├── EN_Card_Data.csv                             # Competition English card database (1,267 unique cards)
├── JP_Card_Data.csv                             # Competition Japanese card database
├── report_assets/                               # 21 high-resolution visualization figures (PNG)
│   ├── notebook_fig_1.png                       # HP & Pareto Efficiency Frontier
│   ├── notebook_fig_3.png                       # Spectral Graph Embedding (Laplacian)
│   ├── notebook_fig_4.png                       # PageRank Keystone Centrality
│   ├── notebook_fig_5.png                       # Hypergeometric Opening Hand Curve
│   ├── notebook_fig_6.png                       # Archetype Structural Role Partitions
│   ├── notebook_fig_7.png                       # Win-Rate Matrix & Nash Strategy Distribution
│   ├── type_weakness_heatmap.png                # Type -> Weakness Matchup Heatmap
│   └── ex_vs_regular.png                        # Regular vs Pokémon ex HP/Damage Comparison
├── .gitignore                                   # Excludes large raw PDFs and bytecode
└── README.md                                    # Project documentation
```

---

## ⚡ Nash-Optimal Decklist: Turbo Lightning (60 Cards)

All 60 cards have been verified against the official Kaggle dataset Card IDs:

| Category | Card Name | Count | Card ID | Strategic Function |
|---|---|---|---|---|
| **Primary Attacker** | Miraidon ex | 3 | 957 | 220 HP, Lightning type, bench-acceleration ability |
| **Burst Attacker** | Pikachu ex (Tera Stellar) | 2 | 210 | 200 HP, Topaz Bolt 300 damage burst ceiling |
| **Pivot Attacker** | Team Rocket's Zapdos | 2 | 425 | 120 HP Lightning, cheap pivot attacker |
| **Utility Pivot** | Zeraora | 2 | 956 | 120 HP Lightning, free-retreat pivot |
| **Basic Base** | Pikachu | 2 | 948 | Evolves to Raichu for mid-game flexibility |
| **Stage 1** | Raichu | 1 | 949 | Stage 1 Lightning backup attacker |
| **Supporter** | Boss's Orders | 4 | 1182 | Gust effect — target weakened bench for prize grabs |
| **Supporter** | Lillie's Determination | 4 | 1227 | Draw until 6 cards in hand |
| **Supporter** | Cyrano | 3 | 1205 | Draw 3 cards — flexible hand refill |
| **Supporter** | Larry's Skill | 2 | 1206 | Search Pokémon on demand |
| **Search Item** | Ultra Ball | 4 | 1121 | Discard 2, search any Pokémon (PageRank #1) |
| **Search Item** | Mega Signal | 4 | 1145 | Search 2 Pokémon ex directly to bench |
| **Search Item** | Dusk Ball | 2 | 1102 | Conditional search when deck count > hand count |
| **Mobility Item** | Switch | 4 | 1123 | Free pivot out of Active spot |
| **Utility Item** | Boxed Order | 2 | 1084 | Retrieve key card from discard pile |
| **ACE SPEC Tool** | Maximum Belt | 1 | 1158 | +50 damage vs Pokémon ex (OHKO threshold) |
| **Stadium** | Levincia | 2 | 1254 | Recycle up to 2 Basic {L} Energy from discard each turn |
| **Stadium** | Academy at Night | 1 | 1248 | Top-deck manipulation for draw consistency |
| **Energy** | Basic {L} Energy | 13 | 4 | Primary attack fuel |
| **Special Energy**| Ignition Energy | 2 | 17 | Provides 3× Colorless energy for off-type coverage |

---

## 📊 Methodology Summary

```mermaid
graph TD
    A["Card Data Parsing (1,267 Cards)"] --> B["Feature Vectorization (EDR & EHP)"]
    B --> C["Spectral Graph Laplacian & PageRank"]
    C --> D["MILP Deck Synthesis (N ≥ 8 Basics Constraint)"]
    D --> E["Monte Carlo Combat Simulation (10,000+ Matches)"]
    E --> F["4x4 Empirical Payoff Matrix"]
    F --> G["Minimax Nash Equilibrium LP Solver"]
    G --> H["100% Turbo Lightning Dominant Strategy"]
```

---

## 🚀 How to Run

### 1. Requirements
Ensure Python 3.10+ and required dependencies are installed:
```bash
pip install numpy pandas matplotlib seaborn scipy python-docx
```

### 2. Run Optimization & Visualizations
Execute the analysis scripts:
```bash
python ptcg-ai-strategy-agentic-optimization-framework.ipynb
```

### 3. Generate Submission Package
To rebuild `submission.tar.gz` for Kaggle Simulation Category:
```python
import tarfile

with tarfile.open("submission.tar.gz", "w:gz") as tar:
    tar.add("main.py", arcname="main.py")
    tar.add("deck.csv", arcname="deck.csv")
```

---

## 📝 Submission Checklist for Kaggle

1. **Simulation Category Track:** Upload [`submission.tar.gz`](submission.tar.gz) on the [Pokémon TCG AI Battle Simulation Page](https://www.kaggle.com/competitions/pokemon-tcg-ai-battle).
2. **Strategy Category Track:** Create a writeup on the [Strategy Category Projects Page](https://www.kaggle.com/competitions/pokemon-tcg-ai-battle-challenge-strategy/projects), copy [`strategy_report.md`](strategy_report.md), and attach images from [`report_assets/`](report_assets/).

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for details.
