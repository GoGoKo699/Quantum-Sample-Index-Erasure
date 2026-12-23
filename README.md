# Quantum Sample Index Erasure

**How much coherence can we recover from a limited supply of quantum examples?** If one value is missing from a million, preparing a uniform state on the entire range already gives fidelity near one. Recovering half of the remaining error still takes a number of copies proportional to the number of addresses. With fewer copies a collective operation can outperform independent attempts.

An injection $`f:[N]\to[M]`$ supplies copies of

```math
|a_f\rangle=\frac1{\sqrt N}\sum_{x=1}^N|x\rangle|f(x)\rangle.
```

The requested output is the pure coherent image

```math
|s_f\rangle=\frac1{\sqrt N}\sum_{x=1}^N|f(x)\rangle.
```

Tracing out the address gives an ordinary mixture of values. The task requires the cross terms between distinct values as well.

## How much do the examples add?

Write $`p=N/M`$ for the best fidelity without examples and $`q=1-p`$ for the remaining error. Fidelity is the probability of passing a projection onto the target. For **every** $`M>N`$, recovering any fixed fraction $`0\lt f\lt1`$ of that error costs $`\Theta_f(N)`$ copies. At $`M=N`$ the target is known exactly.

The [optimal gain](science/fidelity_gain.md) with $`1\le k\le N/8`$ copies, writing $`x=k/N`$, is

```math
F_k-p\asymp q\left[x+\sqrt{px}\min\{1,k/\sqrt N\}\right].
```

Here the two sides agree up to absolute factors, for both average and worst-case fidelity. Independent attempts with a uniform fallback give the first term. [Pairing neighboring counts of distinct addresses](science/coherent_pairing.md) lets the two amplitudes interfere. For $`M=2N`$ and $`k\asymp\sqrt N`$ the gain rises from order $`N^{-1/2}`$ to order $`N^{-1/4}`$.

## Fixed accuracy for large ranges

Let $`N\ge64`$ and $`M\ge N^4`$. Every processor achieving mean target fidelity at least $`2/3`$ over uniformly random injections requires more than $`N/32`$ source copies. The lower bound permits arbitrary joint quantum operations, unlimited auxiliary memory, adaptive measurements, and function-dependent discarded garbage.

A known projection of one address register onto its uniform state succeeds with probability $`1/N`$ and gives the exact target. At most $`\lceil N\log(1/\varepsilon)\rceil`$ attempts give unconditional half-trace error at most $`\varepsilon`$, including every failed attempt. Thus, at fixed accuracy in the stated range regime, the optimal specimen cost is $`\Theta(N)`$.

| Access to the unknown function | Fixed-accuracy cost | Attribution and qualification |
|---|---:|---|
| Supplied coherent graph-state copies | $`\Theta(N)`$ specimens | Linear copy lower bound developed here; upper by known index projection |
| Reversible function-evaluation oracle | $`\Theta(\sqrt N)`$ queries | Established index-erasure theorem [AMRR11, LR22] |
| Preparation unitary and its inverse | $`\Theta(\sqrt N)`$ queries in the worst case over completions | Amplitude-amplification upper and an explicit reduction to the established oracle lower bound |

The [precise theorem](science/model.md) distinguishes fidelity from half trace distance. The [resource account](science/resources.md) states preparation, known gates, memory, failure and precision costs, and explains why a specially informative source-unitary completion need not be hard. No QRAM or free function table is supplied.

## Run the specimen algorithm

