## Mark Vladimir Prizmic

**Independent researcher: open problems in combinatorics and number theory, especially OEIS conjectures, and historical cryptography.**

I work on conjectures recorded in the [OEIS](https://oeis.org) and in recent papers, and I decipher diplomatic cipher letters from the 15th to the 20th century. Every result comes with a written argument and a script that checks it.

**At a glance:** about 350 OEIS conjectures settled · [16 disproved](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/docs/disproved.md) · [15 OEIS misprints found](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/docs/errata.md) · 48 cipher decipherments with Zenodo DOIs

### Selected results

1. **Poonen's conjecture, period 6:** no rational number has exact period 6 under x ↦ x² + c. Stoll's conditional theorem made unconditional using the Lean theorems of constantterm/gln and OpenAI (unrefereed), with L'''(J,1) = 0.836013594… certified by ball arithmetic. [Paper](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/paper/poonen_period6.pdf) · [alphaXiv](https://www.alphaxiv.org/abs/2612.rational-6-cycles-quadratic-polynomials) · [Zenodo](https://doi.org/10.5281/zenodo.25755294)
2. **[A333593](https://oeis.org/A333593):** full proof of Bala's supercongruence a(mp^r) ≡ a(mp^{r−1}) (mod p^{3r}), and of his two-parameter family. [Paper](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/paper/a333593_supercongruence.pdf)
3. **[A286885](https://oeis.org/A286885):** Sun's conjecture that every 6n+1 is x² + 3y² + 54z², proved using the Lean proofs of GRH by Alpöge and of RH for elliptic curves by OpenAI, and verified independently to 2.1·10¹². [Paper](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/paper/a286885_ternary_grh.pdf)
4. **[A343093](https://oeis.org/A343093):** proof of Bala's conjectured generating function for rooted toroidal maps without isthmuses. [Repository](https://github.com/markprizmic1-source/isthmus-free-toroidal-maps)
5. **[A006717](https://oeis.org/A006717) / [A003111](https://oeis.org/A003111):** new terms, the transversal counts of the cyclic Latin squares of orders 27 and 29. [Repository](https://github.com/markprizmic1-source/cyclic-latin-transversals)
6. **Wiener index of graphs:** a counterexample (cubic, n = 36, SAT-verified) to the Knor–Škrekovski–Tepeh conjecture that Wiener-minimal regular graphs have minimum diameter, and their acyclicity conjecture for minimum Wiener orientations proved for subcubic graphs of girth ≥ 5. [Preprints](https://github.com/markprizmic1-source/preprints#mathematics-and-science-projects)
7. **[A244973](https://oeis.org/A244973):** Sun's (pn)³ supercongruence for all n; the last step uses Coleman integration. [Write-up](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/notes/a244973_full_proof.md)

### Repositories

| Repository | What it contains |
|---|---|
| [**oeis-conjecture-proofs**](https://github.com/markprizmic1-source/oeis-conjecture-proofs) | Proofs, counterexamples and corrections for several hundred OEIS conjectures, sorted by area, with typeset papers and a page of [conjectures disproved](https://github.com/markprizmic1-source/oeis-conjecture-proofs/blob/main/docs/disproved.md) |
| [**isthmus-free-toroidal-maps**](https://github.com/markprizmic1-source/isthmus-free-toroidal-maps) | Proof of the conjectured generating function for [A343093](https://oeis.org/A343093) |
| [**cyclic-latin-transversals**](https://github.com/markprizmic1-source/cyclic-latin-transversals) | New terms of [A006717](https://oeis.org/A006717) and [A003111](https://oeis.org/A003111): paper, code and data |
| [**greedy-consecutive-sums**](https://github.com/markprizmic1-source/greedy-consecutive-sums) | Greedy sequences avoiding consecutive sums: the uniform bound and equality runs of [A394676](https://oeis.org/A394676), and the Fibonacci layers of [A242364](https://oeis.org/A242364) |
| [**preprints**](https://github.com/markprizmic1-source/preprints) | Graph-theory preprints (Wiener orientations, the diminished Sombor index, Wiener-minimal regular graphs), partial results on Erdős Problem #195, and a mirror of every Zenodo record |

### Historical cryptography

Decipherments and editions of 48 cipher letters and codes, from a 1428 Malatesta letter to Porfirio Díaz's telegraph code. Each is published on [Zenodo](https://zenodo.org/search?q=creators.name%3APrizmic) with a DOI and mirrored in [preprints](https://github.com/markprizmic1-source/preprints#historical-cryptography-48).

### How this work is done

Much of it is computer-assisted, with Claude (Anthropic) as a research assistant. Each claim is checked by a script in the same repository. Before a result is called new, it is checked against the OEIS entry, [open-math-agents](https://github.com/lefttosolve2/open-math-agents) and the literature; when someone proved it first, they are credited and the result is listed as an independent proof. None of this has been refereed unless stated otherwise.

**Contact:** markvprizmic@alumni.ucla.edu · [Zenodo](https://zenodo.org/search?q=creators.name%3APrizmic)
