# Finite verification

Run the checks from the repository root with Python 3.10 or later and the standard library.

```bash
python3 verification/run_all.py --check
```

This compares a fresh run with [results.json](results.json) without writing to it. Expect `status` to be `passed`, with 3 injection spectra, 698 coherent pair contractions, 7 tuple cases, 426 projection inputs, 343 occupancy identities, 434 hypergeometric comparisons and 432 large hook comparisons. Run `python3 verification/run_all.py` to regenerate the file.

The checks use integers and exact fractions. The report labels floating-point summaries and finite-field ranks separately. Fidelity means the probability of the pure target, and trace distance means half the trace norm.

## Fidelity gain

### Injection spectra

The [fidelity bound](../science/fidelity_gain.md) uses different harmonic weights for the supplied copies and the projected output. The script lists every injection and builds both transposition sums by swapping addresses and values. It obtains the joint projector columns by polynomial interpolation. This works at these sizes because distinct diagrams have distinct content sums. Transitivity makes one column per projector sufficient for the normalized traces.

| Domain size | Range size | Copies | Injections | Source leakage | Lower domain weight | Largest output eigenvalue |
|---:|---:|---:|---:|---:|---:|---:|
| 2 | 3 | 1 | 6 | 1/6 | 1/2 | 5/6 |
| 3 | 5 | 1 | 60 | 2/15 | 1/3 | 31/45 |
| 4 | 5 | 2 | 120 | 11/80 | 11/16 | 7/8 |

For the source, the checks use actual agreement counts and compare the transposition deficit with the average number of distinct addresses in raw strings. For the output, they compute the centered transitions from image intersections and compare every return with its branching prediction. They reconstruct the entrywise product of the equal-tail projector and the target Gram from the resulting eigenvalues. Its largest eigenvalue bounds the projected mass for any positive semidefinite garbage matrix of the prescribed trace, including one with varying diagonal. Optimizing processor fidelity is a separate question.

These small spectra test finite identities outside the theorem's small-copy regime. Within that regime, a separate calculation using full hook products checks 170 return bounds and 446 moves to a larger tail. It includes every tail through one eighth of the domain size for sizes 8, 16, 32 and 64, both with one extra value and with twice as many values as addresses.

### Coherent pairing

The [pairing construction](../science/coherent_pairing.md) can produce a positive cross term only if the two branches share the same garbage registers. The script sums amplitudes for every distinct address tuple and every choice of the removed slot. It includes repeated addresses in the remaining tensor space after projection. For each garbage basis element it checks orthogonality to the uniform output and to each retained value, then contracts against the smaller branch and the target. It checks the sign of the overlap separately before comparing squares.

| Domain size | Range size | Copies | Paired counts | Coverage |
|---:|---:|---:|---|---|
| 3 | 6 | 2 | 1 and 2 | All 120 injections |
| 3 | 8 | 3 | 1 and 2 | All 336 injections |
| 4 | 5 | 3 | 1 and 2, then 2 and 3 in a separate run | All 120 injections per pair |
| 16 | 17 or 32 | 2 | 1 and 2 | One injection per range size |

The report gives the larger branch's success probability, the squared overlap and the squared positive interference term. For rational relative amplitudes the script also adds the two amplitudes directly before squaring and includes the uniform fallback on failures and unpaired counts. For example, at 16 addresses, 32 values and two copies, the paired channel has unconditional fidelity 136733/246016. The construction need not beat independent projections on each finite instance.

A separate recurrence counts address strings by appending one symbol at a time. It checks the probability of the occupancy window and the lower bound on adjacent weights in 160 cases, with domain sizes 32, 64, 256 and 1024 and every copy count from four through one eighth of the domain size.

## Further checks

| Calculation | Finite scope |
|---|---|
| [Index projection and fallback](../science/construction.md) | All injections from 2 to 3, 3 to 5 and 4 to 6 symbols. Compare the uniform and linearly weighted projections and include failure in the half-trace distance for a fixed fallback. |
| Zero-copy target and matching paths | Average target matrices for the first two sizes. Count paths in matching unions for all 426 injections. |
| [Occupancy and deletion](../science/input_harmonics.md) | Every agreement count for domain sizes 2 through 12 and positive copy counts up to half the domain size. Check deletion fibers against central transpositions on seven tuple spaces. |
| [Large-range output](../science/output_harmonics.md) | Compare hypergeometric tails with factorial moments for domain sizes 1 through 6 and admissible range sizes up to 24. Also test fourth-power ranges at sizes 64, 128 and 256. |
| Hook ratios and cutoff | Compare full hooks with cancellation on small diagrams and test representative tails through 255 boxes on large diagrams. Check every cutoff through one thirty-second of the domain size at sizes 64, 96, 128, 256 and 1024 for three range sizes each. |
| [Constant-error contradiction](../science/copy_lower_bound.md) | Compare the positive mass gap squared with 5/9 at domain sizes 64, 65, 96, 128, 256, 1024 and 4096. |

The tuple cases use domain size and tuple length pairs (4, 1), (4, 2), (5, 2), (6, 2), (6, 3), (7, 3) and (8, 3). The script checks full characteristic polynomials through dimension 30. For dimensions 120, 210 and 336 it checks three exact trace moments and ranks over two finite fields. The modular ranks alone do not determine rational rank.

These diagnostics do not build large injection Grams, optimize all quantum channels or prove asymptotic bounds. The [scientific account](../science/model.md) supplies the proofs.

## Hosted mathematics

The separate `Hosted mathematics` pull-request job checks presentation on GitHub at wide and narrow viewports. It probes the repository README before capturing the pinned Markdown inventory. It runs on same-repository pull requests with read-only contents access, no persisted checkout credentials and no secret inputs. Reports and screenshots are retained for fourteen days for visual review.