1. **Take one fresh graph-state copy.** Apply the inverse of the known uniform-state preparation to its address register. For a power-of-two address count, this is a Hadamard on each address qubit after known relabeling. Otherwise use the [known interval circuit](science/construction.md#controls-and-memory) compiled from the address count. Leave the value register untouched.
2. **Measure the address in the computational basis.** On the all-zero outcome, send out the value register unmeasured. It is the exact coherent image in the ideal circuit. On any other outcome, discard the failed specimen and try a new one.
3. **Enforce the copy budget.** Stop when an attempt succeeds or the stated cap is reached. If all attempts fail, return the uniform state on the range. Count every acquisition, including failures. The streaming circuit holds one specimen at a time, with separate costs for the known address gates, any work qubits and finite-precision synthesis. [Attempts, fallback and memory](science/construction.md#a-bounded-unconditional-output)

If the interface supplies a [preparation circuit and its inverse](science/resources.md#source-circuits-and-arbitrary-completions), amplify the same known address-success subspace using the source reflection. Charge one forward and one inverse call per source reflection. The [evaluation-oracle comparison](science/resources.md#ordinary-evaluation-access) uses the established coherent search and uncomputation algorithm.

## Why collective processing cannot remove the bottleneck

The [general proof](science/fidelity_gain.md) bounds the chance of leaving a matching pair of symmetry sectors and resolves what happens when one range value is marked. It keeps track of the size of the missing fraction even when only a single value is absent.

The separate [large-range proof](science/copy_lower_bound.md) compares representation sectors of the source and target Gram matrices. A new tuple-harmonic calculation shows that a sublinear supply of graph-state copies retains almost all its weight in matching domain/range sectors. An accurate coherent image, even with arbitrary garbage, has little weight there. Finite hook bounds and an elementary hypergeometric image-overlap tail make the contradiction uniform at a linear copy cutoff.

The injection-space representation theory and the oracle theorem are inherited foundations. [Related work](references/RELATED_WORK.md) identifies the added specimen result and explains why generic unknown-state projection or unitary-program lower bounds do not directly imply it for this positive classical encoding.

## Read the science

| Question | Authoritative account |
|---|---|
| What is supplied, requested and optimized? | [Model and theorem](science/model.md) |
| How are all failures and the output error accounted for? | [Matching construction](science/construction.md) |
| How does fidelity depend on range and budget? | [Optimal gain](science/fidelity_gain.md) and [coherent pairing](science/coherent_pairing.md) |
| Why do copies retain matching harmonic weight? | [Input harmonics](science/input_harmonics.md) |
| Why can arbitrary output garbage not repair the mismatch? | [Output harmonics](science/output_harmonics.md) |
| How does the mismatch imply a linear copy bound? | [Approximation and lower bound](science/copy_lower_bound.md) |
| What do circuits, source acquisition and memory cost? | [Resources](science/resources.md) |
| What does the separation mean, and where does it stop? | [Interpretation](science/interpretation.md) |

The [science overview](science/README.md) connects these pages. The [retrieval guide](llms.txt) maps reader questions to the same authoritative routes.

## Learn the project

The selected educational anchor is Andrew M. Childs’ *Lecture Notes on Quantum Algorithms*, **17 April 2025**. The [learning route](learning/README.md) identifies the relevant sections without requiring the whole notes first. A [source-to-project bridge](learning/bridge.md) connects oracle algorithms to the specimen model and supplies the missing channel and harmonic ideas. The [30-milestone map](learning/milestones.md) builds from individual states and operations to the full proof and its boundaries.

## Reproduce the finite checks

Use Python 3.10 or later; the suite needs only its standard library.

```bash
python3 verification/run_all.py --check
```

The [verification guide](verification/README.md) describes exact rational checks, coherent interference, finite-field rank diagnostics, tested dimensions and limitations. The analytical asymptotic claim rests on the proof, not on agreement of small examples.

## Scope

The uniform result concerns fidelity gain. The explicit fixed-error constant and the comparison with executable oracles above use the large-range promise. A sharp vanishing-error law and optimal heralded-success frontier remain open here.

The comparison separates two quantum input interfaces. It establishes no application-level classical-versus-quantum runtime advantage, hardware crossover or thermodynamic erasure cost. Source copies and executable oracles must each be physically supplied and charged.

## Purpose and contact

This repository serves as a record of the work and a guide for the author’s self-directed learning. For discussion or potential collaboration, please contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).

