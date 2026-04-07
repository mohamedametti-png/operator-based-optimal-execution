# operator-based-optimal-execution
# Optimal Execution with Cross-Impact

This project implements a multi-asset optimal execution model with transient cross-impact, based on the paper:

**"Optimal Portfolio Choice with Cross-Impact Propagators"**  
by *Eduardo Abi Jaber, Eyal Neuman, and Sturmius Tuschmann*.

---

## Overview

We study a continuous-time optimal execution problem where an investor trades multiple assets under:

- **Temporary impact** (instantaneous execution costs),
- **Transient cross-impact** (market impact with memory across assets),
- **Deterministic predictive signals**,
- **Portfolio risk constraints** (quadratic penalty).

The objective is to determine optimal trading strategies that balance:
- signal exploitation,
- execution costs,
- and risk.

---

## Mathematical Framework

The investor controls the trading rate \( u_t \in \mathbb{R}^N \), with inventory:

\[
X_t = X_0 + \int_0^t u_s \, ds.
\]

The unaffected price process is:

\[
P_t = A_t + M_t,
\]

where:
- \( A_t \) is a deterministic signal,
- \( M_t \) is a martingale noise.

The optimal strategy is obtained from an operator equation:

\[
u^*(t) = (D^{-1} g)(t),
\]

which is discretized into a linear system:

\[
D_n u_n = g_n.
\]

---

## Numerical Method

We implement a **Nyström discretization** of the operator formulation:

- Time grid: \( 0 = t_0 < \cdots < t_n = T \)
- Construction of:
  - the signal vector \( g_n \),
  - the operator matrix \( D_n \),
- Solution via linear system inversion.

The operator includes:
- temporary impact (\( \Lambda \)),
- transient cross-impact via a kernel \( \phi \),
- risk through the covariance matrix \( \Sigma \).

---

## Key Features

- Multi-asset optimal execution
- Several impact kernels:
  - No-transient (baseline)
  - Exponential decay
  - Fractional (power-law memory)
- Correlated assets via covariance matrix \( \Sigma \)
- Cross-impact via matrix \( C \)
- Full implementation of the operator-based solution

---

## Main Results

The experiments highlight the following effects:

- **Transient impact smooths trading strategies**  
  → stronger memory leads to more gradual execution.

- **Correlation couples the assets through risk**  
  → trading decisions become interdependent.

- **Cross-impact introduces execution coupling**  
  → trading one asset affects the cost of trading another.

- **Round-trip strategies may emerge**  
  → assets with zero initial position can be used for execution purposes.

---

## Repository Structure
optimal-execution-cross-impact/
│
├── cross_impact_study.ipynb
├── README.md
└── requirements.txt
