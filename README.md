# Python Concurrency & GIL Performance Benchmark

An operating systems analysis evaluating performance trade-offs between **Multithreading** and **Multiprocessing** in Python, specifically measuring the impact of the **Global Interpreter Lock (GIL)** and identifying the **Efficiency Crossover Point**.

## 📌 Technical Overview
* **GIL Bottleneck:** Demonstrates how Python's mutex prevents true parallel execution in CPU-bound tasks.
* **Communication Tax:** Measures the ~1 second performance overhead created by process initiation and memory isolation (pickling/serialization).
* **Break-Even Analysis:** Identifies the exact workload threshold where true process parallelism outweighs process creation overhead.

## 💻 Benchmark Environment
* **CPU:** Intel Core i7 13th Gen (14 Cores)
* **RAM:** 16 GB
* **OS:** Windows 11 Pro
* **Runtime:** Python 3.x

## 📊 Benchmark Results

### Scenario 1: I/O-Bound Task (50 Tasks)
Threading is superior for I/O tasks as the GIL is released during wait times (`time.sleep`) without heavy process creation costs.

| Execution Model | Time (seconds) | Winner |
|---|---|---|
| Sequential | 5.0218s | - |
| **Multi-threading (5 Threads)** | **1.0078s** | **Winner 🏆** |
| Multi-processing (5 Processes) | 1.9039s | High process tax |

### Scenario 2: CPU-Bound Task & Efficiency Crossover
Finding the break-even point by increasing workload size ($N$):

| Workload ($N$) | Thread Time (s) | Process Time (s) | Winner |
|---|---|---|---|
| 10,000 | 0.0016s | 1.0235s | Threading |
| 1,000,000 | 0.0441s | 1.0246s | Threading |
| 50,000,000 | 2.0370s | 2.1746s | Threading |
| **100,000,000** | **4.0176s** | **3.2150s** | **Multiprocessing 🏆** |
| 200,000,000 | 8.5431s | 6.0731s | **Multiprocessing 🏆** |

> **Key Finding:** The efficiency crossover point lies between $N = 50,000,000$ and $N = 100,000,000$. Beyond this workload, process parallelism compensates for the initial process startup overhead.

## 📁 Repository Structure
* `scenario1.py`: I/O-bound execution comparison script.
* `scenario2.py`: CPU-bound break-even benchmark script.
* `Performance_Report.pdf`: Comprehensive technical report detailing memory models and GIL mechanics.

## 🚀 How to Run
```bash
# Run I/O simulation
python scenario1.py

# Run CPU break-even simulation
python scenario2.py
```
