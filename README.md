# Reinforcement learning against classical control

Can a neural network learn, by trial and error, to control a system as well as an engineer's equations?
This notebook compares **REINFORCE**, coded from scratch in TensorFlow, with **PD** and **LQR** controllers
on a simple system: a unit mass moving on a line.

**Goal:** bring the mass to `x_target = 1` with a bounded force `F ∈ [-1, 1]`, with a low cost (distance to the target + effort).

Try the PD and LQR controllers live: https://el-abde.github.io/#reinforcement-learning

## Results

Cost over 50 starting points never seen in training (lower is better):

| Controller | Knows the equations? | Mean cost | Standard deviation |
|---|---|---|---|
| LQR | yes | 22.54 | 32.46 |
| PD | tuned by hand | 23.90 | 32.69 |
| REINFORCE | no | 24.57 | 33.07 |

LQR wins, as expected on a linear system. The learned controller comes within 9% of it without being given the equations.

![Position, velocity and force for the three controllers](figures/comparison.png)

![Learning curve over 400 episodes](figures/training.png)

## The system

- **State:** position error and velocity, `s = (x - x_target, v)`
- **Action:** bounded force `F ∈ [-1, 1]`
- **Dynamics** (explicit Euler, `Δt = 0.1`, damping `c = 0.2`):
  ```
  x_{k+1} = x_k + Δt · v_k
  v_{k+1} = v_k + Δt · (F_k - c · v_k)
  ```
- **Reward:** `r_k = -[(x_k - x_target)² + λ F_k²]`, with `λ = 0.01`

## Content of the notebook

| Section | Topic |
|---|---|
| 1 to 5 | The environment: initialisation, reset, step, test, full episode |
| 6 and 7 | Open-loop controllers (constant force) and their comparison |
| 8 | PD controller |
| 9 and 10 | LQR controller (Riccati equation), compared with PD |
| 11 | REINFORCE: policy network, training over 400 episodes, evaluation on 50 unseen starting points |

## Run it

```bash
git clone https://github.com/EL-Abde/point-mass-controller.git
cd point-mass-controller
pip install -r requirements.txt
jupyter notebook Point_Mass_Controller.ipynb
```

Python 3.10 or later. The results above were made with TensorFlow 2.21.

## Limits

One training run only. The cost varies a lot from one starting point to another, so the gaps between controllers are small compared with that spread.

## License

MIT

## Reference

Sutton & Barto, [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book.html)
