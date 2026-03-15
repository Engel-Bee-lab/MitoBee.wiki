# Reference-based Mitogenome Extraction

This module of **MitoBee** reconstructs a mitochondrial genome by extracting reads that map to a user-provided reference mitogenome. The goal is to recover a consensus sequence for each sample using a closely related mitochondrial reference.

## Overview

1. **Quality control**
   FastP for quality control

2. **Reference Mapping**
   Trimmed reads are mapped against a reference mitochondrial genome supplied by the user. The reference should ideally come from a closely related species to maximize mapping accuracy.

3. **Read Extraction and Consensus Generation**
   Reads that successfully map to the reference are used to build a consensus mitochondrial genome for each sample.

4. **Low-Coverage Masking**
   Positions with insufficient read support are masked to prevent unreliable base calls:

   * Sites with **read depth ≤ 10** are replaced with **N** in the consensus sequence.

5. **Quality Filtering of Consensus Genomes**
   To ensure only reliable assemblies are reported, each consensus genome is evaluated based on the proportion of masked positions.

   * If **more than 33% of the consensus sequence consists of Ns**, the assembly is considered **low quality**.
   * In this case, the mitogenome for that sample **fails quality control and is not reported**.

## Input 
- Metagenomic reads, paired end 
- Reference host

## Output

For each sample, the module produces:
- PROCESSING: All the intermediate results from all the tools run
- REPORTS:
  - QC/: Includes the QC stats for each metagenome. For example:  

Sample: test1
Total Reads: 12768112
QC Reads: 12768114
Mapped Reads: 3447
Percentage of Mapped Reads: 0.03%


Samples that fail the masking threshold (>33% Ns) will **not produce a final mitogenome sequence**, indicating that insufficient mitochondrial signal was present in the dataset.

## Recommendations

* Use a **closely related mitochondrial reference genome** to improve mapping efficiency and consensus accuracy.
* Samples with **very low mitochondrial read content** may fail the quality threshold due to extensive masking.
