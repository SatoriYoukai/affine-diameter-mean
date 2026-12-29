# The mean number of affine diameters of a convex body

**Siyuan Li** · [Paper](main.pdf) · [Source](main.tex)

Let $K$ be a convex body in dimension $d\ge 2$. An affine diameter joins two points of $K$ on opposite parallel supporting hyperplanes. Count each segment through an interior point once. A single supporting normal can account for infinitely many segments.

## Results

- [Theorems 1 and 2](main.pdf#page=1) characterize finiteness of the mean by surface area on the difference body. The integral over points of finite count divided by the **whole** volume is at most $2^d-1$, with equality exactly for simplices.
- [Theorem 3 and the capsule](main.pdf#page=2) give the sharp bound relative to difference-body volume and a negative answer to the question of Bárány, Hug and Schneider about facet directions.
- [Section 2](main.pdf#page=3) can be read separately. It treats Makeev’s question under positive curvature. In every dimension at least three, analytic bodies of constant width disprove the proposed lower estimate.
- [Section 6](main.pdf#page=12) characterizes when a Borel family of supporting normals sweeps out positive volume. When the mean is finite, it equals one exactly for centrally symmetric bodies.
- [Section 7](main.pdf#page=13) shows why almost every finite count persists under approximation and proves the simplex bound.
- [Section 8](main.pdf#page=16) proves the optimal coefficient $d/2^d$ for the integral over points of finite count relative to difference-body volume. For strictly convex bodies the bound controls the full integral, answering the upper bound question of Domokos and Lángi even if the curvature vanishes. The optimal ratio is approached by analytic bodies of positive curvature converging to a ball. The ball itself has ratio $1/2^d$.

Run `tectonic main.tex` to build the paper. No numerical certificates are required. The paper discloses proof overlap with a companion manuscript and the use of AI. There has been no independent human verification.
