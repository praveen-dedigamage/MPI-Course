# MPI + Multi-GPU Programming with C++
## A Hands-On Notebook Course

This course teaches **MPI (Message Passing Interface)** — the gold standard for distributed and multi-GPU parallel computing — through runnable Jupyter notebooks.

---

## Course Modules

| Notebook | Topic | Key Concepts | Colab |
|----------|-------|--------------|-------|
| `00_Setup.ipynb` | Environment Setup | Install MPI, verify, configure | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/00_Setup.ipynb) |
| `01_Introduction_MPI.ipynb` | MPI Fundamentals | Ranks, communicators, Hello World | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/01_Introduction_MPI.ipynb) |
| `02_Point_to_Point.ipynb` | P2P Communication | Send/Recv, blocking, non-blocking | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/02_Point_to_Point.ipynb) |
| `03_Collective_Operations.ipynb` | Collective Ops | Bcast, Scatter/Gather, Reduce | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/03_Collective_Operations.ipynb) |
| `04_Advanced_MPI.ipynb` | Advanced Features | Derived types, topologies, one-sided | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/04_Advanced_MPI.ipynb) |
| `05_Parallel_Algorithms.ipynb` | Parallel Algorithms | Matrix multiply, Monte Carlo, sorting | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/05_Parallel_Algorithms.ipynb) |
| `06_MPI_GPU_Programming.ipynb` | MPI + Multi-GPU | CUDA+MPI, GPU assignment, GPUDirect | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/praveen-dedigamage/MPI-Course/blob/master/06_MPI_GPU_Programming.ipynb) |

---

## Free Environments (Recommended)

### 1. Google Colab (Best for Beginners)
- Go to [colab.research.google.com](https://colab.research.google.com)
- Upload any notebook from this course
- Run the setup cell — MPI installs automatically
- **Free GPU**: Runtime → Change runtime type → T4 GPU
- Limitation: Single node (simulated multi-process with `mpirun -np N`)

### 2. Kaggle Notebooks (Free GPU - 30h/week)
- Go to [kaggle.com/code](https://kaggle.com/code) → New Notebook
- Add internet access in Settings
- Run `!apt-get install -y openmpi-bin libopenmpi-dev`
- Free P100 or T4 GPU available

### 3. GitHub Codespaces (Best Dev Experience)
- Fork this repo → Code → Codespaces → Create codespace
- Free tier: **120 core-hours/month**
- Full Ubuntu environment, MPI works natively
- Use VS Code in browser with Jupyter support

### 4. Gitpod
- [gitpod.io](https://gitpod.io) — 50 free hours/month
- Full Ubuntu, install MPI with apt-get

### 5. Local WSL2 (Windows — Recommended for Full Performance)
```bash
# In WSL2 (Ubuntu):
sudo apt-get update
sudo apt-get install -y openmpi-bin libopenmpi-dev mpich build-essential
pip install jupyter notebook
jupyter notebook
```

---

## Quick Start on Any Platform

```bash
# 1. Install MPI
sudo apt-get install -y openmpi-bin libopenmpi-dev

# 2. Write a test program
cat > hello.cpp << 'EOF'
#include <mpi.h>
#include <stdio.h>
int main(int argc, char** argv) {
    MPI_Init(&argc, &argv);
    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    printf("Hello from rank %d of %d\n", rank, size);
    MPI_Finalize();
    return 0;
}
EOF

# 3. Compile and run with 4 processes
mpic++ hello.cpp -o hello
mpirun -np 4 ./hello
```

---

## Prerequisites
- Basic C++ knowledge (pointers, arrays, functions)
- Basic understanding of parallel computing concepts
- No prior MPI experience needed

## Learning Path
1. Start with `00_Setup.ipynb` to configure your environment
2. Work through notebooks **in order** — each builds on the previous
3. Do the exercises at the end of each notebook
4. Module 6 requires a GPU (Colab/Kaggle free tier or local CUDA)

---

## MPI + GPU Architecture Overview

```
Node 0                    Node 1
┌─────────────────┐      ┌─────────────────┐
│ MPI Rank 0 ──── GPU0   │ MPI Rank 2 ──── GPU0
│ MPI Rank 1 ──── GPU1   │ MPI Rank 3 ──── GPU1
│      ↕ local MPI│      │      ↕ local MPI│
└────────┬────────┘      └────────┬────────┘
         └────── Network MPI ─────┘
```

Each MPI process owns one GPU. MPI handles communication between GPUs (even across nodes).
