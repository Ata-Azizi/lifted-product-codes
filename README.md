# Bias tailored lifted product codes

> [!NOTE]
> Code rewritten and cleaned up in December 2026. AI assistance was used for code cleanup, debugging, and refinement of the notebook's Markdown documentation.

High rate quantum LDPC codes for Z biased qubits such as cat qubits. The notebook builds quasi-cyclic lifted product (LP) codes from small protographs over $\mathbb{F}_2[x]/(x^L-1)$, computes their distances exactly with Z3, applies bias tailoring by local Hadamards, and compares the CSS and tailored codes with BP-OSD under biased noise.

It continues [asymmetric-css-codes](https://github.com/Ata-Azizi/asymmetric-css-codes) (the hypergraph product is the $L = 1$ case) and uses the noise model of [biased-noise-qec](https://github.com/Ata-Azizi/biased-noise-qec).

Notebook: [`lifted_product_codes.ipynb`](lifted_product_codes.ipynb) (saved with outputs).

## What it does

- Polynomials and circulants: products, commutativity and $a^* \leftrightarrow$ transpose, checked.
- Lifted product $H_X = [A \otimes I \mid I \otimes B^*]$, $H_Z = [I \otimes B \mid A^* \otimes I]$, with $H_X H_Z^T = 0$ checked; $k$ from GF(2) ranks; paired logical operators.
- Exact $d_X$, $d_Z$ with Z3 (XOR constraints and a cardinality bound). Every Z3 witness is checked directly, and the search is cross checked by brute force on a small code.
- Bias tailoring: Hadamard on all qubits of the second block; symplectic commutation of stabilizers and logicals checked; distances against pure Z and pure X noise.
- Code capacity BP-OSD (`ldpc`, OSD-CS order 7) on the symplectic check matrix, $\eta = 1, 100, 10^4$.

## Results ($L = 7$)

| protograph | $[[n,k,d]]$ | rate | $d_Z^\infty$ CSS → tailored |
|---|---|---|---|
| 2×3, monomials | [[91,11,5]] | 0.12 | 5 → 6 |
| 2×3, some weight 2 entries | [[91,7,7]] | 0.077 | 7 → 8 |

A $d = 7$ rotated surface code needs 49 data qubits per logical qubit, so 343 for seven.

BP-OSD on [[91,7,7]], logical error (any of the 7 logical qubits), $10^4$ shots per point:

| $p$ | η = 1 CSS / tailored | η = 100 CSS / tailored | η = 10⁴ CSS / tailored |
|---|---|---|---|
| 0.02 | 8e-4 / 9e-4 | 3.1e-3 / 1.0e-3 | 2.6e-3 / 7e-4 |
| 0.04 | 0.017 / 0.011 | 0.046 / 0.0085 | 0.049 / 0.010 |
| 0.06 | 0.086 / 0.057 | 0.19 / 0.033 | 0.19 / 0.035 |
| 0.10 | 0.42 / 0.31 | 0.64 / 0.19 | 0.65 / 0.18 |

Tailoring raises the pure noise distance only by one here, but under strong bias it lowers the BP-OSD logical error by a factor of about 3 to 6. The small gain at $\eta = 1$ is a decoder effect (Y correlations are ignored differently in the two bases), not a property of the codes.

## Running it

```
pip install numpy scipy ldpc z3-solver matplotlib jupyter
jupyter notebook lifted_product_codes.ipynb
```

About one minute; seed is fixed.

## Limitations

- Small codes ($n = 91$), protographs found by a short random search, not optimized.
- Code capacity noise only; no syndrome extraction circuits, no measurement errors, no hardware scheduling.
- BP-OSD treats X and Z parts independently; a decoder that uses Y correlations could change the η = 1 comparison.
- Only one tailoring choice (Hadamard on the second block).

## References

- P. Panteleev, G. Kalachev, *Degenerate quantum LDPC codes with good finite length performance*, Quantum 5, 585 (2021). [arXiv:1904.02703](https://arxiv.org/abs/1904.02703)
- J. Roffe, L. Z. Cohen, A. O. Quintavalle, D. Chandra, E. T. Campbell, *Bias-tailored quantum LDPC codes*, Quantum 7, 1005 (2023). [arXiv:2202.01702](https://arxiv.org/abs/2202.01702)
- D. Ruiz, J. Guillaud, A. Leverrier, M. Mirrahimi, C. Vuillot, *LDPC-cat codes for low-overhead quantum computing in 2D*, Nat. Commun. 16, 1040 (2025). [arXiv:2401.09541](https://arxiv.org/abs/2401.09541)
- J. Roffe, D. R. White, S. Burton, E. T. Campbell, *Decoding across the quantum LDPC code landscape*, Phys. Rev. Research 2, 043423 (2020). [arXiv:2005.07016](https://arxiv.org/abs/2005.07016)
