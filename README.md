# 🎓 Exam Seat Allocation System
### Analysis of Algorithms — Course Project | CUST

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/CustomTkinter-2CC985?style=flat&logo=python&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

---

## 📌 Project Overview

Automatically assigns **240 students** from **4 departments** (BSAI, BSCS, BSSE, BSIT) to seats across **3 exam halls**, under one core constraint:

> **No two adjacent seats may contain students from the same course.**

The system models each exam hall as a graph (seats = nodes, adjacency = edges) and solves the seating problem using a combination of five classic algorithms — then verifies correctness with a **20-case automated test suite** and measures **real, empirically measured** time and space complexity (not just theoretical Big-O).

---

## ✨ Features

- ✅ Full 7-stage pipeline: load → sort → build graphs → color → backtrack → stress-test → visualize
- ✅ Interactive **desktop GUI** with dark/light theme toggle and animated splash screen
- ✅ **Real measured** runtime AND memory (via `tracemalloc`) for every algorithm — no simulated numbers
- ✅ Zero-conflict seating guarantee, even under a worst-case 2-course stress test
- ✅ Built-in **20-test verification suite**, runnable from CLI or directly inside the GUI
- ✅ Hall layout visualizations, recursion trace tables, and algorithm comparison charts
- ✅ CSV export of the final seating plan

---

## 🧮 Algorithms Used

| Algorithm | Purpose | Time Complexity | Space Complexity |
|---|---|---|---|
| Merge Sort | Sort students by Roll No / Course | O(n log n) — all cases | O(n) |
| Binary Search | Fast course lookup in sorted data | O(log n) | O(1) |
| Graph Construction | Model each hall as a seat adjacency graph | O(rows × cols) | O(V + E) |
| Greedy Graph Coloring | Initial conflict-free seat assignment | O(V + E) | O(V) |
| Constraint-Satisfaction Backtracking | Places students greedy coloring skipped | O(n) avg / O(n!) worst | O(n) |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| CustomTkinter | Modern desktop GUI framework |
| Matplotlib | Hall layouts, complexity charts, recursion trace visuals |
| NumPy | Numerical operations for chart data |
| `tracemalloc` (built-in) | Real memory profiling per algorithm |
| Tkinter (built-in) | GUI backend |

> **Note:** This project intentionally implements its own graph and data-handling logic instead of relying on libraries like `networkx` or `pandas` — a deliberate choice for an Analysis of Algorithms course, where the algorithms themselves are the point.

---

## 📂 Project Structure

```
ExamSeatAllocation/
│
├── main.py                 # CLI pipeline — runs all 7 stages, prints stats, saves charts
├── gui.py                  # Interactive desktop GUI (CustomTkinter, 7 tabs)
├── sorting.py               # Merge Sort + Binary Search
├── graph.py                 # SeatGraph — models each hall as a seat adjacency graph
├── coloring.py               # Greedy Graph Coloring + conflict detection
├── backtracking.py           # Constraint-satisfaction backtracking + stress test
├── visualization.py          # All chart generation (hall layouts, comparisons, scaling)
├── space_complexity.py       # Real memory profiling (tracemalloc) for every algorithm
├── test_cases.py             # 20-case automated test suite (TC-01 to TC-20)
├── generate_data.py           # Generates the 240-student dataset
├── data/
│   └── students.csv          # Generated student dataset
├── output/
│   ├── seating_plan.csv      # Final seat assignments
│   ├── halls/                # Per-hall layout PNGs
│   └── *.png                 # Comparison & scaling charts
├── screenshots/               # Curated result images shown in this README
└── README.md
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/HasnainSherazi/ExamSeatAllocation.git
cd ExamSeatAllocation
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Python 3.8+ required. Tkinter must be available (bundled with standard Python on Windows/macOS).
On Ubuntu/Debian: `sudo apt-get install python3-tk`

### 3. Run it

**Option A — Interactive GUI (recommended for demo)**
```bash
python gui.py
```
Click **"▶ Run All Steps"** in the sidebar — everything runs automatically end to end.

**Option B — Command line (full pipeline)**
```bash
python generate_data.py     # Step 1: generate the 240-student dataset
python main.py              # Step 2: run all algorithms + generate charts
```

**Run the test suite:**
```bash
python test_cases.py
```

---

## 🖥️ GUI Overview

**7 tabs:**

| Tab | What it shows |
|---|---|
| Hall Layout | Colour-coded seat grid per hall |
| Complexity | Theoretical vs. measured runtime comparison charts |
| Space | Real measured memory usage (tracemalloc) per algorithm |
| Trace Table | Backtracking recursion trace (PLACED / BACKTRACK log) |
| Students | Searchable, sortable table of all placed students |
| Stress Test | Worst-case 2-course test with analysis charts |
| Algo Stats | Live summary stats per algorithm run |

**Sidebar controls**, organized in 4 sections — **Pipeline** (step-by-step or Run All), **Tests** (Stress Test, Run Test Cases), **Analysis** (Scaling Experiment, Space Complexity, Animate Hall Fill), and **Export** (Export Seating CSV) — plus a dark/light theme toggle.

---

## 🧠 How It Works

```
Load & Merge-Sort Students (by Roll No / Course)
              │
              ▼
      Build Seat Graphs
   (3 halls → adjacency lists)
              │
              ▼
   Greedy Graph Coloring
 (fills seats where a conflict-free course is available)
              │
              ▼
