# Intelligent Self-Healing Drone Swarm Communication System

An adaptive, AI-powered drone swarm framework that detects failures, predicts communication breakdowns, and autonomously heals the network in real-time using graph learning and reinforcement learning.

---

## Highlights

- 96.8% swarm connectivity under disruptions  
- 4-step recovery vs. 14-step static systems  
- Progressive healing using diffusion models  
- ≤ 2 node failures with RL optimization  
- Multi-model AI system (GNNs, GAN, Diffusion, RL)  
- Adaptive communication radius tuning  
- Real-time monitoring via Streamlit and Unity 3D  

---

## Problem

Drone swarms in real-world environments face:

- Communication link failures due to movement  
- Node failures due to battery depletion  
- Network fragmentation and isolated drones  
- Collapse of swarm coordination  

Traditional systems rely on static rules, making them inefficient and non-resilient.

---

## Solution

A self-healing swarm intelligence system that:

- Learns swarm structure dynamically  
- Predicts link failures  
- Repairs communication using generative models  
- Optimizes recovery using reinforcement learning  

---

## System Architecture

The swarm is modeled as a dynamic graph:

- Nodes → Drones  
- Edges → Communication links  
- Graph → Swarm topology  

### Pipeline

1. Drone movement simulation  
2. Graph reconstruction  
3. Failure injection  
4. Link prediction (GNN models)  
5. Topology generation (GAN/Diffusion)  
6. Reinforcement learning optimization  
7. Orchestrator decision layer  

---

## AI Models Used

<table>
  <tr>
    <th>Model</th>
    <th>Category</th>
    <th>Purpose</th>
    <th>Contribution</th>
  </tr>
  <tr>
    <td>GAE</td>
    <td>Graph Neural Network</td>
    <td>Link prediction</td>
    <td>Recovers missing communication links</td>
  </tr>
  <tr>
    <td>VGAE</td>
    <td>Probabilistic GNN</td>
    <td>Uncertainty modeling</td>
    <td>Improves robustness under noisy conditions</td>
  </tr>
  <tr>
    <td>Graph GAN</td>
    <td>Generative Model</td>
    <td>Topology generation</td>
    <td>Creates realistic and stable swarm structures</td>
  </tr>
  <tr>
    <td>Graph Diffusion</td>
    <td>Generative Model</td>
    <td>Progressive repair</td>
    <td>Ensures smooth and stable topology healing</td>
  </tr>
  <tr>
    <td>RL Agent</td>
    <td>Reinforcement Learning</td>
    <td>Decision optimization</td>
    <td>Minimizes failures and recovery time</td>
  </tr>
</table>

---

## Orchestrator Layer

A central intelligence module that:

- Combines outputs from all models  
- Resolves conflicts between predictions  
- Updates adjacency matrix  
- Maintains stable swarm topology  

---

## Results

<table>
  <tr>
    <th>System</th>
    <th>Connectivity</th>
    <th>Recovery Time</th>
    <th>Failed Nodes</th>
  </tr>
  <tr>
    <td>Static Rule-Based System</td>
    <td>81.6%</td>
    <td>14 steps</td>
    <td>7</td>
  </tr>
  <tr>
    <td>Adaptive Radius System</td>
    <td>89.4%</td>
    <td>9 steps</td>
    <td>4</td>
  </tr>
  <tr>
    <td><b>Proposed Intelligent System</b></td>
    <td><b>96.8%</b></td>
    <td><b>4 steps</b></td>
    <td><b>≤ 2</b></td>
  </tr>
</table>

---

## Visualization

### Streamlit Dashboard
- Live swarm graph  
- Connectivity metrics  
- Failure monitoring  

### Unity 3D Simulation
- Real-time drone movement  
- Dynamic topology visualization  

---

## Tech Stack

- Python  
- PyTorch  
- PyTorch Geometric  
- NetworkX  
- NumPy  
- Streamlit  
- Unity 3D  

---

## Installation

```bash
git clone https://github.com/your-username/drone-swarm-self-healing.git
cd drone-swarm-self-healing
pip install -r requirements.txt
```
## Usage
Run Simulation:
```bash 
python main.py
```
## Project Structure
├── data/
├── models/
├── rl_agent/
├── orchestrator/
├── visualization/
├── main.py
├── requirements.txt
└── README.md

## Future Improvements
1. Real-world drone deployment
2. Edge AI optimization
3. Federated swarm learning
4. Adversarial attack resilience

## Contributing
1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

## Author
Sarayu Mallarapu
B.Tech | AI/ML Enthusiast