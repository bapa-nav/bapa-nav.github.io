# BAPA: Belief-Guided Active Policy Adaptation for Offline-to-Online Robot Crowd Navigation

This repository hosts the anonymous project page for **BAPA: Belief-Guided Active Policy Adaptation for Offline-to-Online Robot Crowd Navigation**.

<p align="center">
  <img src="static/images/framework.png" alt="Overall framework of BAPA" width="100%">
</p>

## Overview

Offline-to-online reinforcement learning (O2O RL) in dynamic human crowds faces non-stationary interaction shifts as the robot updates its policy online and pedestrians react in closed loop. **BAPA** addresses this trade-off between offline conservatism and online adaptation through two coupled components:

- **Belief-Guided Value Adaptation (BVA):** Contrasts frozen offline and online-adapted CausalNav world models to infer transition-level Bayesian beliefs over offline, online, and high-uncertainty dynamics regimes, coupled with policy-support compatibility to regulate state- and action-value learning.
- **Active Exploration and Policy Refinement (AEPR):** Combines clearance-aware active action selection during online interaction with belief-gated policy refinement to safely collect informative close-range interactions and improve continuous actions beyond offline support.

Both mixed ORCA–SFM crowd navigation benchmarks and zero-shot physical TurtleBot 4 trials demonstrate improved safety, navigation efficiency, and sim-to-real transferability over representative O2O RL baselines.

## Contents

- `index.html` — Project webpage source.
- `static/css/index.css` — Stylesheet for responsive desktop and mobile viewing.
- `static/images/framework.png` — Overall architecture diagram of BAPA.
- `static/videos/real_world.mp4` — Zero-shot TurtleBot 4 real-world crowd navigation trial.
- `static/videos/sim_navigation.mp4` — Crowd navigation simulation rollout with candidate action-selection trajectories.

## Code Availability

The full implementation, training configurations, and evaluation scripts will be publicly released upon acceptance.
