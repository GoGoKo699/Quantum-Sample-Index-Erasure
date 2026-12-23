# A fidelity bound for every image size

A uniform state on the entire range already has squared fidelity $`p=N/M`$. If just one value is missing, any fixed error tolerance eventually accepts this answer without data. How much of the remaining error $`q=1-p`$ can the data remove?

Let $`F_k`$ be the best mean fidelity over uniform injections in the [copy model](model.md). Randomly permute the addresses and values on every input in the same way and undo the value permutation on the output. Transitivity gives the original mean fidelity on **each** injection, so optimal worst-case and mean fidelities agree. The average target projector has eigenvalue $`p`$ in the uniform direction and $`q/(M-1)`$ in every perpendicular direction by symmetry. In particular $`F_0=p`$ for $`M>N`$.

## Theorem

For $`M>N`$ and $`1\le k\le N/8`$ put $`x=k/N`$. With absolute comparison constants,

```math
F_k-p\asymp q\left[x+\sqrt{px}\min\{1,k/\sqrt N\}\right].
```

For $`k\ge N/8`$ the gain has order $`q`$. Indeed, [independent projection](construction.md) with uniform fallback gains exactly

```math
q\left[1-(1-1/N)^k\right].
```

Thus for any fixed $`0\lt f\lt 1`$, fidelity $`p+fq`$ costs $`\Theta_f(N)`$ copies uniformly over $`M>N`$. The gain bound vanishes relative to $`q`$ for $`k=o(N)`$. Conversely $`\lceil N\log(1/(1-f))\rceil`$ copies suffice. At $`M=N`$ there is no remaining error.

Below we prove the converse. [Coherent pairing](coherent_pairing.md) gives the matching algorithm. The [large-range proof](copy_lower_bound.md) supplies a separate explicit constant at fidelity $`2/3`$.

## 1. What the input retains

Use the [distinct-tuple decomposition and deletion identity](input_harmonics.md). A tuple of $`k`$ addresses has $`r`$ distinct entries with probability $`w_r`$. The normalized input Gram is the mixture with these weights of the normalized Grams of the distinct-tuple states $`\Phi_f^{(r)}`$. Isotypic probabilities may be computed on the physical states by intertwining.

Write the domain and range diagrams as $`(N-\ell,\nu)`$ and $`(M-j,\theta)`$. Their tails obey $`\nu\subseteq\theta`$ and $`\ell\le j\le r`$ by the horizontal-strip condition and the tuple degrees. Let $`\Pi_k`$ project onto the equal-tail pairs through level $`k`$. We claim the following bound on the probability $`\eta`$ of its complement in the input Gram state.

```math
\eta\le \frac{M-N}{M-2k}\frac{k}{N-2k+1}
\le \frac{16}{9}qx .
```

To see where $`q`$ enters, write $`B_s=\binom s2 I-C_s`$ for the deficit of the transposition sum on $`s`$ symbols. On each distinct tuple the diagonal of $`B_s`$ is $`\binom s2-\binom{s-r}2`$. Both marginals of the physical tuple state are diagonal on distinct tuples. Thus

```math
\mathbb E_r(B_M-B_N)=(M-N)r.
```

On an equal-tail pair the difference of eigenvalues is $`(M-N)\ell`$ by the content formula. To reach the actual range diagram, move $`j-\ell`$ first-row boxes to its tail in Young-diagram order. Each lost first-row content is at least $`M-k`$ and each new content at most $`k`$. Consequently

```math
(M-2k)\Pr_r(j>\ell)
\le (M-N)\mathbb E_r(r-\ell).
```

The domain deletion sum has mean $`r`$ by its diagonal and eigenvalue at least $`(r-\ell)(N-2r+1)`$ by the deletion identity. Substitute this estimate, then average over $`r`$. This proves the leakage bound while retaining the factor that tends to zero for dense images.

## 2. Resolve one marked output value

Let $`L=(M)_N`$ count injections. As in [output harmonics](output_harmonics.md), write the target Gram as $`H=pJ+qQ`$ with $`J`$ all ones. For every positive semidefinite garbage Gram *T* of trace $`L`$ we show

```math
\mathrm{Tr}\left[\Pi_k(H\circ T)/L\right]\le a,\qquad a=p+4qx.
```

Averaging over both permutation groups preserves the trace and makes the diagonal of *T* constant. Multiplicity-freeness reduces the calculation to a single normalized primitive Gram. The $`J`$ term contributes at most $`p`$. Tensoring features with the centered target preserves the domain diagram, so only its own equal-tail partner can contribute to the $`Q`$ term. A domain level above $`k`$ contributes zero.

### Same equal-tail block

Fix the domain diagram $`\lambda=(N-\ell,\nu)`$ and its partner $`\mu=(M-\ell,\nu)`$. Let $`E`$ be the joint projector and $`D`$ its rank. Let $`Z_y`$ multiply each injection coordinate by the indicator that its image contains $`y`$. The centered target Gram is the average over $`y`$ of the outer products of the centered indicators divided by $`pq`$. Indeed the average product of two uncentered indicators is the intersection size divided by $`M`$. Thus the transition back to the same block is

```math
\frac{\mathrm{Tr}[(E Z_y E-pE)^2]}{D p q}.
```

