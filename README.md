# CrashRL — Reinforcement Learning Crash Game

> **Final Year Computer Science Project**  
> *Q-Learning applied to stochastic game environments*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00e5a0?style=flat-square&logo=github)](https://YOUR-USERNAME.github.io/crashrl)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Pure JS](https://img.shields.io/badge/Vanilla-JS-yellow?style=flat-square)]()
[![No Build](https://img.shields.io/badge/No%20Build%20Needed-lightgrey?style=flat-square)]()

---

## Live Demo

**[https://YOUR-USERNAME.github.io/crashrl](https://YOUR-USERNAME.github.io/crashrl)**

---

## What is this?

CrashRL is a browser-based **Crash gambling game** with a built-in **Q-Learning agent** that learns optimal cash-out timing through self-play. It is a final year dissertation project demonstrating reinforcement learning in a real-time stochastic environment.

### The Game

- A multiplier starts at **1.00×** and rises exponentially each tick
- At a random point it **crashes** — players who haven't cashed out lose their bet
- Players must decide *when* to cash out, balancing higher reward vs higher crash risk
- Crash point follows: `P(crash > x) ≈ 0.96 / x` (4% house edge)

### The RL Agent

| Component | Definition |
|-----------|-----------|
| **State** | Discretised multiplier bucket: `[1.0–1.5, 1.5–2.0, 2.0–3.0, 3.0–5.0, 5.0+]` |
| **Action** | `HOLD (0)` or `CASH-OUT (1)` |
| **Reward** | `+bet × (mult − 1)` on cash-out; `−bet` on crash |
| **Algorithm** | Tabular Q-Learning, ε-greedy exploration |

**Bellman update:**
```
Q(s,a) ← Q(s,a) + α · [r + γ · max Q(s′,a′) − Q(s,a)]
```

---

## Features

- Real-time animated crash curve (HTML5 Canvas)
- Manual play — bet, watch, cash out
- Auto cash-out at set multiplier
- Simulated live bot players each round
- Round history with colour-coded multipliers
- Configurable Q-Learning agent (α, γ, ε, bet size)
- Live Q-table showing learned policy
- Epsilon decay visualisation
- Cumulative reward chart (pure canvas, no libraries)
- Zero dependencies — single HTML file

---

## Run Locally

```bash
# Clone
git clone https://github.com/YOUR-USERNAME/crashrl.git
cd crashrl

# Open directly in browser
open index.html

# Or serve locally
npx serve .
python3 -m http.server 8080
```

---

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: `Deploy from a branch` → `main` → `/ (root)`
4. Click **Save**
5. Wait ~60 seconds → live at `https://YOUR-USERNAME.github.io/crashrl`

---

## Project Structure

```
crashrl/
├── index.html    ← entire app (game + agent + UI), zero dependencies
└── README.md
```

---

## Academic Context

Submitted as part of a Final Year dissertation:

**"Reinforcement Learning in Stochastic Game Environments: A Case Study using Crash"**

Key concepts demonstrated:
- Tabular Q-Learning in a continuous-state, discrete-action MDP
- State space discretisation for tractable learning
- ε-greedy exploration with exponential decay
- Bellman optimality and temporal-difference updates
- House-edge analysis of optimal strategy convergence

---

## License

MIT © 2025 — Educational purposes only. No real money involved.
