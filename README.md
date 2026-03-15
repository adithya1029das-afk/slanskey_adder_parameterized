# Parameterized Sklansky Adder (Verilog)

This project implements a **Sklansky Prefix Adder** in Verilog HDL. The design was initially developed for an **8-bit adder** and later extended into a **generalized parameterized architecture supporting N-bit addition**.

The goal of this project is to explore **high-speed parallel prefix adders** used in modern digital systems and understand how carry computation can be optimized using prefix tree structures.

---

## Overview

The **Sklansky Adder** is a parallel prefix adder that computes carries using a tree-based structure.  
It reduces the carry propagation delay compared to ripple carry adders by performing carry generation in parallel.

Key characteristics:

- Logarithmic carry computation delay
- Parallel prefix carry generation
- Suitable for high-performance digital arithmetic units

---

## Project Development

### 1. 8-bit Sklansky Adder
The initial implementation focused on designing and verifying an **8-bit Sklansky adder**.

Steps involved:
- Generate and Propagate signal generation
- Prefix carry computation using the Sklansky tree structure
- Sum calculation using generated carries
- Functional verification using a testbench

### 2. Generalized N-bit Sklansky Adder
After verifying the 8-bit design, the architecture was extended to support **parameterized bit widths**.

Features:
- Parameterized module design
- Supports configurable bit widths (N)
- Scalable prefix carry computation
- Reusable design for wider datapaths
parameter N = 8,16,32;
