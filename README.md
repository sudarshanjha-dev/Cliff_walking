# 🤖 Reinforcement Learning: Cliff Walking (SARSA vs Q-Learning)

## 📌 Overview
This project demonstrates the implementation of reinforcement learning algorithms to solve the classic **Cliff Walking** problem using the Gymnasium library. The objective is to train an agent to navigate a grid-world environment while avoiding penalties and maximizing rewards.

---

## ⚙️ Algorithms Implemented

- **SARSA (State-Action-Reward-State-Action)**
  - On-policy learning algorithm
  - Updates Q-values based on the action actually taken

- **Q-Learning**
  - Off-policy learning algorithm
  - Updates Q-values using the optimal future action

---

## 🧠 Key Concepts

- On-policy vs Off-policy learning  
- Exploration vs Exploitation  
- Reward maximization  
- Policy learning and convergence  

---

## 🏗️ Environment

- **Cliff Walking Environment (Gymnasium)**
  - Grid-based world
  - Goal: Reach destination while avoiding cliff (high negative reward)
  - Agent learns optimal path over episodes

---

## 🔄 Workflow

1. Initialize environment using Gymnasium  
2. Implement SARSA and Q-Learning algorithms  
3. Train agent over multiple episodes  
4. Update Q-values based on rewards  
5. Evaluate and compare performance  

---


## 🛠️ Tech Stack

- Python  
- Gymnasium  
- NumPy  
- Matplotlib  

---


