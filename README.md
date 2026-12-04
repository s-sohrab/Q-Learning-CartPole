
# 🎯 Q-Learning CartPole: A Tabular Reinforcement Learning Agent

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)
![Gymnasium](https://img.shields.io/badge/Gymnasium-0.29.1-green?style=for-the-badge)
![NumPy](https://img.shields.io/badge/NumPy-1.26.4-blue?style=for-the-badge&logo=numpy)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A complete implementation of Tabular Q-Learning for the classic CartPole-v1 environment, featuring state discretization, ε-greedy exploration, and comprehensive performance analysis.**

</div>

---

## 📖 Overview
This repository contains a clean, modular, and fully documented implementation of a **Tabular Q-Learning** agent designed to solve the `CartPole-v1` environment from the [Gymnasium](https://gymnasium.farama.org/) library. 

Unlike supervised learning, the agent learns optimal behavior through trial-and-error interactions with the environment, using the **Bellman Equation** to iteratively update a Q-Table. To handle the continuous state space of CartPole, we employ a **state discretization** technique, mapping continuous observations into a finite grid of bins.

---

## ✨ Key Features
- **Object-Oriented Design:** Modular code structure with a dedicated `QLearningAgent` class.
- **State Discretization:** Robust mapping of continuous 4D state space into a discrete grid `(12, 24, 12, 24)`.
- **ε-Greedy Exploration:** Dynamic decay of exploration rate (`epsilon`) to balance exploration vs. exploitation.
- **Correct Terminal State Handling:** Implements `best_next_q = 0` for terminal states to prevent the agent from learning incorrect behaviors at the end of an episode.
- **Comprehensive Evaluation:** Includes a separate evaluation loop (without exploration) and visualizes the learning curve using `matplotlib`.

---

## 📊 Results & Performance
After training for **5,000 episodes**, the agent was evaluated on **100 independent test episodes** (with `epsilon = 0`):

| Metric | Value |
| :--- | :--- |
| **Average Reward (100 Episodes)** | **312.2** |
| **Maximum Reward** | **500** (Perfect score) |
| **Minimum Reward** | **17** |

> **Note:** The agent consistently achieves the maximum possible reward (500 steps) in a significant number of test episodes, demonstrating successful convergence and stable policy learning.

---

## 📁 Project Structure
```text
Q-Learning-CartPole/
│
├── main.py              # Complete implementation (Agent class, Training, Evaluation, Plotting)
├── requirements.txt     # Python dependencies
└── README.md            # Project documentation (this file)
🚀 Quick Start
Prerequisites
Ensure you have Python 3.8+ installed.

Installation
Clone the repository:

bash
git clone https://github.com/YOUR_USERNAME/Q-Learning-CartPole.git
cd Q-Learning-CartPole
Install the required dependencies:

bash
pip install -r requirements.txt
Usage
Run the main script to train the agent, evaluate its performance, and generate the learning curve plot:

bash
python main.py
🧠 Methodology & Implementation Details
1. State Discretization
The CartPole environment provides a 4-dimensional continuous state: [cart_position, cart_velocity, pole_angle, pole_angular_velocity]. We discretize each dimension into a predefined number of bins:

cart_position: 12 bins

cart_velocity: 24 bins (bounded to [-1.0, 1.0])

pole_angle: 12 bins

pole_angular_velocity: 24 bins (bounded to [-1.0, 1.0])

2. Q-Learning Update Rule
The Q-Table is updated using the standard Bellman equation:

Q
(
s
,
a
)
←
Q
(
s
,
a
)
+
α
[
r
+
γ
max
⁡
a
′
Q
(
s
′
,
a
′
)
−
Q
(
s
,
a
)
]
Q(s,a)←Q(s,a)+α[r+γ 
a 
′
 
max
​
 Q(s 
′
 ,a 
′
 )−Q(s,a)]
Learning Rate (
α
α): 0.1

Discount Factor (
γ
γ): 0.99

Terminal State Handling: If 
s
′
s 
′
  is a terminal state, 
max
⁡
a
′
Q
(
s
′
,
a
′
)
max 
a 
′
 
​
 Q(s 
′
 ,a 
′
 ) is set to 0.

3. Exploration Strategy
We use an ε-greedy policy:

Start with 
ϵ
=
1.0
ϵ=1.0 (pure exploration).

Decay 
ϵ
ϵ by a factor of 0.9995 after each episode.

Minimum 
ϵ
=
0.01
ϵ=0.01 to maintain a small amount of exploration.

📈 Learning Curve
(Insert your generated plot here in GitHub by uploading the image and replacing this text with ![Learning Curve](path_to_image.png))

The plot above illustrates the reward per episode (light blue) and the 100-episode moving average (red line). The upward trend confirms that the agent successfully learns to balance the pole over time.

🔮 Future Work
Deep Q-Network (DQN): Replace the tabular Q-Table with a neural network to handle continuous states without discretization.

Hyperparameter Tuning: Use Grid Search or Optuna to find the optimal number of bins and learning rates.

Environment Variations: Test the agent's generalization capability by applying noise to the environment dynamics.

📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

<div align="center"> <i>Developed with ❤️ as part of a Reinforcement Learning Course Assignment.</i> </div> ```
