# PMTDHL: Parallel Multi-Criteria Tree Decomposition-Based Hub Labeling for Diversified Queries over Heterogeneous Road Networks

This repository contains the official implementation of the paper:
**PMTDHL: Parallel Multi-Criteria Tree Decomposition-Based Hub Labeling for Diversified Queries over Heterogeneous Road Networks**

## Overview
We propose PMTDHL, a parallel multi-criteria tree decomposition-based hub labeling framework optimized for heterogeneous road networks. It supports unified diversified queries including shortest path (SP), k-nearest neighbor (KNN), and local clustering coefficient (LCC) queries with high efficiency.

## Experimental Environment
- **CPU**: AMD Ryzen 9 7945HX (2.5 GHz, 16 cores, 32 threads)
- **Memory**: 32 GB RAM
- **OS**: Windows 11 64-bit
- **Compiler**: Microsoft Visual C++ 2026
- **Parallel Library**: OpenMP 2.0

## Datasets
Five real-world road networks are used in the experiments:
- ROMA
- COL
- NY
- FLA
- BAY

## How to Compile & Run
1. Open the project with Microsoft Visual Studio 2026.
2. Enable OpenMP support in project settings.
3. Build the solution in Release mode.
4. Run the executable with corresponding dataset paths.

## Performance Highlights
- Reduces treewidth by 8.79% compared with TDHL
- Reduces index size by 5.72%
- Reduces index construction time by 23.11%
- Accelerates intra-partition SP queries by 92.8%
- Accelerates cross-partition SP queries by 85.9%
- Accelerates KNN queries by nearly 95%
- Improves LCC query efficiency by 10–20%

## Citation
If you use this code in your research, please cite our paper.
