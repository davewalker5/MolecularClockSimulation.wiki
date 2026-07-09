Neighbour Joining (NJ) reconstructs an unrooted phylogenetic tree from an existing distance matrix. Like UPGMA, it does not analyse DNA sequences directly. Instead, it works entirely from the estimated evolutionary distances between every pair of taxa.

Unlike UPGMA, however, Neighbour Joining does **not** assume that every lineage evolves at the same rate. Instead of repeatedly joining the two closest taxa, it identifies the pair whose joining best explains the overall pattern of distances across the entire dataset.

<img src="https://github.com/davewalker5/MolecularClockSimulation/blob/main/diagrams/nj-reconstruction.png" width="100%">

Because it does not rely on a strict molecular clock, Neighbour Joining can often reconstruct more accurate evolutionary relationships when substitution rates vary between lineages.

# The Basic Idea

Imagine that every taxon initially forms its own cluster.

The algorithm repeatedly performs five simple operations:

1. Calculate how far every taxon lies from all remaining taxa.
2. Identify the pair of taxa that are closest after accounting for those overall distances.
3. Join that pair into a new internal node.
4. Calculate the branch lengths from the new node to its children.
5. Update the distance matrix to include the new cluster.

This process continues until only three clusters remain, allowing the final unrooted centre of the tree to be reconstructed.

Unlike UPGMA, the algorithm does **not** simply join the smallest pairwise distance. Instead, it attempts to identify neighbouring taxa while compensating for differences in evolutionary rate across the tree.

# Why "Neighbour" Joining?

Two taxa are not necessarily close relatives simply because they have the smallest observed distance.

For example, one lineage may have evolved unusually slowly while another accumulated substitutions more rapidly. Looking only at the pairwise distances can therefore be misleading.

Neighbour Joining instead asks a different question:

> Which pair of taxa are most likely to be immediate evolutionary neighbours within the context of the entire dataset?

To answer this, it adjusts each pairwise distance using information from every remaining taxon before deciding which pair to join.

# The Q Matrix

Rather than selecting the smallest distance directly, Neighbour Joining first constructs a modified distance matrix known as the **Q matrix**.

For taxa *i* and *j*:

```text
Q(i,j) = (n − 2)d(i,j) − r(i) − r(j)
```

where:

- **n** is the number of remaining taxa
- **d(i,j)** is their observed distance
- **r(i)** is the sum of distances from taxon *i* to every remaining taxon
- **r(j)** is the sum of distances from taxon *j* to every remaining taxon

The pair with the smallest Q value is selected for joining.

Although the equation appears more complicated than UPGMA's arithmetic mean, its purpose is straightforward: it compensates for taxa that are generally distant from everything else, helping to identify genuine neighbouring lineages.

# Calculating Branch Lengths

Once two neighbouring taxa have been identified, the branch lengths to the new internal node are calculated separately.

Unlike UPGMA, the two branches are not necessarily equal.

If one lineage has accumulated substitutions more rapidly than the other, its branch will naturally become longer.

This allows the reconstructed tree to represent unequal evolutionary rates while still preserving the observed pairwise distances as closely as possible.

# An Unrooted Tree

Neighbour Joining reconstructs an **unrooted** tree.

Unlike UPGMA, it does not attempt to identify the position of the common ancestor or estimate divergence times. Instead, it reconstructs the pattern of evolutionary relationships between taxa.

Within this project, the algorithm stops when three clusters remain.

The final three pairwise distances are then used to calculate branch lengths from a central node to each remaining cluster.

Although exported as a three-child Newick root for convenience, this central node should not be interpreted as the biological root of the tree.

# When Neighbour Joining Works Well

Neighbour Joining performs well when:

- evolutionary rates differ between lineages
- evolutionary distances have been estimated accurately
- the distance matrix captures the true evolutionary relationships reasonably well

Unlike UPGMA, it does not require a strict molecular clock.

This makes it suitable for analysing both the Strict and Relaxed Molecular Clock simulations included in this project.

# Comparison with UPGMA

Both reconstruction algorithms begin with exactly the same distance matrix.

The difference lies entirely in the assumptions they make.

UPGMA assumes that all lineages evolve at approximately the same rate and therefore always produces a rooted ultrametric tree.

Neighbour Joining makes no such assumption. It instead reconstructs an unrooted tree whose branch lengths can differ between lineages.

This often produces a reconstruction that more closely matches the true evolutionary history when substitution rates vary.

# Example Reconstruction

The images below compare the true simulated tree with the Neighbour Joining reconstruction.

Although the branch lengths are not expected to match exactly, the reconstructed topology closely follows the original evolutionary relationships.

<img src="https://github.com/davewalker5/MolecularClockSimulation/blob/main/diagrams/nj-relaxed-hky85.png" width="100%">

# Running the Tree Reconstruction

To run the tree reconstruction algorithm, first create a virtual environment. From the root of the project:

```bash
python -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -e .
```

These commands are correct for macOS/Linux but may need modification for Windows.

Once the environment has been created and activated, run the reconstruction as follows:

```bash
python -m phylogeny --input "/path/to/distance_matrix_hky85.json" --method nj
```

When _--output_ is omitted, the reconstructed tree is written beside the input distance matrix using its _distance_metric_ value. The example above produces _nj_hky85.newick_.

Use _--output /path/to/custom_tree.newick_ to override the destination.

The output uses Newick format with six decimal places for every branch length.

For example:

```text
((A:0.042000,B:0.031000,C:0.027000),D:0.018000);
```

Unlike UPGMA, the exported tree represents an **unrooted** reconstruction. The outermost grouping exists for Newick compatibility and should not be interpreted as the biological root of the tree.