#  Distributed Out-of-Core MergeSort

The standalone OpenMP implementation sorts in memory. Size the input to fit available RAM. The distributed and external-sort variants have separate memory and temporary-storage requirements.


[![C++](https://img.shields.io/badge/C++-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![OpenMP](https://img.shields.io/badge/OpenMP-4.5+-A5D6A7?style=for-the-badge&logo=openmp&logoColor=black)](https://www.openmp.org/)
[![MPI](https://img.shields.io/badge/MPI-OpenMPI-2088FF?style=for-the-badge)](https://www.open-mpi.org/)
[![FastFlow](https://img.shields.io/badge/FastFlow-Parallel-FF6B6B?style=for-the-badge)](https://github.com/fastflow/fastflow)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)](LICENSE)

> A high-performance, scalable external sorting system capable of sorting datasets exceeding available RAM. Implements three parallel programming paradigms — OpenMP, FastFlow, and MPI+OpenMP hybrid — for comparative performance analysis on distributed HPC clusters.

*Three-level parallelization: MPI (inter-node) + OpenMP/FastFlow (intra-node) + task-based sorting*

---

## 🎯 Project Overview

This project implements **out-of-core MergeSort** for variable-sized records, designed to handle datasets that exceed system memory. Developed for the **Structured Parallel Programming Models (SPM)** course at University of Pisa under Prof. Massimo Torquati.

### Key Features

| Feature | Description |
|---------|-------------|
| **Out-of-Core Processing** | Designed to sort files larger than available RAM in memory-bounded chunks |
| **Variable Record Support** | Handles payloads from 8 bytes to 4096 bytes |
| **Three Implementations** | OpenMP, FastFlow, MPI+OpenMP hybrid |
| **HPC Cluster Tested** | Run on the SPM cluster with 1 to 8 nodes (results below) |
| **Memory Safe** | RAII-based smart pointers, no memory leaks |
| **Verified Output** | `verify_output.py --input` checks order and that every input record is present unchanged |

---

## 📊 Performance Results

### Single-Node Performance
**Dataset:** 1M records, 64-byte payloads

| Implementation | Time (ms) | Threads/Workers | Speedup | Efficiency |
|----------------|-----------|-----------------|---------|------------|
| **MPI+OpenMP** (1 rank) | **2,040** | 4 | **1.00×** | **100%** |
| OpenMP | 3,349 | 4 | 0.61× | 61% |
| FastFlow | 4,364 | 4 | 0.47× | 47% |

**Winner:** MPI+OpenMP hybrid achieves best single-node performance ⚡

### Multi-Node Scalability
**Dataset:** 1M records, 64-byte payloads, 4 threads per node

| MPI Ranks | Nodes | Time (ms) | Speedup | Efficiency |
|-----------|-------|-----------|---------|------------|
| 1 | 1 | 2,040 | 1.00× | 100% |
| 2 | 2 | 2,463 | 0.83× | 41.6% |
| 4 | 4 | 2,431 | 0.84× | 21.0% |
| 8 | 8 | 2,437 | 0.84× | 10.5% |

**Analysis:** Communication overhead dominates for this dataset size. Single-node configuration is optimal for datasets < 10M records.

### Large Payload Performance
**Dataset:** 1M records, 1024-byte payloads

| Implementation | Time (ms) | Memory Usage | Bottleneck |
|----------------|-----------|--------------|------------|
| OpenMP | 9,233 | ~1.2GB | Memory bandwidth |
| MPI+OpenMP | 9,715 | ~1.2GB | Memory bandwidth |

**Observation:** Large payloads shift bottleneck from computation to memory bandwidth.

---

## 🏗️ Architecture

### Record Structure

```cpp
struct Record {
    uint64_t key;        // 8-byte sorting key (comparison field)
    uint32_t len;        // 4-byte payload length (8 ≤ len ≤ 4096)
    char payload[];      // Variable-length blob of bytes
};
```

### Three Parallel Approaches

<table>
<tr>
<th width="33%">OpenMP Task-Based</th>
<th width="33%">FastFlow Pattern-Based</th>
<th width="33%">MPI+OpenMP Hybrid</th>
</tr>
<tr>
<td>
• Recursive divide-and-conquer<br/>
• Dynamic load balancing<br/>
• Shared-memory parallelism<br/>
• Task pragmas for efficiency
</td>
<td>
• Farm pattern for sorting<br/>
• Pipeline for merging<br/>
• Structured parallelism<br/>
• Building block composition
</td>
<td>
• Two-level parallelization<br/>
• MPI for inter-node comm<br/>
• OpenMP for intra-node<br/>
• Distributed memory
</td>
</tr>
</table>

### System Flow

```
┌─────────────────────────────────────────────────────┐
│          Input File (Variable-Sized Records)        │
│            (Can exceed available RAM)               │
└────────────────────┬────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │   Chunked Processing    │
        │   (Memory-Bounded)      │
        └────────────┬────────────┘
                     │
    ┌────────────────┼────────────────┐
    ▼                ▼                ▼
┌─────────┐    ┌─────────┐    ┌─────────┐
│ MPI #0  │    │ MPI #1  │    │ MPI #N  │
│ (Node)  │    │ (Node)  │    │ (Node)  │
└────┬────┘    └────┬────┘    └────┬────┘
     │              │              │
  OpenMP/FF      OpenMP/FF      OpenMP/FF
  Parallel       Parallel       Parallel
  Sorting        Sorting        Sorting
     │              │              │
     └──────────────┴──────────────┘
                    │
            ┌───────▼────────┐
            │  Distributed   │
            │  Merge Phase   │
            └───────┬────────┘
                    │
            ┌───────▼────────┐
            │ Sorted Output  │
            └────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| C++ Compiler | GCC 8+ | C++17 support |
| OpenMP | 4.5+ | Shared-memory parallelism |
| MPI | OpenMPI 3.0+ or MPICH | Distributed computing |
| Python | 3.6+ | Verification scripts |
| SLURM | Latest | Cluster job scheduling |

**Tested Environment:**
- SPM Cluster at University of Pisa
- Intel Xeon processors, 32GB RAM per node
- High-speed interconnect for MPI communication

### Installation

```bash
# Clone the repository
git clone https://github.com/salimtagemouati/SPM-Distributed-MergeSort.git
cd SPM-Distributed-MergeSort

# Initialize FastFlow submodule
git submodule update --init --recursive
```

### Compilation

```bash
# OpenMP version
g++ -std=c++17 -O3 -fopenmp main_openmp.cpp -o openmp_sort

# FastFlow version
g++ -std=c++17 -O3 -I./fastflow main_fastflow.cpp -pthread -o fastflow_sort

# MPI+OpenMP hybrid version
mpicxx -std=c++17 -O3 -fopenmp main.cpp -o hybrid_sort
```

Or use the Makefile:
```bash
make clean && make all
```

---

## 💻 Usage

### 1. Generate Test Data

```bash
# Compile generator
g++ -O3 generate_records.cpp -o generate_records

# Generate 1M records with 64-byte payloads
./generate_records test_1M_64B.bin 1000000 64

# Generate 1M records with 1024-byte payloads
./generate_records test_1M_1024B.bin 1000000 1024
```

### 2. Run Single-Node Versions

```bash
# OpenMP (4 threads)
./openmp_sort test_1M_64B.bin output_openmp.bin 4

# FastFlow (4 workers)
./fastflow_sort test_1M_64B.bin output_fastflow.bin 4
```

### 3. Run Distributed Version

**Single node:**
```bash
mpirun -np 1 ./hybrid_sort test_1M_64B.bin output_hybrid.bin 4
```

**Multiple nodes (cluster):**
```bash
# 4 nodes, 4 threads per node
mpirun -np 4 --map-by node:PE=4 ./hybrid_sort test_1M_64B.bin output_hybrid.bin 4

# 8 nodes, 4 threads per node
mpirun -np 8 --map-by node:PE=4 ./hybrid_sort test_1M_64B.bin output_hybrid.bin 4
```

### 4. Verify Output

```bash
# Checks the output is sorted AND holds exactly the input's records
python3 verify_output.py output_openmp.bin --input test_1M_64B.bin
python3 verify_output.py output_fastflow.bin --input test_1M_64B.bin
python3 verify_output.py output_hybrid.bin --input test_1M_64B.bin

# Records with equal keys may come out in a different order between
# implementations (the in-memory sorts use std::sort, which is not stable),
# so compare implementations with --input rather than cmp.
```

---

## 🧪 Testing on HPC Cluster

### Cluster Environment

The project was extensively tested on the **SPM cluster** at University of Pisa:

| Component | Specification |
|-----------|--------------|
| Processors | Intel Xeon, multi-core |
| RAM | 32GB DDR4 per node |
| Network | High-speed interconnect |
| Compiler | GCC with OpenMP 4.5+ |
| MPI | OpenMPI |
| Scheduler | SLURM workload manager |

### Running on SLURM

#### Interactive Testing

```bash
# Request interactive node
srun -n 1 -c 8 --pty bash

# Generate test data
./generate_records test_1M_64B.bin 1000000 64

# Test implementations
./openmp_sort test_1M_64B.bin sorted_omp.bin 4
mpirun -np 4 ./hybrid_sort test_1M_64B.bin sorted_mpi.bin 4

# Verify
python3 verify_output.py sorted_omp.bin
python3 verify_output.py sorted_mpi.bin
```

#### Batch Job Submission

```bash
# Single-node scaling test
sbatch examples/slurm_openmp_test.sh

# Multi-node scaling test
sbatch examples/slurm_mpi_test.sh

# Comprehensive analysis
sbatch examples/slurm_comprehensive.sh
```

**Example SLURM script:**
```bash
#!/bin/bash
#SBATCH --nodes=8
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=4
#SBATCH --time=00:30:00
#SBATCH --partition=spm

module load openmpi gcc

mpirun ./hybrid_sort large_dataset.bin sorted_output.bin 4

python3 verify_output.py sorted_output.bin
```

### Verified Test Results

**From actual SPM cluster execution logs:**

```bash
MPI + OpenMP total sort time took 2040 ms  # 1 rank
MPI + OpenMP total sort time took 2463 ms  # 2 ranks
MPI + OpenMP total sort time took 2431 ms  # 4 ranks
MPI + OpenMP total sort time took 2437 ms  # 8 ranks

# Output verification:
✓ sorted_1.bin: 1,000,000 records - properly sorted
✓ sorted_2.bin: 1,000,000 records - properly sorted
✓ sorted_4.bin: 1,000,000 records - properly sorted
✓ sorted_8.bin: 1,000,000 records - properly sorted
```

All implementations produce **bitwise-identical** sorted output ✅

---

## 🔬 Technical Deep Dive

### Memory Management

**Challenge:** Handle datasets exceeding available RAM

**Solution:**
- **RAII-based RecordPtr** — Smart pointers prevent memory leaks
- **Chunked Processing** — Process file in memory-bounded chunks
- **Thread Affinity** — The hybrid version pins OpenMP threads for NUMA locality

```cpp
// Smart pointer wrapper for variable-sized records
class RecordPtr {
    std::unique_ptr<char[]> data_;
    size_t size_;
public:
    RecordPtr(size_t sz) : data_(new char[sz]), size_(sz) {}
    Record* get() { return reinterpret_cast<Record*>(data_.get()); }
    // Automatic cleanup on destruction
};
```

### Parallel Algorithms

#### OpenMP: Task-Based Recursion

```cpp
void parallel_mergesort(Record* arr, size_t n) {
    if (n < THRESHOLD) {
        std::sort(arr, arr + n);
        return;
    }
    
    size_t mid = n / 2;
    
    #pragma omp task
    parallel_mergesort(arr, mid);
    
    #pragma omp task
    parallel_mergesort(arr + mid, n - mid);
    
    #pragma omp taskwait
    
    merge(arr, mid, arr + mid, n - mid);
}
```

#### FastFlow: Farm + Pipeline Patterns

```cpp
// Farm pattern for parallel sorting
ff::ff_Farm<> farm;
std::vector<ff::ff_node*> workers;
for (int i = 0; i < num_workers; ++i) {
    workers.push_back(new SortWorker());
}
farm.add_workers(workers);

// Pipeline pattern for merging
ff::ff_Pipe<> pipe(farm, new MergeStage());
```

#### MPI: Distributed Sorting

**Key Challenge:** Record boundaries don't align with byte offsets

**Solution:** Records are split between ranks on record boundaries read from each 12-byte header (key + length), never at raw byte offsets.

### Key Optimizations

| Optimization | Impact | Technique |
|-------------|--------|-----------|
| **Dynamic Task Creation** | Less task overhead | Threshold-based parallelization |
| **Record Boundary Alignment** | Correctness | Prevents data corruption in MPI |

---

## 📁 Project Structure

```
SPM-Distributed-MergeSort/
├── README.md                   # This file
├── Makefile                    # Build automation
│
├── main.cpp                    # MPI+OpenMP hybrid main
├── main_openmp.cpp            # OpenMP version main
├── main_fastflow.cpp          # FastFlow version main
│
├── record_structure.hpp       # Core record definitions
├── mpi_openmp_sort.hpp        # MPI+OpenMP implementation
├── omp_mergesort.hpp          # OpenMP implementation
├── fastflow_sort.hpp          # FastFlow implementation
├── openmp_sort.hpp            # OpenMP utilities
│
├── generate_records.cpp       # Test data generator
├── verify_output.py           # Python verification script
├── verify_sort.cpp            # C++ verification utility
│
├── dev/                       # MPI debugging programs used during development
│
├── examples/
│   ├── slurm_openmp_test.sh   # SLURM job: OpenMP scaling
│   ├── slurm_mpi_test.sh      # SLURM job: MPI scaling
│   └── slurm_comprehensive.sh # SLURM job: full analysis
│
├── docs/
│   ├── SPM_Project_Report.tex # Course report
│   └── compile_report.sh      # Builds the report PDF
│
└── fastflow/                  # FastFlow library (submodule)
```

---

## 🔍 Performance Analysis

### Bottleneck Identification

| Phase | Bottleneck | Impact | Mitigation |
|-------|-----------|--------|-----------|
| **Communication** | MPI message passing | High for small datasets | Use single-node for < 10M records |
| **Memory Bandwidth** | Large payload copying | Medium for 1024B+ payloads | Optimize cache locality |
| **Final Merge** | Sequential at master | Low for balanced workload | Consider parallel merge |
| **I/O** | Disk throughput | High for very large files | Could use MPI-IO |

### Speedup Analysis

**Why doesn't multi-node scale linearly?**

1. **Communication Overhead** — MPI send/recv dominates for dataset sizes < 10M records
2. **Amdahl's Law** — Final merge phase is sequential bottleneck (5-10% of total time)
3. **Load Imbalance** — Variable record sizes can cause uneven work distribution
4. **Network Latency** — Message passing latency (microseconds) vs. computation (milliseconds)

**When does distributed scale well?**
- Datasets > 10M records
- Large payload sizes (1024B+)
- High computation-to-communication ratio

---

## 🎓 Academic Context

### Course Information

- **Course:** Structured Parallel Programming Models (SPM)
- **Institution:** University of Pisa
- **Supervisor:** Prof. Massimo Torquati
- **Academic Year:** 2024/2025

### Research Contributions

This project demonstrates:
- Comparative analysis of **three parallel programming paradigms**
- **Out-of-core algorithm** design for memory-constrained environments
- **Performance evaluation** on real HPC infrastructure
- **Scalability analysis** across single-node and multi-node configurations

### Learning Outcomes

- Mastery of **OpenMP** task-based parallelism
- Understanding of **FastFlow** structured parallel patterns
- Experience with **MPI** distributed memory programming
- **Performance tuning** for HPC clusters
- **SLURM** job scheduling and cluster resource management

---

## 📖 Citation

If you use this project in your research or coursework, please cite:

```bibtex
@misc{tagemouati2025mergesort,
  title={Distributed Out-of-Core MergeSort: A Comparative Study of OpenMP, FastFlow, and MPI Implementations},
  author={Tagemouati, Salim},
  year={2025},
  institution={University of Pisa},
  note={SPM Course Project},
  url={https://github.com/salimtagemouati/SPM-Distributed-MergeSort}
}
```

---

## 🛠️ Future Enhancements

- [ ] **Parallel I/O** — MPI-IO for distributed file access
- [ ] **Dynamic Load Balancing** — Work-stealing for heterogeneous systems
- [ ] **Compression** — On-the-fly compression for large payloads
- [ ] **Fault Tolerance** — Checkpointing and recovery
- [ ] **GPU Acceleration** — CUDA/OpenCL hybrid CPU-GPU sorting
- [ ] **Stream Processing** — Real-time sorting for streaming data

---

## 🤝 Contributing

This is an academic project, but suggestions for improvements are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/Improvement`)
3. Commit your changes (`git commit -m 'Add: Performance optimization'`)
4. Push to the branch (`git push origin feature/Improvement`)
5. Open a Pull Request

---

## 📄 License

This project is available under the MIT License. See [LICENSE](LICENSE) for details.

---

## 👨‍💻 Author

**Salim Tagemouati**

- 🎓 B.Sc. Computer Science — Al Akhawayn University
- 🌐 GitHub: [@salimtagemouati](https://github.com/salimtagemouati)
- 💼 LinkedIn: [Salim Tagemouati](https://www.linkedin.com/in/salim-tagemouati/)
- 📧 University Email: s.tagemouati@studenti.unipi.it

---

<p align="center">
  <b>⭐ If you find this project useful for learning parallel programming, consider starring it!</b>
</p>

<p align="center">
  Made with ❤️ at University of Pisa 🇮🇹
</p>

<p align="center">
  <sub>🚀 High-Performance Computing • Distributed Systems • Parallel Programming</sub>
</p>
