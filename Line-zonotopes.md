__Definition__: A set $Z \subset \mathbb{R}^n$ is a _line zonotope_ if there exist $(\mathbf{M},\mathbf{G},\mathbf{c},\mathbf{S},\mathbf{A},\mathbf{b}) \in \mathbb{R}^{n \times n_\ell} \times \mathbb{R}^{n \times n_g} \times \mathbb{R}^{n} \times \mathbb{R}^{n_c \times n_\ell} \times \mathbb{R}^{n_c \times n_g} \times \mathbb{R}^{n_c}$ such that

$Z = \\{\mathbf{M} \delta + \mathbf{G} \xi + \mathbf{c}~: \delta \in \mathbb{R}^{n_\ell}, \lVert\xi\rVert_\infty \leq 1, \mathbf{S} \delta + \mathbf{A}\xi = \mathbf{b} \\}$

Line zonotopes are an extension of [[constrained zonotopes|Constrained zonotopes]] implemented in ZETA through the object `LZonotope`, located in the `objects` folder.