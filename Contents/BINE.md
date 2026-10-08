### Descrizione dello stato dell'arte
To explain why we
expect Bine trees to reduce the number of bytes on global links
compared to standard binomial trees, we start by considering the distance between communicating ranks. In standard distance-halving
binomial trees, two communicating ranks differ for the bit in position 𝑠 − 𝑖 − 1 (i.e., the distance is 𝛿𝑏𝑖𝑛𝑜𝑚𝑖𝑎𝑙 (𝑖) = 2
𝑠−𝑖−1
). In distancehalving Bine trees3
, however, the negabinary representations of
the two communicating ranks differ in the 𝑠 − 𝑖 least significant
bits, which are all equal to 1 for one rank, and all equal to 0 for the
other rank. Thus, the distance between the two ranks at step 𝑖 is:
𝛿𝑏𝑖𝑛𝑒 (𝑖) = |
Í𝑠−𝑖−1
𝑗=0
(−2)
𝑗
| = |
1
3
−
1
3
(−2)
𝑠−𝑖
| ≈ 2
𝑠−𝑖
3
.
In binomial trees, the maximum distance between ranks is 𝑝/2,
so the distance between communicating ranks coincides with their
modular distance. This allows us to compare Bine and standard
binomial trees in terms of modular distance and to quantify the
reduction in distance between communicating ranks using the ratio:
𝛿𝑏𝑖𝑛𝑒 (𝑖)
𝛿𝑏𝑖𝑛𝑜𝑚𝑖𝑎𝑙 (𝑖)
=
2
𝑠−𝑖
3 · 2
𝑠−𝑖−1
=
2
3
(2)
