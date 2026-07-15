# Analyzing a Social Network Using Linear Algebra

**By Molly Shay and Radiah Khan**

## Overview

We modeled a real social network of 20 Smith College first-years based on one-on-one texting relationships, then applied two linear algebra techniques to extract structural insights from the network.

## Methods

### PageRank
- Constructed an adjacency matrix from the texting graph and derived a Markov transition matrix with a teleportation parameter (α) to avoid rank sinks.
- Iteratively computed the stationary rank vector (converged by iteration 50) to identify the most "important" node in the network.
- Analyzed the effect of α on the spectral radius ρ(M), balancing realism and convergence speed.

### Spectral Clustering (Community Detection)
- Computed the graph Laplacian and its eigenvalues to detect natural community structure.
- Applied spectral clustering using the smallest eigenvalues/eigenvectors to partition the network into 3 and 4 communities.
- Validated results against known friend groups — the algorithmic clusters closely matched real-world social circles.

## Key Findings

- **PageRank** identified the most connected individual as the highest-ranked node, consistent with qualitative expectations.
- **Spectral clustering with 3 communities** recovered the three known friend groups (Molly's, Addie's, Genevieve's) plus one isolated node.
- **Spectral clustering with 4 communities** further subdivided the network, revealing a bridge node connecting two clusters.

## Tools

- **MATLAB** — adjacency matrix construction, eigenvalue decomposition, iterative PageRank, spectral clustering, network visualization
