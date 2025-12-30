# libtrigonomatrix: Cyclotomic Resonance Theory (CRT)

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![Python Version](https://img.shields.io/badge/python-3.9%2B-blue)]()

**libtrigonomatrix** is a research framework and computational library designed to explore **Cyclotomic Resonance Theory (CRT)**. It focuses on the spectral analysis of *Trigonomatrices*—complex vector spaces where prime number gaps are encoded into the eigenvalues of matrices defined by trigonometric shears.

---

## 📋 Abstract

Standard analytic number theory operates primarily on the integers $\mathbb{Z}$. CRT proposes a mapping of integers into a spectral matrix domain. The central object is the **Canonical Trigonomatrix**, where elements are determined by trigonometric functions of integer sequences modulo $n$, with a specific "phase shear" introduced by Primorial denominators.

This library provides tools to generate these matrices, compute their *Harmonic Determinants*, and test the *Spectral Gap Conjecture*.

---

## 📐 The Master Equation

The core governing law of this framework is the **Cyclotomic Trace Identity**. It connects the spectral density of the matrix to the Riemann Zeta function and the distribution of prime powers.

$$
\lim_{N \to \infty} \oint_{\partial \Omega} \frac{\text{Tr}\left( \mathcal{T}_N(\mathbb{P}) \cdot \left[ z\mathbf{I} - \mathcal{T}_N(\mathbb{P}) \right]^{-1} \right)}{z^s} \, dz = \frac{\zeta(s)}{\zeta(2s)} \sum_{n=1}^{\infty} \frac{\Lambda(n) \cdot \chi_{\Phi}(n)}{n^s}
$$

### Variable Definitions
* **$\mathcal{T}_N(\mathbb{P})$**: The Canonical Trigonomatrix of dimension $N$.
* **$[z\mathbf{I} - \mathcal{T}]^{-1}$**: The Resolvent Operator (Green's function).
* **$\Lambda(n)$**: The Von Mangoldt function (detects prime powers).
* **$\chi_{\Phi}(n)$**: The Cyclotomic Character (accounts for phase shear discrepancy).

---

## ⚙️ Core Definitions

### 1. The Canonical Trigonomatrix
For a strictly increasing sequence of integers $S$ (e.g., the primes), the matrix $\mathcal{T}_n(S)$ is defined as:

$$
[\mathcal{T}_n]_{jk} = \cos\left( \frac{2\pi s_j s_k}{n} \right) + i \sin\left( \frac{2\pi s_j s_k}{P_n} \right)
$$

Where $P_n$ is the $n$-th Primorial ($p_n \#$). The distinct denominators ($n$ vs $P_n$) create the necessary tension to filter composite numbers from the spectrum.

### 2. The Harmonic Determinant
A specialized operator for evaluating system stability:

$$
\det_{\Phi}(\mathcal{T}_n) = \sum_{\sigma \in S_n} \text{sgn}(\sigma) \prod_{j=1}^n \left( [\mathcal{T}_n]_{j\sigma(j)} \cdot e^{-i \theta_j} \right)
$$

---

## 🚀 Installation & Usage

### Prerequisites
* Python 3.9+
* NumPy / SciPy

### Basic Implementation

```python
import numpy as np
from scipy.special import factorial

def primorial(n):
    # Simplified placeholder for P_n
    primes = [2, 3, 5, 7, 11, 13, 17, 19] # sequence extension required
    result = 1
    for i in range(n):
        result *= primes[i]
    return result

def generate_trigonomatrix(n, sequence):
    """
    Generates the Canonical Trigonomatrix T_n.
    """
    T = np.zeros((n, n), dtype=complex)
    Pn = primorial(n)
    
    for j in range(n):
        for k in range(n):
            term = sequence[j] * sequence[k]
            real_part = np.cos((2 * np.pi * term) / n)
            imag_part = np.sin((2 * np.pi * term) / Pn)
            T[j, k] = real_part + 1j * imag_part
            
    return T
