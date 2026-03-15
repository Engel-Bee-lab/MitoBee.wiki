# Reference search 

This module helps identify an appropriate mitochondrial reference genome to use with the `mitobee run` workflow. It is particularly useful when a suitable reference mitogenome is not already known for the organism of interest.

The workflow evaluates how well sequencing reads map to a set of candidate mitochondrial references and ranks them based on mapping statistics. The highest-ranked reference genome can then be used for downstream mitogenome reconstruction.

## Overview
This module helps identify an appropriate mitochondrial reference genome to use with the mitobee run workflow. It is particularly useful when a suitable reference mitogenome is not already known for the organism of interest.

The workflow evaluates how well sequencing reads map to a set of candidate mitochondrial references and ranks them based on mapping statistics. The highest-ranked reference genome can then be used for downstream mitogenome reconstruction.

### Mapping strategy 
Reads are mapped against the provided reference set, and several mapping metrics are calculated for each reference sequence:
- Total number of mapped reads
- Number of high-quality (unique) alignments
- Breadth of coverage
- Mean read depth

These metrics are combined into a score that ranks candidate references.

## Inputs
- Metagenome reads, Illumina paired end reads 
- Reference datasets: Includes either mitogenomes or specific genes
  Based on this, add params `--mode mitogenome` or `--mode gene`.

## Outputs 
For each sample, the workflow produces intermediate mapping statistics as well as a final ranked summary:
- PROCESSING 
- REPORTS