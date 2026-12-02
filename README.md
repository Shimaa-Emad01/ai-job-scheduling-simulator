# 🤖 AI Job Scheduling Simulator

### Simulating and Comparing CPU/GPU Job Scheduling Strategies

A Python-based simulation project that demonstrates how different scheduling algorithms manage incoming AI jobs competing for limited GPU processing resources.

The project applies **Queue Simulation** concepts to an AI computing environment and compares three scheduling algorithms: **First Come First Served (FCFS), Shortest Job First (SJF), and Priority Scheduling**.

---

## 📌 Project Overview

As AI applications continue to grow, computing resources must be managed efficiently to handle multiple incoming tasks.

This project simulates a simplified AI computing environment where multiple jobs arrive at different times and compete for GPU processing time.

Since the GPU can process only one job at a time in our simulation, incoming jobs may need to wait in a queue.

The simulator applies different scheduling algorithms to determine the order in which jobs are processed, then evaluates their performance using queueing and system performance measures.

## 🎯 Project Objectives

- Understand the concept of queue simulation through a practical AI-related scenario.
- Implement different job scheduling algorithms using Python.
- Compare scheduling strategies under the same workload.
- Calculate important performance measures.
- Visualize and analyze simulation results.
- Understand how scheduling decisions affect system efficiency.

## ⚙️ Scheduling Algorithms

The project implements three scheduling algorithms:

| Algorithm | Description |
|---|---|
| FCFS | Processes jobs in their order of arrival. |
| SJF | Selects the waiting job with the shortest processing time. |
| Priority Scheduling | Selects jobs according to their assigned priority. |

Each algorithm is evaluated using the same generated workload to ensure a fair comparison.

## 📊 Performance Measures

The simulator evaluates scheduling performance using:

- Average Waiting Time
- Probability of Waiting
- GPU Idle Time
- Average Processing Time
- Average Time Between Arrivals
- Average Waiting Time of Jobs That Waited
- Average Time in System

Additional metrics and visualizations are included where implemented.

## 🛠️ Technologies Used

- **Python** — Core programming language.
- **Pandas** — Data handling and tabular results.
- **Matplotlib** — Data visualization and charts.
- **NumPy** — Numerical operations, if used in the implementation.

## 📁 Project Structure

```text
AI-Job-Scheduling-Simulator/
│
├── data/              # Input data and generated jobs
│
├── docs/              # Project documentation
│
├── presentation/      # Final project presentation
│
├── results/           # Simulation outputs and charts
│
├── src/               # Main project source code
│
├── tests/             # Project tests
│
├── main.py            # Main entry point
├── README.md          # Project documentation
└── requirements.txt   # Required Python packages
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/ai-job-scheduling-simulator.git
```

### 2. Navigate to the Project Directory

```bash
cd ai-job-scheduling-simulator
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Simulation

```bash
python main.py
```

Follow the program output to view the simulation results and algorithm comparisons.

## 📈 Results & Visualization

The project generates simulation results and visual comparisons to help evaluate the behavior of different scheduling algorithms.

The results help demonstrate how scheduling strategies can affect:
- Job waiting time.
- Time spent in the system.
- GPU idle time.
- Overall scheduling performance.

## 👥 Team Members

This project was developed collaboratively by a team of five students.

| Team Member | Responsibility |
|---|---|
| Shimaa | Team Leadership & Project Integration |
| Amira | Scheduling Algorithms |
| Ahmed Hagras | Simulation Engine |
| Abdelrahman | Performance Measures & Visualization |
| Mohamed | Job Generation & Probability Distributions |

## 🎓 Course Context

**Course:** Problem Solving & Decision Making

**Project Type:** Queue Simulation & Scheduling Algorithms

The project is inspired by the queue simulation concepts and performance measures discussed in the course material.

## 📚 Learning Outcomes

Through this project, we explored:
- Queue simulation concepts.
- Scheduling algorithms and their differences.
- Probability-based job generation.
- Performance evaluation.
- Python programming and modular code organization.
- Data visualization and result interpretation.
- Team collaboration using Git and GitHub.

---

**Built with Python, teamwork, and a passion for problem solving.** 🚀