Constraint-Satisfaction Backtracking
   (places students greedy coloring had to skip)
              │
              ▼
   Conflict Detection Scan
 (verifies zero adjacent same-course seats)
              │
              ▼
   Worst-Case Stress Test
      (2-course scenario)
              │
              ▼
 Visualizations + CSV Export
```

---

## 📊 Results Summary

| Hall | Seats | Placed | Conflicts |
|---|---|---|---|
| Hall-A | 90 | 90 | 0 |
| Hall-B | 80 | 78 | 0 |
| Hall-C | 70 | 67 | 0 |
| **Stress Test** | **90** | **90** | **0** |

---

## 📸 Visual Results

### Hall Seat Layouts
Each seat is colour-coded by course. Zero adjacent seats share the same colour — the constraint holds across every hall.

**Hall-A — 90/90 filled, 0 conflicts**
![Hall A Layout](screenshots/hall_Hall-A_layout.png)

**Hall-B — 78/80 filled, 0 conflicts**
![Hall B Layout](screenshots/hall_Hall-B_layout.png)

**Hall-C — 67/70 filled, 0 conflicts**
![Hall C Layout](screenshots/hall_Hall-C_layout.png)

### Worst-Case Stress Test
Only 2 courses competing for every seat — the toughest possible case for the constraint. The system still produces a perfect alternating pattern with **zero conflicts**.

![Stress Test Layout](screenshots/stress_test_layout.png)

### Algorithm Runtime Comparison
Real measured execution time for each algorithm on the full 240-student dataset.

![Algorithm Comparison](screenshots/algorithm_comparison.png)

### Greedy Coloring vs. Backtracking
Left: how many students backtracking rescues after greedy coloring alone gets stuck. Right: recursive calls and backtracks explode under the worst-case 2-course stress scenario — a direct illustration of the O(n) average vs. O(n!) worst-case gap.

![Greedy vs Backtrack](screenshots/greedy_vs_backtrack.png)

### Scaling Experiment — Merge Sort
Measured time and comparison counts for n = 10 to 500, plotted against the theoretical O(n log n) curve — confirming the implementation matches its expected complexity in practice.

![Scaling Experiment](screenshots/scaling_experiment.png)

---

## ✅ Verification — Test Suite

20 automated test cases (`test_cases.py`) cover every module:

- **TC-01 – TC-04**: Merge Sort correctness, stability, edge cases
- **TC-05 – TC-07**: Binary Search — found / not-found / step-bound checks
- **TC-08 – TC-10**: Graph construction — node count, corner & centre adjacency
- **TC-11 – TC-14**: Greedy Coloring — capacity, zero-conflict guarantee, single-course edge case
- **TC-15 – TC-18**: Backtracking — placement, zero-conflict guarantee, full-hall edge case
- **TC-19 – TC-20**: Worst-case stress test — zero conflicts, full placement

```bash
python test_cases.py
```
Expected output: **all 20 tests pass ✅**

---

## 📈 Complexity Summary

| Algorithm | Time | Space |
|---|---|---|
| Merge Sort | O(n log n) — all cases | O(n) |
| Binary Search | O(log n) | O(1) |
| Graph Build | O(V + E) | O(V + E) |
| Greedy Coloring | O(V + E) | O(V) |
| Backtracking | O(n) avg / O(n!) worst | O(n) |

All time values above are cross-checked against **real measured runtimes**; all space values are cross-checked against **real measured peak memory** via `space_complexity.py`.

---

## 👤 Author

**Syed Muhammad Hasnain Sherazi**
AI Undergraduate @ CUST, Islamabad

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/syed-muhammad-hasnain-sherazi)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/HasnainSherazi)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/HasnainSherazi)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
