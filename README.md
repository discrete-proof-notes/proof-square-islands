# Square islands on two rows and a counterexample to the dyadic construction

[Original question / 原题](https://acta.hu/download.phtml?id=3086#page=14)

Eszter K. Horváth, Gábor Horváth, Zoltán Németh and Csaba Szabó conjectured in Remark 10 of their 2010 paper that their binary construction s always gives the maximum possible number f of square islands. We find f(3,n)=⌊2n/3⌋ for every n≥1 in their gridpoint notation. Their formula gives s(3,n)=⌊n/2⌋ for n≠3, and s(3,3)=2. Thus their conjecture fails for every n≥5 in this strip. [Original paper, §§2.1–2.2 and Remark 10](https://acta.hu/download.phtml?id=3086)

**A counterexample from the definition.** A 2-by-4 rectangle of cells, equivalently 3-by-5 gridpoints, has the following heights by rows:

    2 1 0 1
    1 1 0 0

Islands are axis-aligned squares all of whose neighboring exterior cells, including diagonal neighbors, have height strictly below the minimum inside. The first two columns form a 2-by-2 island, and there are one-cell islands at the top left and top right. This yields 3 islands, while the construction gives s(3,5)=2. In the source's binary expansion, only the 2-by-4 gridpoint block contributes, and it contributes two.

**Exact answer for strips.** By Lemma 2 of the paper, the gridpoint sets of any two islands are nested or disjoint. A maximal island in a strip of three gridpoint rows has gridpoint side 2 or 3. All maximal islands use the middle gridpoint row, so their intervals of gridpoint columns are disjoint. A side-2 island contributes just itself. A side-3 island contains at most one additional side-2 island since all its possible side-2 subgrids share its central gridpoint. Thus an interval of width 2 contributes at most one, and an interval of width 3 at most two. Summing gives f(3,n)≤⌊2n/3⌋.

For the reverse inequality use successive disjoint 3-column blocks, each with a side-3 island and one nested side-2 island. Use a final side-2 island if two columns remain. Lemma 2 realizes this family by a single height function, including the whole board when it is square. The count is ⌊2n/3⌋. Substitution of 3=2+1 in the source's binary recurrence gives s(3,n)=⌊n/2⌋+1_{n=3}. The two-row construction determines the exact extremum, not just a larger lower bound.

The same projection argument gives f(3,…,3,n)=⌊2n/3⌋ in every dimension at least two. All maximal hypercubes meet the central grid line parallel to the long side. A side-3 hypercube contains at most one proper island because all its side-2 subcubes share its central gridpoint. In particular (3,…,3,6) gives f=4 while the two contributing dyadic blocks give s=2+1=3. This directly addresses the higher-dimensional formulation of Remark 10 as well.

The argument uses the paper's nested/disjoint characterization and does not determine f on boxes of arbitrary dimensions. AI-assisted note for independent review.
