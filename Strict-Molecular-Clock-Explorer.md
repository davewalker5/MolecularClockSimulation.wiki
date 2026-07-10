## Overview 

The Strict Molecular Clock Explorer provides an interactive environment for exploring the project’s strict molecular clock simulation and the complete workflow from sequence evolution to phylogenetic reconstruction.

Built on top of the strict clock simulation engine, the explorer allows simulation parameters to be adjusted interactively before generating a new evolutionary history with a single click. The resulting phylogenetic tree is displayed immediately, after which the simulated DNA sequences can be analysed using multiple evolutionary distance models, visualised as an interactive distance matrix and used to reconstruct phylogenetic trees with UPGMA or Neighbor Joining.

The explorer complements the existing command-line interface rather than replacing it. Both interfaces use the same underlying simulation, distance analysis and reconstruction modules, producing identical results while providing an interactive environment for experimentation and learning.

<img src="https://github.com/davewalker5/MolecularClockSimulation/blob/main/diagrams/strict-clock-explorer-simulation.png" width="100%">

## Features

The explorer currently provides:

- Interactive visualisation of the simulated phylogenetic tree
- Integrated sequence analysis workspace
- Pairwise sequence comparison
- Multiple evolutionary distance models
- Interactive distance matrix heat-map
- Distance correction visualisation
- Phylogenetic tree reconstruction
- Comparison of simulated and reconstructed trees
- Export of FASTA, Newick and analysis outputs

The command-line interface remains the recommended approach for automated generation of FASTA and Newick outputs, while the explorer is intended for experimentation and learning.

## Simulation Parameters

The explorer exposes the principal simulation parameters through an interactive sidebar.

Current parameters include:

| Parameter       | Description                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------- |
| Number of taxa  | Number of extant taxa to simulate.                                                            |
| Sequence length | Length of each simulated DNA sequence.                                                        |
| Mutation rate   | Probability of mutation during sequence evolution.                                            |
| Random seed     | Seed controlling the pseudo-random simulation. Identical seeds produce identical simulations. |
| Branching model | Strategy used to construct the phylogenetic topology (for example balanced or random).        |
| Root age        | Age assigned to the root of the simulated phylogeny.                                          |

After modifying one or more parameters, selecting **Generate** runs a new simulation using the updated configuration.

## Phylogenetic Tree

The primary output of the explorer is an interactive visualisation of the generated phylogenetic tree.

The displayed tree represents the *true* evolutionary history produced by the simulation. It is not inferred from sequence data, but rather is the ground truth against which future phylogenetic reconstruction algorithms can be compared.

Under the strict molecular clock model:

- All extant taxa terminate at the same evolutionary time.
- Branch lengths represent elapsed evolutionary time.
- Internal nodes represent simulated divergence events.

Different branching models may produce markedly different topologies while remaining fully ultrametric.

## Simulation Summary

Following each simulation the explorer displays a summary including:

- Number of taxa
- Sequence length
- Total simulated mutations
- Random seed

This information provides a concise overview of the generated simulation and allows runs to be reproduced simply by reusing the same parameter set and random seed.

## Analysis Workspace

Following each simulation, the explorer provides an integrated analysis workspace that allows the simulated data to be explored from multiple perspectives.

The analysis is organised into several tabs, each representing a different stage of the molecular phylogenetics workflow.

### FASTA Sequences

Displays the simulated DNA sequences for every taxon. These sequences represent the observed data from which evolutionary distances and phylogenetic trees are subsequently inferred.

### Newick Output

Displays the true simulated phylogenetic tree in standard Newick format, allowing comparison with reconstructed trees or export for use in external phylogenetic software.

### Distance Analysis

Calculates pairwise evolutionary distances directly from the simulated sequences.

<img src="https://github.com/davewalker5/MolecularClockSimulation/blob/main/diagrams/strict-clock-explorer-distance-matrix.png" width="100%">

The explorer allows different substitution models to be selected interactively, including Hamming distance, proportional distance and the implemented evolutionary correction models. Alongside the complete distance matrix, the explorer provides a detailed comparison of any selected pair of taxa, including observed substitutions, transition/transversion counts, corrected evolutionary distance and an explanation of the chosen substitution model.

Interactive heat-map visualisation helps reveal clusters of closely related taxa and the overall structure of the distance matrix.

### Reconstruction

Reconstructs a phylogenetic tree from the estimated evolutionary distances using UPGMA or Neighbor Joining.

<img src="https://github.com/davewalker5/MolecularClockSimulation/blob/main/diagrams/strict-clock-explorer-reconstruction.png" width="100%">

The reconstructed tree can be compared directly with the known simulated tree, allowing users to explore both the strengths and limitations of distance-based phylogenetic inference.

UPGMA assumes a constant molecular clock and produces rooted trees. Neighbor Joining does not assume equal evolutionary rates and reconstructs an unrooted tree that is often more accurate when evolutionary rates differ.

### Downloads

Provides convenient export of the generated simulation outputs for further analysis or use by external software.

## Relationship to the Command-Line Interface

The explorer is built directly on the project's simulation library.

The existing command-line interface remains fully supported and continues to provide generation of FASTA and Newick files suitable for downstream analysis.

The explorer is intended as an additional way of interacting with the simulator rather than an alternative implementation.

## Running the Explorer

To run the explorer, first create a virtual environment. From the root of the project:

```bash
python -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -e .
```

These commands are correct for MacOS/Linux but may need modification for Windows.

Once the environment has been created and activated, run the explorer as follows:

```bash
streamlit run src/strictclock/explorer.py
```