All values of $`y`$ give the same answer. The compression commutes with the domain group and the subgroup fixing $`y`$. By [Young branching and the injection decomposition](../references/RELATED_WORK.md), restriction of this block splits without multiplicity, once per removable corner of $`\mu`$.

On each tail removal the compression is the identity. Indeed, $`I-Z_y`$ projects onto the injections into the other $`M-1`$ values. Its range cannot contain that restricted pair because deleting a tail box leaves a diagram that no longer contains $`\lambda`$. On the first-row removal the compression is scalar. With $`d_\rho`$ denoting diagram dimension, the fraction of the block on tail removals is

```math
w=1-\frac{d_{(M-1-\ell,\nu)}}{d_\mu}.
```

Trace mean $`p`$ follows by transitivity, forcing the remaining scalar to be $`(p-w)/(1-w)`$. Substitution gives the **exact** return probability

```math
\frac{wq}{p(1-w)}.
```

Write the [first-row hook correction](output_harmonics.md) as

```math
P_s=\prod_{c=1}^{\nu_1}
\left(1+\frac{\nu'_c}{s-\ell-c+1}\right).
```

For the empty tail take the product as one. On $`[M-1,M]`$ the absolute derivative of its logarithm is at most $`\ell/(M-2\ell)^2`$. The dimension ratio is $`(1-\ell/M)P_M/P_{M-1}`$. Hence

```math
w\le\frac{\ell}{M}+\frac{\ell}{(M-2\ell)^2}
\le \frac{5\ell}{4M}.
```

Here $`M>N\ge8`$ and $`\ell\le N/8`$. This bounds the return probability by $`2k/N`$.

### A different range block

A nonzero transition must come from moving one box. Indeed, the standard representation is contained in the permutation representation. Tensoring by the latter amounts to restricting to the point stabilizer and inducing back. This follows by splitting the tensor space into one fiber per value, with the stabilizer acting on the corresponding fiber. Branching removes then adds a corner. Since any admissible tail must contain $`\nu`$, the only different possibility adds one tail box at the expense of the first row.

The [reverse-transition identity](output_harmonics.md) bounds the desired transition by the ratio of the smaller block dimension to the larger. The hook formula bounds that ratio by

```math
\frac{\ell+1}{M-\ell}
\exp\left(\frac{\ell+1}{M-2\ell-1}\right)
\le \frac{4k}{M}.
```

Indeed the tail dimension cannot decrease on adding a box, the old correction is at least one, and the logarithm of the new correction is at most the exponent shown. For the last inequality use $`\ell+1\le2k`$, $`M-\ell\ge7M/8`$ and $`M-2\ell-1\ge5M/8`$. This completes the output estimate.

## 3. Keep the occupancy penalty

An average over domain permutations at fixed image leaves the target unchanged. It removes the input cross terms between inequivalent domain representations. We may therefore analyze two orthogonal groups separately, domain level $`\ell=k`$ and levels $`\ell\lt k`$. Their probabilities are independent of the injection by covariance. Intertwining identifies each conditional Gram with the corresponding normalized compression. In particular the top group has zero leakage since $`\ell\le j\le k`$. For the lower group, of weight $`W`$,

```math
W\le \min\left\{1,\frac{\binom{k}{2}}N+\frac{k}{N-k+1}\right\}.
```

The first summand pays for any repeated address. If there are no repeats the [top-domain estimate](input_harmonics.md) gives the second. This separation keeps all coherence **within** each domain group. Measuring the number of distinct addresses could destroy useful information.

For a nonempty group, use a common isometric implementation of the processor and form the [purified label sum](copy_lower_bound.md) $`\Xi`$ of the conditional outputs. Project its physical output onto the target controlled by the mathematical injection label. Normalize the projected sum as a whole. Its overlap with $`\Xi`$ is $`\sqrt{F_{\rm group}}`$, since its squared norm before normalization is the group's mean fidelity. Zero fidelity needs no estimate. The projected state's reduced Gram has precisely the form in Section 2, up to transpose. The garbage vectors may have different norms but their squared norms sum to $`L`$. The projectors are real.

Write $`z\in[0,1]`$ for source leakage in this group and $`\tau\in[0,a]`$ for the projected state's probability inside $`\Pi_k`$. Cauchy–Schwarz in the two orthogonal pieces gives

```math
\begin{aligned}
F_{\rm group}
&\le\left(\sqrt{(1-z)\tau}+\sqrt{z(1-\tau)}\right)^2\\
&\le a+2\sqrt{a(1-a)z}+z .
\end{aligned}
```

For $`z\le1-a`$ the first bound is maximized by taking the largest allowed value of the projected probability. For greater leakage the last expression exceeds one. Use $`z=0`$ on the top group and $`z=\eta/W`$ on the lower group if present. Thus

```math
F_k\le a+2\sqrt{a(1-a)W\eta}+\eta .
```

Finally $`1-a\le q`$, $`\sqrt a\le\sqrt p+2\sqrt x`$ and $`\sqrt W=O(\min\{1,k/\sqrt N\})`$. Together with Section 1 this proves the upper half of the theorem. The next step is to [realize the cross term](coherent_pairing.md).
