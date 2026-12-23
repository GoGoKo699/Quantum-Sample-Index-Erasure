# Turning collisions into fidelity

Suppose $`M=2N`$ and $`k`$ is of order $`\sqrt N`$. Independent projections improve on fidelity $`1/2`$ by order $`N^{-1/2}`$. We can gain order $`N^{-1/4}`$ by preserving the relative amplitude between two possibilities, a repeated address and an extra distinct address.

Here is the construction for $`M>N`$ and $`1\le k\le N/8`$. Use $`p=N/M`$, $`q=1-p`$ and $`x=k/N`$ as in the [fidelity theorem](fidelity_gain.md).

## Reorganize the copies reversibly

Group addresses by equality in order of first appearance. A computational basis string determines a set partition of the slots and a tuple of distinct addresses. Repeated addresses and values can be cleared against the first occurrence. This is a reversible rearrangement on the promised support. For a fixed number $`r`$ of blocks, each partition gives the same normalized state

```math
|\Phi_f^{(r)}\rangle=
\frac{\sum_{X}|X\rangle|f(X)\rangle}{\sqrt{(N)_r}},
```

where the sum runs over ordered distinct tuples and $`f`$ acts componentwise. The equal superposition of the partitions with $`r`$ blocks is known given $`k,r`$. Undo its preparation coherently, obtaining

```math
\sum_{r=1}^k\sqrt{w_r}\,|r\rangle|\Phi_f^{(r)}\rangle,
\qquad w_r=\frac{S(k,r)(N)_r}{N^k}.
```

Here $`S(k,r)`$ counts set partitions and $`(N)_r`$ is a falling factorial. Measure only **which pair** of adjacent counts contains the answer. Pair either all even upper endpoints with their predecessor or all odd upper endpoints with their predecessor, omitting invalid pairs. The parity choice is specified below. Return the uniform state $`u_M`$ on any unpaired count.

## Map both sectors into the same registers

Fix a pair $`r-1,r`$. Pad the registers to common sizes, including the full tensor space for the remaining addresses. Define one success operator by its two restrictions.

* Send the smaller sector unchanged to the garbage registers and append $`u_M`$ as output.
* In the larger sector select the subspace with exactly one address in the uniform direction $`u_N`$ and all other addresses perpendicular to it. Move that address and its value to the last slot, preserving the order of the others. Remove the uniform address. Project the slot record onto its uniform vector over $`r`$ possibilities.
* With the other $`r-1`$ values as coherent controls, project the last value perpendicular to their basis vectors and to $`u_M`$. Use this last value as output and the other address-value registers as garbage.

The slot labels in the second step are orthogonal before the final slot projection, so this is a contraction. The two restrictions have orthogonal **output** directions. Their sum therefore remains a contraction with no record of the sector left over. Take the complementary effect for failure and always emit $`u_M`$ there. No success flag is required.

## Calculate the interference

Let

```math
b=\frac{M-N}{M-r+1},\qquad h=(1-1/N)^{r-1}.
```

On the normalized larger sector the reordered slot branches coincide by simultaneous permutation symmetry. The slot projection gives a factor $`\sqrt r`$ in amplitude relative to a single branch. Contracting the specified last address against $`u_N`$ gives a factor $`1/\sqrt N`$ and leaves a uniform superposition on the $`N-r+1`$ unused image values, conditioned on each earlier tuple.

On the unused range the last projection removes the uniform direction on $`M-r+1`$ values. The surviving squared norm of this conditional vector is $`b`$. Its overlap with the full image target is $`b\sqrt{(N-r+1)/N}`$. Indeed the restriction of the target to that support is the unprojected vector times this square root. Each earlier value tuple uniquely fixes its address tuple. Thus the diagonal matrix element of the earlier address projections contributes $`h`$ to both a squared norm and an inner product with the unchanged smaller state.

Writing $`V_r`$ for the larger sector's success vector, we have proved

```math
\begin{aligned}
\Vert V_r\Vert^2&=(r/N)hb,\\
\langle\Phi_f^{(r-1)},s_f|V_r\rangle
&=\sqrt{r/N}\,h b\sqrt{(N-r+1)/N}.
\end{aligned}
```

The second line is real and positive. The cross term in fidelity is twice this line times $`\sqrt{p w_{r-1}w_r}`$. Measuring the individual count first would delete this term. The smaller sector already gives the baseline. The larger one can lose at most $`p w_r\Vert V_r\Vert^2`$ against the baseline, since all failures still return the uniform state. As $`q\le b\le 2q`$ and $`h`$ is bounded below, the total loss is at most $`2qx`$ and the gain before that loss is at least a constant times

```math
q\sqrt p\sum_{\rm pairs}\sqrt{(r/N) w_{r-1}w_r}.
```

## Why enough adjacent counts overlap

For $`k\ge4`$, the expected number $`k-r`$ of repeat occurrences is at most $`\binom{k}{2}/N`$ by counting equal pairs. With probability at least $`3/4`$,

```math
k-r\le 2k^2/N,\qquad r\ge 3k/4.
```

There are at least $`2r-k`$ singleton blocks. Merge two singletons. The reverse operation splits a doubleton, with at most $`k-r+1`$ choices in a partition into $`r-1`$ blocks. Counting the edges of this relation in both directions gives

```math
\frac{w_{r-1}}{w_r}
\ge\frac{\binom{2r-k}{2}}{(k-r+1)(N-r+1)}
\ge c\min\{1,k^2/N\}
```

on the displayed event, for an absolute $`c>0`$. Choose the parity with the larger sum, computable from the known weights. It captures at least half the sum over all adjacent pairs. The resulting gain is at least

```math
c' q\sqrt{px}\min\{1,k/\sqrt N\}-2qx.
```

The [streaming alternative](construction.md) guarantees a constant times $`qx`$. Choose the better certified bound, or mix the two methods with a sufficiently small constant probability of pairing. For $`k\le3`$ the second term inside the [theorem's bracket](fidelity_gain.md) is at most $`\sqrt{3}x`$, so streaming suffices. This completes the proof.

## Physical accounting

The collective method holds the supplied copies coherently, along with pattern, permutation and work registers. The input bank alone takes $`k(\lceil\log_2 N\rceil+\lceil\log_2 M\rceil)`$ qubits. The known finite-dimensional changes of basis and controlled projections require no function oracle. Their gate count and working memory have not been optimized. An unconditional implementation error in half trace distance of $`o(F_k-p)`$ preserves the order of the gain, because a target-projector probability changes by at most this distance. The copy theorem assumes ideal processing.
