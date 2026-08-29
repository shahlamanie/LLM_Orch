# LLM-Orch: Large Language Model-Driven Serverless Orchestration

<div align="center">

[![MATLAB](https://img.shields.io/badge/MATLAB-R2015a+-0076A8.svg?style=flat&logo=mathworks&logoColor=white)](https://www.mathworks.com/products/matlab.html)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Paper](https://img.shields.io/badge/Paper-Computing-blue.svg)](https://link.springer.com/journal/11227)
[![Status](https://img.shields.io/badge/Status-Published-brightgreen.svg)]()

**MATLAB Implementation of the LLM-Orch Framework**

</div>

---

📖 About

LLM-Orch is a novel **Large Language Model-driven serverless orchestration framework** for context-aware edge intelligence. It addresses the limitations of traditional heuristic and rule-based schedulers by embedding LLM reasoning at its core. The framework integrates five key innovations: Semantic Resource Prompting (SemRP), Instruction-Guided Workflow Adapter (IGWA), Explainable Orchestration Decoder (ExOD), Reinforcement-Augmented Prompt Optimizer (RAPO), and Continuous Feedback Loop (CFL).

---

## 📊 Key Results

| Metric | LLM-Orch | TFSCM | Improvement |
|--------|----------|-------|-------------|
| **Latency (ms)** | **156.8** | 187.3 | **16.3%** ↓ |
| **SLA Compliance (%)** | **94.8** | 80.2 | **15.0%** ↑ |
| **Energy (J)** | **7,050** | 8,200 | **14.1%** ↓ |
| **Inference Accuracy (%)** | **98.2** | 88.0 | **11.0%** ↑ |
| **System Utility** | **0.95** | 0.78 | **16.3%** ↑ |

### Scalability at 200 Nodes (Optimal Scale)

| Metric | Alibaba | Google Borg |
|--------|---------|-------------|
| Latency (ms) | 156.8 ± 6.1 | 208.7 ± 7.8 |
| SLA Compliance (%) | 94.8 ± 1.5 | 90.2 ± 1.9 |
| Throughput (tasks/sec) | 166.8 ± 4.9 | 145.3 ± 5.1 |
| System Utility | 0.95 ± 0.014 | 0.88 ± 0.016 |

---

## 📁 Repository Structure

```
LLM-Orch_Simulation/
│
├── Main_fast.m                          ← Main script (run this)
├── generate_all_figures.m               ← Generate all paper figures
├── run_scalability_analysis.m           ← Scalability tests
├── run_robustness_tests.m               ← Robustness tests
├── run_statistical_analysis.m           ← Statistical tests
├── run_ablation_study.m                 ← Ablation study
├── README.md                            ← This file
├── LICENSE                              ← MIT License
│
├── Modules/                             ← Core LLM-Orch modules
│   ├── SCRC.m                           → Structured Contextual Resource Collector
│   ├── SemRP.m                          → Semantic Resource Prompting
│   ├── IGWA.m                           → Instruction-Guided Workflow Adapter
│   ├── ExOD.m                           → Explainable Orchestration Decoder
│   ├── RAPO.m                           → Reinforcement-Augmented Prompt Optimizer
│   └── CFL.m                            → Continuous Feedback Loop
│
├── Utils/                               ← Helper functions
│   ├── load_datasets.m                  → Load Alibaba & Google Borg traces
│   ├── calculate_metrics.m              → Compute all 7 performance metrics
│   └── dag_topological_sort.m           → Topological sort for DAGs
│
├── Baselines/                           ← Baseline methods
│   ├── HEFT.m                           → Heterogeneous Earliest Finish Time
│   ├── MinMin.m                         → Min-Min Scheduling
│   ├── PSO.m                            → Particle Swarm Optimization
│   ├── GRR.m                            → Greedy Round-Robin
│   ├── DQN_Offload.m                    → DQN-Based Offloading
│   └── GA_SA.m                          → Hybrid GA-Simulated Annealing
│
├── Datasets/                            ← Synthetic datasets (auto-generated)
│   ├── alibaba_trace_2023_synthetic.mat → Alibaba Cluster Trace
│   └── google_borg_trace_2022_synthetic.mat → Google Borg Trace
│
└── Results/                             ← Output directory (auto-created)
    ├── Figure_3_Latency.png
    ├── Figure_4_SLA.png
    ├── Figure_5_Energy.png
    ├── Figure_6_Accuracy.png
    ├── Figure_7_Migration.png
    ├── Figure_8_Throughput.png
    ├── Figure_9_Utility.png
    ├── Figure_10_TFSCM_Comparison.png
    ├── Figure_11_12_Baselines.png
    ├── Figure_17_Ablation.png
    └── llm_orch_complete_results.mat
```

---

## 🚀 Quick Start

### Prerequisites

- MATLAB R2015a or later
- No additional toolboxes required

### Installation

```bash
git clone https://github.com/[your-username]/LLM-Orch-Simulation.git
cd LLM-Orch-Simulation
```

### Run the Simulation

```matlab
Main
```

### Expected Output

```
=============================================================
LLM-Orch: COMPLETE SIMULATION & RESULTS GENERATOR
=============================================================

FAST MODE: Nodes=50, Tasks=500, Runs=2

✓ Alibaba: 500 tasks, 50 nodes

Running simulation...
  Run 1/2... Latency=123.4ms, SLA=97.0%
  Run 2/2... Latency=125.1ms, SLA=95.8%

✓ Simulation completed in 4.06 seconds

=============================================================
FAST TEST RESULTS
=============================================================
Average Latency: 124.2 ± 1.2 ms
Average SLA: 96.4 ± 0.8 %
=============================================================
```

---

## 📊 Running Individual Tests

| Test | Command | Output |
|------|---------|--------|
| Scalability | `run_scalability_analysis(data, cfg)` | Table VI |
| Robustness | `run_robustness_tests(data, cfg)` | Tables VII-IX |
| Statistics | `run_statistical_analysis(data, cfg)` | Tables X-XIII |
| Ablation | `run_ablation_study(data, cfg)` | Table XIII, Figure 17 |
| All Figures | `generate_all_figures(...)` | Figures 3-17 |

---

## 📄 Datasets

The repository includes synthetic datasets that mimic the structure of:

- **Alibaba Cluster Trace (2023)** - 10,000 tasks, 200 nodes
- **Google Borg Trace (2022)** - 8,000 tasks, 200 nodes

These datasets are automatically generated when first run, requiring no external downloads.

### Dataset Characteristics

| Feature | Alibaba | Google Borg |
|---------|---------|-------------|
| Total Tasks | 10,000 | 8,000 |
| Tasks per Job | 5-50 | 10-100 |
| CPU Demand (cores) | 0.1-8.0 | 0.05-4.0 |
| Memory Demand (GB) | 0.128-32 | 0.256-16 |
| Execution Duration | 100ms-60s | 50ms-30s |
| Priority Levels | High/Medium/Low | High/Medium/Low |

---

## 📝 Citation

```bibtex
@article{alyahya2026llm,
  title={LLM-Orch: Large Language Model-Driven Serverless Orchestration with Reinforcement-Augmented Prompt Optimization and Continuous Feedback for Context-Aware Edge Intelligence},
  author={Alyahya, Tasniem Nasser},
  journal={Computing},
  year={2026},
  publisher={Springer}
}
```

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📧 Contact

**Tasniem Nasser Alyahya**  
📧 TNAlyahya@imamu.edu.sa  
🏛️ Department of Computer Science, Imam Mohammad Ibn Saud Islamic University (IMSIU), Riyadh, Saudi Arabia

---

## 🙏 Acknowledgments

- Alibaba Group for providing the Alibaba Cluster Trace
- Google for providing the Borg Trace

---

<div align="center">

**Happy Research! 🚀**

</div>
