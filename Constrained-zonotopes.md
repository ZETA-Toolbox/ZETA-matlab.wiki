__Definition__: A set $Z \subset \mathbb{R}^n$ is a _constrained zonotope_ if there exist $(\mathbf{G},\mathbf{c},\mathbf{A},\mathbf{b}) \in \mathbb{R}^{n \times n_g} \times \mathbb{R}^{n} \times \mathbb{R}^{n_c \times n_g} \times \mathbb{R}^{n_c}$ such that

$Z = \\{\mathbf{G} \xi + \mathbf{c}~: \lVert\xi\rVert_\infty \leq 1, \mathbf{A}\xi = \mathbf{b} \\}$

Constrained zonotopes are an extension of [[zonotopes|Zonotopes]] implemented in ZETA through the object `CZonotope`, located in the `objects` folder.