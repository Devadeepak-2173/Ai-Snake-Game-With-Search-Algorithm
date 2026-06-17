# 🐍 AI Snake Game with Search Algorithms

An AI-powered Snake Game built using **Python** and **Pygame** that demonstrates the performance of different search algorithms including **BFS**, **DFS**, **A***, and **Hamiltonian Cycle**.

## 📌 Features

* 🎮 Human-controlled Snake Mode
* 🤖 AI-controlled Snake using:

  * Breadth First Search (BFS)
  * Depth First Search (DFS)
  * A* Search Algorithm
  * Hamiltonian Cycle
* 📊 Algorithm Performance Comparison
* 💾 Automatic Result Logging
* 📈 Graph Visualization using Matplotlib
* 🖥️ Interactive Dashboard Interface

---

## 🛠️ Technologies Used

* Python 3
* Pygame
* Pandas
* Matplotlib

---

## 📂 Project Structure

```text
AI-Snake-Game-With-Search-Algorithm/
│
├── frontend.py      # Game UI and Dashboard
├── backend.py       # Search Algorithms & Data Analysis
├── results.csv      # Stores game results
├── README.md
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Devadeepak-2173/Ai-Snake-Game-With-Search-Algorithm.git
cd Ai-Snake-Game-With-Search-Algorithm
```

### 2. Install Required Libraries

```bash
pip install pygame pandas matplotlib
```

### 3. Run the Project

```bash
python frontend.py
```

---

## 🎮 Game Modes

### Human Mode

Control the snake manually using arrow keys.

### BFS (Breadth First Search)

Finds the shortest path to food by exploring all neighboring nodes level-by-level.

### DFS (Depth First Search)

Explores paths deeply before backtracking.

### A* Search

Uses a heuristic function to efficiently find an optimal path.

### Hamiltonian Cycle

Follows a predefined cycle covering all cells in the grid.

---

## 📊 Performance Analysis

The game automatically records:

* Algorithm Name
* Score
* Steps Taken
* Execution Time

Results are stored in:

```text
results.csv
```

Click **GRAPH** from the dashboard to generate a comparison graph of algorithm performance.

---

## ⌨️ Controls

| Key         | Action                  |
| ----------- | ----------------------- |
| ↑ ↓ ← →     | Move Snake (Human Mode) |
| Space       | Pause / Resume          |
| Stop Button | End Current Game        |

---

## 📷 Dashboard Options

* **START** → Start a new game
* **GRAPH** → View algorithm comparison graph
* **CLEAR** → Clear saved results
* **EXIT** → Close application

---

## 🎯 Educational Purpose

This project demonstrates how different AI search algorithms can be applied to game pathfinding problems and allows users to compare their efficiency visually.

---

## 👨‍💻 Author

**V. Devadeepak**

* Python Developer
* AI & Machine Learning Enthusiast
* MERN Stack Learner

GitHub: https://github.com/Devadeepak-2173

---

## ⭐ Future Improvements

* Genetic Algorithm Integration
* Reinforcement Learning Agent
* Obstacles and Multiple Levels
* Real-time Statistics Dashboard
* Improved Hamiltonian Strategy

---

If you found this project useful, consider giving it a ⭐ on GitHub!
