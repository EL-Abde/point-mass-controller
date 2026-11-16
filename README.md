# Point-Mass Controller

A pedagogical project on **optimal control and reinforcement learning (RL)**
applied to a simple dynamical system: a unit point mass moving on a line.

**Goal:** drive the mass to a target position `x_target = 1` using a bounded
force `F ∈ [-1, 1]`, minimizing a quadratic cost (tracking error + control effort).

## The System

- **State:** position error and velocity `s = (x - x_target, v)`
- **Action:** bounded force `F ∈ [-1, 1]`
- **Dynamics** (explicit Euler):
  ```
  x_{k+1} = x_k + Δt · v_k
  v_{k+1} = v_k + Δt · (F_k - c · v_k)
  ```
- **Reward:** `r_k = -[(x_k - x_target)² + λ F_k²]`

## Notebook Content

A single notebook, `Point_Mass_Controller.ipynb`, walks through:

| Section | Topic |
|---|---|
| 1 | Environment initialization |
| 2 | Reset method |
| 3 | Step method (dynamics + reward) |
| 4 | Manual environment test |
| 5 | Episode rollout |
| 6 | Open-loop controllers (zero, +0.5, −0.5) |
| 7 | Controller comparison (plots) |
| 8 | *(Optional)* LQR baseline |
| 9 | *(Optional)* PPO training with Stable-Baselines3 |

## Installation

```bash
git clone https://github.com/<YOUR_USERNAME>/point-mass-controller.git
cd point-mass-controller
pip install -r requirements.txt
```

## 📦 Dependencies

Python ≥ 3.10, NumPy, Matplotlib, SciPy, Stable-Baselines3, Jupyter.

## 📄 License

MIT — see [LICENSE](LICENSE).

## 🙏 References

- [Stable-Baselines3](https://stable-baselines3.readthedocs.io/)
- [Gymnasium](https://gymnasium.farama.org/)
- [Sutton & Barto — Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book.html)
