# Phylogenetic Tree Construction

This module builds phylogenetic trees from mitochondrial genomes produced by the `mitobee run` workflow. Users may optionally include additional reference mitochondrial genomes if they wish to compare their samples to previously published sequences.

## Overview

The workflow reconstructs phylogenetic relationships using predicted mitochondrial proteins and commonly used mitochondrial marker genes.

### 1. Genome Annotation

All mitochondrial genomes are first annotated using [**MitosS**](https://gitlab.com/Bernt/MITOS/-/tree/mitos2), which predicts protein-coding genes within each genome. The database for this is also downloaded in this section of the workflow. 
  - User can update the option to change the specific_db from `refseq89m` for metazoa to others in the `config/config.yaml` 

### 2. Protein Selection

From the set of predicted proteins, only genes that are **present across all genomes** are retained for downstream phylogenetic analysis. This ensures that the final alignment contains homologous sequences shared among all samples.
 - User should be careful that the reference genomes are complete, as partial mitogenomes can lead to poor quality of the tree. 

### 3. Protein Alignment

Each selected protein is aligned independently using [**MAFFT**](https://github.com/GSLBiotech/mafft), generating multiple sequence alignments for every gene.

### 4. Concatenated Alignment

The individual protein alignments are concatenated using an internal script provided in the workflow. The resulting combined alignment represents the shared mitochondrial protein dataset across all genomes.

### 5. Species Tree Inference

The concatenated alignment is used to construct a phylogenetic tree using [**IQ-TREE**](https://iqtree.github.io), which performs model selection and bootstrap analysis to estimate branch support.

### 6. Gene Trees

In addition to the concatenated protein tree, the workflow also generates **single-gene phylogenies** for two widely used mitochondrial marker genes: **COX1** and **COB**. 
  - User can alter these genes for others by updating the list in `config/config.yaml` 

These genes are commonly used for species identification and allow users to compare gene-level phylogenetic signals with the genome-wide tree.

## Input
- mitogenomes set, a directory

## Example command 

```
    #After the mitogenomes are made from the mitobee run results. Add other references to build a tree
    #Once again example with test files
    mitobee tree --input test-files/mitogenomes --extn fasta --output output -k all

```

## Output 
- PROCESSING: Intermediate file 
  - mitogenome/<sample>_consensus_mitogenome: MITOS outputs 
  - mitogenome/mafft: Mafft alignments 
  - mitogenome/iqtree: Tree results
- REPORTS
  - tree/mitogenome_phylo_tree.treefile
  - tree/mitogenome_phylo_tree.log

