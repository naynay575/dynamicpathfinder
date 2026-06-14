# dynamicpathfinder
# Dynamic Pathfinding Agent — Premium UI Edition

An interactive, premium-designed desktop simulator demonstrating advanced pathfinding algorithms ($A^*$ and Greedy Best-First Search) maneuvering through completely unpredictable environments. Built in Python using raw memory elements and an optimized Tkinter GUI engine.

---

## 🌟 Overview

Unlike standard grid visualizers, this tool acts as a true **Dynamic Agent Simulation**. When dynamic obstacles are spawned mid-movement, the agent reads its upcoming path segment, catches the conflict, alerts the system, and recalculates an alternative trajectory from its *current* real-time coordinate to the goal vertex on the fly.

---

## 🛠️ System Architecture & Algorithms

The engine implements two cornerstone shortest-path algorithms mapped onto a configurable graph grid:

### 1. Algorithms
* **$A^*$ Search (A-Star):** Guarantees the absolute shortest path using a combined heuristic cost value: 
    $$f(n) = g(n) + h(n)$$
    Where $g(n)$ represents the exact step cost from the start to the node, and $h(n)$ is the estimated cost to the goal.
* **Greedy Best-First Search (GBFS):** A faster, purely exploratory algorithm focusing strictly on the heuristic: 
    $$f(n) = h(n)$$
    This prioritizes speed over path optimization, simulating quick target hunting.

### 2. Supported Distance Metrics
* **Manhattan Distance:** Optimized for orthogonal 4-directional grids (Up, Down, Left, Right).
* **Euclidean Distance:** Calculates standard straight-line distance, useful for evaluating multi-angle path trajectories.

---

## 💎 Features & Custom Widgets

The interface steps away from generic native UI layouts, crafting custom design tokens inside Tkinter to deliver a modern, dark-mode dashboard:

* **Real-Time Analytical Cards:** Track metrics instantly, including **Nodes Visited**, **Path Cost (Steps)**, **Execution Time (ms)**, and **Re-Plan Cycles**.
* **Dynamic Chaos Engine:** A toggleable spawning system that continuously drops obstacles across the grid based on customizable entry probabilities.
* **Interactive Level Editor:** Left-click to switch cells or paint barriers smoothly with click-and-drag controls.
* **Grid Formatter:** Adjust dimensions natively (Rows and Cols) up to a $60 \times 50$ scale with real-time scaling computations.

---

## 📁 Getting Started

### Prerequisites
* Python 3.x
* Standard Library packages (`tkinter`, `heapq`, `math`, `time`, `random`)

### Installation & Execution
Clone or download the project file, navigate to the directory in your terminal, and run:

```bash
python main.py
