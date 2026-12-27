# One-vertex deletion for two cut isolates with a common neighbor

## Original statement

Let $G$ be a finite simple cubic graph of order $n$. Let $D$ be a minimum 1-limited dominating set of size $n/2+1$. This means each vertex outside $D$ has a neighbor in $D$, each vertex in $D$ has at most one neighbor outside it, and no smaller set has these properties. Assume the graph of edges between $D$ and its complement has precisely two isolated vertices $x,y$, both in $D$, and every other vertex has degree one. Assume $x$ and $y$ have a common neighbor in $D$. Then there exists $z\in D$ for which $G[D\setminus\{z\}]$ is 2-regular on $n/2$ vertices.

## Source or original work

Goran Radić, Gordana Radić, Aleksandra Tepeh, Structural aspects of 1-limited domination in cubic graphs, arXiv:2610.26259v1 (2026). Section 4, page 14, two isolated cut vertices with a common neighbor.

## Definitions and assumptions

Cubic means degree three at every vertex. The cut graph keeps only edges between the two parts. An induced subgraph keeps all edges whose endpoints are selected.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 4 — the two isolated cut vertices

https://arxiv.org/pdf/2610.26259v1

Paper 6b2e57132bb559634f6959a9 / 5 / section-four-two-isolated-cut-vertices

SHA-256: db6b43229e34259b35ce2e29acb619ba24af8ae16b7dc3773e3c6b5d01dbdbc1

Section 4, page 14, two isolated cut vertices with a common neighbor

If $x$ and $y$ have a common neighbor in $G[D]$, then Proposition 4(i) again yields $c_{\mathrm{ind}}(G)\ge n/2$.
