# LCRO: Logical Consistency Reinforcement Optimization

An experimental reinforcement learning framework that improves logical consistency in language model reasoning using custom reward engineering and PPO optimization.

---

## Features

- PPO-based policy optimization
- Logical reward shaping
- Contradiction penalty
- Entailment bonus
- GPT-2 fine-tuning
- Interactive training visualizations
- Performance dashboard

---

## Architecture

<p align="center">
<img src="diagrams/methodology_diagram.png" width="850">
</p>

---

## Results

| Metric | Before | After |
|----------|---------|--------|
| Consistency | 77.5% | 90% |
| Contradiction-free outputs | 83% | 91% |
| Reward stability | Improved by 20% |

---

## Installation

pip install -r requirements.txt

---

## Training

python src/train_lcro.py

---

## Visualization

python visualization/visualize_lcro.py
